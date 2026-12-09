# Ngày 8 · Hướng dẫn cho Nguyên (@nguyenkhoinguyen07122005-cpu)

Ba lượt: **1, 4, 7**. Đọc trước `huong-dan/chung.md` (thứ tự, quy tắc, bốn câu hỏi xếp bậc).

## Lượt 0 · Chuẩn bị fork (trước lượt 1)

1. ✓ Đã fork: https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY08-BaChiEm-AIRegulation
2. Settings → Collaborators: mời `ngocsangnguyen` và `daothithuphuong-1801`.
3. Clone, chép `TEAM.md` và thư mục `huong-dan/` vào fork, commit "Luot 0", push.

## Lượt 1 · Chu trình 1 · Bậc EU (`ngay-08/bac-eu.csv`)

- [ ] `git pull`; đọc `du-lieu/tinh-huong-eu.csv` (E1–E6) và `du-lieu/eu-ai-act-tom-tat.md` (bảng bốn bậc, Phụ lục III, Điều 6(3))
- [ ] Mỗi dòng: `bac_eu` và `can_cu` (điều hoặc phụ lục cụ thể)
- Câu hỏi dẫn đường:
  - Tình huống có nằm trong danh sách hành vi bị cấm của Điều 5 không? Đọc kỹ **điều kiện** của từng hành vi (ví dụ "ở bối cảnh không liên quan", "ở nơi làm việc").
  - Nếu không bị cấm: mục đích thuộc điểm nào của Phụ lục III? Ghi đúng điểm, ví dụ dạng `Phụ lục III điểm …`.
  - Nếu không thuộc Phụ lục III: người dùng có đang tương tác với AI không (Điều 50)?
  - Không thuộc gì ở trên: bậc tối thiểu. Tóm tắt có ví dụ nào giống không?
- [ ] Chạy `python scripts/kiem_bac_eu.py`: đạt khi không còn ✗ và không còn `!` về căn cứ
- [ ] `git add ngay-08/bac-eu.csv` → `git commit -m "Luot 1: Chu trinh 1 bac EU (Nguyen)"` → `git push`

## Lượt 4 · Lab 8 bước 1–2 · Vai và bậc EU (`ngay-08/ma-tran.csv`)

Chỉ điền 4 cột: `vai_caseco`, `bac_eu`, `can_cu_eu` cho U01–U10. Sáu cột còn lại để `…` cho Sang (lượt 5). Script sẽ còn ✗ "còn trống" ở các cột đó: bình thường.

**Bước 1 · Vai (8′).** Đọc `du-lieu/the-tinh-huong.csv`: cột `ai_xay_dung`, `ai_dung`, `thi_truong`.
- Nhà cung cấp: xây và đưa hệ thống vào sử dụng **dưới tên mình**. Bên triển khai: **dùng** hệ thống của người khác. Có thể là cả hai.
- Với mỗi thẻ: ai xây? CaseCo có tự dùng không? Có bán hoặc cho người khác dùng không?
- Rubric nhắc riêng 3 thẻ (FaceCheck, Robotaxi, quảng cáo): ai xây các hệ thống đó?
- Thẻ U03 (chatbot trên mô hình của bên thứ ba): CaseCo tích hợp rồi đưa ra cho khách dưới tên ai?

**Bước 2 · Bậc EU (10′).** Bốn câu hỏi trong `chung.md`, theo thứ tự.
- Cột `thi_truong` chỉ có `VN`: EU AI Act có áp dụng không? (Script báo `!` "thẻ chỉ dùng ở Việt Nam" nếu xếp bậc EU cho thẻ chỉ ở VN.)
- Thẻ có camera suy luận cảm xúc người lao động: đọc lại Điều 5 trong tóm tắt.
- Thẻ đối chiếu khuôn mặt 1:1: đọc mục "Sinh trắc học: xác minh khác nhận dạng".
- Thẻ tuyển dụng, chấm điểm hiệu suất tài xế: đọc Phụ lục III điểm 4, cả (a) và (b). Có ngoại lệ Điều 6(3) không, và ngoại lệ có bị loại khi có profiling không?
- Thẻ chấm điểm tín dụng, phát hiện gian lận: đọc Phụ lục III điểm 5(b), chú ý phần "**trừ**".
- Video quảng cáo có "người" trông như thật: Điều 50 khoản nào?
- U02 và U06 là **ca biên**: chọn một bậc, ghi căn cứ, và ghi lại lập luận của nhóm cho Phương dùng ở lượt 6.
- [ ] Chạy `python scripts/kiem_ma_tran.py`. Vì `muc_vn`, `quyet_dinh` còn trống, script chỉ báo ✗ "còn trống" và **chưa kiểm căn cứ** ở lượt này. Tự soát theo luật của script:
  - `CAM` thì `can_cu_eu` phải có chữ `Điều 5`; `CAO` phải có `Phụ lục III`, `Phụ lục I` hoặc `Điều 6`; `MINH_BACH` phải có `Điều 50`
  - Script cảnh báo khi thẻ chỉ có `VN` ở `thi_truong` mà vẫn xếp bậc EU, và khi thẻ có `EU` mà xếp `NGOAI_PHAM_VI`
  - Sau lượt 5, nếu Sang thấy `!` về cột EU, hai người cùng sửa
- [ ] `git add ngay-08/ma-tran.csv` → `git commit -m "Luot 4: Lab 8 buoc 1-2 vai va bac EU (Nguyen)"` → `git push`

## Lượt 7 · Lab 8 bước 6 · Ghi chép (`ngay-08/lab-8.md`)

- [ ] `git pull`; chạy `python scripts/kiem_ma_tran.py` rồi mở `ket-qua/ma-tran-nghia-vu.md`, mục **Hai luật xếp rất khác nhau**
- [ ] Dòng đầu: Nhóm BaChiEm, 3 tên GitHub
- [ ] Ba câu, mỗi câu **dẫn ví dụ từ ma trận** (mã thẻ, bậc, mức, mã nghĩa vụ):
  1. Hệ thống nào hai luật xếp khác nhau nhiều nhất, vì sao hai luật khác nhau ở chỗ đó?
  2. CaseCo đóng vai gì với FaceCheck và Robotaxi, điều đó đổi nghĩa vụ thế nào?
  3. Chỉ được làm **một** nghĩa vụ trước 2/12/2027 cho DriverFast thì chọn mã nào, vì sao?
- [ ] Mục "Câu hỏi mang sang Ngày 9": xóa `…`, viết ý của nhóm
- [ ] **Bắt buộc (RULES.md):** thêm mục "Nguồn sử dụng trợ lý AI": nhóm dùng trợ lý AI (Claude) để lập phân công và hướng dẫn quy trình; mọi bậc, mức, điều luật do nhóm tự xếp và kiểm lại với hai bản tóm tắt
- [ ] Chạy `python -m labkit`: đạt khi in **Sẵn sàng nộp** (capstone chưa làm là bình thường)
- [ ] `git add ngay-08/lab-8.md ket-qua/ma-tran-nghia-vu.md` → `git commit -m "Luot 7: Lab 8 ghi chep (Nguyen)"` → `git push`

## Mở rộng (tùy chọn, không tính điểm)

`ngay-08/su-co.csv` (4 thẻ sự cố), `python scripts/kiem_su_co.py`. Gợi ý của đề: Điều 3(49), 3(61), Điều 73(2)–(4); K4 thêm Điều 12 Luật 134 và Điều 19 NĐ 142. Bản tóm tắt không có các khoản này: phải tra văn bản gốc, không đoán.
