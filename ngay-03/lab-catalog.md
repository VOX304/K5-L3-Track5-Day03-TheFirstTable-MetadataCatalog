# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** TheFirstTable
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | Võ Công Minh - 2A202603520 - @VOX304, Đậu Phúc Đức - 2A202603580 - @Dpduc313 |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | Nguyễn Khánh Vinh - 2A202603390 - @vinhnk2753-blip |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có 2 kênh trên `dashboard_doanh_thu`, mỗi kênh có một tuần giảm khoảng 18 đến 19%.
   - `doanh_nghiep` tuần `2026-11-16` giảm 18,4%. Doanh thu giảm từ `30.393.000` xuống `24.801.000` đồng, số chuyến giảm từ `205` xuống `172`.
   - `doi_tac` tuần `2026-11-23` giảm 18,9%. Doanh thu giảm từ `42.556.000` xuống `34.519.025` đồng, trong khi số chuyến tăng từ `280` lên `294`.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Lệnh `python scripts/lineage.py --tac-dong thanh_toan` liệt kê 4 bảng phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu` và `phan_bo_ngan_sach`. Mỗi bảng đọc từ bảng đứng trước nó trong danh sách này.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - `doanh_nghiep` tuần `2026-11-16` giảm 18,4% là **dao động thật**. Mọi giao dịch của kênh này ghi `don_vi = 'VND'`. Số chuyến giảm từ `205` xuống `172`, gần cùng tỷ lệ với doanh thu. Doanh thu bình quân mỗi chuyến gần như giữ nguyên, từ khoảng `148.259` xuống `144.192` đồng.
   - `doi_tac` tuần `2026-11-23` giảm 18,9% là **lỗi dữ liệu**. Số chuyến tăng từ `280` lên `294`, nhưng doanh thu giảm còn `34.519.025` đồng.
   - Bằng chứng nằm ở bảng `thanh_toan`. Từ `2026-11-23 07:10:26` đến `2026-11-29 21:29:05`, đối tác `HK02` có 67 dòng `trang_thai = 'thanh_cong'` ghi `don_vi = 'nghin_VND'`. Tổng `so_tien` của 67 dòng này là `9.025`, tức `9.025.000` đồng. Ví dụ, chuyến `CD004201` có `chuyen_di.gia_cuoc_vnd = 102.000` nhưng `thanh_toan.so_tien = 102`.
   - Bước `02_stg_thanh_toan.sql` giữ nguyên `so_tien` và `don_vi`, không quy đổi. Dòng 7 của `03_doanh_thu_theo_kenh.sql` tính `COALESCE(SUM(t.so_tien), 0) AS doanh_thu_vnd` mà không đọc `t.don_vi`. Vì vậy doanh thu `doi_tac` thiếu `9.015.975` đồng.
   - Sau khi quy đổi, doanh thu `doi_tac` tuần `2026-11-23` là `43.535.000` đồng, tăng 2,3%. Tỷ lệ ngân sách đúng của `doi_tac` là 25,5%, không phải 21,4%.
   - Truy vấn kiểm chứng: `SELECT doi_tac_id, don_vi, COUNT(*) AS so_dong, SUM(so_tien) AS tong_tien FROM thanh_toan WHERE trang_thai = 'thanh_cong' GROUP BY doi_tac_id, don_vi;`
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Ba truy vấn trong `du-lieu/sql/phan-tich/` cùng đếm trong khoảng từ `2026-11-02` đến `2026-11-29`.
   - Định nghĩa A của Vận hành cho 5.083. Truy vấn `dinh-nghia-a.sql` đếm các chuyến tài xế bấm kết thúc trong bảng `chuyen_di`.
   - Định nghĩa B của Tài chính cho 4.894. Truy vấn `dinh-nghia-b.sql` đếm thanh toán thành công trong bảng `thanh_toan`, trừ các khoản hoàn tiền trong 7 ngày.
   - Định nghĩa C của Marketing cho 5.247. Truy vấn `dinh-nghia-c.sql` đếm lượt đặt trong `su_kien_ung_dung` không bị hủy trong 2 phút đầu.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Đạt |
| Người duyệt đúng tầng | 20 | Đạt |
| Catalog có owner nghiệp vụ | 20 | Đạt |
| Lineage và lỗi | 20 | Đạt |
| Hợp đồng kiểm tra được | 20 | Đạt |
| Tổng | 100/100 | Đạt |

## Kết luận và bài học rút ra

Kết luận cho CaseCo:

- Marketing không nên chia lại ngân sách theo dashboard đang lỗi. Chỉ mức giảm 18,4% của `doanh_nghiep` tuần `2026-11-16` là dao động thật.
- Mức giảm 18,9% của `doi_tac` tuần `2026-11-23` là lỗi đơn vị tiền. Bước `03_doanh_thu_theo_kenh.sql` cộng 67 dòng `nghin_VND` của `HK02` như thể chúng ghi bằng `VND`, nên doanh thu thiếu `9.015.975` đồng.
- Doanh thu thật của `doi_tac` tuần đó là `43.535.000` đồng, tăng 2,3%. Tỷ lệ ngân sách đúng của `doi_tac` là 25,5%.

Bài học nhóm rút ra:

- Pipeline SQL chạy không báo lỗi vẫn có thể cho ra con số sai nghĩa. Mỗi kết luận cần bằng chứng truy được tới bảng, cột và dòng SQL.
- `scripts/lineage.py` chỉ đọc file SQL, nên không thấy bước ứng dụng ghi `su_kien_ung_dung` vào `chuyen_di`. Nhóm cần lineage vẽ tay để bổ sung bước này.
- Ba con số `5.083`, `4.894` và `5.247` khác nhau vì ba khối dùng chung một tên cho ba sự kiện khác nhau. Mỗi nghĩa cần một tên riêng, và mỗi thuật ngữ cần đủ sự kiện, khoảng thời gian và hệ thống nguồn.
- Catalog cần tách owner nghiệp vụ khỏi custodian kỹ thuật.
- Golden record cần quy tắc chọn nguồn thắng cho từng trường.
- Hợp đồng dữ liệu cần ghi đơn vị tiền, ngưỡng bằng số và số ngày báo trước, để bên tạo dữ liệu chặn lỗi ngay ở nguồn.
