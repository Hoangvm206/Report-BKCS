# Báo cáo khảo sát & Lộ trình — Chuỗi sự kiện tấn công (Attack Chain / Kill Chain)

> [!NOTE]
> - **Thời điểm khảo sát gốc:** `07/12/2026 21:40` (giờ Việt Nam).
> - **Cập nhật thiết kế (v2):** `08/12/2026` — bổ sung kiểm chứng thực địa bổ trợ trên `.25` (`100503`, `87702`, tốc độ truy vấn 7 ngày / 14 ngày trên `wazuh-archives-4.x-*`), đối chiếu mã nguồn template Suricata của OPNsense, hiệu chỉnh công thức chấm điểm, mô hình nối chuỗi và quy trình đánh giá.
> - **Nguồn:** máy lab `10.30.20.25`, gồm OpenSearch `wazuh-alerts-4.x-*`, `wazuh-archives-4.x-*` và Wazuh API `4.14.9`.
> - **Cách làm:** **chỉ đọc** (`_search`, `_count`, `_mapping`, `GET`); không ghi hay sửa gì trên `.25`.
> - **Tệp script & dữ liệu thô đính kèm (thư mục làm việc cục bộ):**
>   - `scratch/survey_killchain.py` → `scratch/survey_killchain.json`
>   - `scratch/survey_killchain_candidates.py` → `scratch/survey_killchain_candidates.json`

---

## 0. Tóm tắt

**Kết luận chính:**
- Trường dữ liệu trên `.25` **đủ nhất quán để xây bộ nối chuỗi**: mọi trường IP, rule và MITRE đều là `keyword`, `rule.level` là `long`, `timestamp` là `date`.
- Tuy nhiên dữ liệu hiện có **chưa đủ để minh họa một chuỗi tấn công OT nhiều bước thật**:
  - Không có cảnh báo quét mạng.
  - Không có lưu lượng tới cổng OT trên toàn bộ 43 ngày `archives`.
  - IDS chỉ có chữ ký thử nghiệm.
  - Không có thiết bị nào vừa bị tấn công rồi lại tấn công tiếp sang máy khác (pivot).
  - Nhóm cảnh báo mức cao nhất (`87702`) chủ yếu bị nhiễu broadcast DHCP (`37/40`), chỉ có `3/40` sự kiện chặn kết nối unicast thật.
- Vì vậy GĐ5 cần làm **song song 2 luồng** ngay từ tuần đầu:
  1. **Tạo dữ liệu tấn công có đáp án trong lab Vagrant riêng** (chạy lặp tham số hóa, tách tập tinh chỉnh và tập kiểm định).
  2. **Xây bộ nối chuỗi theo quy tắc có giải thích được**, với bảng `stage_map.json`, các bộ dò dẫn xuất D1–D7, tập `allowedConduits` theo IEC 62443, baseline 14 ngày nạp từ `archives` và kiểm thử dương tính giả trực tiếp trên 48 ngày dữ liệu `.25`.

| # | Phát hiện | Số liệu thật trên `.25` | Hệ quả cho thiết kế |
| :-: | :--- | :--- | :--- |
| 1 | Cảnh báo ít và phần lớn là kiểm tra cấu hình | `3.934` alert trong 48 ngày (~82/ngày); `rootcheck` chiếm `2.528` (64,3%) | Phải lọc theo nhóm rule trước khi nối chuỗi |
| 2 | Độ phủ MITRE thấp | `405/3.934` alert (10,3%) có `rule.mitre.*`; ruleset có `4.542` rule (`4.540` đang bật, `2` tắt), trong đó `1.065/4.540` rule đang bật (23,5%) gắn MITRE | Không thể chỉ dựa vào MITRE có sẵn → cần bảng ánh xạ `stage_map.json` |
| 3 | Chỉ có MITRE Enterprise, không có ICS | CSDL MITRE của Wazuh có `14` tactic và `750` technique (Enterprise); `0` rule ICS | Phải tự thêm ánh xạ ATT&CK for ICS (`T08xx`) |
| 4 | Một rule bị gán nhiều tactic | Rule `5715` (SSH đăng nhập thành công) gán 5 tactic; `100500` gán 4 tactic | Cần chọn một **giai đoạn chính** cho mỗi sự kiện |
| 5 | 8/14 tactic có xuất hiện | Thiếu Reconnaissance, Execution, Collection, C2, Exfiltration, Resource Development | Các bước "quét" và "đẩy dữ liệu ra" phải dò từ log thô |
| 6 | IDS Suricata mới chỉ là dữ liệu thử | `80` alert (`OTSA-IDS-*` / `OTSA-SEV-*`) chỉ trong `25–28/10`; `0` chữ ký ICS/SCAN/EXPLOIT. Template OPNsense có bật sẵn `app-layer.protocols.modbus` cho luật `alert`, nhưng UI mặc định chỉ nghe `wan` và không có nút bật `eve-log` cho `modbus`/`flow` | Trong lab phải bật giao diện `LAN` trên UI, nạp ET Open + luật ICS và đặt YAML tùy chỉnh vào `/usr/local/etc/suricata/conf.d/*.yaml` |
| 7 | Log tường lửa `pf` chỉ thấy phía WAN/quản trị | **7 ngày gần nhất:** `6.441` sự kiện `pf`, 100% trên `vmx0`, 98% UDP. **Toàn bộ 43 ngày `archives`:** `0` sự kiện tới cổng OT (502/102/20000/44818/47808/2404/4840/1911) | Chưa thấy lưu lượng LAN/OT → lab phải bật log `pf` trên giao diện LAN |
| 8 | Rule mức cao nhất phần lớn bị nhiễu DHCP, còn một phần nhỏ là chặn thật | Rule `87702` (level 10, gán `T1110`): **`37/40`** lần do gói broadcast DHCP `0.0.0.0:68 → 255.255.255.255:67`; **`3/40`** lần (`26/10`, `28/10`, `OTSA.internal`) là TCP SYN unicast `192.168.56.1 → 192.168.56.56:8081` bị chặn lặp lại | Chỉ allowlist địa chỉ broadcast/DHCP; giữ `87702` unicast làm tín hiệu dò kết nối `S1` (không gộp nhầm là báo nhầm toàn bộ) |
| 9 | Không có pivot | `0` máy vừa là nạn nhân vừa là nguồn tấn công trong log `pf`/`sshd` | Cần kịch bản lab có di chuyển ngang để kiểm chứng |
| 10 | Chuỗi ứng viên nhiều khả năng là thao tác quản trị + widget tự poll | `30.1.1.40` (`01/12`, `15:20–15:42` VN): WebGUI sai → đúng → SSH sai/đúng, kèm `146` sự kiện `100503` — đã kiểm chứng **chính là các widget Dashboard WebGUI OPNsense tự động AJAX-poll sau khi hết phiên** (`/api/diagnostics/*`, `system_resources`, `wireguard/service/show`…) | Phải lọc danh sách endpoint polling widget cho `100503`, xác nhận với vận hành lab, và giảm trọng số **chỉ trên `S1–S3`** với subnet quản trị |
| 11 | Cụm OpenSearch không có plugin Security Analytics | Có `alerting`, `anomaly-detection`, `ml`, `sql` (PPL), `job-scheduler`; **không có** `security-analytics` | Tự xây bộ nối chuỗi trong plugin `otsd-graph` |
| 12 | Không có agent trên PLC/HMI | 6 agent: manager + 5 OTSA (FreeBSD/BSD); `OTSA.internal` đang `disconnected` | Thiết bị OT chỉ nhìn thấy qua log mạng của OTSA |

---

## 1. Phạm vi & phương pháp

- **Câu hỏi khảo sát:**
  1. Đã có những tín hiệu nào cho từng giai đoạn tấn công?
  2. Độ phủ MITRE đến đâu?
  3. IDS và tường lửa có đủ để dò quét mạng và hoạt động OT không?
  4. Đã có chuỗi nào trong dữ liệu thật chưa?
  5. Hạ tầng có sẵn công cụ correlation không?
- **Truy vấn & đối chiếu đã chạy:**
  - Tổng quan index (`_count`, `_search`, `_mapping`).
  - Aggregation `rule.mitre.*`, `rule.id`, `rule.groups`.
  - Kiểm chứng chi tiết các sự kiện `87702` (phần không phải DHCP) và URL nguồn gốc của `100503` từ `30.1.1.40`.
  - Suricata: `data.event_type`, `data.alert.*`, tìm chữ ký theo từ khóa ICS, và đối chiếu trực tiếp template `core/src/opnsense/service/templates/OPNsense/IDS/suricata.yaml` cùng model `IDS.xml` trong mã nguồn OPNsense.
  - `pf` trong 7 ngày gần nhất (số cổng/máy khác nhau theo cửa sổ 5 phút) và truy vấn cổng OT trên toàn bộ 43 ngày `archives`.
  - Đo hiệu năng thực tế truy vấn D1/D2 (7 ngày) và nạp baseline (14 ngày) trên `wazuh-archives-4.x-*`.
  - Wazuh API: toàn bộ **`4.542` rule** (`4.540` bật / `2` tắt), decoder, agent, CSDL MITRE.
- **Giới hạn:**
  - `.25` là lab, không phải môi trường sản xuất OT thật, nên số liệu phản ánh **hoạt động lab**.
  - Khảo sát chưa bao gồm log syslog thô ngoài OpenSearch.

---

## 2. Kết quả khảo sát chi tiết

### 2.1. Tổng quan dữ liệu

| Index | Tổng tài liệu | Khoảng thời gian | Thành phần chính |
| :--- | :---: | :--- | :--- |
| `wazuh-alerts-4.x-*` | **`3.934`** | `21/10 → 07/12/2026` (48 ngày có dữ liệu) | `rootcheck` 2.528 · `ossec` 396 · `sca` 370 · `solaris_bsm`/OTSA 227 · `sshd` 142 · Suricata 80 · `syscheck` 68 · `pf` 40 |
| `wazuh-archives-4.x-*` | **`8.645.229`** | `25/10 → 07/12/2026` (43 ngày, ~221.000/ngày) | `otsd-telemetry.json` 7.913.596 (91,5%) · `syscollector` 451.224 · `opnsense_syslog` 196.117 · `pf` 32.271 |

- Cảnh báo theo mức: level 3 = `3.456`, 4 = `207`, 5 = `57`, 7 = `164`, 8 = `10`, 10 = `40`. **Không có cảnh báo nào ≥ 11.**
- Nhóm cảnh báo có ý nghĩa mạng hoặc xác thực (`otsa`, `sshd`, `pf`, `suricata`) chỉ khoảng **`545` (13,9%)**.

### 2.2. Độ phủ MITRE ATT&CK

| Tactic xuất hiện trong alert | Số alert |
| :--- | :---: |
| Defense Evasion | 266 |
| Initial Access / Persistence / Privilege Escalation | 172 mỗi loại (cùng rule) |
| Lateral Movement | 140 |
| Credential Access | 74 |
| Impact | 65 |
| Discovery | 10 |
| *Reconnaissance, Execution, Collection, C2, Exfiltration, Resource Development* | **0** |

Các rule có gắn MITRE thực sự xuất hiện:

| Rule | Mô tả | Số lần | MITRE | Nhận xét khi nối chuỗi |
| :--- | :--- | :---: | :--- | :--- |
| `5715` | sshd đăng nhập thành công | 134 | T1021, T1078 (5 tactic) | Phần lớn là quản trị hợp lệ; chỉ đáng ngờ khi **đứng sau chuỗi đăng nhập sai** |
| `550` | Checksum file thay đổi | 65 | T1565.001 | Sự kiện trên máy (không có IP nguồn) → gắn theo máy bị tác động |
| `504` / `506` | Agent mất kết nối / dừng | 53 / 41 | T1562.001 | Nhiễu vận hành cao nếu gắn tự do → **chỉ gộp làm `S3` khi có `S2`/đổi cấu hình trước đó trong `Δhost`** |
| `87702` | Nhiều lần bị tường lửa chặn từ cùng nguồn | 40 | T1110 | `37/40` là nhiễu broadcast DHCP; `3/40` là TCP `8081` unicast bị chặn thật trên `OTSA.internal` → giữ nhánh unicast làm `S1` |
| `100500` / `100505` | Đăng nhập WebGUI OTSA thành công | 15 / 23 | T1078 | Rule tự viết của nhóm, có gắn MITRE |
| `100501` / `100506` | Đăng nhập WebGUI OTSA thất bại | 7 / 11 | T1110 | Tín hiệu bước "truy cập ban đầu" |
| `5104` | Card mạng vào chế độ promiscuous | 10 | T1040 | Nghe lén / trinh sát |
| `5760` / `5710` | SSH đăng nhập sai / user không tồn tại | 4 / 2 | T1110.001, T1021.004 | Tín hiệu dò mật khẩu |

- **Ruleset:** Tổng **`4.542` rule** (`4.540` rule đang bật, `2` rule tắt); **`1.065/4.540` rule đang bật (23,5%)** có MITRE, thuộc `169` technique (nhiều nhất là T1484, T1110, T1078, T1499).
- **Rule tự viết:** `30` rule (`local_rules.xml` và `otsa_rules.xml`); `9` rule có MITRE (T1078, T1110, T1136).
- Các rule dò mật khẩu theo tần suất **chưa từng kích hoạt**: `5712`, `5720`, `5763`, `100508`, `100509` đều bằng `0`.

### 2.3. IDS Suricata

- **Đã có trên `.25`:**
  - `80` alert (index alerts) và `39` alert (archives).
  - Tất cả đều là chữ ký tự viết để thử nghiệm (`OTSA-IDS-GEN`, `OTSA-IDSX-23xx`, `OTSA-SEV-1..5`), từ **1 nguồn duy nhất** (`10.0.2.15`), chỉ trong `25–28/10/2026`.
- **Chưa có trên `.25`:**
  - Bộ luật ET Open hay luật quét (`ET SCAN`), metadata `mitre_*`, chữ ký OT (`0`), `app_proto` gần như trống (chỉ 2 bản ghi `tls`).
- **Kiểm chứng khả năng bật Modbus trên OPNsense (từ mã nguồn `suricata.yaml` & `IDS.xml`):**
  - Template OPNsense **đã bật sẵn `app-layer.protocols.modbus` (`enabled: yes`, `dp: 502`, `stream-depth: 0`)** nên các chữ ký IDS dạng `alert modbus ...` hoạt động ngay khi nạp file `.rules`.
  - Tuy nhiên, giao diện WebGUI OPNsense **mặc định chỉ lắng nghe `wan`** và **không có tùy chọn bật xuất telemetry `modbus` hay `flow` ra `eve.json`** (UI `IDS.xml` chỉ hỗ trợ `eveLog.http` và `eveLog.tls`), đồng thời chưa khai báo parser `dnp3`/`enip`.
  - Vì vậy trong lab cần: **(a)** chọn thêm giao diện `LAN` trong WebGUI Suricata, **(b)** đặt file cấu hình bổ sung vào `/usr/local/etc/suricata/conf.d/otsa-ot.yaml` (được `suricata.yaml` tự động `include`) để bật `eve-log` mở rộng nếu cần telemetry, và **(c)** nạp ET Open + tập luật ICS riêng.
- **Rule Wazuh `86601`** (Suricata alert) chỉ có level `3` và không gắn MITRE → cần ánh xạ theo `data.alert.signature_id` / `category` trong `stage_map.json`.

### 2.4. Tường lửa `pf`

- **7 ngày gần nhất (`archives`):** `6.441` sự kiện; `block` 3.362 / `pass` 3.071; UDP 98%; 100% trên `vmx0`.
  - Số cổng khác nhau từ một nguồn trong cửa sổ 5 phút tối đa chỉ **`2`** (không có quét dọc).
  - `10.30.20.35` (`otsa-sa01`) chạm tới tối đa `53` máy khác nhau trong 5 phút (`74` cửa sổ có ≥ 10 máy) nhưng chỉ qua **≤ 3 cổng dịch vụ cố định**. Bộ dò quét ngang không được miễn trừ theo IP của `otsa-sa01` (vì nếu `otsa-sa01` bị chiếm rồi quét cổng khác sẽ bị mù), mà phải allowlist **đúng cặp dịch vụ định kỳ `(srcIp, proto, dstPort, dstCidr)`**.
- **Toàn bộ 43 ngày (`25/10 → 07/12/2026`):** cổng OT (`502, 102, 20000, 44818, 47808, 2404, 4840, 1911`) có **`0` sự kiện từ trước tới nay**.

### 2.5. Chuỗi ứng viên trong dữ liệu thật

| Nguồn | Mục tiêu | Diễn biến chính trên `.25` | Kết quả kiểm chứng nguồn gốc & đánh giá |
| :--- | :--- | :--- | :--- |
| `30.1.1.40` | `otsa-sa01` | `01/12`: `100500/100505` OK xen kẽ `100501` FAIL → `5715` SSH OK → `5760` SSH FAIL → `5715` SSH OK; ngoài ra có **`146` lần `100503`** | Kiểm tra URL của `146` bản ghi `100503`: gồm `/api/diagnostics/traffic/interface` (56), `/api/core/service/search` (15), `system_resources` (12), `system_information` (11), `/api/wireguard/service/show` (11), `system_temperature` (9), `system_time` (9)… bắn đồng thời trong cùng 1 giây → **đây là widget Dashboard WebGUI OPNsense tự động poll khi hết phiên**. Hoạt động đăng nhập xen kẽ dồn vào `15:00` và `20:00` nhiều khả năng là kiểm thử của nhóm (cần xác nhận) |
| `30.1.1.25` | `otsa-sa01` | `30/11` lúc `00:39–02:41` VN: `5715` SSH OK ×`100` → `100503` → `100500` | 100 lần SSH thành công lúc nửa đêm (khả năng là script kiểm thử/vận hành tự động) → cần nhóm vận hành lab xác nhận |
| `10.0.2.2` | `otsa-lab56` | `5715` ×`17` | IP gateway NAT mặc định của Vagrant → không được dùng làm cầu nối gộp chuỗi chung |

> [!IMPORTANT]
> Khi xử lý nhiễu quản trị, quy tắc thiết kế là **chỉ giảm trọng số cho các giai đoạn `S1–S3`** (trinh sát, xác thực, thao tác quản trị trên máy) và **tuyệt đối không giảm trọng số cho `S4–S6`** (di chuyển ngang, đẩy dữ liệu ra ngoài, tác động OT) cũng như luôn lọc bỏ widget polling ở `100503`. Nhờ vậy quản trị viên hợp lệ không bị báo nhầm, nhưng nếu máy quản trị bị chiếm để đánh xuống PLC thì chuỗi vẫn báo mức **Nghiêm trọng**.

### 2.6. Hạ tầng & ánh xạ trường

- Mọi trường nối chuỗi đều là `keyword` (`rule.mitre.*`, `rule.id`, `rule.groups`, `data.srcip`, `data.dstip`, `data.src_ip`, `data.dest_ip`, `data.dstport`, `data.dest_port`, `data.alert.*`, `data.url`).
- Không lọc CIDR trực tiếp trong DSL nên dùng lại helper `cidrToClauses` của GĐ2.
- Log host-based (`sshd`, WebGUI OTSA) thường thiếu IP đích → suy ra mục tiêu từ `agent.ip` / `agent.name` theo quy tắc `dstIpFallback` của GĐ1.
- OpenSearch không có plugin `security-analytics` nên tự xây bộ nối chuỗi trong `otsd-graph`.

---

## 3. Khoảng trống dữ liệu theo từng giai đoạn

| Giai đoạn đề xuất | Tín hiệu cần có | Hiện trạng trên `.25` | Cách bù trong GĐ5 |
| :--- | :--- | :---: | :--- |
| **S1 Trinh sát** | Quét cổng/máy, nghe lén, dò API lạ, chặn tường lửa unicast lặp lại | 🟡 Một phần (`5104`, `87702` unicast 3 lần; `100503` bị nhiễu widget) | Bộ dò quét dọc/ngang `D1/D2` (allowlist theo tuple dịch vụ, không bỏ qua theo IP); lọc widget cho `100503`; bật `ET SCAN` trong lab |
| **S2 Truy cập ban đầu** | Dò mật khẩu, đăng nhập sai rồi đúng, khai thác | 🟢 Có (`100501/100506`, `5760`, `5710`, `5715`) | Bộ dò `D3` "sai liên tiếp rồi thành công"; `ET EXPLOIT` trong lab |
| **S3 Chiếm giữ & né tránh** | Đổi cấu hình, tạo user, tắt agent/IDS, đổi file | 🟢 Có (`100510`, `100511`, `504/506`, `550/554`) | `504/506` chỉ tính là `S3` khi đi sau sự kiện `S2` hoặc đổi cấu hình trong `Δhost = 30 phút` |
| **S4 Di chuyển ngang** | Pivot từ máy bị xâm nhập sang máy khác, đi xuyên tầng vi phạm thiết kế | 🔴 Không (`0` pivot, `0` log LAN) | Bật log `pf` LAN trong lab; D4/D6 dùng `allowedConduits` (IEC 62443) + baseline lịch sử 14 ngày nạp từ `archives` |
| **S5 Điều khiển & đẩy dữ liệu ra** | Kết nối từ L1–L3 ra IP ngoài trái phép, C2 | 🔴 Không | Bộ dò `D7` + `ET TROJAN/POLICY` |
| **S6 Tác động OT** | Lệnh ghi Modbus FC 5/6/15/16 từ nguồn không hợp lệ, DoS PLC | 🔴 Không (`0` lưu lượng OT trong 43 ngày) | Lab bật Suricata trên `LAN` + `conf.d/otsa-ot.yaml` + luật ICS dùng sẵn parser `modbus` của OPNsense |

---

## 4. Kiến trúc đề xuất

### 4.1. Mô hình 6 giai đoạn hiển thị

| Giai đoạn | Tactic Enterprise | Technique ICS (đối chiếu ATT&CK for ICS) | Ví dụ  |
| :--- | :--- | :--- | :--- |
| **S1 Trinh sát** | Reconnaissance, Discovery | T0846, T0840, T0842, T0888 | Quét mạng, quét lỗ hổng |
| **S2 Truy cập ban đầu** | Initial Access, Credential Access | T0859, T0866, T0822, T0883 | Khai thác (exploit) |
| **S3 Chiếm giữ & né tránh** | Execution, Persistence, Privilege Escalation, Defense Evasion | T0878, T0872 | — |
| **S4 Di chuyển ngang** | Lateral Movement | T0886, T0867 | — |
| **S5 Điều khiển & đẩy dữ liệu ra** | Collection, Command and Control, Exfiltration | T0869, T0884 | Traffic bất thường ra ngoài |
| **S6 Tác động OT** | Impact, Inhibit Response Function, Impair Process Control | T0855, T0836, T0814 | — |

**Bảng ánh xạ `stage_map.json`** (validate bằng Ajv như `config.json`). Thứ tự ưu tiên:
1. `rule.id` (chỉ định rõ giai đoạn chính + điều kiện lọc nhiễu + technique ICS).
2. `data.alert.signature_id` / `category` của Suricata.
3. **Tactic có thứ tự giai đoạn sớm nhất** trong `rule.mitre.tactic`.
4. `rule.groups` (`authentication_failed` → S2, `config_changed` → S3…).
5. Không khớp → `null` (không đưa vào chuỗi).

Bản nháp ánh xạ các rule thật trên `.25`:

| Rule | Giai đoạn chính | Điều kiện lọc nhiễu & ghi chú |
| :--- | :---: | :--- |
| `100503` | S1 | **Loại trừ** danh sách endpoint polling widget WebGUI OPNsense (hoặc bỏ qua nếu IP vừa có `100500/100505` trong phiên) |
| `5104` | S1 | Card mạng vào chế độ promiscuous |
| `87702` | S1 | **Chỉ lấy kết nối unicast** (loại `0.0.0.0` / `255.255.255.255` DHCP), ghi đè nhãn `T1110` mặc định |
| `100501`, `100506`, `5760`, `5710` | S2 | Đăng nhập thất bại |
| `100500`, `100505`, `5715` | S2 | Đăng nhập thành công (chỉ kích hoạt `S2` đáng ngờ hoặc kích hoạt thưởng khi đứng sau ≥ `N` lần sai) |
| `100510`, `100511`, `554`, `550` | S3 | Đổi cấu hình, tạo user, thay đổi file |
| `504`, `506` | S3 | **Chỉ gộp vào chuỗi** khi ngoài khung bảo trì **và** cùng máy đó vừa có `S2` đáng ngờ hoặc `100510/100511` trong `Δhost = 30 phút` |

### 4.2. Luồng xử lý

```mermaid
flowchart LR
    A["wazuh-alerts / archives (OpenSearch)"] --> B["Nạp Baseline 14 ngày (archives) & allowedConduits (IEC 62443)"]
    A --> N["Chuẩn hóa sự kiện: actor, target, time, rule, level"]
    W["AlertBus (Webhook GĐ4)"] --> N
    A --> D["Bộ dò dẫn xuất D1–D7 (lọc exists: data.action & data.srcip)"]
    B --> D
    D --> N
    N --> M["Gán giai đoạn (stage_map.json)"]
    M --> C["Nối chuỗi theo luồng thời gian (temporal forward-chaining)"]
    B --> C
    C --> S["Chấm điểm (tách hệ số S1–S3 vs S4–S6) & phân loại"]
    S --> API["API /chains, /chains/:id, SSE chain_update"]
    API --> UI["UI: danh sách, dòng thời gian, phủ đồ thị Purdue"]
    UI -->|"Xác nhận / Báo nhầm"| L["Danh sách quản trị / bỏ qua theo tuple"]
    L --> C
```

Thành phần tái sử dụng từ GĐ1–4: `nat_resolver`, `purdueLevel`, `AlertBus` + SSE, `cidrToClauses`, `wazuh_client`, thư viện Cytoscape + bố cục Purdue.

### 4.3. Bộ dò dẫn xuất D1–D7, nạp baseline 14 ngày & hiệu năng thực tế

| Mã | Mô tả | Điều kiện & ngoại lệ an toàn | Giai đoạn |
| :-: | :--- | :--- | :---: |
| D1 | Quét dọc: 1 nguồn → 1 đích, nhiều cổng | ≥ `20` cổng khác nhau trong `5 phút` | S1 |
| D2 | Quét ngang: 1 nguồn → nhiều đích | ≥ `10` đích trong `5 phút`; **không miễn trừ theo IP của OTSA** — chỉ allowlist broadcast/multicast và **đúng tuple dịch vụ định kỳ `(srcIp, proto, dstPort, dstCidr)`** hoặc vượt ≥ `3×` baseline 14 ngày của chính cặp `(srcIp, dstPort)` | S1 |
| D3 | Dò mật khẩu dồn dập | ≥ `5` lần sai trong `2 phút`, cùng nguồn → cùng mục tiêu | S2 |
| D4 | Máy mới truy cập cổng OT | Tuple `(srcIp, dstIp, dstPort)` tới cổng OT chưa có trong **baseline 14 ngày** và `srcIp` không thuộc danh sách HMI/master | S4/S6 |
| D5 | Lệnh ghi Modbus từ máy lạ | Suricata `modbus` Function Code `5/6/15/16` từ nguồn không nằm trong conduit ghi hợp lệ | S6 |
| D6 | Vi phạm conduit xuyên tầng Purdue (IEC 62443) | Lưu lượng đi xuống ≥ 1 hoặc ≥ 2 tầng Purdue **lệch khỏi mảng `allowedConduits[]`** khai báo trong `config.json` (gồm các đường port-forward `L3.5 → L1` hợp lệ của GĐ2–3) và chưa có trong baseline 14 ngày | S4 |
| D7 | Kết nối ra ngoài bất thường | Nguồn `L1–L3` → IP ngoài `allowedEgress[]` | S5 |

**Giải pháp trạng thái baseline (không mất khi restart) & chứng minh hiệu năng trên `.25`:**
- **Không lưu baseline chỉ trong RAM:** Khi server plugin khởi động (và làm mới mỗi `15–30 phút`), hệ thống chạy truy vấn aggregation chỉ đọc trên `wazuh-archives-4.x-*` cửa sổ **14 ngày** (`multi_terms: data.srcip, data.dstip, data.dstport`) để nạp lại tập kết nối đã biết cho D2, D4, D6 mà không cần quyền ghi index lên `.25`.
- **Tối ưu truy vấn `archives`:** Do `91,5%` của `8,64 triệu` bản ghi là `otsd-telemetry.json` và `5,2%` là `syscollector`, mọi truy vấn D1–D7 và baseline **bắt buộc** gắn điều kiện lọc tầng chỉ mục `exists: data.action` + `exists: data.srcip`, loại bỏ ngay `99,6%` bản ghi nhiễu.
- **Số đo thực tế trên `.25` (`08/12/2026`):**
  - Truy vấn dò quét D1/D2 cửa sổ **7 ngày** (`now-7d`, `date_histogram 5m`): OpenSearch **`took = 500 ms`** (`861 ms` cả vòng khứ hồi qua mạng) — đáp ứng tốt ngưỡng `< 3 s`.
  - Truy vấn nạp baseline **14 ngày** (`now-14d`, `multi_terms`): OpenSearch **`took = 345 ms`** (`586 ms` khứ hồi qua mạng).

### 4.4. Thuật toán nối chuỗi (`Temporal Forward-Chaining`)

Thay cho union-find vô hướng (dễ gộp nhầm qua cầu nối dùng chung như `10.0.2.2` hay lưu lượng DNS/NTP của OTSA và không tự hỗ trợ tách theo thời gian), bộ nối chuỗi duyệt dòng sự kiện đã sắp theo thời gian tăng dần (dung sai lệch đồng hồ `±2 s`) qua tập chuỗi đang mở `activeChains`:

Mỗi sự kiện chuẩn hóa có `(actor, target, ts, stage, suspiciousAuth)`.

1. **Cùng kẻ tấn công (`Same-Actor Session`):** nếu sự kiện có `stage != null`, `actor` không thuộc danh sách gateway NAT chưa phân giải được, và tồn tại chuỗi `C` có `actor ∈ actors(C)` với `ts − lastActivity(C) ≤ Δgap` (`30 phút`), gộp vào `C`.
2. **Pivot có điều kiện xâm nhập (`Conditional Pivot → S4`):** chỉ nối sự kiện `B → target_mới` vào chuỗi `C` (và gắn dấu **S4**) khi thỏa đồng thời 3 điều kiện:
   - *(i)* Bản thân sự kiện `B → target_mới` mang `stage != null` (loại trừ DNS/NTP/telemetry thông thường từ OTSA hay gateway).
   - *(ii)* Máy `B` trước đó trong `C` đã có **ít nhất một sự kiện xâm nhập mức `S2` đáng ngờ** (dò mật khẩu / sai-rồi-đúng) **hoặc `S3`** (không tính pivot nếu `B` mới chỉ bị quét `S1`).
   - *(iii)* Nằm trong cửa sổ sống của máy bị chiếm: `ts ∈ [t_compromise(B) − 2 s, t_compromise(B) + compromisedHostTTL]`, với **`compromisedHostTTL = 4 giờ`** — cho phép nối được cả bước di chuyển ngang/tác động OT của tấn công rải chậm dù nghỉ lâu hơn `Δgap = 30 phút`.
3. **Sự kiện trên máy không có IP nguồn (`504/506/550/100510`):** không bao giờ tự mở chuỗi mới; chỉ gộp vào chuỗi `C` (giai đoạn `S3`) nếu `target ∈ targets(C)`, trên `target` đã có sự kiện `S2` đáng ngờ hoặc thay đổi cấu hình trong `Δhost = 30 phút` trước đó, và diễn ra ngoài khung bảo trì.
4. **Đóng, tách và giới hạn:** đóng nhánh `Same-Actor` của chuỗi sau `Δgap = 30 phút` im lặng (nhưng vẫn giữ `compromisedHosts` tới hết `4 giờ` để đón pivot); tổng thời lượng tối đa `24 giờ`; tối đa `5.000` sự kiện/chuỗi. Độ phức tạp thời gian là $O(n \log n)$ cho bước sắp xếp cộng quét tuyến tính trên danh sách chuỗi mở.

### 4.5. Chấm điểm (đã kiểm toán số học & tách biệt tầng OT)

$$
R = \alpha_{\text{mgmt}} \sum_{s \in S(C) \cap \{S1,S2,S3\}} w_s \;+\; \sum_{s \in S(C) \cap \{S4,S5,S6\}} w_s \;+\; 2\cdot\mathbb{1}[\text{chuyển pha } \{S1,S2\}\!\to\!\{S4,S5,S6\}] \;+\; 3\cdot\mathbb{1}[\text{vi phạm conduit Purdue}] \;+\; 2\cdot\mathbb{1}[\text{sai rồi đúng}]
$$

- **Trọng số giai đoạn cơ sở:** `w = {S1: 1, S2: 2, S3: 3, S4: 4, S5: 4, S6: 5}`.
- **Hệ số quản trị $\alpha_{\text{mgmt}}$ (chỉ áp dụng cho `S1–S3`, tuyệt đối không giảm `S4–S6` và các điểm thưởng tác động):**
  - `α_mgmt = 0,25` nếu toàn bộ `actors` thuộc `managementCidrs` **và** sự kiện diễn ra trong `maintenanceWindows`.
  - `α_mgmt = 0,50` nếu thỏa **1 trong 2** điều kiện trên.
  - `α_mgmt = 1,00` với mọi nguồn khác.
- **Điều kiện chuyển pha nhân quả (`+2`):** thay thế hoàn toàn điều kiện *"giai đoạn tăng dần"* ở bản v1 (vốn mâu thuẫn với KB1 vì `S5` diễn ra sau `S6`). Thưởng `+2` khi tồn tại ít nhất một cặp $(a, b)$ với $a \in S(C) \cap \{S1, S2\}$ và $b \in S(C) \cap \{S4, S5, S6\}$ sao cho $t_{\text{first}}(a) \le t_{\text{first}}(b) + 2\text{ s}$.
- **Phân loại:** `R ≥ 12` Nghiêm trọng · `8–11,9` Cao · `4–7,9` Trung bình · `< 4` Thấp. Chỉ chuỗi có **≥ 2 giai đoạn khác nhau** mới nâng thành chuỗi tấn công.

**Bảng kiểm chứng số học 4 trường hợp tiêu biểu:**

| Trường hợp | Giai đoạn & yếu tố thưởng | Phép tính chi tiết | Kết quả & phân loại |
| :--- | :--- | :--- | :---: |
| **1. `30.1.1.40` (nếu còn `S1 + S2` + sai rồi đúng)** | `S1(1), S2(2)`, `sai rồi đúng(+2)` *(chưa có `S4–S6`)* | Nguồn ngoài: `1 + 2 + 2 = 5,0`<br/>Subnet quản trị ($\alpha = 0,5$): `0,5 × (1 + 2) + 2 = 3,5`<br/>*(Lưu ý: khi đã lọc widget `100503`, chỉ còn `S2` nên không tạo chuỗi)* | `5,0` (**Trung bình**) / `3,5` (**Thấp**) |
| **2. KB3 — Quản trị hợp lệ** | `S2(2), S3(3)` | Subnet quản trị ngoài giờ ($\alpha = 0,5$): `0,5 × (2 + 3) = 2,5`<br/>Trong giờ bảo trì ($\alpha = 0,25$): `0,25 × 5 = 1,25` | **`2,5` / `1,25` (Thấp)** — không còn báo nhầm Trung bình |
| **3. Máy quản trị bị chiếm → ghi Modbus** | `S2(2), S4(4), S6(5)`, `chuyển pha(+2)`, `vi phạm conduit(+3)` | Subnet quản trị ($\alpha = 0,5$ chỉ lên `S2`): `0,5 × 2 + (4 + 5) + 2 + 3 = 15,0` | **`15,0` (Nghiêm trọng)** — không bị làm nhẹ |
| **4. KB1 — Tấn công đầy đủ `S1→S2→S4→S6→S5`** | `S1(1), S2(2), S4(4), S6(5), S5(4)`, `chuyển pha(+2)`, `vi phạm conduit(+3)`, `sai rồi đúng(+2)` | Nguồn ngoài ($\alpha = 1,0$): `(1 + 2 + 4 + 4 + 5) + 2 + 3 + 2 = 23,0` *(thỏa $t_{\text{first}}(S1) \le t_{\text{first}}(S6)$ dù `S5` đến sau `S6`)* | **`23,0` (Nghiêm trọng)** |

### 4.6. Hợp đồng API

```json
GET /api/otsd_graph/chains?from=now-24h&to=now&minStages=2
{
  "chains": [{
    "id": "c-20261201-0824-10.0.9.7",
    "risk": {
      "score": 22,
      "class": "critical",
      "mgmtFactor": 1.0,
      "factors": ["S1","S2","S3","S4","S6","phase_shift_ot","conduit_violation","fail_then_success"]
    },
    "stages": ["S1","S2","S3","S4","S6"],
    "actors": ["10.0.9.7","10.30.20.35"],
    "targets": [
      { "ip": "10.30.20.35", "name": "otsa-sa01", "purdueLevel": 3.5 },
      { "ip": "10.10.1.50", "name": "plc-01", "purdueLevel": 1 }
    ],
    "start": "2026-12-01T08:24:10Z", "end": "2026-12-01T08:42:21Z",
    "eventCount": 48, "ruleIds": ["100501","100500","100511","D6","D5"],
    "techniques": ["T1046","T1110","T1078","T1021"], "icsTechniques": ["T0846","T0859","T0855"],
    "allowlisted": false
  }],
  "meta": { "queryTimeMs": 500, "baselineAgeMin": 12, "events": 48, "detectorsMs": { "D1_D2": 500 } }
}
GET /api/otsd_graph/chains/:id   → danh sách sự kiện có thứ tự + cạnh pivot + liên kết tới Discover
SSE  event: chain_update          → { id, risk, stages, end, eventCount } (gộp 1 giây như alert_batch)
```

### 4.7. Giao diện (3 khung liên kết)

```text
┌ Chuỗi tấn công (24h) ─────────────┬ Dòng thời gian ──────────────────────────────┐
│ ● Nghiêm trọng  c-…-10.0.9.7      │ S6 Tác động OT        ·            ◆         │
│   [S1■S2■S3■S4■S5□S6■] R=22       │ S5 Ra ngoài                                  │
│ ● Thấp (quản trị) c-…-30.1.1.40   │ S4 Di chuyển ngang          ◆──◆            │
│   [S1■S2■S3□S4□S5□S6□] R=3,5      │ S3 Chiếm giữ          ◆                      │
│   [Xác nhận đúng] [Báo nhầm]      │ S2 Truy cập     ◆◆◆◆─◆                       │
│                                    │ S1 Trinh sát ◆◆◆                             │
│                                    │            08:20   08:30   08:40   08:50     │
├────────────────────────────────────┴──────────────────────────────────────────────┤
│ Đồ thị kết nối (bố cục Purdue): đường đi được tô sáng, cạnh đánh số ①→②→③       │
│ L4  [Attacker 10.0.9.7] ─①→ L3.5 [otsa-sa01] ─②→ L2 [HMI] ─③(Modbus write)→ L1   │
└──────────────────────────────────────────────────────────────────────────────────┘
```

- Dòng thời gian dùng `@elastic/charts` (có sẵn trong OSD); đồ thị dùng lại Cytoscape và bố cục Purdue của GĐ3.
- Bấm một chấm trên dòng thời gian thì đồ thị và bảng bằng chứng nhảy tới sự kiện đó.
- Nút **Xác nhận đúng / Báo nhầm** cập nhật danh sách quản trị hoặc tuple dịch vụ bỏ qua (lưu local/dev index) và làm nhãn đánh giá.

---

## 5. Tạo dữ liệu tấn công có đáp án & phương pháp đánh giá

> [!CAUTION]
> Chỉ chạy kịch bản tấn công trong **lab Vagrant riêng, cô lập**. Không chạy nhắm vào `.25` hay các OTSA đang dùng chung.

**Lab đề xuất:**
- VM kẻ tấn công (Kali/Ubuntu, có `nmap`, `hydra`, `pymodbus`).
- VM HMI (Linux, cài Wazuh agent).
- PLC giả lập (`pymodbus` server cổng 502) đặt sau OTSA (OPNsense bật **log `pf` trên giao diện LAN**, bật **Suricata trên giao diện LAN**, nạp ET Open + `/usr/local/etc/suricata/conf.d/otsa-ot.yaml` + luật ICS dùng parser `modbus`).
- Wazuh manager local và OSD dev.

**Tách tập kịch bản để tránh tối ưu hóa theo đáp án tự viết:**

| Vai trò trong đánh giá | Kịch bản | Các bước (đáp án) | Giai đoạn kỳ vọng | Mục đích |
| :--- | :---: | :--- | :--- | :--- |
| **Tập tinh chỉnh (Dev)** | **KB1 IT → OT kinh điển** | `nmap -sn` → `nmap -sV` → `hydra` SSH → SSH OK → ghi Modbus FC6/FC16 → `curl` IP ngoài | `S1 → S2 → S4 → S6 → S5` | Kiểm tra chuỗi đầy đủ (gồm `S5` sau `S6`) và chuyển pha |
| **Tập tinh chỉnh (Dev)** | **KB2 Chiếm OTSA rồi quét** | Dò WebGUI → đăng nhập → đổi cấu hình (`100511`) → dùng OTSA quét SSH nội bộ (`D2`) → dừng agent (`506`) | `S2 → S3 → S1(OTSA)` | Kiểm chứng không bị mù điểm `D2` khi OTSA bị chiếm |
| **Tập tinh chỉnh (Dev)** | **KB3 Quản trị hợp lệ** | Admin đăng nhập từ `managementCidrs` trong `maintenanceWindows`, đổi cấu hình + widget poll | `S2 → S3` ($\alpha_{\text{mgmt}} = 0,25$) | Đối chứng âm: phải ra mức **Thấp** (`R = 1,25`) |
| **Tập kiểm định (Held-out)** | **KB4 Nền nhiễu & bão alert** | DHCP, NTP, DNS định kỳ + port-forward `allowedConduits` + `1.000` alert ngẫu nhiên | `0` chuỗi ≥ Trung bình | Đo báo nhầm & khả năng chống bão UI/SSE |
| **Tập kiểm định (Held-out)** | **KB5 Hai cuộc tấn công đan xen** | KB1 và KB2 chạy chồng thời gian, cùng đi qua gateway NAT | `2` chuỗi tách biệt | Đo gộp nhầm qua cầu nối chung |
| **Tập kiểm định (Held-out)** | **KB6 Tấn công rải chậm (Low-and-Slow)** | `S1 → S2` chiếm HMI, **ngủ `45–90 phút`** (`> Δgap 30 phút`, `< compromisedHostTTL 4 giờ`), rồi thực hiện `S4 → S6` | `1` chuỗi thống nhất (`S1→S2→S4→S6`) | Kiểm tra trung thực độ phân mảnh chuỗi |
| **Dữ liệu thật (Baseline)** | **48 ngày trên `.25`** | Chạy bộ nối chuỗi batch trên toàn bộ dữ liệu thật `21/10 → 07/12/2026` (chỉ đọc) | Báo cáo số chuỗi/ngày + giải thích từng chuỗi | Đo tỷ lệ dương tính giả thực tế trên hệ thống thật |

**Quy trình chạy lặp tham số hóa:** mỗi kịch bản KB1–KB6 không chạy 1 lượt tĩnh mà được sinh tham số hóa **$N = 30$ lượt** (ngẫu nhiên hóa IP nguồn trong subnet, thời gian nghỉ jitter giữa các bước, mật độ nhiễu nền, cờ công cụ `nmap`/`hydra`/`pymodbus`), báo cáo kết quả dạng **trung bình ± độ lệch chuẩn** trên tập Held-out (không chỉnh lại `stage_map.json` theo tập Held-out).

**Chỉ số đánh giá (khung mục tiêu cần chốt):**

| Chỉ số | Định nghĩa chuẩn xác | Mục tiêu |
| :--- | :--- | :---: |
| Recall theo chuỗi (Held-out + Dev) | Tỷ lệ lượt chạy (trong $N = 30$ lượt/kịch bản) phát hiện thành công chuỗi ≥ 2 giai đoạn đúng kịch bản | ≥ 0,90 |
| Precision theo chuỗi | Số chuỗi mức ≥ Trung bình là tấn công thật / tổng chuỗi mức ≥ Trung bình | ≥ 0,80 |
| Dương tính giả thực địa (`.25`) | Số chuỗi mức ≥ Trung bình / ngày khi chạy batch trên **48 ngày `.25`** (giải thích từng chuỗi) | Báo cáo giá trị thật (`≤ 0,2/ngày` sau khi khai báo quản trị) |
| Độ phân mảnh | Số chuỗi sinh ra cho mỗi cuộc tấn công (bao gồm **KB6 rải chậm**) | ≤ 1,5 |
| Tỉ lệ gộp nhầm | Số chuỗi trộn sự kiện từ ≥ 2 cuộc tấn công độc lập (KB5) | 0 |
| Độ chính xác giai đoạn | Số sự kiện gán đúng giai đoạn / tổng sự kiện có đáp án | ≥ 0,85 |
| Thời gian phát hiện (tách 2 mốc `t0`) | **(a) Nội tại plugin `t_plugin`:** từ lúc webhook nhận sự kiện nâng chuỗi tới SSE `chain_update`<br/>**(b) Đầu-cuối lab `t_e2e`:** từ timestamp sự kiện gốc tới UI | **(a) ≤ 1,5 s**<br/>**(b) ≤ 5,0 s** |
| Hiệu năng API | `/chains` cửa sổ 24h / 7 ngày (`trung vị 5 lượt`; truy vấn D1/D2 7 ngày trên `.25` đã đo `500 ms` / `861 ms` RTT) | `< 1 s` / `< 3 s` |
| Hiệu năng UI | Long Tasks `> 50 ms` khi hiển thị 50 chuỗi + bão `1.000` alert (Chrome CDP + ép GC như GĐ4) | 0 |

---

## 6. Lộ trình GĐ5

Chạy song song **Luồng A (Lab & Dữ liệu)** và **Luồng B (Core Correlation & Baseline `.25`)** ngay từ `W1–W2`, đồng thời dự trữ **1 tuần đệm thi cuối kỳ** để đảm bảo hoàn thành trước Tết Nguyên Đán:

| Tuần | Thời gian | Luồng A (Lab & Tín hiệu OT) | Luồng B (Thuật toán, Backend & UI) | Tiêu chí chấp nhận |
| :-: | :--- | :--- | :--- | :--- |
| **W0** | 07–11/12/2026 | Chốt phạm vi Mục 8.1 với thầy Đồng; hỏi Mục 8.2 với nhóm vận hành lab `.25` | Thiết kế `stage_map.json`, `allowedConduits`, công thức v2 | Chốt được phạm vi & subnet quản trị |
| **W1–W2** | 14–25/12 | **5.1a Vagrant Lab:** dựng VM, bật `pf` LAN, Suricata LAN + `conf.d/otsa-ot.yaml` + ET Open + luật ICS, script sinh tham số hóa KB1–KB6 | **5.1b Baseline & Nối chuỗi sớm:** viết `stage_map.json`, bộ nạp baseline 14 ngày (`~345 ms`), bộ nối chuỗi `S1–S3` và **chạy đo 48 ngày thật trên `.25`** | Lab tái lập được KB1–KB6; có bảng dương tính giả 48 ngày trên `.25` |
| **W3** | 28/12–03/01/2027 | **Tuần đệm thi cuối kỳ** (giảm tải, chỉ xử lý lỗi vặt hoặc hoàn thiện ghi nhãn KB4–KB6) | Giữ tiến độ ổn định trong kỳ thi cuối kỳ | Không trượt mốc trước Tết |
| **W4–W5** | 04–15/01 | Chạy thử $N = 30$ lượt/kịch bản thu bộ dataset Dev (`KB1–KB3`) & Held-out (`KB4–KB6`) | **5.2 Backend hoàn chỉnh:** bộ dò D1–D7, `allowedConduits`, `temporal forward-chaining` + `compromisedHostTTL`, chấm điểm v2, API `/chains` & `/chains/:id`, Jest + `eval-chains.js` | Đạt Recall/Precision/Phân mảnh trên tập Held-out $N=30$; ESLint & Jest pass |
| **W6–W7** | 18–29/01 | Hỗ trợ kiểm thử UI trên luồng dữ liệu thật + bão alert | **5.3 Giao diện & 5.4 Realtime:** 3 khung UI liên kết, nút Xác nhận/Báo nhầm, bộ nối chuỗi tăng dần trên `AlertBus` + SSE `chain_update` | `0` Long Tasks; `t_plugin ≤ 1,5 s`, `t_e2e ≤ 5,0 s` |
| **W8** | 01–06/02 | Nghiệm thu chéo trước kỳ nghỉ Tết | **5.5 Đánh giá & bàn giao:** báo cáo kết quả trung bình ± độ lệch ($N=30$ lượt) + kết quả 48 ngày `.25`, các MR theo `git_conventions.md` | Thầy duyệt MR |

**Chiến lược nhánh và MR:** mỗi phần một nhánh/MR nhỏ xếp chồng (`feat/otsd-attack-chain-lab` → `-backend` → `-ui` → `-realtime`), giữ nguyên chuẩn Conventional Commits như hai MR `!28` và `!30`.

---

## 7. Rủi ro & cách giảm thiểu

| Rủi ro | Mức | Giảm thiểu |
| :--- | :---: | :--- |
| Dữ liệu `.25` không có tấn công thật → khó đo recall | Cao | Tách riêng **tập Dev (KB1–KB3)** / **Held-out (KB4–KB6)** chạy lặp $N = 30$ lượt trong lab cô lập, kết hợp đo dương tính giả thực tế trên **48 ngày `.25`** |
| Báo nhầm do quản trị hợp lệ & widget WebGUI (`30.1.1.40`, `100503`, `504/506`) | Cao | Lọc endpoint polling Dashboard của `100503`; chỉ gắn `504/506` sau `S2`; chỉ giảm trọng số `S1–S3` ($\alpha_{\text{mgmt}}$) và **không giảm `S4–S6`** |
| Mất trạng thái "lần đầu" (D4/D6) khi khởi động lại OSD vì không ghi được lên `.25` | Cao | Nạp baseline `(srcip, dstip, dstport)` cửa sổ **14 ngày** trực tiếp từ `wazuh-archives-4.x-*` lúc startup (`took = 345 ms`) + định kỳ mỗi 15–30 phút |
| Cầu nối chung (`10.0.2.2`, DNS/NTP của OTSA) làm gộp nhầm nhiều chuỗi | TB | Dùng `temporal forward-chaining` có điều kiện xâm nhập (`S2/S3` mới mở pivot `S4`) và chỉ nối sự kiện có `stage != null` |
| Tắc nghẽn truy vấn `archives` 8,64 triệu doc (91,5% telemetry) | TB | Bắt buộc lọc `exists: data.action` + `exists: data.srcip` ở mọi truy vấn D1–D7/baseline (đã đo `500 ms` cho 7 ngày trên `.25`) |
| Lệch đồng hồ giữa các nguồn log | TB | Đồng bộ NTP trong lab; dung sai `±2 s` khi kiểm tra thứ tự chuyển pha |
| Không tạo được index lưu kết quả trên `.25` | TB | `.25` luôn chỉ đọc; lưu phản hồi *"Xác nhận / Báo nhầm"* và cache chuỗi trong bộ nhớ/file config local hoặc index dev |

---

## 8. Câu hỏi cần chốt

### 8.1. Câu hỏi chốt phạm vi gửi thầy Đồng (kèm đề xuất mặc định)

1. **Mô hình giai đoạn (đề xuất chốt trước):** Nhóm đề xuất dùng **mô hình 6 giai đoạn (`S1–S6`)** ở mục 4.1 (ánh xạ 2 chiều từ ATT&CK Enterprise và ATT&CK for ICS `T08xx`), vì trực quan trên đồ thị Purdue và khớp với ví dụ của thầy hơn việc chỉ chia 2 pha thô của SANS ICS Kill Chain. *Thầy có đồng ý chốt theo mô hình 6 giai đoạn này không?*
2. **Phương pháp & phạm vi thuật toán (đề xuất chốt trước):** Nhóm đề xuất **bộ nối chuỗi theo quy tắc có giải thích được** (`temporal forward-chaining` + `allowedConduits` IEC 62443 + chấm điểm giải thích từng yếu tố), chưa đưa học máy (`anomaly-detection` / `ml`) vào phạm vi GĐ5 để đảm bảo chiều sâu và hoàn thành đúng hạn trước Tết. *Thầy có đồng ý giới hạn GĐ5 ở hướng rule-based có giải thích không?*
3. **Thứ tự triển khai & nghiệm thu:** Triển khai **batch + đo dương tính giả 48 ngày trên `.25` trước** (song song dựng lab từ W1), sau đó mở rộng sang **realtime SSE**; nghiệm thu với $N = 30$ lượt tham số hóa trên tập Dev (`KB1–KB3`) và Held-out (`KB4–KB6`). *Các ngưỡng mục tiêu ở Mục 5 đã phù hợp yêu cầu đề tài chưa ạ?*
4. **Hạ tầng lab:** Thầy có đồng ý nhóm dựng **lab Vagrant cô lập riêng** (bật log `pf` phía LAN và Suricata Modbus/ICS) và có cần đối chiếu thêm bộ dữ liệu ICS công khai nào không?

### 8.2. Câu hỏi làm việc với nhóm vận hành lab `.25`

1. **Danh sách quản trị & bảo trì:** Xin xác nhận `managementCidrs` chính thức (có đúng là `30.1.1.0/24` không?), danh sách HMI/master hợp lệ, các conduit `L3.5 → L1` đang mở và khung giờ bảo trì định kỳ.
2. **Xác nhận 2 chuỗi thực địa trên `.25`:** Chuỗi thao tác ngày `01/12` từ **`30.1.1.40`** và **`100` phiên SSH lúc `00:39–02:41` sáng `30/11` từ `30.1.1.25` vào `otsa-sa01`** có phải kịch bản kiểm thử/cron của nhóm không?
3. **Chính sách lưu phản hồi kỹ sư:** Trên cụm dev có được tạo index `otsd-attack-chains-*` lưu phản hồi *"Xác nhận / Báo nhầm"* không, hay lưu hoàn toàn ở cấu hình cục bộ?

---

## Phụ lục — Truy vấn đã dùng (đã kiểm chứng tốc độ trên `.25`)

```json
// 1. Khảo sát MITRE trên alerts
POST wazuh-alerts-4.x-*/_search
{ "size": 0, "query": { "exists": { "field": "rule.mitre.id" } },
  "aggs": { "tactic": { "terms": { "field": "rule.mitre.tactic", "size": 50 } },
            "rules":  { "terms": { "field": "rule.id", "size": 60 } } } }

// 2. Bộ dò quét D1/D2 cửa sổ 7 ngày trên archives (đo thực tế: took = 500 ms, RTT = 861 ms)
POST wazuh-archives-4.x-*/_search
{ "size": 0, "query": { "bool": { "filter": [
    { "range": { "timestamp": { "gte": "now-7d" } } },
    { "exists": { "field": "data.action" } },
    { "exists": { "field": "data.srcip" } } ] } },
  "aggs": { "by_src": { "terms": { "field": "data.srcip", "size": 50 },
    "aggs": { "w": { "date_histogram": { "field": "timestamp", "fixed_interval": "5m" },
      "aggs": { "dports": { "cardinality": { "field": "data.dstport" } },
                "dsts":   { "cardinality": { "field": "data.dstip" } } } } } } } }

// 3. Nạp baseline lịch sử 14 ngày lúc khởi động (đo thực tế: took = 345 ms, RTT = 586 ms)
POST wazuh-archives-4.x-*/_search
{ "size": 0, "query": { "bool": { "filter": [
    { "range": { "timestamp": { "gte": "now-14d" } } },
    { "exists": { "field": "data.action" } },
    { "exists": { "field": "data.srcip" } } ] } },
  "aggs": { "tuples": {
    "multi_terms": {
      "terms": [
        { "field": "data.srcip" },
        { "field": "data.dstip" },
        { "field": "data.dstport" }
      ],
      "size": 5000
    } } } }
```
