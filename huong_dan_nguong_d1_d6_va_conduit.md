# Hướng dẫn chi tiết: Ngưỡng D1–D6, Baseline tự học và Conduit (IEC 62443)

Tài liệu này giải thích từng cơ chế của 6 bộ phát hiện **D1–D6** trong `otsd-graph`, bám sát đúng mã nguồn hiện tại trên nhánh `feat/otsd-graph-attack-chain`:

- Bộ phát hiện & baseline: [attack_chain_detectors.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/services/attack_chain_detectors.ts)
- Thuật toán quét lưới hiệu chỉnh: [threshold_calibration.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/services/threshold_calibration.ts)
- Script chạy tại nhà máy/lab: [calibrate-thresholds.js](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/scripts/calibrate-thresholds.js)
- API backend: [chains.ts](file:////wsl.localhost/Ubuntu-24.04/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/server/routes/chains.ts#L101-L140)

---

## 1. Tổng quan: Vì sao D1–D3 phải chỉnh ngưỡng, còn D4–D6 thì không?

Trong hệ thống phát hiện chuỗi tấn công (`attackChain`), 6 bộ phát hiện được chia thành **2 nhóm bản chất hoàn toàn khác nhau**:

| Nhóm | Bộ dò | Bản chất phát hiện | Có ngưỡng số? | Cách cấu hình tại nhà máy |
|---|---|---|---|---|
| **Đếm hành vi** | **D1, D2, D3** | Đếm số cổng / số máy / số lần đăng nhập sai trong một khoảng thời gian trượt | **Có** | Chạy `calibrate-thresholds.js` trên dữ liệu thật để tìm ngưỡng ít báo nhầm nhất mà vẫn bắt được tấn công |
| **Lệch chuẩn & chính sách** | **D4, D5, D6** | Kiểm tra kết nối OT, lệnh ghi Modbus, hoặc nhảy xuyên vùng có **được phép** hay **đã từng thấy** chưa | **Không** | Tự học **baseline** từ OpenSearch (`wazuh-archives-4.x-*`) kết hợp khai báo **conduit hợp lệ** (`allowedConduits`) |

```mermaid
flowchart LR
    A["Log pf LAN & Cảnh báo Wazuh/Suricata"] --> B["D1-D3: Đếm trong cửa sổ trượt"]
    A --> C["D4-D6: So với Baseline & Conduit"]
    B --> B1["Ngưỡng số<br/>(calibrate-thresholds.js)"]
    C --> C1["Baseline tự học<br/>(OpenSearch archives)"]
    C --> C2["allowedConduits<br/>(Chính sách IEC 62443)"]
    B1 --> D["Gán giai đoạn S1 / S2<br/>và kỹ thuật MITRE"]
    C1 --> E["Gán giai đoạn S1 / S4 / S6<br/>& cờ conduitViolation"]
    C2 --> E
    D --> F["Bộ nối chuỗi Attack Chain"]
    E --> F
```

---

## 2. Giải thích chi tiết từng bộ dò D1 → D6

### 2.1. D1 — Quét dọc cổng (Vertical Port Scan)
- **Ý nghĩa:** Một máy nguồn gõ cửa **nhiều cổng khác nhau** trên **cùng một máy đích** trong thời gian ngắn (ví dụ chạy `nmap 10.20.40.10`).
- **Nguồn dữ liệu:** Luồng tường lửa `pf` (`pfFlows`).
- **Tham số mặc định:**
  - `d1PortThreshold`: **`20`** cổng phân biệt (distinct `dstPort`)
  - `d1WindowMin`: **`5`** phút (cửa sổ trượt)
- **Điều kiện lọc nhiễu:**
  - Bỏ qua địa chỉ `broadcast`/`multicast` và luồng thiếu `dstPort`.
  - Bỏ qua IP nguồn nằm trong `attackChain.detectors.scannerAllowCidrs` (máy quét lỗ hổng hoặc công cụ kiểm kê tài sản OT hợp lệ).
  - Sau khi đã phát hiện 1 đợt cho cặp `(actor, target)`, chờ hết `d1WindowMin` mới báo tiếp để tránh ngập alert.
  - **Xác nhận chéo:** Nếu Suricata/Wazuh đã sinh cảnh báo quét (`T0846`, `T0840`, `T1046`, `T1595`, `T1018`) cho cùng máy nguồn trong `±d1WindowMin`, D1 chỉ ghi thêm `corroboratedBy: ['D1']` vào cảnh báo đó thay vì tạo sự kiện trùng.
- **Đầu ra:** Giai đoạn **`S1`**, kỹ thuật `T1046` / `T0846`, tactic `Reconnaissance`.

---

### 2.2. D2 — Quét ngang nhiều máy (Horizontal Host Scan)
- **Ý nghĩa:** Một máy nguồn kết nối tới **nhiều máy đích khác nhau** (ví dụ dò dải PLC/HMI tìm máy nào đang mở cổng `22` hoặc `502`).
- **Nguồn dữ liệu:** Luồng tường lửa `pf` (`pfFlows`), **chỉ xét những cặp `(actor, target, dstPort)` CHƯA có trong baseline**.
- **Tham số mặc định:**
  - `d2HostThreshold`: **`10`** máy đích phân biệt (distinct `target`)
  - `d2WindowMin`: **`5`** phút
- **Điểm thiết kế quan trọng (chống điểm mù):**
  - D2 **không miễn trừ cứng** theo IP của OTSA hay gateway — vì nếu chính OTSA bị chiếm và dùng để quét LAN, hệ thống vẫn phải thấy.
  - Thay vào đó, lưu lượng định kỳ hợp lệ (DNS, NTP, telemetry, polling cũ) được lọc bỏ theo từng bộ `(nguồn, đích, cổng)` nhờ **baseline tự học**.
  - Cũng bỏ qua `broadcast`/`multicast`, `scannerAllowCidrs`, và xác nhận chéo `corroboratedBy` nếu cảm biến đã báo đợt quét.
- **Đầu ra:** Giai đoạn **`S1`**, kỹ thuật `T1046` / `T0846`, tactic `Discovery`.

> [!NOTE]
> Vì D2 chỉ đếm các luồng **chưa có trong baseline**, nếu **baseline trống** (`baselineTuples = 0`) thì mọi kết nối bình thường đều bị coi là mới và dễ làm D2 báo nhầm.

---

### 2.3. D3 — Dò mật khẩu & Đăng nhập sai rồi đúng (Brute Force / Fail-then-Success)
- **Ý nghĩa:** Phát hiện hành vi đoán mật khẩu SSH/PAM/web lặp lại, hoặc nguy hiểm hơn là **vừa đăng nhập sai xong lại đăng nhập thành công**.
- **Nguồn dữ liệu:** Các cảnh báo giai đoạn **`S2`** (loại trừ sự kiện `hostScoped` như mở phiên nội bộ).
- **Tham số mặc định:**
  - `d3FailThreshold`: **`3`** lần sai
  - `d3WindowMin`: **`2`** phút (theo từng cặp `(actor, target)`)
- **4 nhánh xử lý trong code:**
  1. Cảnh báo đã tự báo sai-rồi-đúng (ví dụ rule Wazuh `40112`, `ev.failThenSuccess === true`): gắn `suspiciousAuth = true`, `detectorId = 'D3'`.
  2. Cảnh báo dò mật khẩu ở tầng mạng (`T1110` / `T1110.*`, ví dụ luật Suricata ngưỡng SSH): coi 1 cảnh báo là đủ để gắn `D3` (rất hữu ích cho máy không cài Wazuh agent).
  3. Sự kiện đăng nhập **thất bại** (`authOutcome === 'fail'`): lưu mốc thời gian vào cửa sổ `d3WindowMin`; nếu số lần sai `>= d3FailThreshold` thì gắn `detectorId = 'D3'`.
  4. Sự kiện đăng nhập **thành công** (`authOutcome === 'success'`) khi trước đó trong cửa sổ `d3WindowMin` đã có ít nhất 1 lần sai: bật `suspiciousAuth = true`, `failThenSuccess = true`, `detectorId = 'D3'`.
- **Lưu ý khi hiệu chỉnh:** Các nhánh (1) và (2) **không phụ thuộc `d3FailThreshold`**, nên trong báo cáo hiệu chỉnh chúng được tách riêng thành `thresholdIndependentAlarms`.

---

### 2.4. D4 — Truy cập cổng OT bị chặn hoặc kết nối OT mới cùng vùng
- **Ý nghĩa:** Theo dõi các lần truy cập tới danh sách cổng điều khiển công nghiệp `otPorts` (mặc định: **`502` Modbus, `102` S7, `20000` DNP3, `44818` EtherNet/IP, `47808` BACnet**).
- **Nguồn dữ liệu:** Luồng tường lửa `pf` có `dstPort` thuộc `otPorts`.
- **Không có ngưỡng số**, chia làm 2 nhánh:
  1. **Nhánh bị tường lửa chặn (`pf block`):**
     - Bỏ qua nếu nguồn nằm trong `scannerAllowCidrs` hoặc đã có alert quét tương ứng trong 5 phút (`±300s`, cùng đích).
     - Gộp tối đa 1 sự kiện mỗi `(actor, target, dstPort)` trong **5 phút**.
     - Gán giai đoạn **`S1`** (`T1046` / `T0846`, `conduitViolation: false`) — coi là hành vi **cố gắng/dò tìm cổng OT** dù chưa lọt qua tường lửa.
  2. **Nhánh được cho qua (`pf pass`) nhưng mới / lạ (và không vượt vùng):**
     - Miễn trừ nếu thỏa ít nhất 1 trong 3 điều kiện:
       - Đã có trong **baseline** `(actor, target, dstPort)`.
       - Nằm trong **`allowedConduits`** (chỉ cần quyền đọc, `requireWrite = false`).
       - `actor` nằm trong **`allowedHmiIps`**.
     - Nếu **không** thỏa cả 3 (và không trùng cảnh báo OT trong cửa sổ 15 giây):
       - Nếu cùng phân vùng → **`D4`**, giai đoạn **`S4`** (`T1021` / `T0886`, `conduitViolation: true`).
       - Nếu vượt phân vùng → chuyển sang **`D6`** (xem bên dưới).

---

### 2.5. D5 — Ghi Modbus trái phép (Unauthorized Modbus Write)
- **Ý nghĩa:** Bắt các lệnh ghi thay đổi trạng thái PLC (ví dụ Suricata `FC 5/6/15/16` — `ev.isModbusWrite === true`).
- **Nguồn dữ liệu:** Cảnh báo Suricata đã giải mã/gắn nhãn ghi Modbus (`stage_map.json`: SID `9100002`, `9100004`, `9100006`, `9100007`).
- **Không có ngưỡng số**, hoạt động theo **2 chế độ** tùy bạn đã khai báo `allowedConduits` hay chưa:

| Trạng thái `allowedConduits` | Điều kiện để lệnh ghi được coi là **HỢP LỆ** | Nếu **KHÔNG** hợp lệ |
|---|---|---|
| **Đã khai báo** (`length > 0`) | Phải khớp một conduit có **`allowWrite: true`** (áp dụng nghiêm theo IEC 62443) | Gắn `detectorId = 'D5'`, `conduitViolation = true` |
| **Chưa khai báo** (`[]`) | `actor` nằm trong `allowedHmiIps` **HOẶC** cặp `(actor, target, dstPort)` đã từng xuất hiện trong **baseline** | Gắn `detectorId = 'D5'`, `conduitViolation = true` |

> [!IMPORTANT]
> Khi triển khai thật, hãy khai báo `allowedConduits` rõ ràng: một máy kỹ thuật hoặc port-forward có thể được **đọc** PLC (`allowWrite: false`), nhưng mọi lệnh **ghi** xuống PLC ngoài danh sách `allowWrite: true` đều lập tức bị D5 gắn vi phạm.

---

### 2.6. D6 — Nhảy xuyên phân vùng trái phép (Cross-Zone Violation)
- **Ý nghĩa:** Phát hiện lưu lượng đi qua ranh giới hai vùng mạng khác nhau (ví dụ từ vùng IT/HMI/Server sang vùng PLC) mà **không nằm trong conduit được phép** và **chưa từng có trong baseline**.
- **Cách xác định "vượt vùng" (`crossesZone`):**
  1. **Ưu tiên theo phân vùng mạng (`segment`):** nếu có cả `actorSegment` và `targetSegment` (tên `zone` cấu hình, hoặc `/24`) thì vượt vùng khi `actorSegment !== targetSegment`.
  2. **Dự phòng theo bậc Purdue** (khi thiếu segment): chỉ xét khi đích là `L0–L2` (`targetPurdue <= 2`); nếu nguồn không rõ tầng thì coi là vượt vùng, nếu rõ tầng thì so `actorPurdue > targetPurdue` (với luồng `pf`) hoặc `actorPurdue >= targetPurdue` (với alert).
- **Điều kiện báo D6:** Vượt vùng **VÀ** không khớp `allowedConduits` (`requireWrite = false`) **VÀ** không có trong baseline (đối với luồng `pf` cũng kiểm tra thêm không nằm trong `allowedHmiIps`).
- **Đầu ra:** Giai đoạn **`S4`**, cờ **`conduitViolation: true`**. (Với luồng `pf`: `T1021` / `T0886`; với cảnh báo gốc như Suricata: giữ nguyên kỹ thuật của cảnh báo gốc và gắn thêm `detectorId = 'D6'`.)

---

## 3. Conduit là gì? (Theo chuẩn IEC 62443)

Hãy hình dung nhà máy như một tòa nhà chia nhiều phòng an ninh:

- **Zone (Vùng):** là **từng căn phòng** gom các thiết bị có cùng mức độ tin cậy và chức năng.
  - Ví dụ trong lab hiện tại:
    - `10.20.40.0/24` = **Vùng PLC/OT (L1)**
    - `10.20.41.0/24` = **Vùng HMI (L2)**
    - `10.20.42.0/24` = **Vùng WAN / Attacker / Lab**
- **Conduit (Ống dẫn):** là **đường ống được phép nối giữa 2 vùng**, quy định rõ:
  1. Ai được phép nói chuyện với ai (`srcCidr` → `dstCidr`)
  2. Được đi qua **cổng nào** (`ports`)
  3. Có được phép **ghi thay đổi PLC** hay chỉ đọc (`allowWrite`)

> **Nói ngắn gọn:** Không có Conduit thì mặc định "cấm đi xuyên vùng"; có Conduit nghĩa là "chỉ mở đúng những lỗ nhỏ đã phê duyệt — đi lệch khỏi đó là báo **D5/D6** ngay".

### Cách khai báo `allowedConduits` trong `otsd-graph`

Mỗi phần tử trong `attackChain.allowedConduits` gồm 5 trường:

| Trường | Bắt buộc | Ý nghĩa |
|---|---|---|
| `srcCidr` | Có | IP/dải nguồn được phép (ví dụ `"10.20.41.11/32"`) |
| `dstCidr` | Có | IP/dải đích được phép (ví dụ `"10.20.40.10/32"`) |
| `ports` | Có | Mảng cổng đích được phép (ví dụ `[502]`) |
| `allowWrite` | Không (mặc định `false`) | `true` = được phép ghi Modbus (vượt qua D5); `false` = chỉ đọc |
| `note` | Không | Ghi chú giải thích mục đích luồng cho người vận hành |

**Ví dụ áp dụng đúng IP lab hiện tại** (đặt trong file overlay riêng, nạp qua `OTSD_GRAPH_OVERLAYS`):

```json
{
  "attackChain": {
    "allowedHmiIps": ["10.20.41.11"],
    "allowedConduits": [
      {
        "srcCidr": "10.20.41.11/32",
        "dstCidr": "10.20.40.10/32",
        "ports": [502],
        "allowWrite": false,
        "note": "HMI chỉ đọc thanh ghi PLC1 qua Modbus TCP; mọi lệnh ghi sẽ bị D5 báo"
      }
    ]
  }
}
```

- Nếu thực tế HMI vận hành hợp lệ **có cần ghi setpoint** xuống PLC1, đổi `"allowWrite": true` — khi đó chỉ riêng `10.20.41.11 -> 10.20.40.10:502` được ghi, còn **bất kỳ máy nào khác** (ví dụ `10.20.42.50` Attacker hay máy trạm lạ) ghi Modbus xuống `10.20.40.10:502` vẫn bị **D5** bắt ngay.

---

## 4. Baseline tự học hoạt động như thế nào?

Hàm `fetchBaselineTuples` trong `attack_chain_detectors.ts` **không lưu trong RAM kiểu "chạy từ đầu"**, mà **truy vấn trực tiếp dữ liệu lịch sử trong OpenSearch (`wazuh-archives-4.x-*`)** mỗi khi khởi động lại hoặc hết hạn cache.

### Dữ liệu nào được học vào baseline?
- Các tài liệu trong `archivesIndex` có đồng thời `data.action` và `data.srcip` (tức lưu lượng tường lửa `pf`), gom theo bộ 3:
  **`(srcIp, dstIp, dstPort)`**
- Tự động chuẩn hóa qua `resolveAssetInfo` và ánh xạ `dnatTargets` (nếu cấu hình port-forward) để khớp đúng IP đích bên trong.
- Dùng **`composite` aggregation phân trang** (`5.000` tuple/trang, tối đa `maxBaselineTuples = 200.000`) nên **không bỏ sót** các luồng hợp lệ nhưng hiếm (như backup đêm, bảo trì hàng tuần).
- Cache LRU tối đa `32` mục, làm mới mỗi `baselineRefreshMin = 20` phút.

### 2 chế độ cửa sổ học baseline

| Chế độ | Cấu hình | Ưu điểm | Nhược điểm / Khi nào dùng |
|---|---|---|---|
| **Cửa sổ trượt** *(mặc định)* | `baselineWindowDays: 14` | Tự thích nghi khi thêm máy hoặc thay đổi vận hành nhỏ | Nếu kẻ tấn công "nằm vùng" quá 14 ngày thì luồng xấu có thể lọt vào baseline |
| **Cửa sổ cố định** *(khuyên dùng sau nghiệm thu)* | `baselineFixedWindow: { "from": "...Z", "to": "...Z" }` | **Khóa chặt** hành vi sạch đã duyệt — chống kẻ tấn công đầu độc baseline dần dần | Khi thêm máy/luồng hợp lệ mới, cần khai báo `allowedConduits` hoặc cập nhật lại cửa sổ cố định |

> [!TIP]
> **Nếu `baselineTuples = 0`:** D2 sẽ coi mọi luồng là mới, còn D4/D6 sẽ coi mọi kết nối OT chưa khai báo conduit là vi phạm lần đầu (gắn `conduitViolation = true`). Khi đó cần kiểm tra đã có log `pf` trong khoảng thời gian học chưa, hoặc khai báo `baselineFixedWindow` / `allowedConduits`.

---

## 5. Cách chạy hiệu chỉnh ngưỡng D1–D3 tại nhà máy (`calibrate-thresholds.js`)

Script này gọi `POST /api/otsd_graph/chains/calibrate` ở chế độ **chỉ đọc** (không tự sửa `config.json`). Server tải dữ liệu một lần, sau đó chạy lại **đúng hàm `runDetectors` thật** qua toàn bộ lưới giá trị:

- **D1 (`d1PortThreshold`):** `[3, 5, 8, 10, 15, 20, 25, 30, 40, 50, 75, 100]`
- **D2 (`d2HostThreshold`):** `[2, 3, 4, 5, 8, 10, 15, 20, 30, 50]`
- **D3 (`d3FailThreshold`):** `[2, 3, 4, 5, 6, 8, 10, 15, 20]`

### Hai kịch bản sử dụng

1. **Chỉ có lưu lượng bình thường sạch (chưa diễn tập tấn công):**
   - Truyền `--labels` rỗng (hoặc bỏ qua `--labels`).
   - Kết quả đo chính xác **số đợt báo nhầm mỗi ngày (`FP/day`)** ở từng ngưỡng và gợi ý mức ngưỡng thấp nhất thỏa `FP/day ≤ target-fp`.
2. **Có cả lưu lượng sạch + diễn tập tấn công đã biết giờ:**
   - Chuẩn bị file `labels.json`:
     ```json
     [
       {
         "name": "nmap PLC1",
         "actor": "10.20.42.50",
         "from": "2026-12-28T08:00:00Z",
         "to": "2026-12-28T08:05:00Z",
         "detectors": ["D1"]
       },
       {
         "name": "Quet dai OT",
         "actor": "10.20.42.0/24",
         "from": "2026-12-28T08:10:00Z",
         "to": "2026-12-28T08:15:00Z",
         "detectors": ["D2"]
       },
       {
         "name": "SSH brute force HMI",
         "actor": "10.20.42.50",
         "from": "2026-12-28T08:20:00Z",
         "to": "2026-12-28T08:25:00Z",
         "detectors": ["D3"]
       }
     ]
     ```
   - Kết quả tính cả **tỉ lệ phát hiện (`recall`)** và **`FP/day`**; `--slack-min` (mặc định `2` phút) nới hai đầu khoảng nhãn để bù lệch đồng hồ giữa CALDERA và cảm biến.

### Lệnh chạy thực tế

```bash
export OSD_USER=<tai_khoan_co_quyen_otsd>
read -rs OSD_PASS; export OSD_PASS

node otsd-graph/scripts/calibrate-thresholds.js \
  --osd https://10.30.20.25 \
  --from 2026-12-21T00:00:00Z \
  --to 2026-12-28T00:00:00Z \
  --labels labels.json \
  --target-fp 1 \
  --slack-min 2 \
  --out ./calib-out \
  --insecure
```

*(Bỏ `--insecure` nếu OSD dùng chứng chỉ tin cậy. Nếu OSD có base path thì truyền kèm vào `--osd`, ví dụ `https://localhost:5601/tfb`.)*

### Đầu ra trong `./calib-out/`
- `calibration.md`: bảng tổng hợp dễ đọc, đánh dấu `←` ở ngưỡng **đề xuất (`recommended`)**, ghi **dải an toàn (`safeBand`)**, cảnh báo nếu `truncated` hoặc `baselineTuples === 0`, kèm **đoạn JSON gợi ý** để dán vào `attackChain.detectors`.
- `calibration.csv`: dữ liệu thô để vẽ biểu đồ / đưa vào báo cáo đánh giá.
- `calibration.json`: toàn bộ phản hồi API gốc.

### Lộ trình 3 bước triển khai tại nhà máy
1. **Giai đoạn học sạch (khuyến nghị 7–14 ngày):** vận hành bình thường, khai báo `allowedConduits`, `allowedHmiIps`, `scannerAllowCidrs` cho công cụ kiểm kê/quét lỗ hổng hợp lệ.
2. **Giai đoạn hiệu chỉnh:** chạy `calibrate-thresholds.js` trên giai đoạn sạch (và bổ sung lượt diễn tập có `labels.json` nếu có) → chọn ngưỡng trong `safeBand` đạt `FP/day ≤ target-fp` và recall cao nhất.
3. **Giai đoạn khóa vận hành:** cập nhật `attackChain.detectors` bằng ngưỡng đã duyệt và đặt `baselineFixedWindow` trỏ đúng vào khoảng vận hành sạch đã kiểm chứng.

---

## 6. Bảng tra cứu nhanh cấu hình `attackChain`

| Khóa cấu hình | Mặc định | Nhóm | Ghi chú |
|---|---|---|---|
| `detectors.d1PortThreshold` | `20` | D1 | Số cổng phân biệt tối thiểu để báo quét dọc |
| `detectors.d1WindowMin` | `5` | D1 | Cửa sổ trượt (phút) |
| `detectors.d2HostThreshold` | `10` | D2 | Số máy đích phân biệt (ngoài baseline) |
| `detectors.d2WindowMin` | `5` | D2 | Cửa sổ trượt (phút) |
| `detectors.d3FailThreshold` | `3` | D3 | Số lần đăng nhập sai S2 để báo brute force |
| `detectors.d3WindowMin` | `2` | D3 | Cửa sổ trượt (phút) |
| `detectors.otPorts` | `[502, 102, 20000, 44818, 47808]` | D4–D6 | Cổng công nghiệp được giám sát |
| `detectors.scannerAllowCidrs` | `[]` | D1, D2, D4-block | Miễn trừ máy quét/kiểm kê hợp lệ |
| `allowedConduits` | `[]` (trong site mới) | D4–D6 | Danh sách đường ống zone-to-zone hợp lệ (`allowWrite` điều khiển D5) |
| `allowedHmiIps` | `[]` | D4, D5, D6 | IP HMI hợp lệ (dùng cho D4/D6 `pf`, và D5 khi chưa khai báo `allowedConduits`) |
| `baselineWindowDays` | `14` | D2, D4–D6 | Số ngày lịch sử tự học (cửa sổ trượt) |
| `baselineFixedWindow` | không đặt | D2, D4–D6 | Khoảng ISO `{ from, to }` cố định (ưu tiên hơn cửa sổ trượt) |
| `baselineRefreshMin` | `20` | D2, D4–D6 | Chu kỳ làm mới cache baseline (phút) |
| `maxBaselineTuples` | `200000` | D2, D4–D6 | Trần số bộ `(src, dst, port)` đọc bằng `composite` |
