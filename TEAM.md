# TEAM · Track 5 · Day 03

- **Tên nhóm:** TheFirstTable
- **Lớp:** K5-L3-Track5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @vinhnk2753-blip | Nguyễn Khánh Vinh | 2A202603390 | Kỹ thuật | Chạy pipeline (`tao_du_lieu.py`, `chay_pipeline.py`), lần ngược 5 bước SQL & truy vấn SQLite, chạy lineage tự động (`lineage.py --tac-dong`, `--ghi`), trả lời 4 câu hỏi kỹ thuật, rà soát CDE và chạy `labkit` |
| 2 | @VOX304 | Võ Công Minh | 2A202603520 | Nghiệp vụ | |
| 3 | @dpduc313 | Đậu Phúc Đức | 2A202603580 | Nghiệp vụ | Soạn 6 thuật ngữ bổ sung trong `capstone/thuat-ngu.md`, điền mục Glossary & catalog của `capstone/van-hanh/charter-v0.md`, rà lại văn phong các file `ngay-03/` |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup | | | | |
| Ca 3 · Target Canada | | | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @vinhnk2753-blip

- **Phần tôi đã đóng góp:** Phụ trách mảng **kỹ thuật** trong Lab 3: kiểm tra môi trường (`check_setup.py`), tạo dữ liệu giả lập và chạy pipeline (`scripts/tao_du_lieu.py`, `scripts/chay_pipeline.py`), chạy phân tích tác động và sinh lineage tự động (`scripts/lineage.py --tac-dong thanh_toan` và `--ghi` ra `capstone/catalog/lineage-tu-dong.md`). Lần ngược 5 tệp `du-lieu/sql/01–05*.sql` và truy vấn trực tiếp `caseco.sqlite` để chứng minh `doanh_nghiep` tuần `2026-11-16` (−18,4%, chuyến `205 → 172`) là dao động thật, còn `doi_tac` tuần `2026-11-23` (−18,9%) là lỗi dữ liệu do 67 dòng của đối tác `HK02` trong `thanh_toan` ghi `don_vi = 'nghin_VND'` bị cộng thẳng tại `03_doanh_thu_theo_kenh.sql` (làm thiếu `9.015.975` đồng, khiến ngân sách kênh đối tác bị cắt oan từ `25,5%` xuống `21,4%`). Hoàn thiện 4 câu hỏi kỹ thuật và kết luận trong `ngay-03/lab-catalog.md`, ghi nhận khác biệt giữa lineage vẽ tay và lineage tự động (cạnh ngoài SQL `su_kien_ung_dung → chuyen_di`), chuẩn hóa tên cột CDE trong `capstone/catalog/README.md` theo đúng schema thực tế và chạy kiểm tra tự động `python -m labkit`.
- **Điều tôi học được:** Một pipeline SQL chạy không báo lỗi cú pháp vẫn có thể tạo ra sai lệch nghiêm trọng nếu thiếu kiểm soát metadata và đơn vị dữ liệu; mọi kết luận phân tích phải truy được về bằng chứng cụ thể (bảng, cột, dòng SQL). Đồng thời, công cụ lineage tự động rất hữu ích để khoanh vùng nhanh các bảng hạ lưu nhưng không thấy được bước ngoài tầng SQL (`su_kien_ung_dung → chuyen_di`), vì vậy mảng kỹ thuật và nghiệp vụ cần phối hợp qua Glossary đủ 3 thành phần, Catalog phân rõ Owner nghiệp vụ vs Custodian kỹ thuật và Data Contract có ngưỡng số kiểm tra được để chặn lỗi ngay từ đầu nguồn.

### @dpduc313

- **Phần tôi đã đóng góp:** Soạn 6 thuật ngữ bổ sung trong `capstone/thuat-ngu.md` (Giá cước, Kênh đặt xe, Chuyến hủy, Hoàn tiền, Biến động doanh thu tuần, Tỷ lệ ngân sách theo kênh), mỗi thuật ngữ dẫn về một cột hoặc một file SQL. Điền mục Glossary & catalog của charter. Chạy lại pipeline và lineage để kiểm kết quả của mảng kỹ thuật.
- **Điều tôi học được:**

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
