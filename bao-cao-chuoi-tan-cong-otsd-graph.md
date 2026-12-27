# Báo cáo chuyên đề: Phát hiện và phân tích chuỗi tấn công trong OTSD Graph

**Phạm vi code:** plugin `otsd-graph` trong OSD live, source thuộc repo WSL `OTSD-Plugins`, nhánh `feat/otsd-graph-phase3-4`, HEAD `6399d1c` cộng các thay đổi chưa commit. Docker bind thư mục plugin từ `/home/hoangvm/Documents/OT/otsd/OTSD-Plugins/otsd-graph` vào `/home/node/kbn/plugins/otsd-graph`.

**Cách rà soát:** đọc source, config và test hiện có; không chạy test suite hoặc benchmark tải. Vì vậy phần tải bên dưới mô tả giới hạn và tối ưu nhìn thấy trong code, không phải kết quả đo throughput.

## 1. Tóm tắt cho người tiếp nhận

Chức năng Attack Chain gom nhiều sự kiện bảo mật có liên quan thành một chuỗi theo thời gian, tác nhân, máy đích và bước pivot. Nó lấy alert và log đã được Wazuh ghi vào OpenSearch, chuẩn hóa thành sự kiện chung, chạy các detector D1–D6, ghép sự kiện thành chain, chấm điểm rủi ro rồi hiển thị timeline, trạng thái KCSM/NKCSM, MITRE và log gốc.

Đây là cơ chế **tương quan dựa trên luật, ngưỡng và cấu hình**. Nó không phải mô hình AI tự học. Baseline chỉ là tập bộ ba nguồn–đích–cổng được rút ra từ log lịch sử để phân biệt lưu lượng đã thấy với lưu lượng mới. Calibration thử nhiều ngưỡng D1–D3 dựa trên nhãn do người vận hành cung cấp; kết quả không tự ghi lại cấu hình.

Một attack chain không đồng nghĩa với một alert. Mặc định API chỉ trả chain có ít nhất hai stage khác nhau. Một event đơn lẻ có thể được giữ làm evidence nhưng chưa đủ tạo thành chain được liệt kê.

## 2. Kiến trúc và luồng tổng thể

```mermaid
flowchart LR
  S1[Suricata / host rules] --> WM[Wazuh Manager + ingest]
  S2[pf / firewall / SSH logs] --> WM
  WM --> A[Wazuh alerts index]
  WM --> R[Wazuh archives index]
  A --> Q[Chain API]
  R --> Q
  R --> B[Baseline flow tuples]
  C[stage_map + attackChain config + asset/NAT map] --> N[Normalize events]
  Q --> N
  B --> D[Detectors D1-D6]
  N --> D
  D --> X[Direction annotation]
  X --> K[Correlate sessions and pivots]
  K --> P[Risk scoring]
  P --> API[Chain response]
  API --> UI[Attack Chain Debrief]
  UI --> V1[Timeline / chain list]
  UI --> V2[KCSM / NKCSM]
  UI --> V3[MITRE graph]
  UI --> V4[Raw log evidence]
```

Luồng xử lý một yêu cầu:

```mermaid
sequenceDiagram
  actor Operator as Người vận hành
  participant UI as AttackChainDebrief
  participant Route as /api/otsd_graph/chains
  participant OS as OpenSearch
  participant Norm as Normalizer + Detectors
  participant Corr as Correlator + Scorer

  Operator->>UI: Chọn khoảng thời gian / số stage tối thiểu
  UI->>Route: GET chains?from&to&minStages&minRisk
  Route->>OS: Tìm alert, archive và baseline song song
  OS-->>Route: Các trang tài liệu / aggregation baseline
  Route->>Norm: Chuẩn hóa alert, pf, SSH
  Norm->>Norm: Chạy D1-D6 và gắn hướng mạng
  Norm->>Corr: Danh sách event đã chuẩn hóa
  Corr->>Corr: Ghép cùng actor, host compromise và pivot
  Corr->>Corr: Tính risk score, lọc minStages/minRisk
  Corr-->>Route: Chain summary + meta
  Route-->>UI: JSON response
  UI-->>Operator: Danh sách, timeline và mức rủi ro
```

### Hai luồng liên quan nhưng khác nhau

```mermaid
flowchart LR
  S[Suricata / Wazuh alert] --> WM[Wazuh Manager]
  WM -->|standard ingest| IDX[Wazuh alerts index]
  WM -->|custom-otsd-graph integration, nếu bật| WH[POST /api/otsd_graph/alerts/webhook]
  WH --> BUS[AlertBus]
  BUS --> SSE[Alerts SSE]
  SSE --> BAR[LiveAlertBar]
  IDX --> CHAIN[GET /api/otsd_graph/chains]
  ARC[Wazuh archives index] --> CHAIN
  CHAIN --> TAB[Attack Chain tab]
```

- **Luồng Live Alert:** mẫu `integrations/wazuh/ossec.conf.snippet.xml` gọi webhook với alert JSON (mẫu đang lọc từ level 7). `server/routes/alerts.ts` xác thực secret, chuẩn hóa event và đưa vào `AlertBus`; `graph-app.tsx` nhận SSE rồi cập nhật `LiveAlertBar`.
- **Luồng Attack Chain:** chain service đọc alerts/archives đã được ingest trong OpenSearch, rồi chạy detectors/correlation. `AttackChainDebrief` hiện gọi list API khi tab mount, khi đổi tham số và khi người dùng bấm refresh; component không đăng ký listener SSE để tự chạy lại correlation.
- Vì vậy Suricata alert **là đầu vào của phân tích chain**, nhưng việc alert vừa hiện trong Live Alert không đồng nghĩa chain list được tính lại ngay. Để alert tham gia chain, nó cần được ghi vào index mà chain query đọc; sau đó chain tab phải tải lại list. Hai luồng có thể cùng nhận một Wazuh alert nhưng không dùng chung state.
### Diễn giải các bước

1. **Giao diện tạo truy vấn.** `AttackChainDebrief` mặc định chọn `now-7d` đến `now` và `minStages=2`. API có mặc định riêng là `now-24h` nếu client không truyền thời gian. Người dùng có thể đổi time range, stage tối thiểu và risk tối thiểu.
2. **Route kiểm tra tham số.** `server/routes/chains.ts` kiểm tra query và gọi `queryAttackChains`. Route detail và raw evidence dùng cùng cửa sổ truy vấn để dựng đúng chain đang xem.
3. **Đọc dữ liệu từ OpenSearch.** `fetchAttackChainDocs` truy vấn alert, archive và baseline song song. Chain list lấy event từ index, không lấy trực tiếp payload trong SSE webhook stream; Live Alert là nhánh UI riêng như sơ đồ ngay phía trên.
4. **Phân trang có giới hạn.** Alert và archive được đọc theo `search_after`, sắp xếp timestamp/id, mỗi trang 2.000 tài liệu. Mặc định tối đa 50.000 tài liệu cho mỗi index trong một truy vấn; nếu chạm trần, service thăm dò thêm một bản ghi để xác nhận có bị cắt thật không.
5. **Chuẩn hóa.** `attack_chain_normalizer.ts` đưa tài liệu khác dạng về `AttackChainEvent` hoặc `NormalizedPfFlow`. Nó xác định actor, target, timestamp, rule/SID, port, protocol, Purdue/segment, NAT và MITRE.
6. **Phát hiện hành vi.** `runDetectors` chạy detector trên alert và luồng firewall đã chuẩn hóa; event do detector sinh được gắn nguồn `detector` để phân biệt với log gốc.
7. **Gắn hướng mạng.** `network_direction.ts` đánh giá internal/external và kiểm tra hướng chuyển tiếp trước khi correlation/KCSM dùng nó.
8. **Tương quan chuỗi.** `correlateEventsToChains` sắp theo thời gian, ghép event theo actor/host/pivot và giới hạn thời gian trong config.
9. **Chấm điểm và lọc.** Chain được chấm risk, lọc theo `minRisk` và `minStages`, rồi trả summary cùng metadata về thời gian xử lý và tình trạng bị cắt.
10. **Mở chi tiết.** Khi chọn chain, UI gọi detail, raw logs, kill-chain state và MITRE graph theo nhu cầu; các view này là các biểu diễn khác nhau của cùng tập evidence.

## 3. Dữ liệu được lấy từ đâu?

| Nguồn | Index / cấu hình | Dùng vào việc gì | Lưu ý khi trình bày |
|---|---|---|---|
| Wazuh alerts | Mặc định `wazuh-alerts-4.x-*`; lọc timestamp và tồn tại `rule.id` | Alert từ Wazuh rules, gồm sự kiện Suricata và host/auth nếu đã được ingest | Rule ID, Suricata SID, tactic, group và metadata là đầu vào để gán stage/technique. |
| Wazuh archives | Mặc định `wazuh-archives-4.x-*`; lọc firewall flow và SSH phù hợp | pf/firewall action, source/destination/port; một số log SSHD được tạo thành event dò quét | Archive có thể tạo flow để D1/D2/D4/D6 hoặc làm baseline, dù bản thân log chưa phải alert. |
| Baseline lưu lượng | Aggregation trên archives, theo `srcip`, `dstip`, `dstport` | Tạo tập tuple lưu lượng đã quan sát để nhận biết flow mới | Mặc định nhìn 14 ngày trước đầu time range; refresh cache 20 phút. Có thể cấu hình cửa sổ cố định. Đây không phải mô hình ML. |
| Stage map | `server/config/stage_map.json` | Ánh xạ rule ID/SID/tactic/group sang S1–S6, MITRE, auth outcome và cờ hành vi | Nếu alert không map được, nó có thể không thành chain event; UI/meta có thống kê SID Suricata chưa map. |
| Cấu hình attack chain | `server/config/config.json` và overlay đang bật | Chứa index, cửa sổ correlation, OT ports, baseline, allowed conduits, HMI/scanner, management CIDRs và maintenance window | Các giá trị này phải phù hợp topology/site; thay đổi chúng ảnh hưởng trực tiếp đến false positive và risk. |
| KCSM/NKCSM và MITRE catalog | `kcsm_map.json`, MITRE catalog/bundle | Biến event/technique thành state graph và đồ thị liên hệ | Đây là lớp diễn giải/hiển thị sau khi chain được dựng, không phải nguồn telemetry mới. |

**CALDERA không phải nguồn mà plugin query trực tiếp.** CALDERA có thể được dùng để tạo kịch bản kiểm thử; kết quả chỉ tham gia chain nếu sensor/Wazuh ghi sự kiện tương ứng vào các index mà plugin đọc. Vì CALDERA containers đang dừng theo lần kiểm tra trước, chưa có cơ sở nói pipeline CALDERA đang phát event end-to-end ở runtime hiện tại.

## 4. Gán stage và chuẩn hóa event

Mã stage được dùng trong chain:

| Stage | Ý nghĩa hiển thị |
|---|---|
| S1 | Trinh sát |
| S2 | Truy cập ban đầu / xác thực |
| S3 | Chiếm giữ và né tránh |
| S4 | Di chuyển ngang và khám phá nội bộ |
| S5 | Điều khiển và thu thập OT |
| S6 | Tác động OT |

Alert được ánh xạ stage chủ yếu bằng rule ID hoặc Suricata SID trong stage map; nếu không có mapping trực tiếp thì code có thể dùng tactic/group phù hợp. Tài liệu Suricata còn có thể mang MITRE metadata. Mỗi event giữ `stageSource`/`mitreSource` để phân biệt mapping đến từ rule, tactic, group hay metadata.

Chuẩn hóa địa chỉ không chỉ chép hai chuỗi IP. Code dùng alias/asset config, agent IP/name, Purdue level, segment, NAT/DNAT và port đích hiệu lực. Với log host-scoped không có source IP, actor/target được suy ra từ agent/host context. Vì vậy chất lượng topology, NAT và agent mapping tác động đến việc chain nối đúng máy.

Event archive SSH `Connection closed by ...` có thể thành event S1. Firewall archive trở thành `NormalizedPfFlow`; flow này được đưa vào detector nhưng không nhất thiết trở thành alert gốc trên giao diện. Một event do D1–D6 sinh là event suy luận, không có một tài liệu raw duy nhất tương ứng.

## 5. Detector D1–D6

Ngưỡng hiện lấy từ `attackChain.detectors`; các giá trị hiện trong config live là D1 20 cổng/5 phút, D2 10 host/5 phút, D3 3 lần fail/2 phút. OT ports hiện gồm 502, 102, 20000, 44818 và 47808.

| Detector | Hành vi | Điều kiện chính trong code | Stage thường gán |
|---|---|---|---|
| D1 — vertical scan | Một actor thử nhiều cổng trên cùng target | Số port đích phân biệt đạt ngưỡng trong cửa sổ D1; bỏ broadcast/multicast và scanner CIDR được allow | S1 |
| D2 — horizontal scan | Một actor thử nhiều host | Số target phân biệt đạt ngưỡng trong cửa sổ D2; các tuple đã có trong baseline không được tính vào nhóm flow mới | S1 |
| D3 — password guessing / fail-then-success | Đăng nhập thất bại lặp lại hoặc sau đó thành công | Theo cặp actor-target trong cửa sổ D3; alert Suricata T1110 có thể tự cung cấp detector signal vì rule sensor đã áp ngưỡng | S2 |
| D4 — OT access bất thường | Thử cổng OT bị firewall chặn, hoặc flow mới đến OT service không thấy trong baseline/allow list | pf block được gom tối đa một event/tuple/5 phút; flow mới có thể thành D4 nếu không qua conduit/baseline/HMI allowance | Block thường S1; flow mới thường S4 |
| D5 — Modbus write vi phạm | Ghi Modbus ra ngoài quyền/conduit được phép | Nếu đã khai báo conduit, chỉ conduit có `allowWrite=true` được ghi; nếu chưa có conduit, code fallback sang HMI được allow hoặc tuple baseline | Gắn detector D5 và cờ `conduitViolation`; stage gốc giữ theo mapping event |
| D6 — vượt vùng/conduit | Kết nối OT mới đi qua segment/Purdue boundary không được cho phép | Kiểm tra `allowedConduits` và baseline; flow cross-zone không hợp lệ tạo event D6 | Thường S4 |

Khi alert sensor đã mô tả cùng một scan, detector có thể gắn `corroboratedBy` thay vì sinh thêm event trùng. Điều đó giữ được dấu vết hai nguồn cùng thấy hành vi, giảm duplicate trong chain và tạo một bonus nhỏ khi chấm điểm.

**Diễn giải quan trọng:** D4/D5/D6 phụ thuộc dữ liệu firewall/OT, topology và baseline. Nếu log firewall thiếu action, IP chưa map đúng segment, hay baseline còn quá ít dữ liệu, kết quả có thể nghiêng về false positive hoặc bỏ sót. Đây là lý do cần kiểm tra data coverage trước khi kết luận detector “đúng/sai”.

## 6. Cách các event trở thành một chain

Correlator xử lý event theo thời gian tăng dần. Một chain bắt đầu khi có event chưa khớp chain đang hoạt động; chain có ID dựa trên phút bắt đầu và primary actor. Sau đó code ghép theo các quy tắc chính:

- **Cùng actor:** event của primary/pivot actor có thể nhập cùng session nếu khoảng cách với hoạt động gần nhất không vượt `gapWindowMin` (mặc định 30 phút).
- **Pivot:** host đã được đánh dấu compromise bởi event S2 đáng ngờ/fail-then-success hoặc event S3 có thể trở thành actor của hoạt động outbound tiếp theo. Pivot phải nằm trong TTL compromise (mặc định 240 phút) và chain chưa vượt thời lượng tối đa (24 giờ).
- **Host-scoped event:** có thể gắn vào target host đã thấy hoạt động S2/config trong cửa sổ `hostAttachWindowMin` (mặc định 30 phút); event yêu cầu compromise phải khớp host đã bị compromise.
- **Bảo vệ ngưỡng:** mặc định tối đa 5.000 event trong một chain; clock skew mặc định 2 giây. Có thể bỏ qua gateway và event trong maintenance window theo config.
- **Điều kiện đưa ra danh sách:** mặc định chain cần tối thiểu hai stage khác nhau; kết quả sắp theo risk giảm dần rồi thời điểm kết thúc mới hơn.

Correlator dùng chỉ mục IP → chain ứng viên để tránh duyệt toàn bộ chain cho từng event. Điều này giảm chi phí ghép ở trường hợp có nhiều chain, nhưng không loại bỏ chi phí đọc/normalize/sort toàn bộ dữ liệu trong cửa sổ.

## 7. Risk score có nghĩa gì?

Điểm risk là **điểm ưu tiên theo công thức**, không phải xác suất tấn công và không phải confidence score. Code cộng trọng số một lần cho mỗi stage hiện diện:

| Stage | Trọng số |
|---|---:|
| S1 / S2 / S3 / S4 / S5 / S6 | 1 / 2 / 3 / 4 / 4 / 5 |

Sau đó cộng bonus nếu có phase shift sang OT (+2), conduit violation (+3), fail-then-success (+2) hoặc corroboration từ nhiều nguồn (+1). Management factor có thể nhân phần điểm IT: 0.25 nếu mọi primary actor nằm trong management CIDR và mọi event thuộc maintenance window; 0.5 nếu chỉ một điều kiện đúng; còn lại 1.0.

Phân lớp theo score: dưới 4 là low; từ 4 là medium; từ 8 là high; từ 12 là critical. Ví dụ minh họa: S1+S2+S4 = 1+2+4; nếu có phase shift, conduit violation và fail-then-success thì cộng thêm 2+3+2. Đây là phép tính của rule, không khẳng định xác suất thực tế.

## 8. Giao diện và các endpoint liên quan

| Endpoint | Vai trò |
|---|---|
| `GET /api/otsd_graph/chains` | Tìm chain theo `from`, `to`, `minStages`, `minRisk`. |
| `GET /api/otsd_graph/chains/{id}` | Lấy detail/evidence của chain. |
| `GET /api/otsd_graph/chains/{id}/raw` | Tìm tài liệu alert/archive gốc liên quan; event suy ra từ detector có thể không có một raw document riêng. UI báo nếu kết quả raw bị giới hạn. |
| `GET /api/otsd_graph/chains/{id}/killchain` | Chạy projection sang KCSM/NKCSM, tổng hợp step, host và direction check. |
| `GET /api/otsd_graph/mitre/graph`, `/mitre/catalog` | Lấy MITRE graph và catalog để UI hiển thị technique/entity. |
| `POST /api/otsd_graph/chains/calibrate` | Tính kết quả khảo sát ngưỡng D1–D3 trên cửa sổ dữ liệu và labels gửi trong request. |

UI `AttackChainDebrief` có danh sách/risk, timeline, raw log, KCSM/NKCSM và MITRE. Nút `LiveAlertTrigger` ở header vẫn được render trên cả hai tab và nhận trạng thái SSE/unread count; vì vậy alert webhook mới có thể báo ở đó khi đang xem tab Chain. Banner chi tiết `LiveAlertBanner` chỉ render ở tab đồ thị. `AttackChainDebrief` tải chain khi tab mount, đổi filter/time range hoặc người dùng bấm refresh; nó không subscribe SSE để tự rebuild list khi alert tới. Do đó cần phân biệt thông báo alert đầu vào với thông báo “đã tạo thành attack chain”: hiện chưa có thông báo chain mới tự động. `KillChainStateGraph` cùng `MitreBipartiteGraph` render bằng SVG; raw log panel giúp quay từ event đã tương quan về tài liệu nguồn khi còn mapping. Hệ thống còn trả metadata `truncated`, `coveredFrom`, `baselineTruncated`, số event, thời gian detector/query và SID Suricata chưa map để operator biết kết quả có bị giới hạn hay không.

`/drc` không phải prefix ứng dụng cố định. Trong dev, `yarn start --dev` có thể sinh proxy prefix ngẫu nhiên; chỉ dùng base path của deployment nếu môi trường đích cấu hình `server.basePath`.

## 9. Chịu tải đến đâu?

### Những điểm code đã làm để giới hạn và giảm tải

- Alert/archive phân trang `search_after`, 2.000 tài liệu/trang, tối đa mặc định 50.000 tài liệu cho mỗi index/truy vấn (`maxQueryDocs` có thể cấu hình trong schema). Query song song giữa alerts, archives và baseline.
- Nếu alert/archive chạm trần, code hỏi thêm một hit để xác nhận truncation; sau đó căn hai nguồn về mốc thời gian chung và trả `coveredFrom`/`truncated` thay vì giả vờ đã đọc đủ cửa sổ.
- Baseline composite aggregation phân trang 5.000 tuple/trang, tối đa mặc định 200.000 tuple (`maxBaselineTuples`); baseline được cache 20 phút mặc định.
- D1/D2 dùng sliding-window counter thay vì dựng lại set ở từng event; comment trong code ghi đây là sửa một đường O(n²) từng làm 20k flow mất khoảng 20 giây. Correlator có index theo IP.
- Detail cache giữ tối đa 200 chain trong 10 phút, trong bộ nhớ process. Cache key có request scope để tránh trả detail giữa các phiên người dùng khác nhau.
- Một chain bị chặn ở 5.000 event theo mặc định.

### Kết luận tải có thể bảo vệ trước hội đồng

Có thể nói code **có giới hạn truy vấn và một số tối ưu cụ thể**, nên thiết kế không tải toàn bộ index vô hạn. Không thể từ source alone kết luận “chịu tải tốt” hay cam kết bao nhiêu request/giây. Mỗi request vẫn giữ tài liệu trong RAM để normalize/correlate; một cửa sổ tối đa mặc định có thể tải đến 50.000 alert + 50.000 archive document, rồi tạo event và sort. Khi nhiều người cùng query hoặc index lớn, CPU, heap, OpenSearch latency và baseline cardinality đều cần đo.

Để kết luận production-ready cần benchmark trên đúng OSD/OpenSearch version, cấu hình CPU/RAM, shard/replica, dung lượng index, time range, số người dùng đồng thời và tỷ lệ event thực tế. Nên đo p50/p95 latency, heap/GC, OpenSearch query latency, số event sau normalize, tỷ lệ bị truncate, detector time, false positive/recall. Các file `attack_chain_perf.test.ts` và `backend_scale_fixes*.test.ts` là regression/performance coverage trong source; lượt rà này không chạy chúng và chúng không thay thế benchmark môi trường thật.

## 10. Giới hạn và rủi ro cần nói thẳng

1. **Phụ thuộc ingest:** nếu Wazuh Manager/shipper không ghi event vào index, chain engine không có dữ liệu để phân tích. Lần kiểm tra runtime gần nhất có log `ENOTFOUND wazuh.manager`/`.local`; CALDERA services cũng được ghi nhận đang dừng ở lần kiểm tra đó, nên chưa xác nhận end-to-end tại lab.
2. **Coverage rule/stage:** alert không map được vào stage có thể bị loại khỏi chain. Cần quản lý stage map và theo dõi unmapped SID/rule; mapping mới phải được review.
3. **Baseline không phải ground truth:** baseline lịch sử có thể chứa hành vi bất thường hoặc thiếu hoạt động hiếm. `baselineTruncated` và tuổi cache baseline cần xem trước khi tin D4/D6.
4. **Trần truy vấn:** 50k tài liệu mỗi index và 200k tuple baseline là giới hạn, không phải cam kết mọi event trong time range đã được xét. Phải đọc cờ truncation.
5. **Tương quan heuristic:** actor IP, NAT, host alias và clock skew ảnh hưởng đến pivot. Chain có thể tách nhầm hoặc nối nhầm khi địa chỉ thay đổi/thiếu dữ liệu.
6. **Calibration có phạm vi:** chỉ hiệu chỉnh D1–D3, dựa trên nhãn attack window + actor do người vận hành nhập. D4–D6 phụ thuộc baseline/allow rules và không được calibration bằng endpoint này.
7. **Bảo mật evidence:** raw logs có thể chứa username, payload hoặc thông tin hạ tầng; cần xác minh RBAC/tenant và quyền truy cập route theo mô hình OSD thực tế.
8. **Không phải bằng chứng kết luận sự cố:** kết quả giúp điều tra và ưu tiên; operator cần kiểm tra raw evidence, xác nhận với sensor và vận hành OT trước hành động phản ứng.

## 11. Câu hỏi thầy có thể hỏi và câu trả lời gợi ý

### “Em lấy dữ liệu từ đâu?”

> Em không query trực tiếp CALDERA để tạo attack chain. Plugin đọc `wazuh-alerts-4.x-*` để lấy alert đã có rule ID và `wazuh-archives-4.x-*` để lấy firewall/pf, SSH và flow archive. Wazuh/Suricata là nơi đưa evidence vào index; plugin query theo khoảng thời gian người dùng chọn. Baseline cũng lấy từ archives, gom source–destination–port trong khoảng lịch sử cấu hình.

### “Tại sao cần cả alerts và archives?”

> Alert đã được rule phát hiện, có rule/SID và thường có stage/technique mapping. Archive có log/flow thô, kể cả flow chưa tạo alert, để chạy các heuristic như scan, kết nối OT mới và so sánh baseline. Dùng cả hai giúp nối sensor alert với hành vi mạng quan sát được.

### “Attack chain khác danh sách alert như thế nào?”

> Alert là một sự kiện riêng lẻ. Chain là nhóm event theo thời gian, actor, target và pivot; phải đạt số stage tối thiểu, mặc định là hai, mới xuất hiện trong list. Chain lưu evidence và tóm tắt rủi ro để người vận hành xem diễn tiến.

### “Đây có phải AI hoặc machine learning không?”

> Không. Đây là correlation engine dựa trên stage map, điều kiện D1–D6, baseline tuple, conduit config, time window và risk formula. Calibration thử nhiều ngưỡng D1–D3 theo labels do operator nhập; nó không tự train model và không tự sửa cấu hình.

### “Hệ thống phát hiện pivot thế nào?”

> Khi một host đã có dấu hiệu compromise ở S2 đáng ngờ/fail-then-success hoặc S3, code ghi nhận host đó. Nếu chính IP host ấy trở thành actor của hoạt động tiếp theo trong TTL compromise, mặc định bốn giờ, correlator đánh dấu pivot và có thể nối event sang chain cũ. Chain còn bị giới hạn bởi cửa sổ gap và max duration.

### “Baseline được tạo ra thế nào? Nó có thể sai không?”

> Baseline là composite aggregation trên archive, gom tuple source IP, destination IP và destination port trong cửa sổ lịch sử mặc định 14 ngày. Kết quả được cache mặc định 20 phút. Nó có thể bị thiếu flow hiếm hoặc bị nhiễm hoạt động lạ; vì vậy baseline cache age/truncation cần được xem và allowed conduits vẫn nên được khai báo rõ.

### “Làm sao giảm báo động giả?”

> Có scanner CIDR, allowed HMI, allowed conduits, maintenance windows, baseline, ngưỡng và cửa sổ thời gian, minimum stage, dedup/corroboration. Nhưng không có cấu hình nào bảo đảm zero false positive. Cần đối chiếu raw evidence và hiệu chỉnh theo dữ liệu site; D4–D6 đặc biệt phụ thuộc topology và baseline.

### “MITRE/KCSM có phải dữ liệu độc lập để xác nhận tấn công không?”

> Không. MITRE technique được gắn từ metadata của rule/Suricata hoặc stage map/catalog. KCSM/NKCSM là cách chiếu các event đã có sang state machine để xem transition và hướng. Chúng làm rõ evidence, không tự tạo xác nhận độc lập.

### “Chịu tải tốt không? Em có số liệu benchmark không?”

> Source có phân trang 2.000/lần, trần mặc định 50.000 tài liệu mỗi index, baseline tối đa mặc định 200.000 tuple, cache và tối ưu sliding window/IP index. Nhưng em chưa chạy benchmark trên cấu hình triển khai nên không đưa ra throughput hoặc SLA. Muốn kết luận cần benchmark theo số shard, volume dữ liệu, time range, concurrency, CPU/RAM và p95 latency.

### “Nếu vượt giới hạn truy vấn thì sao?”

> Code probe thêm một hit để biết đã vượt trần thật chưa, căn alert/archive về mốc thời gian chung và trả `truncated`, `coveredFrom`; baseline có `baselineTruncated`. UI có cảnh báo. Khi cờ này bật, kết quả chỉ đại diện cho phần thời gian được bao phủ, không được diễn giải như toàn bộ lịch sử.

### “Có real-time không?”

> Suricata/Wazuh alert có thể đi qua custom integration webhook tới AlertBus/SSE; nút Live Alert ở header vẫn có thể báo unread khi em đang xem tab Chain. Nhưng đó là thông báo alert đầu vào. Chain cũng dùng alert đó sau khi Wazuh ghi vào alerts index, còn tab Chain chỉ query/rebuild khi mở tab, đổi filter hoặc bấm refresh; hiện chưa có thông báo riêng khi một chain mới được tạo. Vì vậy live alert có thể đến trước chain list.

### “Em kiểm chứng kết quả bằng cách nào?”

> Em kiểm tra source, unit/regression tests hiện có và đối chiếu chain với raw logs, detector ID, rule/SID, timestamp, actor/target, baseline/conduit. Với lab, có thể chạy kịch bản có nhãn, xác nhận event đi qua Wazuh vào OpenSearch rồi so với output chain. Trong lượt rà code này em chưa chạy test suite hoặc benchmark; runtime hiện cũng có lỗi DNS Wazuh và CALDERA đang dừng nên chưa tuyên bố end-to-end đã nghiệm thu.

### “Nếu không thấy chain thì có nghĩa là không có tấn công?”

> Không. Có thể không có log, ingest chậm, event thiếu stage mapping, actor/NAT map sai, ngưỡng chưa đạt, baseline che mất flow, time range không đúng hoặc dữ liệu bị truncate. Em sẽ xem meta, unmapped SID, index coverage và raw logs trước khi kết luận.

## 12. File code nên chỉ ra khi thuyết trình

| File | Vai trò trong attack-chain |
|---|---|
| `server/routes/chains.ts` | Validate request; expose list/detail/raw/calibration API. |
| `server/services/attack_chain_service.ts` | Query alerts/archives/baseline, paginate, normalize, run detectors, correlate, cache, tạo response/meta. |
| `server/services/attack_chain_normalizer.ts` | Chuẩn hóa alert/archive, stage/MITRE, actor-target, NAT, flow và SSH event. |
| `server/services/attack_chain_detectors.ts` | D1–D6, baseline tuples, scanner/conduit/maintenance rules. |
| `server/services/attack_chain_correlator.ts` | Ghép session, host evidence, pivot và chain boundary. |
| `server/services/attack_chain_scorer.ts` | Risk score, class và Purdue summary. |
| `server/services/network_direction.ts` | Annotate/check hướng event phục vụ transition và UI. |
| `server/services/threshold_calibration.ts` | Khảo sát threshold D1–D3 theo nhãn. |
| `server/services/chain_raw_logs.ts` | Truy lại tài liệu raw liên quan đến chain. |
| `server/services/kill_chain_state_machine.ts` | Dựng KCSM/NKCSM steps và direction checks từ chain events. |
| `server/services/mitre_bipartite.ts`, `mitre_catalog.ts` | Tạo MITRE bipartite graph và tra catalog. |
| `server/config/config.json`, `stage_map.json`, `kcsm_map.json` | Ngưỡng, time windows, conduits/baseline và mapping stage/state. |
| `public/components/attack-chain-debrief.tsx` | Điều phối chain list, detail, tabs, filter, warning và selection. |
| `public/components/kill-chain-state-graph.tsx`, `mitre-bipartite-graph.tsx` | Hiển thị KCSM/NKCSM và MITRE bằng SVG. |
| `public/components/chain-raw-logs-panel.tsx` | Tra cứu và hiển thị evidence gốc. |

## 13. Kết luận

Attack-chain trong OTSD Graph là pipeline biến Wazuh alert/archive thành event có stage, phát hiện thêm hành vi scan/auth/OT bằng D1–D6, nối event thành chuỗi qua actor và pivot, rồi ưu tiên điều tra bằng risk score. Câu trả lời chính xác về dữ liệu là **Wazuh Indexer/OpenSearch alerts + archives**; CALDERA chỉ là công cụ tạo kịch bản test nếu event của nó được ingest.

Code có giới hạn truy vấn, pagination và tối ưu thuật toán cụ thể; chưa có kết quả benchmark để khẳng định throughput. Khi trình bày, nên nói rõ giới hạn 50.000 docs/index, cờ truncation, độ phụ thuộc baseline/topology, và tình trạng runtime Wazuh/CALDERA hiện chưa xác nhận end-to-end.