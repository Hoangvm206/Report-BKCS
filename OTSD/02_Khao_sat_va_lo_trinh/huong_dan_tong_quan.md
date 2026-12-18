# Hướng dẫn tổng quan OTSD (đọc từ con số 0)

Cập nhật ngày 17/12/2026. Tài liệu này viết cho người chưa biết gì về dự án. Đọc theo thứ tự từ trên xuống:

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
13. KCSM/NKCSM so với bài báo, S1–S6 và D1–D6: đánh giá và cải tiến
14. Ngưỡng D1–D3: hiểu và hiệu chỉnh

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

Nếu Suricata **đã báo** cùng một đợt quét (luật có kỹ thuật quét như T0846, ví dụ luật 9100008), D1/D2/D4 không sinh thêm sự kiện trùng. Thay vào đó, alert của Suricata được đánh dấu "đã xác nhận chéo" (`corroboratedBy`). Chi tiết và các cải tiến khác ở mục 13.3.

### Bước 5b: gán hướng mạng cho từng sự kiện
File `network_direction.ts` xét nguồn và đích của mỗi sự kiện rồi gán một trong các **hướng**:

| Hướng | Nghĩa | Ví dụ |
|---|---|---|
| `inbound` | từ ngoài nhà máy vào | IP Internet → HMI |
| `outbound` | từ trong nhà máy ra ngoài | HMI → máy chủ lạ trên Internet |
| `internal` | giữa hai máy cùng một vùng | HMI → HMI khác cùng vùng |
| `cross-zone` | giữa hai vùng nội bộ khác nhau | vùng HMI → vùng PLC |
| `external` | cả hai máy đều ở ngoài | ít gặp |
| `local` | trên một máy (log của chính máy đó) | log SSH, syscheck của Wazuh |
| `unknown` | thiếu IP | |

"Trong nhà máy" gồm các vùng khai trong `config.json` cộng các dải IP riêng (10.x, 172.16–31.x, 192.168.x…). Có thể chỉnh bằng `internalCidrs` / `externalCidrs`. Bước 7 dùng hướng này để kiểm tra bước chuyển.

### Bước 6: ghép thành chuỗi (correlate)
File `attack_chain_correlator.ts` gom các sự kiện thành **chuỗi**. Hai sự kiện vào cùng chuỗi nếu chúng dính nhau về máy (đích của bước trước là nguồn của bước sau, ví dụ máy bị chiếm thành bàn đạp) và cách nhau không quá `gapWindowMin = 30` phút (cấu hình trong `config.json`).

Khi ghép, correlator còn **chỉnh giai đoạn S theo ngữ cảnh**: một sự kiện trinh sát/khám phá (S1) mà xuất phát **từ máy chuỗi đã chiếm** (máy bàn đạp) thì đó là khám phá nội bộ, nên được đổi thành **S4** (đánh dấu `stageSource: context`, vẫn giữ `originalStage: S1`). Giai đoạn đã ghim tay trong `stage_map.json` thì không bị đổi.

File `attack_chain_scorer.ts` chấm **điểm rủi ro** cho chuỗi. Có thêm điểm thưởng nhỏ `multi_sensor` (+1) khi một hoạt động được cả Suricata/Wazuh lẫn D1–D6 cùng thấy.

### Bước 7: chạy máy trạng thái KCSM
File `kill_chain_state_machine.ts` đi qua từng sự kiện của chuỗi theo thời gian:
1. Lấy **technique**, tra catalog MITRE để ra **tactic**. Ví dụ T0836 → `impair-process-control`.
2. Tra bảng trong `kcsm_map.json` để ra **bước chuyển**. Có 2 bảng: `preFoothold` (trước khi chiếm được máy nào) và `postFoothold` (sau khi đã chiếm). Ví dụ `impair-process-control` → bước **4.3 "Target Manipulation"**.
3. Bước chuyển đó đưa kẻ tấn công sang trạng thái mới, ví dụ **GO (Goal)**.
4. Nếu đích nằm ở **vùng mạng khác** với bước trước thì chèn thêm bước **3.1 Pivot** (nhảy vùng). Đích ở **ngoài nhà máy** (gửi dữ liệu hay C&C ra Internet) thì **không** tính là pivot, vì Internet không phải một vùng của nhà máy bị chiếm.
5. **Kiểm tra hướng mạng** (mới, theo Bảng 1 của bài báo). Bảng `directionRules` trong `kcsm_map.json` quy định mỗi bước chuyển chỉ hợp lệ với một số hướng. Ví dụ 4.4 Exfiltration phải là `outbound`. Nếu tactic gợi ý một bước chuyển sai hướng:
   - nếu sự kiện còn tactic khác khớp hướng thì dùng tactic đó;
   - nếu không thì đổi sang bước chuyển **dự phòng** (ví dụ 4.4 chỉ đi trong nội bộ → 4.1 Collection), đánh dấu `adjusted`;
   - nếu không có dự phòng thì giữ nguyên và đánh dấu `mismatch` để người phân tích xem lại luật.

   Trên Timeline, bước bị đổi có huy hiệu xanh "Direction: 4.4 → 4.1", bước cần xem lại có huy hiệu đỏ "Check direction". Rê chuột vào để xem giải thích.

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
2. Khai IP trong `ot-assets.env`, chạy `./render_rules.sh round2`, rồi nạp lên OPNsense bằng `install_on_opnsense.sh` (xem mục 7).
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
| 9100010 *(mới)* | Có phiên SSH vào HMI từ máy **không phải** trạm kỹ thuật | T0886 Remote Services | Lateral Movement |
| 9100011 *(mới)* | HMI gọi HTTP tới máy **ngoài danh sách được phép** (dấu hiệu C2; agent Caldera gọi về laptop sẽ dính luật này) | T0869 Standard Application Layer Protocol | Command and Control |
| 9100012 *(mới)* | Lệnh ghi Modbus tới PLC từ máy **không phải HMI/trạm kỹ thuật** (vi phạm conduit, mức cao) | T0836 | Impair Process Control |

Ngoài ra, ở bản vòng 2:
- Lệnh ghi 9100002/4/6/7 chỉ áp dụng cho nguồn **được phép** (HMI, trạm kỹ thuật). Nguồn lạ thì rơi vào 9100012, nên một lệnh không bị báo hai lần.
- Mọi luật Modbus có `threshold` (tối đa 1 cảnh báo cho mỗi cặp máy trong 1–5 phút). Lý do: HMI đọc/ghi PLC liên tục khi vận hành bình thường, không giới hạn thì Wazuh bị ngập.
- Luật không chứa IP hay tên Caldera nên dùng được cho nhà máy thật.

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

Backend tách bạch **hai câu hỏi**: kỹ thuật MITRE lấy từ đâu, và stage lấy từ đâu.

**a) Kỹ thuật MITRE** (hàm `resolveMitre`). Thứ tự ưu tiên:
1. `stage_map.json` có ghi `"overrideMitre": true` cho SID/rule đó: nhà máy **chủ động ghi đè**, nên chỉ dùng kỹ thuật trong `stage_map.json`.
2. Luật Suricata có `metadata: mitre_technique_id …`: dùng **mã trong luật**. Kỹ thuật khai báo trong `stage_map.json` bị **bỏ qua** để không trộn hai nguồn. Đây là trường hợp của **vòng 2**.
3. Luật không có metadata: dùng kỹ thuật trong `stage_map.json`. Đây là trường hợp của **vòng 1** và của các bộ luật cũ.

Trong trường hợp 2 và 3 còn gộp thêm `rule.mitre.id` của luật Wazuh, như SSH, PAM, syscheck.

Mỗi sự kiện mang trường **`mitreSource`** cho biết mã MITRE đến từ đâu: `rule-metadata`, `stage-map`, `wazuh-rule` hay `none`. Trên bảng Timeline, rê chuột vào cột Technique sẽ thấy nguồn. Kỹ thuật lấy từ luật Suricata có thêm dấu **●**. Nhờ vậy khi trình bày vòng 2 có thể chỉ ra ngay: "mã này đến từ chính luật".

**b) Stage S1–S6.** Stage là khái niệm riêng của OTSD, dùng để chấm điểm và ghép chuỗi, không phải của MITRE. Thứ tự lấy:
1. Nếu SID/rule có trong `stage_map.json` thì lấy stage ở đó (đã tinh chỉnh theo nhà máy).
2. Nếu không, suy từ tactic: tactic ghi trong luật (`mitre_tactic_name` hoặc `mitre_tactic_id` như TA0106), không có thì tra catalog MITRE theo mã kỹ thuật.

Tên tactic viết kiểu nào cũng được nhận: `Impair_Process_Control`, `impair-process-control`, `impact-ics`…

**Vì sao KHÔNG xoá `stage_map.json`:**
- File này còn chứa 23 luật Wazuh, bảng đổi tactic ra stage, và bộ lọc nhiễu.
- Nếu chỉ xoá 7 SID Modbus thì luật vòng 1 (không có metadata) sẽ mất hết, không còn gì để so sánh.
- Với thứ tự ưu tiên ở trên, giữ nguyên 7 SID cũng không làm "bẩn" vòng 2, vì kỹ thuật vòng 2 lấy từ luật.

**Luật bị bỏ qua không còn im lặng.** Alert Suricata có SID không nằm trong `stage_map.json` và luật không gắn MITRE thì vẫn bị bỏ (không biết thuộc giai đoạn nào). Nhưng màn hình Chuỗi tấn công sẽ hiện **cảnh báo vàng** liệt kê các SID đó để người vận hành bổ sung (API trả trong `meta.unmappedSuricata`). Chạy thử trên dữ liệu thật, cảnh báo này đã phát hiện SID 9900001 "OTSD demo - Modbus" (9 alert) đang bị bỏ.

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
   alert modbus any any -> $OT_PLC 502 (msg:"OTSD-OT Modbus Diagnostics (FC 8)"; flow:to_server,established; modbus: function 8; threshold: type limit, track by_both, count 1, seconds 60; classtype:attempted-dos; metadata: mitre_technique_id T0814, mitre_tactic_id TA0107, mitre_tactic_name Inhibit_Response_Function; sid:9100013; rev:1;)
   ```
   Giải thích từng phần:
   - `alert modbus`: báo động, dùng bộ giải mã Modbus của Suricata.
   - `any any -> $OT_PLC 502`: từ bất kỳ IP/cổng nào tới PLC cổng 502.
   - `threshold: type limit, track by_both, count 1, seconds 60`: mỗi cặp nguồn–đích báo tối đa 1 lần/phút.
   - `msg`: dòng chữ hiện trong log. Nên bắt đầu bằng `OTSD-OT` cho dễ lọc.
   - `flow:to_server,established`: chỉ xét chiều đi tới PLC, trong kết nối đã mở.
   - `modbus: function 8`: điều kiện chính.
   - `classtype`: loại cảnh báo, quyết định mức nghiêm trọng.
   - `metadata: mitre_technique_id …, mitre_tactic_name …`: **chỗ gắn MITRE**. Tên tactic viết bằng tiếng Anh, thay dấu cách bằng `_`.
   - `sid`, `rev`: mã luật và số lần sửa. Sửa luật thì tăng `rev`.
4. **Thêm vào file khuôn** `otsa-ot-round2.rules`. Trong file khuôn **không ghi IP**, chỉ dùng các nhóm địa chỉ:
   - `$OT_HMI`: máy HMI;
   - `$OT_PLC`: PLC và thiết bị trường;
   - `$OT_ENG`: trạm kỹ thuật/quản trị;
   - `$OT_ALLOWED_SERVERS`: các máy chủ HMI được phép gọi tới.
5. **Khai IP của nhà máy/lab** một lần: chép `ot-assets.env.example` thành `ot-assets.env` rồi sửa IP.
6. **Dựng luật cho vòng cần chạy:**
   ```
   ./render_rules.sh round2     # vòng 2: thay IP, kiểm không còn biến sót, ghi vào otsa-modbus.rules
   ./render_rules.sh round1     # quay lại vòng 1 (7 luật cũ, bản lưu ở otsa-modbus.round1.rules)
   ```
   Cả hai lệnh đều ghi vào cùng tên file `otsa-modbus.rules`. Nhờ vậy `install_on_opnsense.sh` nạp được như cũ và hai vòng không bao giờ chạy lẫn nhau: hai bộ trùng SID nên không được nạp cùng lúc.
7. **Nạp lên OPNsense:** chép thư mục `opnsense/` lên máy OPNsense rồi chạy `sh install_on_opnsense.sh`. Script tự chạy `suricata -T` để **kiểm cú pháp** rồi khởi động lại Suricata.
8. **Thử:** từ HMI gửi một lệnh FC8. Kiểm tra lần lượt:
   - `eve.json` trên OPNsense có dòng `signature_id: 9100013` và có `metadata`;
   - Wazuh có alert rule 86601;
   - otsd-graph, tab Raw logs, cột MITRE hiện `T0814`.
9. **Không cần sửa code hay `stage_map.json`.** Backend tự đọc metadata. Chỉ khi muốn ép stage khác với tactic thì mới thêm SID vào `stage_map.json`, mục `suricataSids`.

> Các luật dùng `detection_filter` / `threshold` để không báo động tràn lan. Ví dụ 9100009 chỉ báo khi một máy mở ≥5 phiên SSH trong 60 giây.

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
| `config.json` (+ `config.schema.json`) | Cấu hình chính: tên index Wazuh, danh sách tài sản (IP → tên máy, bậc Purdue), các vùng mạng, conduit được phép, NAT, cửa sổ ghép chuỗi (`gapWindowMin`)… `config.schema.json` kiểm tra file viết đúng khuôn. Khoá mới trong `attackChain`: `internalCidrs`, `externalCidrs` (hướng mạng), `baselineFixedWindow` (khoá baseline đã duyệt), `detectors.scannerAllowCidrs` (máy quét hợp lệ). Xem mục 13. |
| `config.lab.json` | Cấu hình riêng cho lab (IP lab). |
| `loader.ts` | Đọc và kiểm tra `config.json`. |
| **`stage_map.json`** (+ schema, `stage_map_loader.ts`) | **Bảng tra "log nào thuộc giai đoạn nào"**: `rules` (23 rule ID Wazuh), `suricataSids` (SID → stage + kỹ thuật), `tacticToStage` (tactic → stage), bộ lọc nhiễu. |
| **`kcsm_map.json`** (+ schema, `kcsm_map_loader.ts`) | **Định nghĩa máy trạng thái KCSM**: danh sách trạng thái (TS, AV, … GO), bước chuyển (1.1 … 4.4) kèm tên Việt/Anh, các bảng `preFoothold` và `postFoothold` (tactic → bước chuyển), bản rút gọn NKCSM 6 trạng thái, và bảng `directionRules` (bước chuyển nào hợp lệ với hướng mạng nào, dự phòng khi sai hướng). |
| `site_config.ts` | Cho phép đặt `config.json`, `stage_map.json`, `kcsm_map.json` của từng nhà máy ở thư mục ngoài plugin (biến môi trường `OTSD_GRAPH_CONFIG_DIR`), để nâng cấp plugin không mất cấu hình. |
| `mitre/attack_catalog.json`, `mitre/attack_ics_bundle.json` | Catalog MITRE chạy offline: tên và tactic của từng kỹ thuật. |

### 8.4 Các route (API) (`server/routes/`)

| File | API | Tác dụng |
|---|---|---|
| `chains.ts` | `GET /chains`, `GET /chains/{id}`, **`GET /chains/{id}/raw`**, **`POST /chains/calibrate`** | Danh sách chuỗi tấn công, chi tiết một chuỗi, **log thô của chuỗi**, **hiệu chỉnh ngưỡng D1–D3** (mới, xem mục 14). |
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
| `attack_chain_service.ts` | **Nhạc trưởng**: lấy alert + archive từ Indexer theo khoảng thời gian, rồi gọi lần lượt normalizer → detectors → correlator → scorer, sau đó cache kết quả. Hàm chính: `queryAttackChains`, `getAttackChainById`, `buildChainsFromDocs`. Hai hàm `fetchAttackChainDocs` (lấy dữ liệu) và `normalizeChainDocs` (chuẩn hoá) được tách ra để công cụ hiệu chỉnh ngưỡng dùng lại đúng cách lấy dữ liệu này. |
| **`attack_chain_normalizer.ts`** | Biến log thô của Wazuh thành **sự kiện chuẩn**: xác định nguồn/đích, stage, kỹ thuật MITRE, chi tiết Modbus, lọc nhiễu. **Đọc MITRE từ metadata Suricata** (`suricataMitreMetadata`). |
| `attack_chain_detectors.ts` | 6 bộ phát hiện tự viết **D1–D6** (xem mục 4, bước 5 và mục 13.3), dựa trên log tường lửa `pf` và baseline 14 ngày. Không sinh sự kiện trùng khi Suricata đã báo. |
| `network_direction.ts` *(mới)* | Gán **hướng mạng** cho sự kiện (inbound / outbound / internal / cross-zone…) để KCSM kiểm tra bước chuyển. |
| `attack_chain_correlator.ts` | Ghép sự kiện thành chuỗi theo máy và thời gian; chỉnh S1 → S4 khi khám phá xuất phát từ máy đã bị chiếm. |
| `attack_chain_scorer.ts` | Chấm điểm rủi ro chuỗi (low/medium/high/critical). |
| **`kill_chain_state_machine.ts`** | Chạy máy trạng thái KCSM: technique → tactic → bước chuyển → trạng thái; chèn bước Pivot 3.1 khi đổi vùng; **kiểm tra hướng mạng** (`directionAllows`); rút gọn sang NKCSM. Hàm chính `buildKillChain`. |
| `threshold_calibration.ts` *(mới)* | **Hiệu chỉnh ngưỡng D1–D3**: chạy lại bộ phát hiện với nhiều mức ngưỡng, so với nhãn tấn công, tính tỉ lệ phát hiện, báo nhầm mỗi ngày, dải an toàn, mức đề xuất. Hàm chính `calibrateThresholds`. Xem mục 14. |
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

**Test:** mỗi file `*.test.ts` bên cạnh là kiểm thử tự động. Test của phần mới là `round2_mitre_raw_logs.test.ts` (vòng 2, log thô) `direction_stage_detectors.test.ts` (hướng mạng, S1–S6, D1–D6) và `threshold_calibration.test.ts` (hiệu chỉnh ngưỡng). Dữ liệu mẫu nằm trong `server/__fixtures__/`.

---

### 8.6 Bộ luật Suricata (ngoài plugin)

Thư mục `caldera-ot-spike/step3a-otsa-kit/opnsense/`:

| File | Tác dụng |
|---|---|
| `otsa-modbus.rules` | File **đang được nạp** lên OPNsense; do `render_rules.sh` ghi ra. |
| `otsa-modbus.round1.rules` | Bản lưu bộ luật vòng 1 (7 luật Modbus, chưa gắn MITRE). |
| `otsa-ot-round2.rules` | **Khuôn** bộ luật vòng 2 (12 luật, gắn MITRE, dùng biến `$OT_*`). |
| `ot-assets.env.example` | Mẫu khai IP: HMI, PLC, trạm kỹ thuật, máy chủ được phép. Chép thành `ot-assets.env`. |
| `render_rules.sh` | `round1` / `round2`: dựng luật, thay IP, kiểm không còn biến sót. |
| `install_on_opnsense.sh` | Chạy trên OPNsense: chép luật, kiểm cú pháp (`suricata -T`), khởi động lại Suricata, kiểm agent Wazuh. |
| `otsa-ot.yaml` | Tinh chỉnh Suricata (stream, bộ nhớ) cho traffic OT. |

### 8.7 Script chạy ngoài plugin (`scripts/`)

| File | Tác dụng |
|---|---|
| `calibrate-thresholds.js` *(mới)* | Chạy trên laptop bằng Node.js. Gọi `POST /chains/calibrate`, ghi kết quả ra `calibration.md`, `calibration.csv`, `calibration.json`. Tài khoản lấy từ biến môi trường `OSD_USER`, `OSD_PASS`, không ghi trong file. |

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
| `POST /chains/calibrate` (thân: `from`, `to`, `labels`, `targetFalsePositivesPerDay`…) | Bảng hiệu chỉnh ngưỡng D1–D3. Chỉ đọc dữ liệu, không sửa cấu hình. Cần header `osd-xsrf: true`. |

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

# Hiệu chỉnh ngưỡng trên OSD dev (labels.json có thể là [] nếu chỉ đo báo nhầm)
OSD_USER=admin OSD_PASS=admin node scripts/calibrate-thresholds.js --osd https://localhost:5601/cxu --from now-7d --labels labels.json --out calib-out --insecure

# Đếm alert Suricata có mã MITRE trong metadata (vòng 2)
docker exec os-dev-2196-os1-1 curl -sk -u admin:admin "https://localhost:9200/wazuh-alerts-4.x-*/_count?q=_exists_:data.alert.metadata.mitre_technique_id"
```

**Khi container `os-dev-2196-osd-1` không chạy được.** Sau khi tắt rồi mở lại Docker Desktop, container OSD dev có thể báo lỗi `failed to mount local volume … no such file or directory`. Lý do: Docker Desktop đổi đường dẫn bind mount sang WSL, nhưng container cũ vẫn giữ đường dẫn cũ. Cách xử lý:
- Muốn chạy lại OSD: dựng lại stack bằng `dev.sh` trong `OTSD-Dashboard-Plugins/docker/osd-dev` (không sửa tay `dev.override.generated.yml`).
- Chỉ cần test/lint: chạy trong một container tạm, không cần OSD đang chạy:
```bash
P=/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph
docker run --rm -v $P:/home/node/kbn/plugins/otsd-graph -w /home/node/kbn/plugins/otsd-graph \
  --entrypoint bash quay.io/wazuh/osd-dev:2.19.6 -c 'yarn -s test:jest --ci'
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

**"KCSM 13 / NKCSM 6 có đúng bài báo không?"**
Số trạng thái và 4 pha đúng theo Wilkens et al. 2021 (bài báo nói rõ NKCSM rút từ 13 xuống 6 trạng thái). Khác bài báo ở cách gán alert vào bước chuyển: bài báo dùng hướng mạng, OTSD dùng tactic MITRE rồi **kiểm tra lại bằng hướng mạng** như bài báo. Chi tiết ở mục 13.1.

**"Sao cần cả S1–S6 lẫn KCSM?"**
S1–S6 là thang thô để **lọc và chấm điểm** danh sách chuỗi (nhanh, chạy cho mọi chuỗi). KCSM là mô hình hành vi chi tiết, chỉ dựng khi mở một chuỗi. Mỗi S tương ứng một pha KCSM (bảng ở mục 13.2).

**"Ngưỡng 20 cổng, 10 máy, 3 lần sai lấy ở đâu ra? Sao biết là đúng?"**
Giá trị mặc định là giá trị kinh nghiệm, chưa phải con số đã đo. Plugin có công cụ hiệu chỉnh (mục 14): chạy lại đúng mã D1–D3 với nhiều mức ngưỡng trên dữ liệu thật có ghi nhãn tấn công, đo tỉ lệ phát hiện và số báo nhầm mỗi ngày ở từng mức, rồi chọn mức giữa dải an toàn. Không có "ngưỡng chuẩn" chung cho mọi nhà máy; mỗi mạng phải đo trên dữ liệu của nó.

**"D1–D6 và 7 luật là của ai?"**
Đều là **tự viết** trong dự án. 7 luật Modbus (nay thêm 5 luật vòng 2) nằm trong `caldera-ot-spike/step3a-otsa-kit/opnsense/`. D1–D6 nằm trong `server/services/attack_chain_detectors.ts`. Bộ luật chuẩn của OISF Suricata (`modbus-events.rules`) chỉ bắt **lỗi giao thức**, không bắt từng mã chức năng, nên phải tự viết.

---

## 13. KCSM/NKCSM so với bài báo, S1–S6 và D1–D6: đánh giá và cải tiến (16/12/2026)

### 13.1 KCSM 13 trạng thái và NKCSM 6 trạng thái có đúng bài báo không?

Bài báo gốc: Wilkens, Ortmann, Haas, Vallentin, Fischer, *"Multi-Stage Attack Detection via Kill Chain State Machines"*, CYSARM@CCS 2021 ([arXiv 2103.14628](https://arxiv.org/abs/2103.14628)).

**Đúng theo bài báo:**
- KCSM đầy đủ có **13 trạng thái**. NKCSM là bản rút gọn của chính bài báo, chỉ giữ các bước thấy được từ mạng, **từ 13 xuống 6 trạng thái**.
- **4 pha**: Outside of target organization, General target infection, New network zone breaching, Campaign goals.
- **Cách đánh số bước chuyển**: 1.1 Reconnaissance, 2.3 Exploitation, 2.4 Lateral Movement, 3.1 Pivot, 3.2 Discovery, 4.1 Collect, 4.3 Manipulate, 4.4 Exfiltration…, và mũi tên quay ngược Goal → Infected.
- KCSM bắt nguồn từ Unified Kill Chain (Pols 2017).

**Cần tự đối chiếu:** tên đầy đủ của 13 trạng thái nằm trong Hình 2 của bài báo. Hãy mở Hình 2(a), 2(b) so với `kcsm_map.json` trước khi bảo vệ.

**OTSD khác bài báo ở đâu (phải nói rõ là mở rộng của mình):**

| | Bài báo | OTSD |
|---|---|---|
| Gán alert vào bước chuyển | Theo **hướng mạng** giữa các vùng (Bảng 1: vào → trinh sát/delivery; ra → delivery lần 2, C&C, exfiltration; nội bộ → lateral…) | Theo **tactic MITRE** (`preFoothold`/`postFoothold`), rồi **kiểm tra lại bằng hướng mạng** (`directionRules`, mới) |
| NKCSM giữ những bước nào | Bỏ các bước chỉ thấy trên máy, kể cả 4.1 Collection và 4.3 Manipulation | Giữ 4.1/4.3, vì ở mạng OT Suricata đọc được lệnh Modbus đọc/ghi. Đây là luận điểm "mở rộng NKCSM cho OT" |
| Bước 2.8 | Không có | Thêm cho tác động lên máy IT, chưa chạm quy trình |
| Pivot 3.1 | Đổi vùng mạng | Đổi phân vùng (zone CIDR, mặc định /24); không tính khi đích ở ngoài nhà máy |
| Dữ liệu đánh giá | Mạng IT (CSE-CIC-IDS2018) | Mạng OT, Modbus, Caldera |

**Bảng kiểm tra hướng mạng hiện tại** (`directionRules` trong `kcsm_map.json`, sửa được cho từng nhà máy):

| Bước chuyển | Hướng hợp lệ | Sai hướng thì |
|---|---|---|
| 1.1 Reconnaissance | inbound, internal, cross-zone, external | đánh dấu (máy nội bộ quét ra Internet không phải trinh sát mục tiêu) |
| 2.4 Lateral Movement | internal, cross-zone | đổi sang **2.1 Delivery** (từ ngoài vào là xâm nhập mới) |
| 2.5 C&C | inbound, outbound, cross-zone, external | đánh dấu (C&C trong cùng vùng là bất thường) |
| 3.2 Discovery | internal, cross-zone | đổi sang **1.1 Reconnaissance** (quét từ ngoài vào) |
| 4.1 Collection | internal, cross-zone | đánh dấu |
| 4.4 Exfiltration | outbound, external | đổi sang **4.1 Collection** (chỉ gom dữ liệu trong nội bộ) |

Sự kiện `local` (log trên một máy) và `unknown` không bị kiểm tra: thiếu bằng chứng thì không bác tactic. Với lab hiện tại, kết quả thử trên dữ liệu thật: 4 bước được kiểm tra, 0 bị đổi. Sơ đồ không đổi vì luật vòng 2 đã gắn MITRE hợp lý. Lợi ích thấy rõ khi nhà máy có nhiều luật do nhiều người viết.

**Câu bảo vệ gợi ý:** *"Bọn em giữ nguyên cấu trúc 13/6 trạng thái của Wilkens et al. Bọn em gán bằng tactic MITRE để biết kẻ tấn công **làm gì**, rồi dùng hướng mạng như Bảng 1 của bài để kiểm tra bước đó có **hợp lý về đường đi** không. Ngoài ra bọn em mở rộng NKCSM cho OT bằng cách giữ 4.1/4.3, vì Modbus nhìn thấy được trên mạng."*

### 13.2 S1–S6

S1–S6 là cách chia giai đoạn **riêng của dự án** (gần với ICS Cyber Kill Chain), không có trong bài báo. Vai trò: lọc danh sách chuỗi (`minStages`) và chấm điểm rủi ro. KCSM mới là mô hình hành vi chi tiết.

**Tương ứng với pha KCSM:**

| S | Tên | Tương ứng KCSM |
|---|---|---|
| S1 | Reconnaissance | Pha 1: 1.1, 1.2 |
| S2 | Initial access | Pha 2: 2.1–2.3 |
| S3 | Foothold & evasion | Pha 2 sau khi vào: 2.5 C&C, 2.6, 2.7, 3.3–3.5, 2.8 |
| S4 | Lateral movement & internal discovery | Pha 3: 2.4, 3.1 Pivot, 3.2 Discovery sau foothold |
| S5 | OT control & collection | Pha 4: 4.1, 4.4 |
| S6 | OT impact | Pha 4: 4.3 |

**Đã sửa:**
1. **C&C từ S5 sang S3.** C&C là để giữ chỗ đứng (foothold), không phải điều khiển quy trình OT.
2. **Chỉnh theo ngữ cảnh** (correlator): khám phá (S1) xuất phát từ máy đã bị chiếm → **S4**. Trước đây luôn ra S1 dù đã ở trong mạng; KCSM thì phân biệt trước/sau foothold, nên hai mô hình lệch nhau. Giờ S có `stageSource` (rule / tactic / group / detector / context) để biết S lấy từ đâu.
3. **Bổ sung tactic còn thiếu** trong `tacticToStage`: `evasion` (ICS) và `resource development`. Có test kiểm tra mọi tactic dùng trong KCSM đều có S, để không sự kiện nào rơi khỏi chuỗi.
4. Đổi tên S4 thành "Lateral movement & internal discovery" cho đúng nội dung.

**Còn hạn chế:** tactic `impact` của IT (ví dụ mã hoá file trên máy văn phòng) vẫn ra S6 "OT impact". KCSM đã tách được (2.8 so với 4.3) nhờ quy tắc thiết bị trường, nhưng S thì chưa.

### 13.3 D1–D6

D1–D6 đều **tự viết**, là các kiểu phát hiện phổ biến của IDS cho OT.

| D | Phát hiện | Nguồn | Ngưỡng mặc định (`config.json` → `attackChain.detectors`) |
|---|---|---|---|
| D1 | Quét dọc: một nguồn, nhiều cổng của một máy | log `pf` | ≥ 20 cổng / 5 phút |
| D2 | Quét ngang: một nguồn, nhiều máy (ngoài baseline) | log `pf` | ≥ 10 máy / 5 phút |
| D3 | Dò mật khẩu, sai nhiều lần rồi đúng | alert đăng nhập (S2) + alert Suricata T1110 | ≥ 3 lần sai / 2 phút |
| D4 | Kết nối mới tới cổng OT, hoặc bị tường lửa chặn | log `pf` + baseline | so với baseline 14 ngày |
| D5 | Lệnh ghi Modbus ngoài conduit được phép | alert Modbus | `allowedConduits` (hoặc HMI/baseline) |
| D6 | Đi xuyên vùng ngoài conduit | alert + log `pf` | `allowedConduits` + baseline |

**Đã sửa:**
1. **Không báo trùng với Suricata.** Khi bật luật quét 9100008 ở vòng 2, một đợt quét từng ra **hai** sự kiện (alert Suricata + D1), làm chuỗi bị đếm hai lần. Giờ D1/D2 tra xem Suricata đã báo quét từ cùng nguồn trong cùng cửa sổ chưa. D4 (bị chặn) còn phải cùng máy đích. Nếu có thì chỉ đánh dấu `corroboratedBy: ['D1']` trên alert, không sinh sự kiện mới. Điểm rủi ro cộng `multi_sensor` +1, vì hai nguồn độc lập cùng thấy thì đáng tin hơn.
2. **D3 dùng được cho máy không có agent.** HMI ở lab Pi không có agent Wazuh nên không có log đăng nhập. Giờ alert Suricata dò mật khẩu (kỹ thuật T1110, luật 9100009) được tính là bằng chứng dò mật khẩu. Một alert là đủ, vì luật Suricata đã tự áp ngưỡng.
3. **Danh sách máy quét hợp lệ** `detectors.scannerAllowCidrs`. Nhà máy thật có máy quét lỗ hổng và công cụ kiểm kê tài sản OT chạy định kỳ. Không có danh sách này, D1/D2/D4 báo động giả liên tục.
4. **Khoá baseline đã duyệt** `baselineFixedWindow: { from, to }`. Baseline trượt 14 ngày có thể bị "đầu độc": kẻ tấn công nằm vùng đủ lâu thì hành vi của nó thành "bình thường". Sau khi duyệt hành vi bình thường (ví dụ giai đoạn nghiệm thu), khoá baseline vào khoảng đó.
5. **Cảnh báo baseline trống** trên màn hình (khi `baselineTuples = 0`): lúc mới cài, D4/D6 sẽ coi mọi kết nối OT là mới.

**Còn hạn chế:**
- Ngưỡng vẫn là giá trị cố định trong cấu hình. Nay đã có **công cụ hiệu chỉnh** (mục 14) để đo và chọn ngưỡng theo dữ liệu, nhưng việc áp dụng vẫn do người duyệt.
- Chưa có **số đo thật** về tỉ lệ phát hiện / báo nhầm. Phải chạy Caldera trong lab có ghi nhãn rồi chạy công cụ hiệu chỉnh (hướng dẫn lab, mục 10).

### 13.4 Kiểm tra sau đợt cải tiến

- Jest: 241 test qua, 1 bỏ qua. Có thêm 20 test trong `direction_stage_detectors.test.ts`.
- Sau khi thêm công cụ hiệu chỉnh ngưỡng (17/12): 37 bộ test, **246 test qua**, 1 bỏ qua; tsc 0 lỗi ở server/common; eslint sạch trên các file mới và file đã sửa. API calibrate chưa gọi thử trên OSD đang chạy.
- eslint sạch trên các file đã sửa; tsc không lỗi ở server/common.
- API thật (dữ liệu lab): chuỗi `c-20261212-0159-…` vẫn đi `1.1 → 1.2 → 2.1 → 2.3 → 2.6 → 3.2 → 4.1 → 4.3`, trạng thái cuối GO; 4 bước được kiểm tra hướng, đều khớp.
- **Chưa kiểm tra:** giao diện mới (huy hiệu hướng, callout baseline) chưa xem trực tiếp trên trình duyệt; chưa chạy ở lab Pi.

Nguồn:
- [arXiv 2103.14628 – Multi-Stage Attack Detection via Kill Chain State Machines](https://arxiv.org/abs/2103.14628)
- [Bản HTML trên arXiv](https://arxiv.org/html/2103.14628v1)
- [dblp – CYSARM@CCS 2021](https://dblp.uni-trier.de/rec/conf/ccs/WilkensOHV021.html)
- [Luận án Florian Wilkens](https://ediss.sub.uni-hamburg.de/bitstream/ediss/10398/2/Dissertation_Florian-Wilkens.pdf)

---

## 14. Ngưỡng D1–D3: hiểu và hiệu chỉnh (17/12/2026)

### 14.1 Ngưỡng là gì, nằm ở đâu

Trong `attackChain.detectors` của `server/config/config.json`:

| D | Đếm cái gì | Ngưỡng | Cửa sổ | Mặc định |
|---|---|---|---|---|
| D1 quét dọc | Số **cổng khác nhau** một máy chạm vào **một** máy đích | `d1PortThreshold` | `d1WindowMin` | 20 cổng / 5 phút |
| D2 quét ngang | Số **máy đích khác nhau** một máy chạm vào, bỏ qua các cặp đã có trong baseline | `d2HostThreshold` | `d2WindowMin` | 10 máy / 5 phút |
| D3 dò mật khẩu | Số lần **đăng nhập sai** từ một máy vào một máy | `d3FailThreshold` | `d3WindowMin` | 3 lần / 2 phút |

- Cửa sổ trượt: đếm trong mọi khoảng dài bằng cửa sổ, không phải theo mốc giờ cố định.
- D4–D6 không có ngưỡng số (dựa vào baseline và luồng được phép), nên không thuộc phần này.
- D3 còn hai đường **không phụ thuộc ngưỡng**: alert Suricata T1110, và "sai nhiều lần rồi đăng nhập thành công". Đổi `d3FailThreshold` không ảnh hưởng hai đường này.
- `scannerAllowCidrs`: dải IP được phép quét (máy quét lỗ hổng, máy giám sát), bỏ qua với D1, D2. Thêm máy quét hợp lệ vào đây trước khi hiệu chỉnh, nếu không nó làm ngưỡng bị đẩy lên cao.
- Sửa cấu hình xong phải **khởi động lại** Dashboards vì cấu hình được đọc một lần lúc khởi động.

### 14.2 Đánh đổi

- Ngưỡng **thấp**: bắt cả quét chậm, nhưng traffic bình thường (HMI đọc nhiều cổng, máy giám sát ping nhiều máy) cũng vượt ngưỡng → **báo nhầm**.
- Ngưỡng **cao**: ít báo nhầm, nhưng kẻ tấn công quét chậm hoặc quét ít cổng sẽ lọt → **sót**.
- Kẻ tấn công cố ý quét dưới ngưỡng (ví dụ 1 cổng mỗi 10 phút) thì không ngưỡng nào bắt được trong cửa sổ 5 phút. Đó là giới hạn của cách đếm theo cửa sổ; khi đó phải dựa vào D4 (kết nối mới so với baseline) và luật Suricata.
- Trong OT, báo nhầm rất tốn kém: người vận hành bỏ qua cảnh báo sau vài lần báo sai. Vì vậy mục tiêu thường là **≤ 1 báo nhầm mỗi ngày** cho mỗi D.

### 14.3 Công cụ hiệu chỉnh đo gì

Công cụ (`threshold_calibration.ts`, API `POST /chains/calibrate`, script `calibrate-thresholds.js`) lấy dữ liệu trong khoảng `from`–`to` **đúng như màn hình chuỗi tấn công**, rồi chạy lại D1–D3 với từng mức ngưỡng trong lưới:

- D1: 3, 5, 8, 10, 15, 20, 25, 30, 40, 50, 75, 100
- D2: 2, 3, 4, 5, 8, 10, 15, 20, 30, 50
- D3: 2, 3, 4, 5, 6, 8, 10, 15, 20

Các khái niệm:
- **Đợt cảnh báo:** nhiều cảnh báo liên tiếp của cùng một máy, cách nhau không quá một cửa sổ, gộp thành **một đợt**. Một lần quét sinh hàng chục cảnh báo nhưng người vận hành chỉ thấy một sự việc.
- **Nhãn:** tệp `labels.json`, mỗi đợt tấn công ghi IP (hoặc dải CIDR), giờ bắt đầu, giờ kết thúc, D nào lẽ ra phải báo.
- **Đúng (TP):** đợt cảnh báo trùng một nhãn (cùng máy, thời gian nằm trong nhãn, nới thêm `slackMin` phút, mặc định 2).
- **Nhầm (FP):** đợt cảnh báo không trùng nhãn nào. **Nhầm/ngày** = số FP chia số ngày của khoảng dữ liệu.
- **Tỉ lệ phát hiện (recall):** số nhãn của D đó có ít nhất một đợt cảnh báo trùng / tổng số nhãn của D đó. Không có nhãn cho D đó thì để trống.

Hai chi tiết để số đo không sai:
- Khi đo D1, D2, công cụ **bỏ alert quét của Suricata** khỏi dữ liệu. Bình thường D1, D2 không sinh sự kiện khi Suricata đã báo quét cùng máy (tránh trùng); nếu giữ alert đó, D1, D2 sẽ trông như "không bắt được" dù thực ra bắt được.
- Khi đo D3, công cụ chỉ tính cảnh báo **phụ thuộc ngưỡng**. Cảnh báo từ hai đường không phụ thuộc ngưỡng (14.1) được đếm riêng, ghi ở `thresholdIndependentAlarms`.

### 14.4 Cách chọn mức đề xuất

1. Bỏ các mức có nhầm/ngày vượt mục tiêu (`--target-fp`, mặc định 1).
2. **Có nhãn:** trong các mức còn lại, giữ những mức đạt tỉ lệ phát hiện cao nhất → đó là **dải an toàn**. Đề xuất mức **ở giữa dải** (lệch về phía thấp). Chọn giữa để có biên ở hai phía: traffic bình thường tăng lên chưa chạm tới mức báo nhầm, kẻ tấn công quét chậm hơn một chút vẫn bị bắt.
3. **Chưa có nhãn:** lấy mức thấp nhất không báo nhầm, rồi chọn mức gần nhất trong lưới **≥ 1,5 lần** mức đó (cộng 50% biên). Báo cáo ghi rõ "chưa biết tỉ lệ phát hiện".
4. Không mức nào đạt mục tiêu báo nhầm → không đề xuất. Khi đó xem lại: có máy quét hợp lệ chưa đưa vào `scannerAllowCidrs` không, hoặc tăng cửa sổ.

Ví dụ trong test: traffic bình thường chạm 4 cổng, kẻ tấn công quét 30 cổng. Dải an toàn của D1 là 5–40, đề xuất 15. Chọn 5 thì chỉ hơn traffic bình thường 1 cổng, quá sát.

**Không áp dụng tự động.** Công cụ chỉ đọc dữ liệu và in đề xuất; người duyệt bảng rồi mới sửa `config.json`.

### 14.5 Đọc kết quả có phê phán

- **Số nhãn ít** (lab chỉ vài đợt tấn công) thì tỉ lệ phát hiện chỉ là 0%, 50%, 100%… Con số đúng cho tập nhãn đó, chưa đủ để nói chung.
- **Dữ liệu bình thường ngắn** (1 ngày) có thể bỏ sót những việc hiếm như sao lưu ban đêm, bảo trì định kỳ. Nhà máy thật nên dùng 1–2 tuần.
- **Mạng nhỏ:** lab chỉ có vài máy nên D2 không thể có cảnh báo ở ngưỡng cao hơn số máy. Số đo D2 ở lab chỉ minh hoạ phương pháp.
- **D3 ở HMI:** HMI không có agent Wazuh nên không có log đăng nhập sai; D3 ở đó chỉ dựa vào alert Suricata (không phụ thuộc ngưỡng).
- **Cần log pf:** D1, D2 đếm từ log tường lửa. Luật firewall trên OPNsense phải bật ghi log.
- **Dữ liệu bị cắt** (`maxQueryDocs`): báo cáo cảnh báo; chia khoảng thời gian nhỏ hơn.
- **Đo lại** mỗi khi mạng thay đổi (thêm máy, thêm SCADA polling mới).

### 14.6 Dùng thế nào

- Lab (từng bước, lệnh nmap, mẫu `labels.json`, lệnh chạy script): **hướng dẫn lab, mục 10**.
- OSD dev: lệnh ở mục 11.
- Đưa vào báo cáo đồ án: dùng `calibration.csv` vẽ đường "tỉ lệ phát hiện theo nhầm/ngày" cho từng D, kèm dải an toàn và ngưỡng đã chọn.
