# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0
**Ngày hiệu lực:** 2026-12-02

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Giá cước hành khách phải trả cho chuyến đi, đơn vị đồng Việt Nam (VND), kiểu số nguyên không âm; đã gồm cước cơ bản, phụ phí giờ cao điểm và thuế VAT; chưa trừ mã khuyến mãi của Marketing và chưa gồm tiền tip cho tài xế (trống nếu chuyến hủy trước khi phát sinh cước). |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| gia_cuoc_vnd không âm và đúng đơn vị VND (chuyến hoàn thành >= 1.000 VND) | 100% | Truy vấn kiểm tra tự động hằng ngày |
| Chuyến hoàn thành có đủ gia_cuoc_vnd và ket_thuc_luc (không NULL) | >= 99,5% | Truy vấn đếm tỷ lệ hợp lệ hằng ngày |
| kenh thuộc danh sách (ung_dung, doi_tac, doanh_nghiep) và chuyen_id duy nhất | 100% | Truy vấn kiểm tra miền giá trị và trùng lặp hằng ngày |
| Chuyến có kenh = 'doi_tac' phải có doi_tac_id không NULL và khớp danh mục đối tác | 100% | Truy vấn kiểm tra khóa đối tác hằng ngày |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Issue có nhãn hop-dong trên repo và email thông báo tới đầu mối các bên dùng
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát doanh thu chuyến đi, doanh thu theo kênh và hoàn tiền | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi số chuyến hoàn thành, tỷ lệ hủy và điều phối tài xế | Trưởng khối Vận hành |
| Marketing | Đo lường hiệu quả kênh đặt xe, chiến dịch đối tác và phân bổ ngân sách | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Xây dựng dashboard doanh thu theo kênh và phân tích xu hướng kinh doanh | Trưởng nhóm Phân tích kinh doanh |
