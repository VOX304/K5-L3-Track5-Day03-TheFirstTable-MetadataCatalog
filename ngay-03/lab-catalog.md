# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** NhomFirstTable
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | Võ Công Minh - 2A202603520 - @VOX304, Đậu Phúc Đức - 2A202603580 - @@Dpduc313 |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | Nguyễn Khánh Vinh - 2A202603390 - @vinhnk2753-blip |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có **2 kênh** có một tuần giảm khoảng 18–19% trên `dashboard_doanh_thu`: (1) `doanh_nghiep` tuần `2026-11-16` giảm **−18,4%** (doanh thu từ `30.393.000` xuống `24.801.000` đồng, số chuyến giảm từ `205` xuống `172`); (2) `doi_tac` tuần `2026-11-23` giảm **−18,9%** (doanh thu từ `42.556.000` xuống `34.519.025` đồng, dù số chuyến tăng từ `280` lên `294`).
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Chạy `python scripts/lineage.py --tac-dong thanh_toan` cho thấy **4 bảng** phía sau bị ảnh hưởng theo chuỗi: `stg_thanh_toan` → `doanh_thu_theo_kenh` → `dashboard_doanh_thu` → `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - `doanh_nghiep` tuần `2026-11-16` (−18,4%) là **dao động thật**: toàn bộ giao dịch đều ghi `don_vi = 'VND'`, số chuyến giảm tương ứng (`205 → 172`), doanh thu bình quân/chuyến ổn định (~`148.259 → 144.192` đồng).
   - `doi_tac` tuần `2026-11-23` (−18,9%) là **lỗi dữ liệu**: số chuyến tăng (`280 → 294`) nhưng doanh thu tụt còn `34.519.025` đồng. **Bằng chứng:** trong bảng `thanh_toan`, cột `don_vi` có **67 dòng** `trang_thai = 'thanh_cong'` của đối tác `HK02` từ `2026-11-23 07:10:26` đến `2026-11-29 21:29:05` ghi `don_vi = 'nghin_VND'` (tổng `so_tien = 9.025` thay vì `9.025.000` đồng; ví dụ `CD004201` có `chuyen_di.gia_cuoc_vnd = 102.000` nhưng `thanh_toan.so_tien = 102`, `don_vi = 'nghin_VND'`). Bước `02_stg_thanh_toan.sql` giữ nguyên `so_tien` và `don_vi` không chuẩn hóa; bước `03_doanh_thu_theo_kenh.sql` (dòng 7) chạy `COALESCE(SUM(t.so_tien), 0) AS doanh_thu_vnd` mà không kiểm tra `t.don_vi`, làm thiếu `9.015.975` đồng (doanh thu đúng phải là `43.535.000` đồng, tăng `+2,3%`, tỷ lệ ngân sách `doi_tac` đúng là `25,5%` thay vì `21,4%`). Truy vấn kiểm chứng: `SELECT doi_tac_id, don_vi, COUNT(*) AS so_dong, SUM(so_tien) AS tong_tien FROM thanh_toan WHERE trang_thai = 'thanh_cong' GROUP BY doi_tac_id, don_vi;`
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Kết quả chạy `du-lieu/sql/phan-tich/` giai đoạn `2026-11-02` đến `2026-11-29`: **5.083** (Định nghĩa A · Vận hành: `dinh-nghia-a.sql`, tài xế bấm kết thúc chuyến trên `chuyen_di`); **4.894** (Định nghĩa B · Tài chính: `dinh-nghia-b.sql`, thanh toán thành công, trừ hoàn tiền trong 7 ngày trên `thanh_toan`); **5.247** (Định nghĩa C · Marketing: `dinh-nghia-c.sql`, lượt đặt không bị hủy trong 2 phút đầu trên `su_kien_ung_dung`).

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

- **Kết luận CaseCo:** Không cắt ngân sách Marketing theo số liệu dashboard lỗi. Chỉ `doanh_nghiep` tuần `2026-11-16` (−18,4%) là dao động thật; `doi_tac` tuần `2026-11-23` (−18,9%) là lỗi đơn vị tiền (`67` dòng `HK02` ghi `nghin_VND` cộng thẳng vào `VND` ở `03_doanh_thu_theo_kenh.sql`, thiếu `9.015.975` đồng; doanh thu thật là `43.535.000` đồng, `+2,3%`, tỷ lệ ngân sách đúng là `25,5%`).
- **Bài học cốt lõi:** (1) Pipeline SQL chạy không lỗi không đảm bảo dữ liệu đúng ngữ nghĩa — mọi kết luận phải có bằng chứng truy được tới bảng, cột, dòng SQL; (2) Công cụ lineage tự động không thấy bước ngoài SQL (`su_kien_ung_dung → chuyen_di`), cần kết hợp lineage vẽ tay; (3) Cần tách rõ tên thuật ngữ đủ 3 thành phần (`5.083` / `4.894` / `5.247`), phân rõ Owner nghiệp vụ vs Custodian kỹ thuật trong Catalog, đặt luật survivorship theo từng trường cho Golden Record và chặn lỗi đầu nguồn bằng Data Contract có đơn vị, ngưỡng số và số ngày báo trước.
