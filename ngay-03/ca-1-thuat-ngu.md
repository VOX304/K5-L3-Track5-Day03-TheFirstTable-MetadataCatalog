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

- Hệ thống của PHE không nhập sai dòng dữ liệu nào. Vấn đề nằm ở định nghĩa. Định nghĩa không có cửa sổ thời gian, nên con số không còn hợp với mục đích sử dụng.
- Dashboard cũng thiếu metadata nghiệp vụ giải thích cách đếm. Đây vẫn là vấn đề chất lượng dữ liệu về ngữ nghĩa, vì con số không hợp mục đích sử dụng và không nhất quán giữa Anh với Scotland.

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Người ký là lãnh đạo chuyên môn thống kê cấp liên vùng, người chịu trách nhiệm về chỉ số được công bố. Ở CaseCo, chức danh tương ứng cho thuật ngữ dùng chung nhiều khối là Chủ tịch hội đồng dữ liệu.
- Người ký không phải đội dữ liệu hay Data Engineering. Đội dữ liệu là custodian, vận hành hệ thống kỹ thuật, và không có quyền quyết định chính sách hay ý nghĩa nghiệp vụ của chỉ số.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: chuyến hoàn thành là chuyến tài xế bấm "kết thúc chuyến" trong kỳ báo cáo theo ngày hoặc tuần, tính theo giờ Việt Nam. Nguồn là bảng `chuyen_di`, lấy các dòng có `trang_thai = 'hoan_thanh'` và có `ket_thuc_luc`.
- Con số và lý do: định nghĩa của nhóm cho ra 5.083 chuyến, đúng con số của Vận hành trong `dinh-nghia-a.sql`. Tài chính đếm 4.894 thanh toán thành công, trừ hoàn tiền trong 7 ngày, theo `dinh-nghia-b.sql`. Marketing đếm 5.247 lượt đặt không bị hủy trong 2 phút đầu, theo `dinh-nghia-c.sql`. Không con số nào sai dữ liệu. Ba con số khác nhau vì ba khối đo ba sự kiện khác nhau, trên ba khoảng thời gian và ba nguồn khác nhau. Nhóm đề xuất đặt tên riêng cho chỉ số của Tài chính là `Chuyến hoàn tất thanh toán` và của Marketing là `Chuyến đặt hợp lệ`.
