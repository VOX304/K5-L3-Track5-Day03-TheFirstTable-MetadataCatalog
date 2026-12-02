# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | su_kien_ung_dung | Ghi nhận nhật ký sự kiện thô từ ứng dụng đặt xe | Không | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu chuyến đi; Steward dữ liệu doanh thu |
| 2 | chuyen_di | Tổng hợp sự kiện ứng dụng thành bản ghi chuyến đi (một dòng/chuyến) | Không | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu chuyến đi; Steward dữ liệu doanh thu |
| 3 | thanh_toan | Ghi nhận giao dịch thanh toán và hoàn tiền (kèm cột `so_tien`, `don_vi`) | Không | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu doanh thu |
| 4 | stg_chuyen_di | Lọc các chuyến có `trang_thai = 'hoan_thanh'` và loại bản ghi không hợp lệ (`01_stg_chuyen_di.sql`) | Có | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Data Engineering; Steward dữ liệu chuyến đi |
| 5 | stg_thanh_toan | Lọc giao dịch thanh toán thành công nhưng chưa chuẩn hóa cột `don_vi` (`02_stg_thanh_toan.sql`) | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu doanh thu |
| 6 | doanh_thu_theo_kenh | Ghép `stg_chuyen_di` với `stg_thanh_toan`, cộng `SUM(so_tien)` theo `kenh` và ngày mà không quy đổi `don_vi = 'nghin_VND'` của đối tác `HK02` sang `VND` — gây sụt ảo -18,9% (`03_doanh_thu_theo_kenh.sql`) | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu doanh thu |
| 7 | dashboard_doanh_thu | Tổng hợp doanh thu và số chuyến theo tuần, tính `%` biến động so với tuần trước (`04_dashboard_doanh_thu.sql`) | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu doanh thu |
| 8 | phan_bo_ngan_sach | Tính lại tỷ lệ phân bổ ngân sách Marketing theo doanh thu từng kênh (`05_phan_bo_ngan_sach.sql`) | Có | Trưởng Marketing; Trưởng khối Tài chính; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu doanh thu |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Trưởng Data Engineering; Steward dữ liệu doanh thu.

## Kết quả của mảng kỹ thuật

- `doanh_nghiep` tuần 16/11 (-18,4%) là **dao động thật** vì số chuyến thực tế giảm tương ứng (205 -> 172).
- `doi_tac` tuần 23/11 (-18,9%) là **lỗi dữ liệu** vì số chuyến tăng (280 -> 294) nhưng doanh thu giảm mạnh còn `34.519.025`.
- **Bằng chứng:** Trong bảng `thanh_toan`, cột `don_vi` có 67 dòng của đối tác `HK02` ghi `don_vi = 'nghin_VND'` thay vì `'VND'`, trong khi `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng trực tiếp `SUM(so_tien)` mà không kiểm tra hay quy đổi theo cột `don_vi`. Truy vấn kiểm chứng: `SELECT don_vi, COUNT(*) AS so_dong, SUM(so_tien) AS tong_tien FROM thanh_toan GROUP BY don_vi;`
- **So với lineage tự động (`lineage-tu-dong.md`):** Lineage vẽ tay có thêm cạnh `su_kien_ung_dung --> chuyen_di` (do ứng dụng đặt xe ghi trực tiếp, không nằm trong thư mục SQL nên `scripts/lineage.py` không tự quét thấy).
