# Hướng dẫn tổng quan OTSD (đọc từ con số 0)

Cập nhật ngày 16/12/2026. Tài liệu này viết cho người chưa biết gì về dự án. Đọc theo thứ tự từ trên xuống:

1. Bức tranh lớn: hệ thống làm gì
2. Từ điển các từ hay gặp
3. Phòng lab: máy nào làm gì
4. Đường đi của một gói tin, từ lúc tấn công đến lúc lên sơ đồ
5. Hai vòng thí nghiệm của thầy
6. MITRE: gắn ở đâu, để làm gì, so sánh thế nào
7. Cách thêm một luật Suricata mới (từng bước)
8. Bản đồ file: backend
9. Bản đồ file: frontend
10. Các API
11. Lệnh chạy và kiểm tra hay dùng
12. Câu hỏi thầy có thể hỏi và cách trả lời

---

## 1. Bức tranh lớn

Hình dung nhà máy có một máy **HMI** (màn hình người vận hành) điều khiển một **PLC** (bộ điều khiển máy móc) qua giao thức **Modbus**. Kẻ tấn công muốn chiếm HMI rồi ra lệnh sai cho PLC, ví dụ đổi nhiệt độ đặt hay tắt bơm.

Dự án làm 3 việc:

1. **Mô phỏng tấn công** bằng **Caldera**, công cụ tự động chạy kịch bản tấn công.
2. **Phát hiện tấn công** bằng **Suricata**, chạy trên tường lửa **OPNsense** đứng giữa HMI và PLC. Suricata nhìn từng gói tin đi qua và so với các **luật** (rules). Gói nào khớp luật thì nó ghi ra một **cảnh báo** (alert).
3. **Vẽ lại cuộc tấn công** bằng plugin **otsd-graph** trên OpenSearch Dashboards (giao diện web).
   - Plugin gom các cảnh báo rời rạc thành một **chuỗi tấn công** (attack chain).
   - Rồi vẽ chuỗi đó thành **sơ đồ trạng thái**, kiểu "kẻ tấn công đang ở bước nào trong kill chain".

Nói ngắn: **Caldera đánh → Suricata/Wazuh ghi log → otsd-graph đọc log, ghép chuỗi, vẽ sơ đồ.**

Vì sao phải làm thế? HMI ngoài thực tế thường **không cài được agent** giám sát: máy cũ, sợ ảnh hưởng vận hành, nhà cung cấp không cho cài. Nên chỉ còn cách **nhìn từ mạng**: đặt Suricata ở tường lửa và soi traffic đi vào/ra HMI. Đó là ý chính của thầy.

---

## 2. Từ điển các từ hay gặp

| Từ | Nghĩa dễ hiểu |
|---|---|
| **HMI** | Máy tính có màn hình để người vận hành theo dõi và ra lệnh cho máy móc. |
| **PLC** | Bộ điều khiển trực tiếp máy móc: bật/tắt bơm, van, động cơ. |
| **Modbus/TCP** | Ngôn ngữ HMI dùng để nói chuyện với PLC, cổng 502. Mỗi lệnh có một **mã chức năng (FC)**: FC1/FC3 là đọc, FC5/FC6/FC15/FC16 là ghi, FC43 là hỏi thông tin thiết bị. |
| **Caldera** | Phần mềm của MITRE chạy kịch bản tấn công tự động. Mỗi hành động gọi là một **ability**; một lượt chạy gọi là **operation**. Trên máy nạn nhân chạy một agent tên **sandcat**, agent này định kỳ "gọi về" server (gọi là **beacon**). |
| **OPNsense** | Hệ điều hành tường lửa. Trong dự án gọi là **OTSA** (thiết bị an ninh OT). |
| **Suricata** | Bộ phát hiện xâm nhập (IDS) chạy trên OPNsense. Đọc gói tin, so với luật, khớp thì ghi alert vào file `eve.json`. |
| **Luật Suricata (rule)** | Một dòng mô tả "nếu gói tin trông như thế này thì báo động". Mỗi luật có số **SID** riêng, ví dụ 9100002. |
| **Wazuh** | Hệ thống thu thập và phân tích log. Agent Wazuh trên OPNsense đọc `eve.json` rồi gửi về **Wazuh Manager** (máy `10.30.20.25`). Manager lưu vào **Wazuh Indexer**. |
| **Wazuh Indexer** | Cơ sở dữ liệu (thực chất là OpenSearch) chứa log. Có 2 loại kho (index): **wazuh-alerts-*** (log đã thành cảnh báo) và **wazuh-archives-*** (mọi log, kể cả log thường). |
| **Rule 86601** | Luật của Wazuh nghĩa là "đây là một alert của Suricata". Số SID của Suricata nằm trong trường `data.alert.signature_id`. |
| **OpenSearch Dashboards (OSD)** | Giao diện web để xem dữ liệu. Plugin **otsd-graph** cắm vào đây. |
| **MITRE ATT&CK** | "Từ điển" các kỹ thuật tấn công, mỗi kỹ thuật có mã: `T1110` (Brute Force), `T0836` (Modify Parameter)… Mã bắt đầu bằng **T08xx** thuộc bản **ATT&CK for ICS** (hệ thống công nghiệp). |
| **Technique / Tactic** | **Technique** là *cách* làm (ví dụ dò mật khẩu). **Tactic** là *mục đích* (ví dụ lấy thông tin đăng nhập). Một tactic có nhiều technique. |
| **Kill chain** | Chuỗi các bước một cuộc tấn công đi qua: trinh sát → xâm nhập → chiếm giữ → di chuyển → tác động. |
| **KCSM / NKCSM** | **Kill Chain State Machine**, mô hình của bài báo Wilkens et al. 2021. Biểu diễn kill chain thành **các trạng thái** (TS, IN, ZI, GO…) và **các bước chuyển** (1.1, 2.3, 4.3…). NKCSM là bản rút gọn còn 6 trạng thái. Sơ đồ trạng thái trong plugin vẽ theo mô hình này. |
| **Stage S1–S6** | Cách chia giai đoạn đơn giản của dự án: S1 trinh sát, S2 truy cập ban đầu, S3 chiếm giữ, S4 di chuyển ngang, S5 điều khiển/thu thập OT, S6 tác động OT. |
| **D1–D6** | 6 bộ phát hiện **tự viết** trong backend. Chúng tự suy ra sự kiện từ log tường lửa (luồng `pf`) mà Suricata không có luật. |
| **Purdue / Zone / Conduit** | Cách chia mạng nhà máy thành nhiều tầng (Purdue level) và vùng (zone). **Conduit** là "đường được phép" giữa hai vùng. Đi ngoài conduit là đáng ngờ. |

---

## 3. Phòng lab: máy nào làm gì

Lab mới ở trung tâm (lab Docker cũ đã bỏ, vì mọi container nằm chung một mạng LAN nên traffic không đi qua Suricata và Suricata "mù"):

```
   [Laptop của bạn]                      [Wazuh Manager 10.30.20.25]
   Caldera server  ◄──── beacon ────┐            ▲
         │                          │            │ log (agent Wazuh trên OPNsense)
         │ ra lệnh                  │            │
         ▼                          │      ┌───────────┐
   [Pi Attacker] ──── tấn công ────►│      │ OPNsense  │  (Suricata soi mọi gói đi qua)
                                    │      │  (OTSA)   │
   [Pi HMI] ◄───────────────────────┴──────┤           ├──────► [Pi PLC]  (Modbus 502)
   (không có agent Wazuh)                  └───────────┘
```

- **3 Raspberry Pi:** HMI, PLC, Attacker. Pi đã cài sẵn hệ điều hành.
- **OPNsense:** đứng *giữa* các Pi, nên traffic HMI → PLC buộc phải đi qua và Suricata thấy được.
- **Wazuh Manager ở `.25`:** nhận log từ agent Wazuh cài trên OPNsense.
- **Caldera server:** chạy trên laptop của bạn.
- **otsd-graph:** hiện chạy trong Docker trên máy bạn (`os-dev-2196-osd-1`), đọc dữ liệu từ Wazuh Indexer.

---

## 4. Đường đi của một gói tin, từ lúc tấn công đến lúc lên sơ đồ

Lấy ví dụ thật trong lab ngày 12/12: Caldera ra lệnh cho HMI gửi lệnh **Modbus ghi thanh ghi (FC6)** tới PLC.

### Bước 1: Caldera ra lệnh
Agent sandcat trên HMI nhận ability từ Caldera và chạy `modbus_cli … write register …`. HMI gửi gói Modbus FC6 tới PLC, cổng 502.

### Bước 2: Suricata bắt được
Gói tin đi qua OPNsense. Suricata so gói đó với luật:
```
alert modbus any any -> any 502 (msg:"OTSD-OT Modbus Write Single Register (FC 6)"; ... modbus: function 6; ... sid:9100002; rev:1;)
```
Khớp, nên Suricata ghi một dòng JSON vào `/var/log/suricata/eve.json`, trong đó có `"signature_id": 9100002`.

### Bước 3: Wazuh chuyển log về kho
- Agent Wazuh trên OPNsense đọc `eve.json` và gửi về Wazuh Manager.
- Manager thấy đây là alert Suricata, gắn **rule 86601**, rồi lưu vào index `wazuh-alerts-4.x-*`.
- Nội dung Suricata được giữ nguyên trong trường `data.alert.*`.

### Bước 4: otsd-graph đọc và **chuẩn hoá** (normalize)
File `server/services/attack_chain_normalizer.ts` đọc tài liệu đó và trả lời mấy câu hỏi:
- **Ai → ai?** Nguồn là HMI, đích là PLC (từ `data.src_ip` và `data.dest_ip`).
- **Thuộc giai đoạn nào?** Tra SID 9100002 trong `server/config/stage_map.json`, ra `stage: S6`, kỹ thuật `T0836`.
- **Kỹ thuật MITRE nào?** Lấy từ 3 nguồn, xem mục 6.

Kết quả là một **sự kiện chuẩn** (`AttackChainEvent`) gồm thời gian, nguồn, đích, stage, danh sách kỹ thuật, và `rawDocId` (mã của log gốc, để tab Raw logs tìm lại).

### Bước 5: các bộ phát hiện D1–D6 bổ sung
File `attack_chain_detectors.ts` xem thêm log tường lửa (`pf`) trong wazuh-archives để suy ra những thứ Suricata không có luật:
- **D1:** dò cổng dọc (một máy, nhiều cổng)
- **D2:** dò ngang (nhiều máy)
- **D3:** dò mật khẩu, nhiều lần sai rồi một lần đúng
- **D4:** kết nối mới hoặc bị chặn tới cổng OT
- **D5:** lệnh ghi Modbus ngoài conduit
- **D6:** đi xuyên vùng ngoài conduit

### Bước 6: ghép thành chuỗi (correlate)
File `attack_chain_correlator.ts` gom các sự kiện thành **chuỗi**. Hai sự kiện vào cùng chuỗi nếu chúng dính nhau về máy (đích của bước trước là nguồn của bước sau, ví dụ máy bị chiếm thành bàn đạp) và cách nhau không quá `gapWindowMin = 30` phút (cấu hình trong `config.json`).

File `attack_chain_scorer.ts` chấm **điểm rủi ro** cho chuỗi.

### Bước 7: chạy máy trạng thái KCSM
File `kill_chain_state_machine.ts` đi qua từng sự kiện của chuỗi theo thời gian:
1. Lấy **technique**, tra catalog MITRE để ra **tactic**. Ví dụ T0836 → `impair-process-control`.
2. Tra bảng trong `kcsm_map.json` để ra **bước chuyển**. Có 2 bảng: `preFoothold` (trước khi chiếm được máy nào) và `postFoothold` (sau khi đã chiếm). Ví dụ `impair-process-control` → bước **4.3 "Target Manipulation"**.
3. Bước chuyển đó đưa kẻ tấn công sang trạng thái mới, ví dụ **GO (Goal)**.
4. Nếu đích nằm ở **vùng mạng khác** với bước trước thì chèn thêm bước **3.1 Pivot** (nhảy vùng).

Kết quả là **đường đi** của chuỗi lab: `1.1 → 2.1 → 2.3 → 2.4 → 2.6 → 2.8 → 3.2 → 4.1 → 4.3`, trạng thái cuối GO.

### Bước 8: frontend vẽ
Trình duyệt gọi API `/chains/{id}/killchain`, rồi `kill-chain-state-graph.tsx` vẽ các thẻ trạng thái và mũi tên. Bảng Timeline bên dưới liệt kê từng bước. Tab Raw logs gọi `/chains/{id}/raw` để hiện log gốc.

> **Tóm một câu:** gói tin → luật Suricata (SID) → alert trong Wazuh → normalizer gán stage và technique → detector bổ sung → correlator ghép chuỗi → KCSM đổi technique → tactic → bước chuyển → sơ đồ.

---

## 5. Hai vòng thí nghiệm của thầy

Thầy muốn chứng minh một điều: **dù HMI không có agent, chỉ nhìn traffic mạng vẫn dựng lại được cuộc tấn công theo MITRE.** Làm qua 2 vòng.

### Vòng 1: "Bắt được gì với luật hiện có?"
1. Nạp bộ luật **vòng 1**: `caldera-ot-spike/step3a-otsa-kit/opnsense/otsa-modbus.rules` (7 luật Modbus, **chưa có** mã MITRE trong luật).
2. Cho Caldera chạy kịch bản tấn công (HMI → OPNsense → PLC).
3. Xem kết quả:
   - Tab **Raw logs**: những log nào Suricata/Wazuh bắt được.
   - Ghi lại: Caldera đã chạy những ability nào, mỗi ability ứng với kỹ thuật MITRE nào (Caldera ghi sẵn trong report). Rồi đánh dấu ability nào **có** log và ability nào **không**.
4. Kết luận vòng 1: luật cũ bắt được gì, sót gì (ví dụ không thấy beacon C2, không thấy SSH vào HMI…).

Ở vòng 1, sơ đồ vẫn có kỹ thuật vì **plugin tự tra** SID trong `stage_map.json`. Nghĩa là "kiến thức MITRE" đang nằm **ở phía dashboard**, chứ luật không hề nói gì về MITRE.

### Vòng 2: "Thêm MITRE vào chính luật, chạy lại"
1. Từ những gì sót ở vòng 1, viết thêm luật và **gắn mã MITRE vào luật** bằng từ khoá `metadata`. File đã soạn sẵn: `caldera-ot-spike/step3a-otsa-kit/opnsense/otsa-ot-round2.rules`.
2. Nạp luật vòng 2 lên OPNsense (thay IP thật trước, xem mục 7).
3. Cho Caldera chạy **lại đúng kịch bản cũ**.
4. Lúc này log Suricata **tự mang mã MITRE**: `alert.metadata.mitre_technique_id`. otsd-graph đọc trường đó để vẽ sơ đồ. Kể cả luật mới (SID chưa từng khai báo) cũng tự lên sơ đồ.
5. So sánh với vòng 1 (xem mục 6.3).

### Luật vòng 2 gồm những gì

| SID | Bắt cái gì | Mã MITRE gắn vào | Tactic |
|---|---|---|---|
| 9100001 | Modbus đọc coil (FC1) | T0801 Monitor Process State | Collection |
| 9100005 | Modbus đọc thanh ghi (FC3) | T0801 | Collection |
| 9100003 | Modbus hỏi thông tin thiết bị (FC43) | T0888 Remote System Information Discovery | Discovery |
| 9100002 | Modbus ghi 1 thanh ghi (FC6) | T0836 Modify Parameter | Impair Process Control |
| 9100004 | Modbus ghi nhiều thanh ghi (FC16) | T0836 | Impair Process Control |
| 9100006 | Modbus ghi 1 coil (FC5) | T0831 Manipulation of Control | Impact |
| 9100007 | Modbus ghi nhiều coil (FC15) | T0831 | Impact |
| 9100008 *(mới)* | Máy tấn công dò cổng PLC/HMI | T0846 Remote System Discovery | Discovery |
| 9100009 *(mới)* | Dò mật khẩu SSH vào HMI | T1110 Brute Force | Credential Access |
| 9100010 *(mới)* | Có phiên SSH vào HMI | T0886 Remote Services | Lateral Movement |
| 9100011 *(mới)* | Agent Caldera trên HMI gọi về server (`POST /beacon`) | T0869 Standard Application Layer Protocol | Command and Control |
| 9100012 *(mới)* | Lệnh ghi Modbus tới PLC từ máy **không phải HMI** | T0836 | Impair Process Control |

Mã kỹ thuật được chọn **theo ý nghĩa hành vi** trong ATT&CK for ICS, không chép từ Caldera. Nhờ vậy việc so sánh mới công bằng: một bên là "Caldera nói tôi làm kỹ thuật X", một bên là "mạng nhìn thấy kỹ thuật Y".

---

## 6. MITRE: gắn ở đâu, để làm gì, so sánh thế nào

### 6.1 Gắn ở đâu

Trong luật Suricata, thêm vào cuối, trước `sid`:
```
metadata: mitre_technique_id T0836, mitre_tactic_name Impair_Process_Control;
```
Suricata chép nguyên vào `eve.json`:
```json
"alert": { "signature_id": 9100002, "metadata": { "mitre_technique_id": ["T0836"], "mitre_tactic_name": ["Impair_Process_Control"] } }
```
Wazuh giữ nguyên thành `data.alert.metadata.mitre_technique_id`.

### 6.2 Backend dùng nó thế nào

File: `server/services/attack_chain_normalizer.ts`, các hàm `suricataMitreMetadata()` và `normalizeAlertDoc()`.

Một alert lấy kỹ thuật MITRE từ **3 nguồn** rồi gộp lại:
1. **`stage_map.json`:** nếu SID/rule đã khai báo thì lấy stage và kỹ thuật ở đó. Nguồn này **được ưu tiên** khi quyết định stage.
2. **`metadata` của luật Suricata (mới):** mã kỹ thuật được **gộp thêm**. Nếu SID chưa có trong stage_map thì stage được suy từ tactic trong metadata. Nếu luật không ghi tactic thì tactic được tra trong catalog MITRE (`server/config/mitre/`).
3. **`rule.mitre.id` của Wazuh:** các luật Wazuh có sẵn như SSH, PAM, syscheck đã kèm mã MITRE.

Mã bắt đầu bằng `T08` được xếp vào `icsTechniques`; còn lại vào `techniques`.

Hệ quả:
- **Luật mới có metadata:** tự lên sơ đồ, không cần sửa code hay `stage_map.json`.
- **Luật không có metadata, SID cũng không có trong stage_map:** bị bỏ qua, coi như nhiễu.

> **Muốn vòng 2 thật "sạch"**, tức chứng minh mã MITRE đến **hoàn toàn từ luật**, có thể xoá 7 SID 9100001–9100007 khỏi mục `suricataSids` trong `server/config/stage_map.json` trước khi chạy vòng 2. Khi đó stage và kỹ thuật chỉ còn đến từ metadata. Nếu giữ nguyên thì kết quả vẫn đúng, chỉ là có 2 nguồn trùng nhau.

### 6.3 So sánh thế nào

Lập một bảng như sau (ghi vào báo cáo):

| Ability Caldera | Kỹ thuật Caldera ghi | Vòng 1: có log? Kỹ thuật thấy được | Vòng 2: có log? Kỹ thuật thấy được | Ghi chú |
|---|---|---|---|---|
| Quét cổng | T0846 | ❌ (chỉ D1 suy ra từ pf) | ✅ SID 9100008 → T0846 | Luật mới |
| Dò mật khẩu SSH | T1110 | ✅ Wazuh 5760 → T1110.001 (log trên máy đích) | ✅ SID 9100009 → T1110 (từ mạng) | |
| modbus_cli ghi thanh ghi | T0836 | ✅ SID 9100002 (MITRE từ stage_map) | ✅ SID 9100002 → T0836 (MITRE từ luật) | |
| Agent beacon | T0869 | ❌ | ✅ SID 9100011 | Luật mới |

Cách lấy số liệu:
- **Cột Caldera:** trong report operation của Caldera (file JSON tải về), mỗi ability có `technique_id`.
- **Cột vòng 1 / vòng 2:** mở chuỗi trong tab **Raw logs** (cột MITRE, cột Rule/SID) hoặc tab **MITRE ATT&CK**.
- **Chỉ số tóm tắt:**
  - tỉ lệ ability có log = số ability bắt được / tổng số ability;
  - tỉ lệ khớp kỹ thuật = số ability có mã MITRE trùng / tổng số ability.

Làm cho cả 2 vòng để thấy vòng 2 tốt hơn bao nhiêu.

> Trước đây plugin có tab "Đối chiếu Caldera" tự làm việc này. Theo yêu cầu, tab đó **đã bị xoá hẳn**, cả frontend lẫn backend, nên giờ việc so sánh làm thủ công bằng bảng trên.

---

## 7. Cách thêm một luật Suricata mới (từng bước)

Ví dụ: muốn báo động khi có ai gửi lệnh Modbus **FC8 (Diagnostics)** tới PLC.

1. **Chọn SID chưa dùng:** dự án dùng dải `91000xx`, hiện đã dùng tới 9100012. Chọn **9100013**.
2. **Chọn mã MITRE theo ý nghĩa.** Vào trang ATT&CK for ICS và tìm kỹ thuật mô tả đúng hành vi. FC8 có thể làm PLC khởi động lại bộ đếm hoặc chuyển sang chế độ chỉ nghe, nên gần với **T0814 Denial of Service** (tactic *Inhibit Response Function*).
3. **Viết luật** theo đúng khuôn:
   ```
   alert modbus any any -> $PLC_HOST 502 (msg:"OTSD-OT Modbus Diagnostics (FC 8)"; flow:to_server,established; modbus: function 8; classtype:attempted-dos; metadata: mitre_technique_id T0814, mitre_tactic_name Inhibit_Response_Function; sid:9100013; rev:1;)
   ```
   Giải thích từng phần:
   - `alert modbus`: báo động, dùng bộ giải mã Modbus của Suricata.
   - `any any -> $PLC_HOST 502`: từ bất kỳ IP/cổng nào tới PLC cổng 502.
   - `msg`: dòng chữ hiện trong log. Nên bắt đầu bằng `OTSD-OT` cho dễ lọc.
   - `flow:to_server,established`: chỉ xét chiều đi tới PLC, trong kết nối đã mở.
   - `modbus: function 8`: điều kiện chính.
   - `classtype`: loại cảnh báo, quyết định mức nghiêm trọng.
   - `metadata: mitre_technique_id …, mitre_tactic_name …`: **chỗ gắn MITRE**. Tên tactic viết bằng tiếng Anh, thay dấu cách bằng `_`.
   - `sid`, `rev`: mã luật và số lần sửa. Sửa luật thì tăng `rev`.
4. **Thêm vào file luật vòng 2** `otsa-ot-round2.rules`. Thay biến IP:
   ```
   sed -e 's/\$HMI_HOST/<IP HMI>/g' -e 's/\$PLC_HOST/<IP PLC>/g' -e 's/\$ATTACKER_HOST/<IP attacker>/g' -e 's/\$CALDERA_SERVER/<IP laptop>/g' otsa-ot-round2.rules > otsa-ot-round2.local.rules
   ```
5. **Nạp lên OPNsense:** chép file vào thư mục luật của Suricata (script `install_on_opnsense.sh` trong cùng thư mục là mẫu), **kiểm cú pháp** bằng `suricata -T -c /usr/local/etc/suricata/suricata.yaml`, rồi khởi động lại Suricata.
6. **Thử:** từ HMI gửi một lệnh FC8. Kiểm tra lần lượt:
   - `eve.json` trên OPNsense có dòng `signature_id: 9100013` và có `metadata`;
   - Wazuh có alert rule 86601;
   - otsd-graph, tab Raw logs, cột MITRE hiện `T0814`.
7. **Không cần sửa code hay `stage_map.json`.** Backend tự đọc metadata. Chỉ khi muốn ép stage khác với tactic thì mới thêm SID vào `stage_map.json`, mục `suricataSids`.

> Luật SID 9100009–9100012 dùng `detection_filter` / `threshold` để không báo động tràn lan. Ví dụ 9100009 chỉ báo khi một máy mở ≥5 phiên SSH trong 60 giây.

---

## 8. Bản đồ file: backend

Gốc plugin: `/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph/` (trong WSL Ubuntu-24.04). Backend chạy **trong server OSD** (Node.js): nó nhận yêu cầu từ trình duyệt, truy vấn Wazuh Indexer, xử lý rồi trả JSON.

### 8.1 Dùng chung giữa backend và frontend (`common/`)

| File | Tác dụng |
|---|---|
| `common/types.ts` | "Hợp đồng dữ liệu": định nghĩa hình dạng mọi đối tượng trao đổi giữa server và trình duyệt, như `AttackChainEvent` (một sự kiện), `AttackChainDetail` (một chuỗi), `KillChainResponse` (sơ đồ trạng thái), `ChainRawLogsResponse` (log thô)… |
| `common/constants.ts` | Hằng số: đường dẫn API (`/api/otsd_graph/...`), nhãn stage S1–S6 (tiếng Việt và tiếng Anh). |

### 8.2 Khởi động và đăng ký

| File | Tác dụng |
|---|---|
| `server/index.ts`, `server/plugin.ts`, `server/types.ts` | Điểm vào của plugin phía server; đăng ký các route khi OSD khởi động. |
| `server/routes/index.ts` | Gọi lần lượt các hàm `define…Route` để đăng ký mọi API. |

### 8.3 Cấu hình (`server/config/`)

| File | Tác dụng |
|---|---|
| `config.json` (+ `config.schema.json`) | Cấu hình chính: tên index Wazuh, danh sách tài sản (IP → tên máy, bậc Purdue), các vùng mạng, conduit được phép, NAT, cửa sổ ghép chuỗi (`gapWindowMin`)… `config.schema.json` kiểm tra file viết đúng khuôn. |
| `config.lab.json` | Cấu hình riêng cho lab (IP lab). |
| `loader.ts` | Đọc và kiểm tra `config.json`. |
| **`stage_map.json`** (+ schema, `stage_map_loader.ts`) | **Bảng tra "log nào thuộc giai đoạn nào"**: `rules` (23 rule ID Wazuh), `suricataSids` (SID → stage + kỹ thuật), `tacticToStage` (tactic → stage), bộ lọc nhiễu. |
| **`kcsm_map.json`** (+ schema, `kcsm_map_loader.ts`) | **Định nghĩa máy trạng thái KCSM**: danh sách trạng thái (TS, AV, … GO), bước chuyển (1.1 … 4.4) kèm tên Việt/Anh, các bảng `preFoothold` và `postFoothold` (tactic → bước chuyển), bản rút gọn NKCSM 6 trạng thái. |
| `mitre/attack_catalog.json`, `mitre/attack_ics_bundle.json` | Catalog MITRE chạy offline: tên và tactic của từng kỹ thuật. |

### 8.4 Các route (API) (`server/routes/`)

| File | API | Tác dụng |
|---|---|---|
| `chains.ts` | `GET /chains`, `GET /chains/{id}`, **`GET /chains/{id}/raw`** | Danh sách chuỗi tấn công, chi tiết một chuỗi, **log thô của chuỗi** (mới). |
| `mitre.ts` | `GET /chains/{id}/killchain`, `GET /mitre/graph`, `GET /mitre/catalog` | Sơ đồ trạng thái KCSM/NKCSM, đồ thị hai phía thực thể ↔ kỹ thuật, catalog MITRE. *(Route `caldera/evaluate` đã xoá.)* |
| `graph.ts` | `POST /query` | Dựng Connection Graph: ai kết nối với ai. |
| `expand.ts` | `POST /expand` | Mở rộng thêm một nút trên Connection Graph. |
| `node_detail.ts` | `GET /nodes/{id}` | Chi tiết một máy: cảnh báo, package, lỗ hổng, card mạng. |
| `targets.ts` | `GET /targets` | Danh sách máy/IP để chọn trong ô tìm kiếm. |
| `meta.ts` | `GET /meta` | Cấu hình cho giao diện (vùng mạng, mặc định…). |
| `inventory.ts` | `GET /inventory/inferred` | Kết quả tự suy luận tài sản. |
| `alerts.ts` | `/alerts/webhook`, `/alerts/stream`, `/alerts/recent`… | Cảnh báo thời gian thực: Wazuh đẩy vào qua webhook, trình duyệt nhận qua stream. |
| `ping.ts` | `GET /ping` | Kiểm tra plugin còn sống. |

### 8.5 Các service: phần "bộ não" (`server/services/`)

**Nhóm Chuỗi tấn công và sơ đồ trạng thái, liên quan trực tiếp tới đề tài:**

| File | Tác dụng |
|---|---|
| `attack_chain_service.ts` | **Nhạc trưởng**: lấy alert + archive từ Indexer theo khoảng thời gian, rồi gọi lần lượt normalizer → detectors → correlator → scorer, sau đó cache kết quả. Hàm chính: `queryAttackChains`, `getAttackChainById`, `buildChainsFromDocs`. |
| **`attack_chain_normalizer.ts`** | Biến log thô của Wazuh thành **sự kiện chuẩn**: xác định nguồn/đích, stage, kỹ thuật MITRE, chi tiết Modbus, lọc nhiễu. **Đọc MITRE từ metadata Suricata** (`suricataMitreMetadata`). |
| `attack_chain_detectors.ts` | 6 bộ phát hiện tự viết **D1–D6** (xem mục 4, bước 5), dựa trên log tường lửa `pf` và baseline 14 ngày. |
| `attack_chain_correlator.ts` | Ghép sự kiện thành chuỗi theo máy và thời gian. |
| `attack_chain_scorer.ts` | Chấm điểm rủi ro chuỗi (low/medium/high/critical). |
| **`kill_chain_state_machine.ts`** | Chạy máy trạng thái KCSM: technique → tactic → bước chuyển → trạng thái; chèn bước Pivot 3.1 khi đổi vùng; rút gọn sang NKCSM. Hàm chính `buildKillChain`. |
| `chain_raw_logs.ts` *(mới)* | Lấy lại **log gốc** của từng sự kiện trong chuỗi (theo `rawDocId`) cho tab Raw logs. |
| `mitre_catalog.ts` | Đọc catalog MITRE offline, tra tên và tactic của kỹ thuật. |
| `mitre_bipartite.ts` | Dựng đồ thị hai phía "chuỗi/máy ↔ kỹ thuật" cho tab MITRE. |
| `asset_inference.ts` | Tự suy luận tài sản, bậc Purdue, vùng, NAT từ dữ liệu Wazuh, rồi trộn với `config.json`. |

**Nhóm Connection Graph và chi tiết máy (phần khác của plugin):**

| File | Tác dụng |
|---|---|
| `query_builder.ts` | Tạo câu truy vấn OpenSearch (gom nhóm theo cặp IP, ưu tiên cạnh nghiêm trọng). |
| `transform.ts` | Biến kết quả truy vấn thành danh sách nút và cạnh. |
| `tier_plan.ts`, `tier_merge.ts` | Truy vấn nhiều tầng (LAN sau OPNsense, WAN) rồi ghép lại thành một đồ thị. |
| `graph_depth.ts` | Mở rộng đồ thị nhiều bước (độ sâu 2, 3…). |
| `nat_resolver.ts` | Giải NAT: IP ngoài ↔ IP trong. |
| `cidr_filter.ts`, `ip_utils.ts` | Hàm xử lý IP/CIDR. |
| `node_detail.ts` | Lấy chi tiết một máy (cảnh báo, package, lỗ hổng…). |
| `wazuh_client.ts` | Gọi API Wazuh lấy danh sách agent (có cache). |
| `targets.ts` | Danh sách máy cho ô tìm kiếm. |
| `config_drift.ts` | So cấu hình khai báo với mạng quan sát thực tế (phát hiện lệch cấu hình). |
| `alert_bus.ts`, `alert_normalizer.ts` | Kênh cảnh báo thời gian thực và chuẩn hoá cảnh báo đẩy vào. |
| `severity.ts` | Quy đổi mức nghiêm trọng (level Wazuh, severity Suricata) dùng chung. |
| `request_scope.ts` | Tách cache theo người dùng. |

**Test:** mỗi file `*.test.ts` bên cạnh là kiểm thử tự động. Test của phần mới là `round2_mitre_raw_logs.test.ts`. Dữ liệu mẫu nằm trong `server/__fixtures__/`.

---

## 9. Bản đồ file: frontend

Frontend chạy **trong trình duyệt** (React + thư viện giao diện EUI). Nó gọi API ở mục 8 rồi vẽ.

### 9.1 Khung ứng dụng

| File | Tác dụng |
|---|---|
| `public/index.ts`, `public/plugin.ts`, `public/application.tsx`, `public/types.ts` | Điểm vào; đăng ký app "otsd-graph" vào menu OSD. |
| `public/components/graph-app.tsx` | Màn hình chính: chứa các phần lớn (Connection Graph, Chuỗi tấn công…) và chuyển giữa chúng. |

### 9.2 Màn hình Chuỗi tấn công (phần của đề tài)

| File | Tác dụng |
|---|---|
| **`components/attack-chain-debrief.tsx`** | Màn hình Chuỗi tấn công. **Cột trái** là danh sách chuỗi (lọc theo thời gian, số stage, mức rủi ro). **Cột phải** là chi tiết chuỗi: tiêu đề, nút "Xuất báo cáo", **3 tab** và dải số liệu dưới cùng. Tab **State diagram** gồm sơ đồ và bảng **Timeline** ngay dưới (có nút phát lại từng bước, bấm dòng để tô sáng trên sơ đồ, nút 📄 để mở log thô). |
| **`components/kill-chain-state-graph.tsx`** | Vẽ **sơ đồ trạng thái** KCSM/NKCSM bằng SVG: các thẻ trạng thái kéo thả được, mũi tên bước chuyển, khung chi tiết khi bấm vào trạng thái hoặc mũi tên. Toàn bộ chữ tiếng Anh. |
| **`components/chain-raw-logs-panel.tsx`** *(mới)* | Tab **Raw logs**: bảng log gốc, ô lọc, lọc Alerts/Archives; bấm dòng để mở `full_log` và JSON gốc (có nút copy); nút "Show on state diagram". |
| `components/mitre-bipartite-graph.tsx` | Tab **MITRE ATT&CK**: đồ thị chuỗi/máy ↔ kỹ thuật, kèm mã độc liên quan. |
| `services/attack-chain-ui-helpers.ts` | Hàm phụ trợ: dựng các dòng Timeline (`buildTimelineGroups`), tên bước chuyển Việt/Anh (`TRANSITION_VI`, `TRANSITION_EN`), định dạng thời gian, xuất báo cáo HTML. |
| `services/mitre-graph-helpers.ts` | Hàm phụ trợ cho sơ đồ và đồ thị MITRE: màu theo pha, toạ độ trạng thái, lọc đồ thị. |
| `services/attack-stage-palette.ts` | Màu và nhãn cho stage S1–S6 và nguồn log. |
| `services/graph-api.ts` | **Mọi lời gọi API** từ trình duyệt: `fetchAttackChains`, `fetchKillChain`, `fetchChainRawLogs`, `fetchMitreGraph`… |

### 9.3 Connection Graph và các phần khác

| File | Tác dụng |
|---|---|
| `components/graph-canvas.tsx` | Vẽ Connection Graph bằng Cytoscape. |
| `components/filter-bar.tsx` | Thanh lọc phía trên (IP, thời gian, độ sâu…). |
| `components/bottom-tabs.tsx` | Các tab chi tiết máy phía dưới (Cảnh báo, Package, Lỗ hổng…). |
| `components/selection-info.tsx` | Khung thông tin nút/cạnh đang chọn. |
| `components/live-alert-bar.tsx` | Thanh cảnh báo thời gian thực. |
| `components/config-governance-flyout.tsx` | Bảng quản trị cấu hình (lệch cấu hình, tài sản suy luận). |
| `services/inventory-inference-helpers.ts` | Hàm phụ cho phần tài sản suy luận. |

---

## 10. Các API chính của Chuỗi tấn công

Mọi API bắt đầu bằng `https://localhost:5601/<base>/api/otsd_graph`. `<base>` là đoạn ngẫu nhiên mà OSD dev đổi mỗi lần khởi động lại, ví dụ `/cxu`.

| API | Trả về |
|---|---|
| `GET /chains?from=now-7d&to=now&minStages=2` | Danh sách chuỗi. |
| `GET /chains/{id}` | Chi tiết chuỗi: sự kiện, máy, điểm rủi ro. |
| `GET /chains/{id}/killchain?model=nkcsm` | Sơ đồ trạng thái: trạng thái, bước chuyển, đường đi. |
| `GET /chains/{id}/raw` | Log gốc của từng sự kiện (`full_log`, `_source`, mã MITRE). |
| `GET /mitre/graph?chainId=...` | Đồ thị thực thể ↔ kỹ thuật. |

---

## 11. Lệnh chạy và kiểm tra hay dùng

Chạy trong WSL (Ubuntu):

```bash
# Chạy toàn bộ test của plugin
docker exec os-dev-2196-osd-1 bash -lc 'cd /home/node/kbn/plugins/otsd-graph && yarn test:jest --ci'

# Kiểm tra lỗi code (lint) một file
docker exec os-dev-2196-osd-1 bash -lc 'cd /home/node/kbn/plugins/otsd-graph && node_modules/.bin/eslint server/services/attack_chain_normalizer.ts'

# Xem base path hiện tại của OSD (dòng Location: /xxx)
curl -skI https://localhost:5601/ | grep -i location

# Gọi thử API log thô (thay /cxu bằng base path hiện tại; admin:admin là tài khoản dev)
curl -sk -u admin:admin "https://localhost:5601/cxu/api/otsd_graph/chains/<id>/raw?from=now-7d&to=now&minStages=1"

# Đếm alert Suricata có mã MITRE trong metadata (vòng 2)
docker exec os-dev-2196-os1-1 curl -sk -u admin:admin "https://localhost:9200/wazuh-alerts-4.x-*/_count?q=_exists_:data.alert.metadata.mitre_technique_id"
```

---

## 12. Câu hỏi thầy có thể hỏi và cách trả lời

**"Lấy cái gì, từ đâu để vẽ ra sơ đồ trạng thái?"**
Từ log trong Wazuh Indexer. Có 2 nguồn:
1. Alert Suricata (rule 86601), do luật tự viết bắt traffic qua OPNsense; cộng với alert Wazuh có sẵn (SSH, PAM, syscheck).
2. Log tường lửa `pf` trong archives, để 6 bộ phát hiện D1–D6 suy ra thêm.

Mỗi sự kiện mang mã kỹ thuật MITRE. Kỹ thuật được tra ra tactic, tactic được tra ra bước chuyển KCSM qua `kcsm_map.json`, và các bước chuyển nối lại thành sơ đồ.

**"HMI không có log thì sao?"**
Đúng là HMI không có agent. Nhưng mọi lệnh HMI gửi tới PLC, và mọi kết nối vào HMI, đều đi qua OPNsense. Suricata ở đó thấy hết, nên log của HMI chính là **log mạng** do Suricata ghi.

**"Mã MITRE ở đâu ra?"**
- Vòng 1: do dashboard tự tra (`stage_map.json`) và do luật Wazuh có sẵn.
- Vòng 2: **ghi ngay trong luật Suricata** (`metadata: mitre_technique_id`). Suricata đưa vào log, plugin đọc từ log.

**"So sánh như thế nào?"**
Lấy danh sách ability Caldera đã chạy, mỗi ability có mã kỹ thuật. So với những kỹ thuật thấy được trong log ở vòng 1 và vòng 2 (bảng ở mục 6.3). Tính tỉ lệ ability bắt được và tỉ lệ khớp kỹ thuật.

**"Cái L4 → PLC Modbus trên sơ đồ là thật hay minh hoạ?"**
- Lab Docker cũ: Suricata không nằm giữa đường đi nên phần đó chủ yếu để minh hoạ.
- Lab Raspberry Pi mới: OPNsense nằm giữa thật, nên các bước Modbus sẽ đến từ log thật.
- Tab **Raw logs** dùng để chứng minh: mỗi bước trên sơ đồ đều có log gốc đi kèm. Riêng các bước "inferred" (suy ra) và "Pivot" là do thuật toán thêm vào, không có log riêng.

**"D1–D6 và 7 luật là của ai?"**
Đều là **tự viết** trong dự án. 7 luật Modbus (nay thêm 5 luật vòng 2) nằm trong `caldera-ot-spike/step3a-otsa-kit/opnsense/`. D1–D6 nằm trong `server/services/attack_chain_detectors.ts`. Bộ luật chuẩn của OISF Suricata (`modbus-events.rules`) chỉ bắt **lỗi giao thức**, không bắt từng mã chức năng, nên phải tự viết.
