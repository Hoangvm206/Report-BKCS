# Báo cáo tiến độ OTSD

Dec 12, 2026 · @Hoang

## Tóm tắt

- **Việc 1** – tự thu thập tầng Purdue, NAT và zone: xong backend, collector và frontend.
- **Việc 2** – đồ thị MITRE: (A) máy trạng thái KCSM/NKCSM theo Wilkens 2021, (B) đồ thị hai phía thực thể ↔ technique ↔ mã độc theo Kurt 2025, kèm đối chiếu Caldera: xong.
- Điểm yếu còn lại: đồ thị chuỗi tấn công chưa hiện rõ máy/IP ở từng bước, nên người ngoài khó hiểu ý nghĩa (mục Việc còn lại).

## Việc 1 – Tự thu thập Purdue, NAT, zone

Mục tiêu: không phải khai báo tay từng máy; hệ thống tự suy ra tầng Purdue, luật NAT và zone từ log, rồi đối chiếu với cấu hình khai báo.

- ✔ Collector `otsa-telemetry` trên OPNsense gửi interface, zone, NAT/DNAT về Wazuh (rev 9 đã triển khai lên VM)
- ✔ Backend tự suy luận tầng Purdue cho từng tài sản (`asset_inference.ts`), kèm độ tin cậy và nguồn suy luận
- ✔ API inventory trả tài sản đã suy luận, zone, NAT; cấu hình hiệu lực = khai báo + suy luận (`getEffectiveConfig`)
- ✔ Đối chiếu thực tế với khai báo: phát hiện tài sản lệch tầng hoặc chưa khai báo; cho phép ghim giá trị
- ✔ Tách cấu hình riêng của lab ra `config.lab.json` (overlay), cấu hình gốc gọn lại
- ✔ Frontend: bảng Quản trị cấu hình với 3 tab (Đối chiếu thực tế, Đã tự suy luận, Tự động vs Thủ công)
- ✔ Test backend và frontend qua
- ☐ Bản sửa CIDR IPv6 của collector đã có ở máy nhưng chưa triển khai lại lên VM

## Việc 2 – Đồ thị MITRE cho chuỗi tấn công

Mục tiêu: biểu diễn chuỗi tấn công phát hiện được theo hai mô hình trong tài liệu: máy trạng thái của Wilkens 2021 và đồ thị hai phía của Kurt 2025.

**(A) Máy trạng thái KCSM / NKCSM**

- ✔ Sơ đồ đúng như bài: KCSM 13 trạng thái, NKCSM 6 trạng thái; mặc định NKCSM, có nút chuyển sang KCSM
- ✔ Ánh xạ tactic MITRE của từng cảnh báo sang chuyển trạng thái; phân biệt trước và sau khi chiếm được chỗ đứng
- ✔ Pivot 3.1 sinh ra khi chuỗi đổi tầng Purdue (ví dụ L2 → L1); bước suy ra (1.2) được đánh dấu riêng
- ✔ Giao diện: nút tròn tô màu theo 4 pha, cạnh đã quan sát vẽ đậm kèm số lần, phát lại theo từng bước
- ✔ Golden test trên dữ liệu Caldera thật: KCSM 1.1 → 1.2 → 2.1 → 2.3 → 2.6 → 3.1 → 3.2 → 4.1 → 4.3, kết thúc ở Goal

**(B) Đồ thị hai phía thực thể ↔ technique ↔ mã độc**

- ✔ Danh mục MITRE ATT&CK ICS v20.1 (104 technique, 24 phần mềm/mã độc) tạo từ bộ STIX chính thức
- ✔ Thực thể theo chuỗi hoặc theo host; độ tương đồng Jaccard với từng mã độc, chỉ so technique cùng miền
- ✔ Giao diện kiểu Kurt: bố cục lực, mã độc màu cam, technique dùng chung màu xanh đậm; lọc theo tactic và minShared
- ✔ Kết quả lab: chuỗi Caldera giống Industroyer2 nhất (Jaccard 0,25)

**Đối chiếu Caldera và sửa lỗi backend**

- ✔ API `caldera/evaluate`: nạp file báo cáo Caldera, so với chuỗi phát hiện. Lab: 8/8 bước thành công đều phát hiện được, độ trễ trung bình 1,24 s, phủ 5/18 tactic
- ✔ Truy vấn phân trang (search\_after) đến 50.000 tài liệu, có cờ báo cắt bớt
- ✔ Cache tách theo người dùng/tenant; chấm điểm xác thực thất bại lấy từ cấu hình thay vì mã cứng

## Các tab và chức năng

Trang Connection Graph có hai tab lớn: **Đồ thị Kết nối** (nhìn mạng và cảnh báo theo thời gian thực) và **Chuỗi tấn công** (phân tích sau sự cố). Mỗi tab lại có các tab con.

### Tab 1 – Đồ thị Kết nối (Purdue & Cảnh báo)

| Thành phần | Chức năng |
| --- | --- |
| Thanh lọc | Chọn OTSA, khoảng thời gian, IP/user trung tâm, dịch vụ/cổng, mức cảnh báo tối thiểu, số luồng tối đa, gom subnet, tự làm mới |
| Đồ thị | Vẽ máy và luồng kết nối; hai bố cục: tự do (fcose) hoặc xếp theo tầng Purdue (L4 IT → L3.5 DMZ → L2 HMI → L1 PLC); luồng có cảnh báo tô màu theo mức độ |
| Thông tin mục chọn | Bấm một máy: hệ điều hành, tầng Purdue, OTSA phụ trách, trạng thái agent, lưu lượng đi/đến, mức cảnh báo cao nhất |
| Thanh cảnh báo trực tiếp | Báo ngay cảnh báo Cao/Nghiêm trọng; có thể tự mở đồ thị tới máy liên quan |
| Bảng chi tiết (4 tab con) | **Kết nối**: nguồn → đích, cổng, tầng, NAT, số log. **Cảnh báo**: thời gian, rule ID, mô tả, level. **Lỗ hổng**: CVE, CVSS, gói bị ảnh hưởng. **Phần mềm**: gói cài đặt trên máy |
| Quản trị cấu hình (3 tab con, Việc 1) | **Đối chiếu thực tế**: tài sản/subnet/NAT/zone lệch hoặc chưa khai báo. **Đã tự suy luận**: danh sách tài sản kèm tầng, vai trò, độ tin cậy, nút ghim. **Tự động vs Thủ công**: hạng mục nào tự thu thập, hạng mục nào phải khai báo, lý do theo IEC 62443 |

### Tab 2 – Chuỗi tấn công (Debrief & Đối chiếu Caldera, Việc 2)

| Thành phần | Chức năng |
| --- | --- |
| Thanh lọc | 24 giờ / 7 ngày / 30 ngày hoặc mốc lab có sẵn (Bước 3a HMI → PLC, Bước 3b đủ S1–S6), số giai đoạn tối thiểu, mức nghiêm trọng; nút Tải chuỗi tấn công |
| Danh sách chuỗi | Mỗi chuỗi: mức nghiêm trọng và điểm R, số sự kiện, các giai đoạn S1–S6 đã gặp, IP tác nhân, thời điểm bắt đầu |
| Máy trạng thái (NKCSM/KCSM) | Chuỗi đã tiến tới giai đoạn nào trong mô hình Wilkens; bấm nút/cạnh xem hoạt động, technique, zone Purdue, thời gian; thanh phát lại từng bước |
| Technique & mã độc (MITRE) | Chuỗi/host dùng technique nào và giống mã độc ICS nào (Jaccard); lọc theo tactic, minShared, bật/tắt mã độc |
| Purdue | Chuỗi tấn công vẽ trên các tầng Purdue, thấy đường đi từ IT xuống PLC |
| Đối chiếu Caldera | Nạp báo cáo Caldera; bảng từng bước (thành công?, phát hiện?, độ trễ), độ phủ theo tactic và đồ thị MITRE nhúng |

### Tab Chuỗi tấn công dùng để làm gì

Wazuh sinh ra hàng trăm cảnh báo rời rạc. Tab này gom các cảnh báo của cùng một kẻ tấn công thành **một chuỗi**, rồi trả lời ba câu: cuộc tấn công đã đi sâu tới đâu, dùng kỹ thuật gì và giống mã độc nào, và hệ thống có phát hiện đủ các bước của một bài tấn công thử (Caldera) không. Người trực SOC dùng nó để xếp ưu tiên xử lý và biết cần chặn ở bước nào.

**Tab con Máy trạng thái (NKCSM / KCSM)**

Dựa trên mô hình máy trạng thái chuỗi tấn công ICS của Wilkens et al. 2021. Mỗi nút là một trạng thái kẻ tấn công đạt được, mỗi mũi tên là một hành động chuyển trạng thái (mang mã như 2.3 Exploitation). Nút càng về phải và càng đỏ thì cuộc tấn công càng nguy hiểm.

- **KCSM (13 trạng thái)**: bản đầy đủ của bài, chia 4 pha màu: (1) bên ngoài tổ chức mục tiêu, (2) lây nhiễm mục tiêu, (3) xâm nhập zone mạng mới, (4) đạt mục tiêu.
- **NKCSM (6 trạng thái)**: bản rút gọn, gộp các trạng thái giống nhau để dễ đọc; là chế độ mặc định.

| Trạng thái NKCSM | Gộp từ các trạng thái KCSM | Ý nghĩa |
| --- | --- | --- |
| Target Selected | Target selected | Kẻ tấn công đã chọn mục tiêu |
| Ready | Attack vectors known, Ready to act, Target prepared | Đã trinh sát, chuẩn bị công cụ, thử đăng nhập hoặc gửi mã độc |
| Infected | Infected, Persistent | Đã chiếm được một máy và có thể duy trì truy cập |
| Zone | Foothold in new zone | Đã nhảy sang một tầng/zone mạng mới (ví dụ từ L2 xuống L1) |
| Zone Intel | Zone intel, Root on infected box, Zone perms | Đã dò quét, leo thang quyền, lấy thông tin đăng nhập trong zone mới |
| Goal | Dominant in network, Target intel, Goal | Đã thu thập thông tin quá trình và tác động lên thiết bị vật lý (PLC) |

Bấm một nút hoặc mũi tên để xem hoạt động, technique MITRE, tầng Purdue và thời gian; thanh phát lại cho xem chuỗi diễn ra từng bước.

**Tab con Technique & mã độc (MITRE)**

Dựa trên đồ thị hai phía của Kurt et al. 2025. Một phía là chuỗi tấn công (hoặc từng máy), phía kia là các technique MITRE ATT&CK nó đã dùng; các mã độc ICS đã biết (Industroyer2, INCONTROLLER…) được nối vào cùng những technique đó.

- Technique màu xanh đậm là technique dùng chung giữa chuỗi và mã độc: càng nhiều điểm chung thì chuỗi càng giống mã độc đó.
- Bảng độ tương đồng (Jaccard) xếp hạng mã độc giống chuỗi nhất, ví dụ chuỗi lab giống Industroyer2 25%.
- Dùng để tra nhanh cách phòng thủ theo MITRE và đoán bước tiếp theo kẻ tấn công có thể làm, dựa trên hành vi của mã độc giống nhất.

**Tab con Purdue**: vẽ cùng chuỗi đó trên các tầng Purdue, cho thấy đường đi từ IT xuống PLC qua những máy nào.

## Việc còn lại

- [ ] Gắn máy nguồn → máy đích (IP, tên, tầng Purdue), rule và thời gian vào từng bước của máy trạng thái; thêm đoạn tóm tắt bằng lời phía trên đồ thị
- [ ] Bảng MITRE: bấm technique thấy xảy ra trên máy nào, lúc nào; nút chuỗi hiện IP nguồn → đích
- [ ] Sửa lỗi cạnh Ready → Goal vẽ đè qua nút Infected (nhìn như chuỗi đã đi qua Infected)
- [ ] Test hiệu năng với 50.000 cảnh báo
- [ ] Triển khai lại bản sửa CIDR IPv6 của collector lên VM
- [ ] Commit và mở merge request khi nhóm duyệt xong
