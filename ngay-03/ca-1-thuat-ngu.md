# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** 
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Số ca tử vong ở người từng có kết quả xét nghiệm COVID-19 dương tính, không giới hạn khoảng thời gian kể từ ngày dương tính, tổng hợp từ dữ liệu kết quả xét nghiệm và hồ sơ tử vong. |
| B · 28 ngày | Số ca tử vong ở người có kết quả xét nghiệm COVID-19 dương tính xảy ra trong vòng 28 ngày kể từ ngày lấy mẫu dương tính đầu tiên, tổng hợp từ dữ liệu kết quả xét nghiệm và hồ sơ tử vong. |
| C · 60 ngày | Số ca tử vong ở người có kết quả xét nghiệm COVID-19 dương tính xảy ra trong vòng 60 ngày kể từ ngày lấy mẫu dương tính đầu tiên hoặc lâu hơn nếu giấy chứng tử ghi nhận COVID-19, tổng hợp từ dữ liệu kết quả xét nghiệm, hồ sơ tử vong và giấy chứng tử. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Hệ thống của PHE không nhập sai dòng dữ liệu nào; vấn đề nằm ở **định nghĩa đo lường không còn phù hợp với mục đích sử dụng** (không có cửa sổ thời gian) và thiếu metadata nghiệp vụ rõ ràng trên dashboard. Đây vẫn là vấn đề chất lượng dữ liệu về mặt ngữ nghĩa (*fitness for use*) và tính nhất quán giữa Anh với Scotland.

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Chức danh người ký phải là lãnh đạo chuyên môn/thống kê cấp liên vùng chịu trách nhiệm về chỉ số công bố (tương ứng ở doanh nghiệp/CaseCo là **Chủ tịch hội đồng dữ liệu** cho thuật ngữ dùng chung đa khối), không phải đội dữ liệu/Data Engineering vì đội dữ liệu chỉ là custodian vận hành kỹ thuật, không có thẩm quyền quyết định chính sách và ý nghĩa nghiệp vụ.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: Là chuyến đi được tài xế bấm "kết thúc chuyến" (`trang_thai = 'hoan_thanh'`, có `ket_thuc_luc`) trong kỳ báo cáo theo ngày/tuần (giờ Việt Nam), tổng hợp từ bảng dữ liệu chuyến đi (`chuyen_di`).
- Con số và lý do: Định nghĩa này cho ra **5.083** chuyến (Vận hành, `dinh-nghia-a.sql`). Ba con số `5.083` (Vận hành), `4.894` (Tài chính — thanh toán thành công trừ hoàn tiền 7 ngày, `dinh-nghia-b.sql`) và `5.247` (Marketing — không hủy trong 2 phút đầu, `dinh-nghia-c.sql`) đều không sai dữ liệu mà khác nhau do đo 3 sự kiện, 3 khoảng thời gian và 3 nguồn dữ liệu khác nhau; giải pháp là tách tên riêng cho chỉ số của Tài chính (`Chuyến hoàn tất thanh toán`) và Marketing (`Chuyến đặt hợp lệ`).
