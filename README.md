# Hồ sơ OTSA và OTSD

Tài liệu đã được chia thành hai khu vực chính:

- [OTSA](OTSA/) — báo cáo tiến độ thiết bị, kỹ thuật và khảo sát, kiểm thử/demo, cùng tài liệu phối hợp từ phía thiết bị.
- [OTSD](OTSD/) — báo cáo plugin otsd-graph, khảo sát dữ liệu và lộ trình phân tích.

## Cấu trúc

### OTSA
- 01_Bao_cao_tien_do/: báo cáo theo ngày/tuần và tổng hợp việc được giao.
- 02_Ky_thuat_va_khao_sat/: luồng cập nhật, firewall/PF, mTLS, Restore Points và Task 11.
- 03_Demo_va_minh_chung/: demo rollback, hướng dẫn demo và ảnh giao diện Software Update.
- 04_Phoi_hop_OTSD_Wazuh/: bàn giao kênh truyền/model và báo cáo phối hợp OTSD–OTSA.

### OTSD
- 01_Plugin_otsd_graph/: thiết kế backend và đánh giá plugin đồ thị.
- 02_Khao_sat_va_lo_trinh/: khảo sát dữ liệu thực tế và lộ trình Attack Chain.
- 03_Phoi_hop_OTSA_Wazuh/: kế hoạch thiết kế liên ngành OTSD–OTSA–Wazuh.

Ảnh minh chứng được đặt cạnh báo cáo sử dụng chúng để giữ nguyên đường dẫn tương đối. Một số ảnh của báo cáo bao_cao_cai_tien_va_danh_gia_otsd_graph.md vốn trỏ tới đường dẫn trên máy cá nhân (C:/Users/...) và không có trong gói ZIP nguồn, nên vẫn cần bổ sung riêng nếu muốn hiện ảnh trên GitHub. Báo cáo KHAO_SAT_RESTORE_POINTS_KC0104.md cũng có liên kết tới mã nguồn core và otsa-plugins ở ngoài gói ZIP; các đường dẫn đã được giữ theo cấu trúc thư mục ban đầu.

