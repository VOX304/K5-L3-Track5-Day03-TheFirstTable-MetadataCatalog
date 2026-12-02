# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng nhóm Quản lý tài xế
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | Hồ sơ giấy tờ | Ứng dụng tài xế | Luôn lấy theo Hồ sơ giấy tờ đã xác minh từ CCCD (có dấu tiếng Việt chuẩn); Steward dữ liệu tài xế đồng bộ lại sang Ứng dụng và Hệ thống thanh toán. |
| Số điện thoại liên lạc | Hệ thống thanh toán | Hồ sơ giấy tờ | Chọn số cập nhật và xác thực OTP gần nhất (Hệ thống thanh toán 11/2026); tạo cảnh báo để Steward dữ liệu tài xế xác minh và đồng bộ về Hồ sơ và Ứng dụng. |
| Biển số xe | Hồ sơ giấy tờ | Ứng dụng tài xế | Lấy theo Hồ sơ giấy tờ đã xác minh giấy đăng ký xe (mới hơn và chuẩn pháp lý); yêu cầu tài xế cập nhật lại trên ứng dụng nếu bị lệch. |
| Tài khoản nhận tiền | Hệ thống thanh toán | Hồ sơ giấy tờ (đối chiếu tên chủ tài khoản khi thanh toán thiếu/mới mở) | Hệ thống thanh toán là nguồn duy nhất có thẩm quyền (System of Record) đã xác thực ngân hàng; mọi thay đổi phải khớp họ tên trên Hồ sơ giấy tờ trước khi phê duyệt. |

## Bản ghi trùng

Ứng dụng tài xế có 5 mã kết thúc bằng `-B` (`TX0007-B`, `TX0031-B`, `TX0058-B`, `TX0084-B`, `TX0102-B`): cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- Gộp khi hai mã trùng CCCD trong hồ sơ hoặc trùng họ tên chuẩn hóa kèm biển số xe/tài khoản ngân hàng. Giữ mã gốc (không có hậu tố `-B`, đăng ký trước) làm mã chính; chuyển mã `-B` sang trạng thái đã gộp và lưu bảng ánh xạ (không xóa cứng để giữ lịch sử chuyến và đối soát thanh toán). Steward dữ liệu tài xế đề xuất, Trưởng nhóm Quản lý tài xế (Owner) ký duyệt, Data Engineering thực thi và báo Trưởng khối Tài chính cùng DPO.
