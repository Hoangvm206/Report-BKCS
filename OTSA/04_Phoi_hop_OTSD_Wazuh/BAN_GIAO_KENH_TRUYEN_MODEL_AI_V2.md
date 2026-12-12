# Bàn giao kênh truyền & lưu trữ Model AI (OTSD ↔ OTSA v2)

- **Ngày lập:** 05/12/2026
- **Phạm vi:** Chuyển giao phần phân phối file model AI từ OTSD về thiết bị OTSA qua kênh v2 (mTLS cổng 8443) để nhóm AI nối tiếp bộ nạp (loader) vào AI Detection runtime.
- **Trạng thái GitLab:** Đã có sẵn trên nhánh **`dev/otsa/26.7`** của repo **`OTSA-Plugins`** (`http://10.30.20.10/ot/otsa/OTSA-Plugins.git`, từ commit `97bca280c`).

---

## 1. Vị trí mã nguồn & tài liệu trên GitLab

| Thành phần | Đường dẫn trong `OTSA-Plugins` (`dev/otsa/26.7`) | Ghi chú |
| --- | --- | --- |
| Daemon đồng bộ v2 (kênh tải & lưu model) | `otsa/otsd/otsa-update/src/opnsense/scripts/otsa-update/v2_sync.py` | Xem `validate_state` (L159–162), `HTTPTransport` (L375–410), vòng reconcile (L794–860), `ModelStorage` (L1086–1113), đăng ký `consumers['model']` (L1200) |
| Service khởi động nền | `otsa/otsd/otsa-update/src/etc/rc.d/otsa_v2` và `src/etc/rc.syshook.d/start/96-otsa-v2` | Chạy nền với quyền `root` khi bật `otsa_v2` |
| Tài liệu kỹ thuật v2 | `otsa/otsd/otsa-update/V2-SYNC.md` | Mô tả kiến trúc `/var/db/otsa-v2`, `ModelStorage`, và các ràng buộc bảo mật |
| Bộ test tự động | `otsa/otsd/otsa-update/tests/test_v2_sync.py`, `test_v2_combined.py`, `test_f_ipv6.py` | Đã kiểm tải mTLS, ngắt tải + resume `Range/206`, verify SHA256, nâng cấp/thu hồi |

---

## 2. Phần đã hoàn thành (phạm vi `files-only`)

Kênh OTSD v2 hiện đã xử lý trọn vẹn việc **nhận lệnh phân phối, tải file an toàn, xác minh toàn vẹn, lưu trên thiết bị và dọn phiên bản cũ**:

1. **Giao thức nhận & tải file (mTLS, cổng 8443):**
   - `GET /otsa/v2/state` (long-poll `wait=55`, dùng ETag/304) nhận các entry có `type == "model"`:
     ```json
     {
       "type": "model",
       "category": "anomaly",
       "version": "1.2.0",
       "file": {
         "path": "models/anomaly/v1.2.0/model.onnx",
         "size": 123456,
         "sha256": "<64-hex-lowercase>"
       }
     }
     ```
   - `GET /otsa/v2/files/...`: tải vào file tạm `.part`, hỗ trợ tải tiếp bằng HTTP `Range` / `206`, kiểm tra khớp đúng `size` và `sha256`, `fsync` trước khi rename atomic, chặn symlink traversal và chặn ghi đè khác hash trên cùng version/path.
   - `POST /otsa/v2/report`: gửi kết quả `applied` / `failed` / `removed` có outbox lưu bền trong SQLite (`.sync.sqlite`), retry FIFO đến khi OTSD trả `200 {"ok": true}`.

2. **Nơi lưu trữ trên thiết bị OTSA:**
   - Thư mục gốc riêng (root-owned, mode `0700`): **`/var/db/otsa-v2/`**
   - File model đã xác minh: **`/var/db/otsa-v2/models/<category>/v<version>/<filename>`**
   - Manifest danh sách model đang có hiệu lực (mode `0600`, ghi atomic): **`/var/db/otsa-v2/.model-files.json`**
     ```json
     {
       "scope": "files_only_no_ai_loader",
       "models": [
         {
           "category": "anomaly",
           "version": "1.2.0",
           "file": {
             "path": "models/anomaly/v1.2.0/model.onnx",
             "size": 123456,
             "sha256": "..."
           }
         }
       ]
     }
     ```
   - Khi OTSD nâng cấp sang version mới hoặc thu hồi (bỏ entry khỏi `state`), engine chỉ xóa file cũ sau khi consumer báo thành công và không đụng các thư mục/file lạ ngoài manifest.
   - Do hiện chưa có bộ nạp AI thật, `ModelStorage` gắn cờ `files_only = True` nên báo cáo về OTSD kèm mã **`model_files_staged_no_loader`** (xác nhận file đã về đúng chỗ & đúng hash, chưa kết luận đã chạy inference).

---

## 3. Việc cần làm tiếp khi nhận bàn giao (nối với AI Detection)

> *(Lưu ý: trên GitLab hiện có nhánh riêng `feat/otsa-ai-detection` chứa plugin `security/otsa-ai-detection` với `model_registry.py`, nhưng chưa nối với `v2_sync.py`.)*

Để nối model tải từ OTSD vào AI engine, chỉ cần thay hoặc mở rộng adapter tại **`consumers['model']`** trong `v2_sync.py` (dòng 1200):

1. **Hợp đồng callback của `consumers['model']` (`v2_sync.py` dòng 809–859):**
   - Chữ ký: `adapter(kind: str, entries: list[tuple[dict, pathlib.Path]]) -> bool`
     - `kind` luôn là `'model'`.
     - `entries` là danh sách **toàn bộ model đang cần có hiệu lực** `(entry_dict, full_path_on_disk)`, đã được tải đủ & kiểm SHA256. Khi OTSD thu hồi hết model, `entries` là `[]`.
   - **Trả về `True`**: engine ghi nhận trạng thái mới, gửi `applied` / `removed` về OTSD và dọn các file bản cũ.
   - **Trả về `False` (hoặc raise exception)**: engine **giữ nguyên bản applied cũ** (không xóa file cũ), gửi `failed` kèm `adapter.last_error` (nếu có) hoặc thông điệp lỗi (được cắt gọn tối đa 2000 ký tự).
2. **Bỏ cờ `files_only`:**
   - Khi đã thực sự nạp/kích hoạt được model vào AI runtime (kiểm tra load thành công), bỏ thuộc tính `files_only = True` để báo cáo `applied` không còn gắn mã `model_files_staged_no_loader`.
3. **Lưu ý phân quyền & an toàn:**
   - `/var/db/otsa-v2` là thư mục riêng của daemon v2 (`root`, mode `0700`). Không nên nới quyền thư mục này sang `0755`; nếu AI engine chạy bằng user khác hoặc quản lý kho riêng (như `model_registry.py`), adapter nên copy/import file model sang kho của AI engine rồi reload dịch vụ tương ứng.
   - Không chạy lệnh mạng từ trong adapter; giữ nguyên kiểm tra `size`/`sha256` và `regular(path)` trước khi nạp.

---

## 4. Lệnh chạy kiểm thử nhanh trên FreeBSD / OPNsense

Từ thư mục `otsa/otsd/otsa-update` của repo `OTSA-Plugins`:

```sh
# 21 test cô lập kèm loopback mTLS server (state, file, Range resume, revocation, report)
python3 -B -m unittest discover -s tests -p test_v2_sync.py -v

# Test chuyên biệt vòng đời model (files-only, hạ phiên bản, thu hồi)
python3 -B -m unittest tests.test_f_ipv6.V2Ipv6Tests.test_model_lower_version_withdraw_files_only -v
```
