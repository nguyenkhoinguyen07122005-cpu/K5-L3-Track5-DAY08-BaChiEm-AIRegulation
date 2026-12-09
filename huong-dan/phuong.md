# Ngày 8 · Hướng dẫn cho chị Phương (@daothithuphuong-1801)

Ba lượt: **3, 6, 9**. Đọc trước `huong-dan/chung.md` (thứ tự, cách clone, năm thao tác mỗi lượt, quy tắc, bốn câu hỏi xếp bậc).
Chỉ bắt đầu khi người trước nhắn "đã push lượt N".

## Lượt 3 · Chu trình 3 · NIST AI RMF (`ngay-08/nist.csv`)

Đọc `du-lieu/hoat-dong-nist.csv` (N1–N8). Mỗi dòng điền `chuc_nang` và `ly_do` (một câu).

| Mã | Chức năng | Câu hỏi để nhận ra |
|---|---|---|
| `GOVERN` | Chính sách, vai trò, văn hóa | Hoạt động này đặt **luật chơi chung**, ai có quyền gì, hay xây năng lực con người? |
| `MAP` | Bối cảnh, người bị ảnh hưởng | Hoạt động này **mô tả** hệ thống dùng ở đâu, cho ai, giới hạn gì, **trước khi** đo? |
| `MEASURE` | Đo, kiểm thử | Hoạt động này **tạo ra con số** hay phát hiện lỗi bằng thử nghiệm? |
| `MANAGE` | Ưu tiên, xử lý, ứng phó | Hoạt động này **quyết định làm gì** khi đã biết rủi ro, hay chuẩn bị ứng phó? |

- [ ] Mỗi lý do nói **động từ chính** của hoạt động (ban hành, lập danh mục, đo, quyết định, đào tạo, mô tả, tấn công thử, lập kế hoạch ứng phó) khớp với chức năng nào
- [ ] `python scripts/kiem_nist.py`: đạt khi in đủ **bốn chức năng**, không còn ✗
- [ ] `git add ngay-08/nist.csv` → `git commit -m "Luot 3: Chu trinh 3 NIST AI RMF (Phuong)"` → `git push`

## Lượt 6 · Lab 8 bước 5 · Hai ca biên (`ngay-08/tranh-luan.md`)

Hai ca: **U02 SafeScore** và **U06 Phát hiện gian lận**. Câu hỏi: có phải rủi ro cao theo EU AI Act không? Ca biên **chấm theo lập luận**, không theo đáp án.

Trước khi viết: `git pull`, xem `ngay-08/ma-tran.csv` dòng U02, U06 (bậc nhóm đã chọn ở lượt 4) và đọc `du-lieu/the-tinh-huong.csv`.

Mỗi ca 4 phần, mỗi phần 2–4 câu, **dẫn điều luật hoặc dòng trong tóm tắt**:
- [ ] **Lập luận xếp rủi ro cao:** điểm nào của Phụ lục III có thể áp dụng? Hệ thống ảnh hưởng gì tới người (thưởng, kỷ luật, tạm ngừng tài khoản, khóa tài khoản, giữ tiền)? Có lập hồ sơ (profiling) cá nhân không, và điều đó làm ngoại lệ Điều 6(3) ra sao?
- [ ] **Lập luận không xếp rủi ro cao:** có ngoại lệ nào trong chính điểm đó (ví dụ phần "trừ" của điểm 5(b))? Điều 6(3) có áp dụng không (việc thủ tục hẹp, việc chuẩn bị, con người quyết định cuối)? Tài xế có phải "người lao động" theo nghĩa điểm 4 không?
- [ ] **Kết luận của nhóm:** chọn một phía và **nêu rõ giả định** (ví dụ: "giả định tài xế được coi là người lao động", "giả định không có người xem trước khi khóa tài khoản"). Kết luận nên khớp với bậc trong `ma-tran.csv`; nếu nhóm đổi ý, nhắn Nguyên để sửa ma trận
- [ ] **Câu hỏi cho Pháp chế:** câu hỏi **cụ thể** mà nếu trả lời khác thì kết luận đổi (ví dụ dạng: "Tài xế công nghệ ở Ba Lan có được coi là … theo Phụ lục III điểm … không?")
- [ ] Xóa hết `…`
- [ ] `python -m labkit`: dòng `tranh-luan.md` không còn ✗
- [ ] `git add ngay-08/tranh-luan.md` → `git commit -m "Luot 6: Lab 8 hai ca bien (Phuong)"` → `git push`

## Lượt 9 · Capstone · Charter (`capstone/van-hanh/charter-v0.md`)

- [ ] `git pull`; nếu nhóm có Charter ở fork Ngày 7 (mục "Quản trị AI" đã điền), chép các mục đã điền sang file này (dòng đầu file dặn)
- [ ] Tìm `## Tuân thủ pháp luật về AI`, **xóa dòng "Điền ở Ngày 8."**, viết 5 gạch đầu dòng theo khung ngay bên dưới:
  1. Thị trường CaseCo hoạt động (Việt Nam; chuẩn bị Ba Lan) và luật áp dụng ở mỗi nơi
  2. Số hệ thống rủi ro cao theo từng luật, hệ thống nào hai luật xếp khác nhau: đếm từ `capstone/khung-ai/xep-loai-rui-ro.csv` (Sang làm ở lượt 8); `python scripts/kiem_xep_loai.py` in sẵn số hệ thống rủi ro cao
  3. Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, ai ký hồ sơ phân loại (chức danh; Luật 134 Điều 10 giao việc tự phân loại cho nhà cung cấp)
  4. Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (mã nghĩa vụ + mốc, ví dụ dạng "trước 2/12/2027 cho hệ thống thuộc Phụ lục III")
  5. Khung quản lý dùng để tổ chức tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn
- [ ] Thay mọi `<link …>` bằng link thật, ví dụ `[xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv)`. labkit báo lỗi nếu còn `…`, `<...>` hoặc `<link `
- [ ] `python -m labkit --capstone`: đạt khi in **Sẵn sàng nộp cả phần capstone**
- [ ] `git add capstone/van-hanh/charter-v0.md` → `git commit -m "Luot 9: Charter tuan thu phap luat ve AI (Phuong)"` → `git push`
- [ ] Nhắn nhóm: "đã push lượt 9, mọi người điền INDIVIDUAL và nộp link"

## Cuối cùng
`git pull`, điền mục INDIVIDUAL của chị trong `TEAM.md`, commit "TEAM: muc INDIVIDUAL (Phuong)", push, nộp link fork trên LMS.
