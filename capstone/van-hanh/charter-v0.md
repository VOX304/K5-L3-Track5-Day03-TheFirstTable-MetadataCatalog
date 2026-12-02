# Charter quản trị dữ liệu CaseCo · v0 · Nhóm TheFirstTable

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu. Ba steward (dữ liệu chuyến đi, dữ liệu doanh thu, dữ liệu tài xế) giữ nội dung. Trưởng Data Engineering là custodian của công cụ.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 dòng (100%), đo ngày 2026-12-02. Glossary có 10 thuật ngữ đã có người duyệt.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, mọi bộ dữ liệu trên đường đi của `dashboard_doanh_thu` và `phan_bo_ngan_sach` có dòng catalog, và ít nhất 95% số dòng đạt "đủ cả ba". Chỉ số chất lượng đi kèm: mỗi tháng steward rà ngẫu nhiên 10 mô tả, và không quá 1 mô tả sai. Không có thay đổi schema hay đơn vị nào ở `chuyen_di` hoặc `thanh_toan` mà thiếu báo trước 14 ngày.
- Quy tắc mô tả do AI viết: mô tả do AI viết mở đầu bằng `[AI, chưa duyệt]` và chưa được tính vào độ phủ. Với cột tiền, steward chạy truy vấn đếm các giá trị khác nhau của cột đơn vị (ví dụ `don_vi`) trước khi bỏ tiền tố. AI không chọn owner, steward, cột dữ liệu cá nhân hay CDE. Không đưa giá trị thật của cột có dữ liệu cá nhân vào prompt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward viết thuật ngữ ở trạng thái "Nháp", rồi gửi người duyệt ở trạng thái "Chờ duyệt". Thuật ngữ một khối dùng do trưởng khối đó ký. Thuật ngữ nhiều khối dùng do Chủ tịch hội đồng dữ liệu ký. Người duyệt trả lời trong 5 ngày làm việc. Khi ký, thuật ngữ chuyển sang "Đã duyệt", có phiên bản và ngày hiệu lực. Khi đổi định nghĩa thì tăng phiên bản, và bản cũ chuyển sang "Đã thay thế".
- Nhịp rà lại catalog và glossary: mỗi tháng, steward rà các dòng catalog có thay đổi. Mỗi quý, steward rà toàn bộ glossary. Steward rà ngay khi SQL của pipeline đổi (chạy lại `scripts/lineage.py --ghi`) hoặc khi hợp đồng dữ liệu đổi phiên bản.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: cho AI điền mô tả hàng loạt để đẩy độ phủ lên 100%. Nhóm chặn bằng cách chỉ tính mô tả đã bỏ tiền tố AI, kèm lượt rà mẫu 10 dòng mỗi tháng. Thêm thuật ngữ trùng nghĩa để tăng số lượng. Nhóm chặn bằng yêu cầu mỗi thuật ngữ mới phải có sự kiện khác với các thuật ngữ đã có.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
