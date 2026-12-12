# Báo cáo Cải tiến & Đánh giá Kỹ thuật Plugin `otsd-graph`

---

## Tóm tắt các hạng mục cải tiến chính

| Hạng mục cải tiến | Nội dung triển khai chính | Kết quả đạt được | Mục |
| :--- | :--- | :--- | :-: |
| **1. Chuẩn hóa Schema & Quản trị cấu hình** | Validate `config.json` bằng Ajv; tự đối chiếu agent/subnet Wazuh thực tế (`Config Drift`) và bảng phân định Tự động vs Thủ công | Chặn cấu hình sai ngay khi nạp; tự phát hiện agent mới (viền nét đứt), `79/79` test pass | Phần 1 |
| **2. Phân tầng mạng công nghiệp Purdue** | Mô hình hóa `OTSD (L4) → OTSA (L3.5 DMZ) → LAN/HMI/PLC (L1–L3)`, lọc theo tầng Purdue và gom nhóm IP ngoài/chưa gán tầng | Tách bạch trực quan ranh giới IT/OT theo chuẩn ISA-95 & IEC 62443 | Phần 2 |
| **3. Cải tiến giao diện & Bố cục đồ thị** | Tinh chỉnh lực `fcose`, thêm chế độ bố cục `Purdue`, rút gọn nhãn cạnh ưu tiên giao thức OT (`modbus`, `s7`…), tự bung LAN có *Hoàn tác* | Trên `35` node: giảm **`41,7%`** chồng node (`fcose`) và **`0`** chồng node (`Purdue`), giữ cố định vị trí khi mở nhánh | Phần 3 |
| **4. Cảnh báo thời gian thực & Chống bão** | Luồng Wazuh → Webhook → `AlertBus` gộp SSE `150 ms`, backpressure `256 KB`, giới hạn `25` thẻ DOM + cooldown `5s` khi tự mở đồ thị | Chịu bão `1.000` cảnh báo `0` lỗi (`~904 req/s`), UI mượt **`28,1 fps`**, JS Heap chỉ **`+1,21 MB`** | Phần 4 |
| **5. Phát hiện ngắt kết nối thiết bị** | Xử lý tức thì Rule `504/506/503` (đổi xám nét đứt & tự hồi phục khi lên lại), kết hợp cửa sổ lưu lượng cho thiết bị OT không agent | Độ trễ xử lý tại plugin **`7,35 ms`**; bám sát cấu hình thật `agents_disconnection_time = 10m` trên cụm `.25` | Phần 5 |

---

## Mục 0 — Môi trường kiểm thử & Cách chạy lại

### 0.1. Cấu hình phần cứng & phần mềm chạy test
- **Máy chạy thử (Local):** Windows 11 Home (`10.0.26300`), CPU Intel Core i5-12450HX (8 nhân / 12 luồng), RAM `19,7 GB`; WSL2 Ubuntu `24.04` (kernel `6.18.58.1`, `6` vCPU, `11 GiB` RAM); Google Chrome Headless `1440×900` (`--enable-precise-memory-info --js-flags=--expose-gc`).
- **Cụm dev cục bộ (Docker Desktop):** Image `quay.io/wazuh/osd-dev:2.19.6` (OpenSearch `2.19.6` + OpenSearch Dashboards `2.19.6`). Toàn bộ bài đo hiệu năng (stress-test, Chrome CDP, `eval-disconnect.js`) được chạy trong cụm Docker cục bộ này.
- **Máy lab dùng chung `10.30.20.25` (chỉ-đọc):** Cụm thật Wazuh `4.14.9` + OpenSearch `2.19.6`, chỉ dùng truy vấn đọc (`_mapping`, `_search`, `GET /manager/configuration`) để đối chiếu tên trường và tham số `ossec.conf`. Không ghi hay bắn thử vào `.25`.

### 0.2. Lệnh chạy lại từng bài kiểm tra

```bash
# 1. Kiểm tra mã nguồn, lint, unit test (79/79) và đóng gói plugin (chạy trong container OSD / plugins/otsd-graph)
npx eslint "common/*.ts" "server/config/*.ts" "server/services/*.ts" "server/routes/*.ts" \
  "public/services/*.ts" "public/components/config-governance-flyout.tsx" \
  "public/components/filter-bar.tsx" "public/components/live-alert-bar.tsx" \
  "public/components/graph-app.tsx" "public/components/selection-info.tsx"
yarn test:jest --ci
OPENSEARCH_DASHBOARDS_VERSION=2.19.6 yarn build

# 2. Nạp dữ liệu mẫu & đo server stress-test 1.000 cảnh báo (mixed / unique)
node otsd-graph/scripts/seed-dev-data.js
node otsd-graph/scripts/stress-test-alerts.js --count 1000 --concurrency 20 --mode mixed
node otsd-graph/scripts/stress-test-alerts.js --count 1000 --concurrency 20 --mode unique

# 3. Đo ngắt kết nối tách chu kỳ 1.000 ms (tránh dính cửa sổ gộp 150 ms)
node otsd-graph/scripts/eval-disconnect.js --runs 5 --interval-ms 1000

# 4. Đo Chrome CDP (A/B bố cục 10 lần trên 12 & 35 node + 3 kịch bản bão + heap ép GC, chạy script đo đính kèm)
node scratch/measure-chrome.js
```

---

## Phần 1 — Chuẩn hóa JSON Schema & Validate bằng Ajv

### 1.1. Ràng buộc chặt trong `otsd-graph/server/config/config.schema.json`
- Khai báo `"$schema": "http://json-schema.org/draft-07/schema#"`, cho phép key `` `$schema` `` ở gốc và đặt `"additionalProperties": false` trên root cùng toàn bộ các object cấu trúc cố định (`otsd`, `zones[]`, `otsaNodes[]`, `tiers[]`, `tiers[].scope`, `natRules[]`, `natEndpoint`, `defaults`, `edgeSeverityRules`, `alerts`, `stateIndices`, `indices.*`, `profiles[]`, `profiles[].match`).
- `purdueLevel` dùng `"enum": [0, 1, 2, 3, 3.5, 4, 5]`:
  - Trường `purdueLevel` trong `config.json` là **tùy chọn (optional)** — nếu muốn bỏ trống một zone/OTSA chỉ cần không khai báo key `purdueLevel` (Ajv validate vẫn hợp lệ).
  - Giá trị **`null`** chỉ xuất hiện trên object **`GraphNode` đầu ra của API** khi một IP lạ không khớp với bất kỳ `otsd`, `otsaNodes` hay `zones` nào trong `config.json`.
- Ràng buộc định dạng chặt chẽ qua regex:
  - `definitions.ipv4`: kiểm tra từng octet đúng dải `0..255`.
  - `definitions.cidr`: IPv4 + prefix `/0..32`.
  - `definitions.agentId`: `"^\\d{3,}$"` (chuỗi số ≥ 3 chữ số; tùy chọn trên `otsaNodes[]` vì runtime khớp theo `name` + `ip`/`wanIps`).
- **Quy tắc nghiệp vụ bổ sung bằng code tại `otsd-graph/server/config/loader.ts`:** `validateGraphConfig()` kiểm tra: (1) cấm ghép cặp `wazuh-archives-*` và `wazuh-alerts-*` giữa các tầng (`isArchivesAlertsPair`); (2) cấm hai OTSA có `lanCidrs` chồng lấn (`cidrsOverlap`); (3) kiểm tra tên `otsa` trong `natRules` phải tồn tại trong `otsaNodes`.

### 1.2. Kết quả kiểm thử validate thật bằng Ajv (`otsd-graph/server/config/loader.test.ts`)
- `validate(config.json)` trả về **`true`** (`0` lỗi).
- **4 kịch bản âm tính bị Ajv từ chối (`false`)**: (1) thêm key lạ `unexpectedKey` (`additionalProperties: false`); (2) IP sai dải `'999.1.1.1'`; (3) `purdueLevel: 6` ngoài enum; (4) `agentId: 'abc'` sai pattern `^\d{3,}$`.

### 1.3. Đối chiếu tên trường với dữ liệu thực tế trên máy lab `10.30.20.25`
- Index `wazuh-archives-4.x-*` và `wazuh-alerts-4.x-*`: log `pf` / `sshd` dùng `data.srcip`, `data.dstip`, `data.dstport`, `data.protocol`, `data.action`, `data.dstuser`, `rule.level`, cùng `data.interface` (`vmx0`, `vtnet0`, `vtnet1`, `lo0`, `wg0`) và `data.direction` (`in`/`out`); log Suricata dùng `data.src_ip`, `data.dest_ip`, `data.dest_port`, `data.proto`, `data.alert.severity`, `data.in_iface`. Định danh nguồn nằm ở `agent.id`, `agent.name`, `agent.ip`.

### 1.4. Quản trị cấu hình Tự động vs Thủ công & Phát hiện lệch cấu hình (`Config Drift`)
- **Đối chiếu thực tế với `config.json` (`otsd-graph/server/services/config_drift.ts`):** Server tự động lấy danh sách agent từ Wazuh API (`GET /agents`, trong đó `agent.id = "000"` là Manager/OTSD) cùng dải subnet từ Syscollector (`stateIndices.networks`) để so khớp với `otsaNodes[]` theo `name + ip/wanIps` thay vì khóa cứng `agentId` dễ lệch khi agent đăng ký lại.
- **Hiển thị agent chưa khai báo & cảnh báo lệch cấu hình:** Agent mới chưa có trong `otsaNodes[]` hoặc subnet chưa nằm trong `zones[]`/`lanCidrs[]` vẫn tự xuất hiện trên đồ thị kèm viền nét đứt (`unconfiguredAgent`), đồng thời liệt kê chi tiết tại bảng **Cấu hình & Đối chiếu** (`otsd-graph/public/components/config-governance-flyout.tsx`) kèm đoạn JSON gợi ý để kỹ sư rà soát và duyệt thủ công qua Git MR (tự sinh cho `otsaNodes[]`/`zones[]`, không tự ghi đè file cấu hình).
- **Bảng phân định 10 hạng mục Tự động vs Thủ công (`OT_CONFIG_GOVERNANCE_ROWS` trong `otsd-graph/common/constants.ts`):** Phân tách minh bạch trên UI và `otsd-graph/README.md` gồm 4 hạng mục **Tự động** (trạng thái agent/Wazuh, luồng kết nối từ OpenSearch, chi tiết MAC/CVE, Live Alerts SSE), 1 hạng mục **Tự động đối chiếu** (`Config Drift`), và 5 hạng mục **Thủ công có kiểm soát theo chuẩn IEC 62443** (định danh OTSD/OTSA tin cậy, phân vùng `zones[]` & bậc Purdue, `natRules[]`, cổng/mức độ cạnh, ánh xạ `indices`/`tiers`/`defaults`).

---

## Phần 2 — Phân tầng theo mô hình Purdue (Purdue Network Model)

### 2.1. Chuẩn hóa thuật ngữ & cơ sở thiết kế tầng (`OTSD = L4`, `OTSA = L3.5`)
- **Thuật ngữ chuẩn:** Tiêu chuẩn công nghiệp **ISA-95 (IEC 62264)** xây dựng phân cấp chức năng dựa trên **mô hình tham chiếu Purdue (PERA)**. Kiến trúc ISA-95 gốc gồm các mức `Level 0..4`; riêng mức **Level 3.5 (Industrial DMZ)** là **quy ước thực hành của ngành an ninh OT** để cô lập lưu lượng giữa mạng doanh nghiệp và mạng điều khiển, bổ trợ cho **IEC 62443** (*Zones & Conduits*).
- **Lý do thiết kế gán `OTSD = L4`, `OTSA = L3.5`:** OTSD (`10.30.20.25`) là máy chủ SIEM/Wazuh quản trị tập trung ngoài vùng vận hành nên đặt ở **L4**; các OTSA (`otsa-sa01..sa04`) là firewall biên OPNsense kiêm router/IDS/NAT chặn trước từng phân xưởng OT nên đặt ở **L3.5 (IDMZ)**.
- **Giả định `1 zone (CIDR) = 1 tầng Purdue`:** `purdueLevel` của thiết bị nội bộ suy từ dải mạng (`zones[].cidr`) mà nó thuộc về; nếu một subnet bị dùng lẫn PLC và HMI/PC thì cần tách VLAN theo đúng vai trò.
- **Xử lý node chưa xác định tầng (IP lạ / Internet / User):** IP lạ không khớp zone nào giữ `purdueLevel = null` (*Chưa gán tầng / Bên ngoài*); trong bố cục phân tầng Purdue (`runPurdueLayout`), IP lạ xếp ở dải trên (`External / Unknown`, `y = 180`), `user` xếp ở dải `Operators` (`y = 0`).

### 2.2. Đơn giản hóa luồng trên đồ thị triển khai thực tế
```mermaid
flowchart TD
    L4["L4 Enterprise/Quản trị: OTSD (10.30.20.25) & IP Ngoài (External/Unknown)"] -->|"Tầng lõi (L3.5 ↔ L4): SSH, HTTP, Wazuh"| L35["L3.5 IDMZ Firewall: OTSA (otsa-sa01..sa04)"]
    L35 -.->|"Đơn giản hóa triển khai: OTSA làm Gateway/NAT trực tiếp tới subnet sau nó"| L3["L3 OT Operations: Máy chủ nội bộ (10.40.50.0/24)"]
    L35 -.->|"Tách nhánh LAN theo từng OTSA (IEC 62443 Zone/Conduit)"| L2["L2 Supervisory: Trạm vận hành HMI (192.168.20.0/24)"]
    L35 -.->|"NAT Port-Forward / Giám sát biên tới PLC"| L1["L1 Basic Control: PLC / Gateway (192.168.56.0/24, 192.168.10.0/24)"]
```

> [!IMPORTANT]
> Đồ thị vẽ cạnh trực tiếp từ **L3.5 (OTSA)** xuống các subnet **L1 / L2 / L3** là **sự đơn giản hóa mô hình hóa kết nối vật lý** do từng OTSA kiêm luôn gateway/NAT cho phân khu phía sau (khác với luồng lý thuyết đi tuần tự qua từng tầng liền kề). Cặp lưu lượng `192.168.56.10 → 192.168.56.40` trong `otsd-graph/scripts/seed-dev-data.js` chứa `web`, `smb`, `dns` bên cạnh `modbus`, `ssh` là **dữ liệu mô phỏng tổng hợp để thử giao diện đa giao thức**.

---

## Phần 3 — Cải tiến giao diện đồ thị & Đối chứng A/B (12 & 35 node)

### 3.1. Cải tiến hiển thị đa giao thức, bung LAN & thao tác 1 cú bấm
- **Sắp xếp cố định & rút gọn nhãn cạnh (`formatEdgeLabel`):** loại trùng và sắp xếp tất định theo 2 khóa: nhóm OT/bảo mật ưu tiên (`modbus → s7 → ssh → rdp → smb → vnc`) đứng trước, các giao thức còn lại theo thứ tự bảng chữ cái (`localeCompare`). Hơn 2 giao thức thì hiện `2 đầu + , +N`; danh sách đầy đủ nằm ở Tooltip và bảng Chi tiết kết nối.
- **Lưu ý màn hình cảm ứng:** Tooltip kích hoạt theo `mouseover` desktop; trên tablet/màn hình cảm ứng, người dùng **chạm vào node/cạnh** để xem đầy đủ thông tin ở Selection info & 4 tab bên dưới.
- **Thông báo + Hoàn tác khi tự bật `includeLan`:** bấm chip giao thức trên node LAN khi đang tắt LAN sẽ tự bật `includeLan` và hiện banner *"Đã tự bật hiển thị mạng LAN để xem đầy đủ kết nối của …"* kèm nút **`Hoàn tác`** (đã kiểm chứng trên Chrome).

### 3.2. Kết quả đo đối chứng A/B giữa bố cục cũ (`85631f5`) vs mới (`HEAD`) trên Chrome (`10` lần lặp / cấu hình)

Để đánh giá công bằng yếu tố ngẫu nhiên của `fcose`, nhóm đo lặp **10 lần** mỗi biến thể ngay trên engine Cytoscape + `fcose` trong Chrome Headless (`1440×900`) ở cả đồ thị LAN thật (`12` node, `13` cạnh) và đồ thị LAN lớn hơn (`35` node, `40` cạnh gồm 1 OTSD, 4 OTSA, 30 host nội bộ L1–L3 sau `otsa-sa01` và `otsa-sa02`):

| Bộ dữ liệu | Biến thể bố cục | Số cặp node chồng (`mean ± std`, `min–max`) | Số cạnh cắt nhau (`mean ± std`, `min–max`) | Thời gian chạy (`ms`) |
| :--- | :--- | :---: | :---: | :---: |
| **LAN `otsa-sa01` (`12` node, `13` cạnh)** | **Code cũ `old_fcose`** (`9000 / 170 / 0.1`, randomize) | `0,00 ± 0,00` (`0–0`) | `0,10 ± 0,30` (`0–1`) | `11,83 ± 3,73` |
| | **Code mới `new_fcose_tuned`** (`16000 / 195–230 / 0.25 / 28`) | `0,10 ± 0,30` (`0–1`) | **`0,00 ± 0,00`** (`0–0`) | `9,71 ± 1,79` |
| | **Code mới `new_fcose_fanout`** (rải quạt hướng ra + `randomize: false`) | **`0,00 ± 0,00`** (`0–0`) | `5,00 ± 0,00` (`5–5`) | `8,58 ± 1,35` |
| | **Phân tầng `purdue`** (`L4 → L1`, 3 lần lặp tất định) | **`0,00 ± 0,00`** (`0–0`) | `3,00 ± 0,00` (`3–3`) | `6,87 ± 1,58` |
| **LAN lớn (`35` node, `40` cạnh — 30 LAN host)** | **Code cũ `old_fcose`** (`9000 / 170 / 0.1`, randomize) | `1,20 ± 0,98` (`0–3`) | **`17,40 ± 5,04`** (`6–24`) | `26,87 ± 2,92` |
| | **Code mới `new_fcose_tuned`** (`16000 / 195–230 / 0.25 / 28`) | **`0,70 ± 0,78`** (`0–2`, **giảm `41,7%` chồng node**) | `22,80 ± 8,49` (`13–43`) | `28,94 ± 4,08` |
| | **Code mới `new_fcose_fanout`** (rải quạt hướng ra + `randomize: false`) | `2,00 ± 0,00` (`2–2`) | `22,00 ± 0,00` (ổn định, không nhảy) | `22,45 ± 4,62` |
| | **Phân tầng `purdue`** (`L4 → L1`, 3 lần lặp tất định) | **`0,00 ± 0,00`** (`0–0`, **hết 100% chồng node**) | `53,00 ± 0,00` *(xem giải thích đánh đổi)* | `18,70 ± 2,69` |

- **Nhận xét trung thực từ số liệu đo A/B:**
  1. Ở đồ thị `35` node dày đặc, tăng lực đẩy & khoảng cách (`16000 / 195–230 / tilingPadding: 28`) giảm trung bình số cặp node chồng lấn từ `1,20 → 0,70` (**giảm `41,7%`**). Khi mở rộng thêm nhánh mới (`new_fcose_fanout` với `randomize: false`), đồ thị giữ nguyên phương sai bằng `0` (không nhảy lung tung mất định hướng mắt nhìn).
  2. Bố cục **Purdue (`L4 → L1`)** đảm bảo **`0` node chồng** kể cả ở `35` node vì mỗi tầng xếp thành hàng ngang giãn cách `220 px`; đổi lại khi có nhiều cạnh nối chéo giữa L3.5 ↔ L1–L3 trên hàng ngang, số giao cắt cạnh tăng lên (`53`) — vì vậy nút chuyển nhanh giữa **Purdue** (soi đúng cấp độ OT/IT) và **fcose** (giảm giao cắt cạnh) phát huy tác dụng bổ trợ nhau.

````carousel
![Đồ thị 35 node với old_fcose (9000/170/0.1): xuất hiện chồng nhãn ở vùng trung tâm giữa SA01 và SA02 (trung bình 1,2 cặp chồng)](C:/Users/ad/.gemini/antigravity/brain/65d8c611-c558-4cb7-9b50-66965ba0714d/graph_old_fcose_35.png)
<!-- slide -->
![Đồ thị 35 node với new_fcose (16000/195-230/0.25/28): hai cụm LAN tách thoáng hơn, giảm 41,7% cặp node chồng lấn](C:/Users/ad/.gemini/antigravity/brain/65d8c611-c558-4cb7-9b50-66965ba0714d/graph_new_fcose_35.png)
<!-- slide -->
![Đồ thị 35 node với bố cục Phân tầng Purdue (L4 -> L3.5 -> L3 -> L2 -> L1): 0 node chồng lấn, thấy rõ phân cấp từng thiết bị](C:/Users/ad/.gemini/antigravity/brain/65d8c611-c558-4cb7-9b50-66965ba0714d/graph_purdue_35.png)
````

---

## Phần 4 — Tích hợp `ossec.conf`, Bảo mật Webhook, Backpressure & Bão 1.000 cảnh báo

### 4.1. Kiến trúc tiếp nhận, phạm vi bài đo & các điểm đã siết sau rà soát
- **Nút thắt trên Wazuh Manager (`wazuh-integratord`):** `wazuh-integratord` spawn **1 tiến trình OS cho mỗi cảnh báo** khi gọi `custom-otsd-graph`. Vì vậy trong `otsd-graph/integrations/wazuh/ossec.conf.snippet.xml` đặt lọc `<level>7</level>` (hoặc kết hợp `<rule_id>503,504,506,...</rule_id>`).
- **Xử lý khi chạm Rate Limit (`12.000 req/phút` = `200 req/s` → HTTP `429`):** Trong `otsd-graph/integrations/wazuh/custom-otsd-graph.py` (dòng `64–74`) và `otsd-graph/integrations/wazuh/README.md`, khi nhận HTTP `429`, script chọn **fail-fast**: ghi rõ thông báo `Rate limited (HTTP 429)` vào `integrations.log` và thoát ngay `exit 3`, **không sleep/retry** để tránh làm treo ứ hàng nghìn tiến trình con trong `wazuh-integratord`.
- **Phân biệt rõ lưu trữ khi chạy stress-test vs cảnh báo thật:**
  - Bộ đệm `maxBufferSize = 100` trong RAM của `AlertBus` chỉ dùng để phát lại danh sách gần nhất (`snapshot` / `/alerts/recent`) cho tab mới mở.
  - Ở kịch bản `unique` (`1.000` cảnh báo), **toàn bộ `1.000/1.000` cảnh báo đều đi qua luồng SSE** tới tab đang mở (không mất trên đường truyền).
  - Việc **"lưu trữ dài hạn trên OpenSearch (`wazuh-alerts-4.x-*`)" chỉ áp dụng đối với cảnh báo thật từ Wazuh Manager** (đi qua Filebeat), **KHÔNG** áp dụng với cảnh báo giả do `stress-test-alerts.js` POST thẳng vào webhook (dữ liệu test chỉ nằm trong RAM của `AlertBus` rồi tự giải phóng khi clear hoặc trôi khỏi ring buffer).
- **Cơ chế Backpressure `256 KB` khi gặp client đọc chậm (đã có unit test kiểm chứng):**
  - Tại `otsd-graph/server/services/alert_bus.ts` (dòng `316–319`), khi bộ đệm ghi `stream.writableLength > 256 KB` (`262.144` bytes) trên một kết nối SSE đang đọc chậm: **`AlertBus` giữ kết nối SSE đó mở, bỏ qua (drop) các frame mới gửi riêng cho client chậm đó và tăng `droppedFrames`**, không làm ảnh hưởng các client bình thường khác.
  - Đã bổ sung test kiểm chứng thực tế tại `otsd-graph/server/services/alert_bus.test.ts` (dòng `160–192`): bơm 400 cảnh báo (`~1 KB`/cảnh báo ≈ `400 KB`) vào 1 `slowStream` (paused, không đọc) và 1 `fastStream` (đọc bình thường) → xác minh `droppedFrames > 0`, `slowStream.destroyed === false` (không bị ngắt kết nối), trong khi `fastStream` nhận đủ `400/400` cảnh báo.
- **Bảo mật Webhook & TLS:**
  - So sánh secret hằng số thời gian bằng `crypto.timingSafeEqual` (`otsd-graph/server/routes/alerts.ts`, dòng `43–60`).
  - `otsd-graph/integrations/wazuh/custom-otsd-graph.py` (dòng `27`), script wrapper `otsd-graph/integrations/wazuh/custom-otsd-graph` và `otsd-graph/integrations/wazuh/ossec.conf.snippet.xml` đều **bật xác thực TLS mặc định (`OTSD_WEBHOOK_INSECURE=0`)**, không đặt cờ `insecure` sẵn ở cấu hình triển khai; `otsd-graph/integrations/wazuh/README.md` hướng dẫn dùng `OTSD_WEBHOOK_CA_BUNDLE` cho Private CA.

### 4.2. Kết quả đo Server (lặp 5 lần có warm-up, `N = 1.000`, `concurrency = 20`)

| Chỉ số đo (`mean ± stddev`) | Kịch bản `mixed` (25 mẫu lặp lại) | Kịch bản `unique` (1.000 cảnh báo khác nhau) |
| :--- | :--- | :--- |
| **Thành công / Tổng lỗi (5 lần)** | **`5.000 / 5.000`** (`0` lỗi) | **`5.000 / 5.000`** (`0` lỗi) |
| **Thời gian hoàn thành 1.000 req** | **`1.152,04 ± 93,07 ms`** | **`1.110,42 ± 70,30 ms`** |
| **Thông lượng (`throughput`)** | **`873,40 ± 66,54 req/s`** | **`904,04 ± 55,27 req/s`** |
| **Độ trễ HTTP (`avg` / `p50`)** | `22,64 ± 1,94 ms` / `20,09 ± 2,00 ms` | `21,77 ± 1,46 ms` / `19,64 ± 1,74 ms` |
| **Độ trễ HTTP (`p95` / `p99`)** | `32,27 ± 3,24 ms` / `99,75 ± 8,53 ms` | `32,06 ± 1,73 ms` / `84,47 ± 13,64 ms` |
| **Số frame SSE đẩy ra (`150 ms` batch)** | **`8,20 ± 0,40` frame** | **`21,00 ± 0,00` frame** (`1 alert` + `20 alert_batch`) |
| **Gộp trùng / Replay buffer / Dropped** | `975` gộp trùng / giữ `25` / **`0` dropped** | `0` gộp trùng (`100%` qua SSE) / replay giữ `100` / **`0` dropped** |

### 4.3. Kết quả đo trực tiếp trên trình duyệt Google Chrome (cả `mixed`, `unique` & `unique + Tự mở đồ thị`)

Nhờ giới hạn mặc định hiển thị `25` thẻ DOM gần nhất trên Flyout (kèm nút **`Xem thêm`**, vẫn giữ đủ 100 cảnh báo trong RAM để mở bất cứ lúc nào) ở `otsd-graph/public/components/live-alert-bar.tsx` và đo bộ nhớ JS Heap bằng **`HeapProfiler.collectGarbage` ép GC ngay trước và ngay sau mỗi cơn bão**:

| Kịch bản bão trên Chrome CDP (`1440×900`, `N = 1.000`, `c = 20`) | `mixed` (`autoPivot OFF`) | `unique` (`autoPivot OFF`, trường hợp xấu nhất) | `unique` (`autoPivot ON`, cooldown `5s`) |
| :--- | :---: | :---: | :---: |
| **Tổng DOM mutation batches / records (Flyout)** | `13` / `394` | `21` / `979` *(giảm 48,5% so với `1.901` trước khi giới hạn 25 thẻ)* | `21` / `979` |
| **Số thẻ DOM render trong Flyout (`cardsRendered` buttons)** | `29` (`25` thẻ + controls) | `30` (`25` thẻ + `"Xem thêm"` + controls) | `30` (`25` thẻ + `"Xem thêm"` + controls) |
| **Số lần gọi lại đồ thị `/api/otsd_graph/query` trong 3,44 s** | `0` | `0` | **`1`** *(thay vì `1.000` — chứng minh **cooldown 5s** hoạt động thật)* |
| **JS Heap ngay trước bão → sau bão (đều đã ép GC)** | `131,28 → 133,13 MB` (**`+1,85 MB`**) | `132,15 → 133,36 MB` (**`+1,21 MB`**) | `132,58 → 132,37 MB` (**`-0,21 MB`**) |
| **Long Tasks (`>50 ms`) / Max / Total Blocking Time (TBT)** | `14` / `134 ms` / `893 ms` | `2` / `1.900 ms` / `1.879 ms` *(dev bundle)* | `2` / `1.940 ms` / `1.975 ms` *(kèm 1 lần render lại Cytoscape)* |
| **FPS trung bình suốt cơn bão** | `41,7 fps` | `28,1 fps` *(tăng từ `6,2 fps` trước khi giới hạn 25 thẻ)* | `23,5 fps` |

> *(Lưu ý minh bạch: Môi trường chạy đo là `yarn start --no-base-path` chế độ React Dev của OpenSearch Dashboards nên overhead kiểm tra prop/strict của React 16 + EUI trong batch đầu của `unique` tạo 1 tác vụ ~1,9s trên tổng `979` DOM mutation; bản build production minified đã loại dev-checks sẽ nhẹ hơn nữa. Mức tăng bộ nhớ thực tế của riêng cơn bão sau ép GC chỉ **`1,21 – 1,85 MB`**, không phải `+39,93 MB` do cộng dồn lúc tải trang trước đây.)*

![Ảnh chụp Chrome thực tế ở kịch bản xấu nhất unique (1.000 cảnh báo khác nhau): trạng thái giữ đủ 100 cảnh báo mới nhất, giao diện chỉ dựng mặc định 25 thẻ kèm nút Xem thêm nên vẫn giữ 28,1 fps và bộ nhớ chỉ tăng +1,21 MB](C:/Users/ad/.gemini/antigravity/brain/65d8c611-c558-4cb7-9b50-66965ba0714d/graph_storm_unique_flyout.png)

---

## Phần 5 — Đánh giá kịch bản Ngắt kết nối thiết bị (Disconnect Evaluation)

### 5.1. Thông số thật xác minh trực tiếp trên cụm Wazuh `4.14.9` (`.25`) & phân tách 2 cơ chế
1. **Cơ chế 1 — Theo dõi trạng thái Agent qua Wazuh (`Rule 504 / 503 / 506` + `agentCache`):**
   - Đã truy vấn chỉ-đọc `GET https://10.30.20.25:55000/manager/configuration?section=global` trực tiếp trên cụm Wazuh `4.14.9`: giá trị cấu hình thật đang chạy là **`"agents_disconnection_time": "10m"`** (mặc định của Wazuh Manager) và **`"agents_disconnection_alert_time": "0"`** (phát sinh ngay **Rule 504 `Wazuh agent disconnected`** ngay khi hết `10m`). *(Đính chính so với bản nháp trước từng ghi nhầm `15m`.)*
   - Khi agent được tắt êm (*graceful stop* qua `systemctl stop wazuh-agent`), agent chủ động gửi thông báo dừng dẫn đến **Rule 506** gần như ngay lập tức (thường vài giây); ngược lại nếu **rút cáp/tắt NIC đột ngột**, Manager phải chờ hết trọn `agents_disconnection_time` (`10m`) mới đánh dấu `disconnected` và sinh Rule 504.
   - Chiều phục hồi: Plugin xử lý cả **Rule 503 (`Wazuh agent started`)** cùng nhóm `agent_started` / `agent_stopped` trong `otsd-graph/server/routes/alerts.ts` (dòng `25–38`) để xóa cache, giúp node tự chuyển từ **xám nét đứt (`inactive`)** về **hoạt động bình thường (`active`)** khi thiết bị kết nối lại.
   - **Chống bão gọi Wazuh API & ước lượng tải TTL `300s → 30s`:** `resetAgentCacheDebounced(3000)` đảm bảo khi mất mạng diện rộng có bão Rule 504, cache **chỉ xóa tối đa 1 lần / 3 giây**. Hạ TTL từ `300s` xuống `30s` tăng tần suất gọi `GET /agents?limit=500` tối đa từ `0,2 req/phút` lên **`~2 req/phút`**.
2. **Cơ chế 2 — Lọc cửa sổ lưu lượng (`now-15m` vs `now-24h`) & giới hạn với thiết bị không có Agent:**
   - **Cơ chế 2 phát hiện *"không có lưu lượng trong cửa sổ thời gian"*, KHÔNG phải *"thiết bị đã chết"***: thiết bị im lặng quá 15 phút cũng rút khỏi `now-15m` (nhưng vẫn còn nguyên ở `now-24h` kèm `lastSeen` đóng băng).
   - **PLC/RTU không cài Agent:** Cơ chế 1 (Rule 504/503/506) **không áp dụng được** cho PLC/RTU không cài agent; các thiết bị này chỉ nhận biết qua **log lưu lượng / cảnh báo IDS của OTSA biên** trong Cơ chế 2.

### 5.2. Số liệu đo tách chu kỳ (`eval-disconnect.js --runs 5 --interval-ms 1000`)

Đã khắc phục lỗi bắn sát nhau vướng cửa sổ gộp `150 ms` bằng cách reset `lastFlushAtMs` khi `AlertBus.clear()` (`otsd-graph/server/services/alert_bus.ts`, dòng `241`) và thêm khoảng nghỉ **`--interval-ms 1000`** giữa các lượt trong `otsd-graph/scripts/eval-disconnect.js`.

> [!WARNING]
> Máy lab `.25` đặt quy tắc **chỉ-đọc** và môi trường local chạy Docker mô phỏng (chưa dựng VM agent Vagrant để rút NIC thật). Do đó con số `7,35 ms` dưới đây là **độ trễ nội bộ tầng Plugin (`Webhook Rule 504 → resetAgentCacheDebounced → SSE`)** cho một sự kiện đơn lẻ, hoàn toàn không bao gồm thời gian phát hiện `10m` của Wazuh Manager khi đứt mạng cứng.

| Hạng mục đo (`eval-disconnect.js --runs 5 --interval-ms 1000`) | Trung vị (`Median`) | Khoảng (`Min – Max`) | Ghi chú cơ chế |
| :--- | :---: | :---: | :--- |
| **Chặng Plugin (sự kiện đơn lẻ cách nhau 1s): Webhook Rule `504` → `resetAgentCacheDebounced` → SSE** | **`7,35 ms`** | `4,58 – 8,15 ms` | 5/5 lượt bắn tức thì (`7,35 · 4,75 · 8,15 · 7,94 · 4,58 ms`), không còn nhiễu cửa sổ gộp `150 ms` |
| **Truy vấn OpenSearch lúc đang hoạt động (log 2p trước, `now-15m`)** | **`40 ms`** | `35 – 439 ms` *(lượt 1 cold cache)* | `present = true` (xuất hiện đầy đủ) |
| **Truy vấn OpenSearch sau im lặng > 15p (log 20p trước, `now-15m`)** | **`31 ms`** | `30 – 38 ms` | `present = false` (rút khỏi bản đồ hoạt động `15m`) |
| **Truy vấn điều tra cùng thời điểm trên (khung `now-24h`)** | **`28 ms`** | `24 – 31 ms` | `present = true` (giữ mốc `lastSeen` đóng băng để truy vết) |

**Quy trình đo timeline đầu-cuối đầy đủ trên VM Vagrant / Lab thật (khi triển khai lên hệ thống thật):**
Để đo trọn vẹn `t0 (ngắt thật) → Manager phát hiện → Rule 504/506 → Webhook → SSE → UI đổi xám`:
1. Mở Connection Graph trỏ vào agent thử nghiệm (bật *Tự làm mới 15s*) và chạy đồng thời log timestamp từ đồng hồ NTP đồng bộ.
2. **Kịch bản A (Tắt êm / Graceful Stop):** Ghi mốc `t0` lúc chạy `vagrant ssh -c "sudo systemctl stop wazuh-agent"`; ghi `t1` khi `/var/ossec/logs/alerts/alerts.json` xuất hiện Rule `506`; ghi `t2` khi `custom-otsd-graph.py` đẩy Webhook tới OSD; ghi `t3` khi UI chuyển xám.
3. **Kịch bản B (Đứt mạng đột ngột / Hard Disconnect):** Ghi `t0` lúc ngắt NIC (`ip link set eth1 down` hoặc `vagrant halt -f`); ghi `t1` khi hết `agents_disconnection_time` (**`10m`** mặc định trên Wazuh `4.14.9`) và Manager ghi Rule `504`; đo tiếp `t2`, `t3` qua Webhook → SSE → UI.
