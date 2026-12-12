# Báo cáo Kỹ thuật Backend — Plugin `otsd-graph` (OTSD – OTSA – Wazuh)

> [!NOTE]
> **Mục đích tài liệu:** Tổng hợp toàn bộ các quyết định kiến trúc, xử lý dữ liệu đặc thù và lỗi thực tế đã phát hiện & khắc phục trên máy lab `10.30.20.25` để phục vụ buổi báo cáo kỹ thuật với giảng viên (ngày `2026-12-01`).
> - **Nhánh mã nguồn:** `feat/otsd-graph` (commits `7815fd4`, `ef0ed43`) trong `http://10.30.20.10/ot/otsd/OTSD-Plugins`
> - **Nền tảng:** OpenSearch Dashboards `2.19.6` · Wazuh `4.14.9` · OpenSearch Indexer (`wazuh-cluster`)

---

## 1. Kiến trúc tổng thể Backend (`server/`)

Toàn bộ backend chạy trực tiếp trong tiến trình server của OpenSearch Dashboards (plugin gốc `@2.19.6`), **không dựng thêm server trung gian ngoài** và **không bao giờ gửi thông tin xác thực OpenSearch/Wazuh xuống trình duyệt**.

```mermaid
flowchart LR
    UI["Frontend UI (5 vùng)"]
    R1["POST /api/otsd_graph/query"]
    R2["GET /api/otsd_graph/nodes/{id}"]
    CFG["config.json + loader.ts"]
    QB["query_builder.ts (_msearch)"]
    TF["transform.ts (pure function)"]
    WC["wazuh_client.ts (wazuhCore + TTL cache)"]
    ND["node_detail.ts (Promise.all)"]
    OS[("OpenSearch 9200\narchives / alerts / states")]
    WZ[("Wazuh API 55000\n/agents (JWT)")]

    UI --> R1
    UI --> R2
    R1 --> CFG
    R1 --> QB
    QB --> OS
    R1 --> WC
    OS --> TF
    WC --> TF
    TF --> UI

    R2 --> CFG
    R2 --> ND
    ND --> WC
    WC --> WZ
    ND --> OS
    ND --> UI
```

**Danh sách module chính:**
- Cấu hình ngoài mã nguồn: [config.json](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/config/config.json), [loader.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/config/loader.ts)
- Dựng truy vấn & biến đổi đồ thị: [query_builder.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/services/query_builder.ts), [transform.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/services/transform.ts)
- Kết nối Wazuh API & tổng hợp 3 tab phụ: [wazuh_client.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/services/wazuh_client.ts), [node_detail.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/services/node_detail.ts)
- Định tuyến & kiểm tra đầu vào (`@osd/config-schema`): [graph.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/routes/graph.ts), [node_detail.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/routes/node_detail.ts)

---

## 2. Các kỹ thuật

### 2.1. Xử lý 2 nguồn log khác schema trong cùng 1 index (`pf_sshd` vs `Suricata`) bằng `_msearch`
- **Vấn đề thực tế trên `10.30.20.25`:** Trong cả `wazuh-archives-4.x-*` và `wazuh-alerts-4.x-*`, hai nguồn log mạng quan trọng nhất dùng **hai bộ tên trường khác hoàn toàn nhau**:

| Thuộc tính | Profile `pf_sshd` (Tường lửa OPNsense / SSH) | Profile `suricata` (IDS Suricata luật OT) |
| :--- | :--- | :--- |
| IP nguồn / đích | `data.srcip` / `data.dstip` | `data.src_ip` / `data.dest_ip` |
| Cổng đích / Giao thức | `data.dstport` / `data.protocol` | `data.dest_port` / `data.proto` |
| Mức cảnh báo | `data.action` (`pass`/`block`) & `rule.level` | `data.alert.severity` (`"1"` cao nhất → `"4"` thấp nhất) |
| Bẫy kỹ thuật | `sshd` **thiếu `data.dstip`** | **`rule.level` luôn bằng `3`** — lọc theo `rule.level` sẽ mất sạch Suricata! |

- **Giải pháp đã code:**
  - Khai báo `profiles[]` trong `config.json` thay vì viết cứng trong code.
  - `buildMsearchPlan()` đóng gói toàn bộ profile thành **1 request `_msearch` duy nhất** sang OpenSearch.
  - `transformMsearchResponses()` gộp các cạnh cùng chiều (`source|target`) từ mọi profile thành 1 cạnh duy nhất, giữ tổng `count` và tách riêng từng nguồn trong **`countBySource`** (`{ pf_sshd: ..., suricata: ... }`).

---

### 2.2. Lọc bỏ ~92,5% nhiễu `otsd-telemetry.json` và chỉ lấy aggregation (`size: 0`)
- **Vấn đề thực tế:** Trên `.25`, `wazuh-archives-4.x-*` có **6,37 triệu bản ghi**, trong đó **5,89 triệu dòng (~92,5%)** là log telemetry phần cứng `/var/log/otsa/otsd-telemetry.json` không hề có IP kết nối mạng.
- **Giải pháp đã code:**
  - **Bắt buộc** chèn điều kiện `{ exists: { field: profile.match.exists } }` (`data.srcip` hoặc `data.src_ip`) vào `bool.filter` ở **mọi truy vấn** → loại 100% nhiễu telemetry ngay từ tầng filter cache của OpenSearch.
  - Luôn đặt `size: 0` và `track_total_hits: false` để **không kéo log thô về Node.js**, chỉ nhận các bucket aggregation đã gom sẵn từ OpenSearch.
  - Luôn đặt **`minimum_should_match: 1`** trong mọi khối `bool` có cả `filter` và `should` (tránh bẫy mặc định của OpenSearch khiến `should` trở thành tùy chọn và trả về toàn bộ index).

---

### 2.3. Tách nhánh `outbound_no_dst` cho log SSH thiếu IP đích & Fallback giao thức ICMP
- **Log SSH (`sshd`) thiếu `data.dstip`:** Thực tế khảo sát trên `.25` cho thấy các bản ghi `sshd` (`rule.id: 5710`) chỉ có `data.srcip` + `data.dstuser` + `agent.ip`, hoàn toàn không có `data.dstip`.
  - Backend tách riêng 3 nhánh aggregation ngang hàng: `outbound` (có `dstip`), `outbound_no_dst` (không có `dstip` → gom theo `agent.ip`), và `inbound` (khớp `dstip` hoặc `!exists(dstip) && agent.ip`).
- **Log ICMP không có cổng đích (`dstport` / `dest_port`):** Khi `ports.buckets` rỗng, `transform.ts` tự động lấy tên giao thức từ `protos.buckets` (`data.proto` / `data.protocol`, ví dụ `"icmp"`), nên cạnh ICMP vẫn hiển thị rõ nhãn dịch vụ thay vì để trống.

---

### 2.4. Hai lỗi schema thật phát hiện & sửa kịp khi đối chiếu read-only với `10.30.20.25`

> [!IMPORTANT]
> Đây là 2 điểm rất dễ bị bỏ sót nếu chỉ test trên mock hoặc dữ liệu tự tạo, đã được bắt và sửa triệt để nhờ chạy script đối chiếu read-only trực tiếp với `10.30.20.25`:

1. **`data.alert.severity` trên `.25` có kiểu `keyword` (chuỗi `"1".."4"`), không phải `long`:**
   - Dùng aggregation `min` trên trường `keyword` bị OpenSearch trả lỗi `illegal_argument_exception` ở 6 shard.
   - **Cách sửa:** Đổi sang `terms` aggregation (`suricata_sevs`) và lọc `terms` bằng mảng chuỗi (`["1"]`, `["1","2"]`) → chạy sạch **108/108 shard**, hoạt động đúng với cả `keyword` lẫn `long`.
2. **Trường IP của `wazuh-states-inventory-networks-wazuh.manager` là `network.ip`:**
   - Schema ECS của Wazuh `4.14.9` lưu địa chỉ IP card mạng ở `network.ip` (không phải `network.address`).
   - **Cách sửa:** Cập nhật `mergeInterfacesAndNetworks()` ưu tiên đọc `network.ip` trước khi fallback sang `network.address`, đồng thời lọc bỏ MAC giả `00:00:00:00:00:00` (như card `enc0` đang `down`).

---

### 2.5. Quy tắc nâng mức cảnh báo sau gom (Post-Aggregation Severity Escalation)
- Mức cảnh báo được tính theo **2 tầng**:
  1. **Tầng bản ghi (trong từng profile):**
     - `pf_sshd`: `rule.level` (`≥12 critical`, `≥10 high`, `≥7 medium`, còn lại `low`); riêng `archives` nếu có `data.action = "block"` tối thiểu `medium`.
     - `suricata`: ánh xạ trực tiếp từ `data.alert.severity` (`1 → high`, `2 → medium`, `3/4 → low`), **tuyệt đối không lọc theo `rule.level`**.
  2. **Tầng cạnh (sau khi gộp bucket ở `transform.ts`):**
     - Nếu số lần `block` trên cùng 1 cạnh **≥ `repeatBlockThreshold` (20)** → nâng mức cạnh lên tối thiểu **`high`**.
     - Nếu cạnh đi qua **cổng OT nhạy cảm (`502` Modbus, `102` S7)** và có `block` hoặc mức `≥ medium` → nâng lên tối thiểu **`high`**.
- **Chi tiết ở `query_builder.ts`:** Khi người dùng lọc `minSeverity = high` trên `wazuh-archives-4.x-*`, query vẫn giữ lại các dòng `data.action = "block"` gửi lên `transform.ts` để kiểm tra có vượt ngưỡng nâng mức hay không rồi mới lọc lần cuối sau nâng mức — tránh làm sót các luồng bị chặn lặp lại.

---

### 2.6. Cắt `topN` toàn cục, tính `otherLogs`, loại cạnh tự nối & Gom nhóm subnet `/24`
- **Loại cạnh tự nối (self-loop):** Mọi bucket có `source === target` bị loại bỏ ngay khi gộp cạnh.
- **Cắt `topN` toàn cục minh bạch:** Sắp xếp mọi cạnh theo `count` giảm dần (ưu tiên thêm `severity` rồi `id` để kết quả xác định), giữ đúng `topN` cạnh đầu. Tổng `count` của các cạnh bị cắt cộng với `sum_other_doc_count` từ OpenSearch được trả về trong **`meta.otherLogs`** và bật **`meta.truncated = true`** để UI hiện banner cảnh báo trung thực.
- **Gom subnet `/24` an toàn (`applySubnetGrouping`):**
  - Chỉ kích hoạt khi tổng số node vượt `groupingThreshold` (`25`).
  - **Guard bảo vệ:** Tự động bỏ qua `otsd`, `otsa`, `user:`, `centerId`, và **IPv6** (kiểm tra `isValidIpv4()` chặt 4 octet `0–255`), chỉ gom các host IPv4 cùng `/24` có từ 2 máy trở lên thành compound node `net:x.y.z.0/24`.

---

### 2.7. Cách gọi Wazuh API chuẩn `OTSD-Plugins` (`wazuhCore`) + Cache TTL & Graceful Degrade
- **Tận dụng hạ tầng có sẵn của OSD/Wazuh (`context.wazuh_core`):**
  - Khai báo `"optionalPlugins": ["wazuhCore"]` trong `opensearch_dashboards.json`.
  - Gọi `/agents` qua `context.wazuh_core.api.client.asInternalUser.request('GET', '/agents', ...)` — **tự động tái sử dụng cấu hình `wazuh.yml`, xác thực JWT và cơ chế tự cấp lại token 15 phút** mà không phải lưu thêm password trong plugin.
- **Chống quá tải Wazuh API (rate limit 300 req/phút):**
  - Cache danh sách `/agents` trong bộ nhớ server theo `agentCacheTtlSec` (**300 giây**) kèm **in-flight deduplication** (nhiều request đến cùng lúc dùng chung 1 Promise) và error cache ngắn (**20 giây**).
- **Xử lý đặc thù Manager `000` & Graceful Degrade:**
  - Agent `000` (`wazuh.manager`) báo IP là `127.0.0.1` trong Wazuh API → backend tự ánh xạ sang `config.otsd.ip` (`10.30.20.25`) để bấm vào node OTSD vẫn tìm đúng agent `000`.
  - Khi nhiều agent cũ/mới trùng IP (do lab revert snapshot), luôn ưu tiên agent có `status === 'active'`.
  - Nếu Wazuh API tạm không kết nối được (như môi trường dev local không chạy Wazuh Manager), `wazuh_client.ts` tự hạ cấp sạch về `[]` và `node_detail.ts` đọc dự phòng từ `wazuh-states-inventory-system-wazuh.manager` để API không bao giờ lỗi 500.

---

### 2.8. Truy vấn song song 3 tab phụ (`Promise.all`) & chống mất lịch sử khi đổi `agent.id`
- **Tối ưu tốc độ:** `getNodeDetail()` bắn song song bằng `Promise.all` tối đa 5 truy vấn (`alerts`, `interfaces`, `networks`, `packages`, `vulnerabilities`), mỗi truy vấn đều bọc `safeSearchHits()` để nếu index chưa tồn tại trên cluster mới thì trả `[]` sạch sẽ.
- **Chống mất cảnh báo cũ khi CI-Live re-enroll:** Do trên `.25` một máy OTSA (như `otsa-sa01`) có nhiều `agent.id` lịch sử khác nhau (`044`, `040`, `042`...), Tab Cảnh báo lọc theo **`agent.ip` + `agent.name` + các trường IP nguồn/đích** (cả `pf` lẫn `suricata`) thay vì khóa cứng `agent.id`. Nhờ đó ngay cả **thiết bị OT không cài agent** vẫn hiện được các cảnh báo Suricata/pf liên quan tới IP của nó.
- **Tính chính xác 3 trạng thái Tab Lỗ hổng (`vulnScanStatus`):**
  - `no_agent`: không cài agent → bỏ qua truy vấn inventory & vulnerabilities.
  - `unsupported_os`: tên OS chứa từ khóa trong `unsupportedVulnOsKeywords` (`freebsd`, `openbsd`, `netbsd`, `bsd`) → **không gọi truy vấn lên index CVE**, trả thông báo rõ cho người dùng.
  - `scanned`: hệ điều hành được hỗ trợ (Linux/Windows) → truy vấn `wazuh-states-vulnerabilities-wazuh.manager`, sắp xếp theo `vulnerability.score.base` (CVSS) giảm dần.

---

### 2.9. Bảo mật, kiểm soát đầu vào & đối chiếu thực nghiệm
- **Whitelist & Validate chặt:** Toàn bộ payload request được validate bằng `@osd/config-schema`; chỉ cho phép truy vấn các index có mặt trong whitelist `config.json`, từ chối ngay (`400 Bad Request`) nếu truyền index lạ.
- **Truy vấn OpenSearch bằng quyền phiên hiện tại:** Dùng `context.core.opensearch.client.asCurrentUser` (kế thừa RBAC & xác thực của OpenSearch Dashboards).
- **Kết quả kiểm chứng thực tế:**
  - **Đối chiếu read-only trên `10.30.20.25`** (`10.30.20.35`, `wazuh-archives-4.x-*`, 60 ngày): `_count` = **9.669** vs query của plugin = `8.984 (out) + 0 (no_dst) + 685 (in) - 0 (self) = 9.669` (**khớp 100%, 0 sai số**).
  - **Unit test (`yarn test:jest --ci`):** **5/5 suite, 20/20 test PASS** (phủ đủ `query_builder`, `transform`, `wazuh_client`, `node_detail`, `ping`).
  - **Build production (`2.19.6`):** Đóng gói sạch `otsdGraph-2.19.6.zip` trong 7 giây, có đầy đủ `server/config/config.json`.

---

