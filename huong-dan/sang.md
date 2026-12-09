# Ngày 8 · Hướng dẫn cho chị Sang (@ngocsangnguyen)

Ba lượt: **2, 5, 8**. Đọc trước `huong-dan/chung.md` (thứ tự, cách clone, năm thao tác mỗi lượt, quy tắc, bốn câu hỏi xếp bậc).
Chỉ bắt đầu khi người trước nhắn "đã push lượt N".

## Lượt 2 · Chu trình 2 · Hai luật (`ngay-08/so-sanh.csv`)

Đọc `du-lieu/he-thong-so-sanh.csv` (S1–S3), `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md`, `du-lieu/nghia-vu.csv`.
Đề giả sử S1–S3 **triển khai ở cả Việt Nam và EU**, tổ chức tự xây, tự dùng.

- [ ] `vai`: tổ chức tự xây, tự dùng thì vai nào trong 3 mã?
- [ ] `bac_eu` + `can_cu_eu`: theo bốn câu hỏi trong `chung.md`. Căn cứ nhắc điều hoặc phụ lục (`CAO` cần `Phụ lục III …`, `MINH_BACH` cần `Điều 50`)
- [ ] `muc_vn` + `can_cu_vn`: `CAO` chỉ khi thuộc **lĩnh vực trong QĐ 33/2026** (ghi `QĐ 33/2026: <lĩnh vực>`); `TRUNG_BINH` khi người dùng có thể không biết là AI (ghi `Điều 9` hoặc `NĐ 142`); còn lại `THAP`
- [ ] `nghia_vu_eu`, `nghia_vu_vn`: **ba mã quan trọng nhất** mỗi luật, lấy từ cột `ma` của `nghia-vu.csv`, khớp cột `ap_dung` (bậc) và `vai`
- Câu hỏi dẫn đường:
  - S1: quyết định cho vay tự động, không có người xem. Phụ lục III điểm nào? QĐ 33/2026 có lĩnh vực nào nói về cấp tín dụng tự động không?
  - S2: tài xế có biết đang nói chuyện với AI không? Đây là chatbot hay hệ thống quyết định về người?
  - S3: dự báo nhu cầu, "không quyết định về một người cụ thể". Có nằm trong Phụ lục III hay danh mục không?
- [ ] `python scripts/kiem_so_sanh.py`: đạt khi không còn ✗. Mỗi `!` "mới có … nghĩa vụ" hoặc "thiếu nghĩa vụ tối thiểu": nhóm xem lại và quyết định có thêm mã không
- [ ] `git add ngay-08/so-sanh.csv` → `git commit -m "Luot 2: Chu trinh 2 hai luat (Sang)"` → `git push`

## Lượt 5 · Lab 8 bước 3–4 · Mức VN, nghĩa vụ, quyết định (`ngay-08/ma-tran.csv`)

Nguyên đã điền `vai_caseco`, `bac_eu`, `can_cu_eu`. Chị điền 6 cột còn lại cho U01–U10.

**Bước 3 · Mức Việt Nam (10′)** · `muc_vn`, `can_cu_vn`
- Đọc bảng 6 lĩnh vực của QĐ 33/2026 trong `luat-ai-vn-tom-tat.md`. `CAO` chỉ khi thuộc lĩnh vực đó; căn cứ ghi `QĐ 33/2026: <lĩnh vực>`.
- Tóm tắt ghi rõ: "Tuyển dụng và quản lý người lao động **không có** trong danh mục hiện hành".
- Thẻ chỉ dùng ở EU (không dùng ở Việt Nam): Luật 134 có áp dụng không? Chọn mức nào và ghi lý do vào căn cứ.
- Ngân hàng dùng mô hình **tự động** quyết định cho vay; xe **tự lái mức cao**: đối chiếu đúng dòng ví dụ trong bảng QĐ 33/2026.
- Video có "người" trông như thật, chatbot: người xem/người dùng có biết là AI không (mức trung bình, căn cứ `Điều 9` hoặc `NĐ 142`)?
- Có thẻ nào thuộc hành vi bị nghiêm cấm ở Điều 7 không? Đọc 4 ví dụ của Điều 7 trong tóm tắt.

**Bước 4 · Nghĩa vụ và quyết định (10′)**
- `nghia_vu_eu`, `nghia_vu_vn`: mã trong `du-lieu/nghia-vu.csv` khớp **bậc** (cột `ap_dung`) và **vai** (cột `vai`). Script đòi tối thiểu:
  - EU `CAO` + nhà cung cấp: `EU-RM`, `EU-DG`, `EU-TD`, `EU-HO`, `EU-CA`; nhà cung cấp ngoài EU thêm `EU-AR` (rubric chấm riêng điểm này)
  - EU `CAO` + bên triển khai: `EU-D-USE`, `EU-D-HO`
  - EU `MINH_BACH`: ít nhất một mã `EU-T50-…` đúng vai
  - VN `CAO` + nhà cung cấp: `VN-PL`, `VN-CA`, `VN-HS`, `VN-HO`; bên triển khai: `VN-HO`
  - VN `TRUNG_BINH`: `VN-MB`
  - Vai `CA_HAI` thì phải đủ của **cả hai** vai
  - EU `CAM`, `TOI_THIEU`, `NGOAI_PHAM_VI`: thường để **trống** (xóa `…`, không ghi gì)
- `quyet_dinh`: `TIEP_TUC`, `TIEP_TUC_CO_DIEU_KIEN`, `DUNG`. Bậc `CAM` ở bất kỳ luật nào → `DUNG` (bắt buộc).
- `dieu_kien`: bắt buộc khi `TIEP_TUC_CO_DIEU_KIEN`. Viết điều kiện cụ thể: làm gì, trước mốc nào (xem bảng mốc thời gian EU, ví dụ 2/12/2027 cho Phụ lục III; VN có hạn chuyển tiếp 1/3/2027 và 1/9/2027).
- [ ] `python scripts/kiem_ma_tran.py`: đạt khi không còn ✗. Đọc mọi `!` (nếu `!` là về cột EU của Nguyên, nhắn Nguyên cùng sửa)
- [ ] Mở `ket-qua/ma-tran-nghia-vu.md`, đọc mục **Hai luật xếp rất khác nhau**; nhắn nhóm các thẻ trong mục đó (Phương và Nguyên cần cho lượt 6, 7)
- [ ] `git add ngay-08/ma-tran.csv ket-qua/ma-tran-nghia-vu.md` → `git commit -m "Luot 5: Lab 8 buoc 3-4 muc VN va nghia vu (Sang)"` → `git push`

## Lượt 8 · Capstone · Xếp loại rủi ro (`capstone/khung-ai/xep-loai-rui-ro.csv`)

**Trước tiên, nhóm quyết định dùng danh mục nào** (`capstone/khung-ai/README.md`):
- `danh-muc-ai.csv` trong repo Ngày 8 là **bản tham khảo của lớp**: A11 là FaceCheck.
- Danh mục của nhóm ở fork Ngày 7 khác: A11–A14 là 4 công cụ shadow, không có FaceCheck.
- README cho phép chép đè bằng danh mục của nhóm, rồi thêm dòng vào `xep-loai-rui-ro.csv` cho **mọi** hệ thống có `la_ai = CO`. Script đòi mọi dòng `la_ai = CO` trong danh mục đều có trong bảng xếp loại.
- Chọn một cách và ghi lý do trong `lab-8.md` hoặc hỏi giảng viên nếu phân vân.

Điền mỗi dòng:
- [ ] Giả định thị trường: CaseCo ở Việt Nam và **chuẩn bị mở dịch vụ ở Ba Lan**. Hệ thống chỉ dùng ở Việt Nam → `bac_eu = NGOAI_PHAM_VI`
- [ ] `bac_eu`, `muc_vn`: có thể đối chiếu thẻ tương ứng trong ma trận lượt 4–5 (ví dụ DriverFast, SafeScore, chatbot, gian lận, FaceCheck)
- [ ] `can_cu`: điều, phụ lục hoặc dòng danh mục **cho cả hai luật**
- [ ] `nghia_vu_chinh`: 1–5 mã quan trọng nhất, cách nhau `;`. Bắt buộc với hệ thống `CAO` ở ít nhất một luật
- [ ] `owner_tuan_thu`: chức danh nghiệp vụ (không phải IT, Data Engineering)
- [ ] `han`: dạng `2027-09` (năm-tháng); nên khớp mốc luật (Phụ lục III: 2/12/2027; VN chuyển tiếp: 1/3/2027 hoặc 1/9/2027)
- [ ] `python scripts/kiem_xep_loai.py`: đạt khi không còn ✗
- [ ] `git add capstone/khung-ai/xep-loai-rui-ro.csv capstone/khung-ai/danh-muc-ai.csv` → `git commit -m "Luot 8: Capstone xep loai rui ro (Sang)"` → `git push`

## Cuối cùng
`git pull`, điền mục INDIVIDUAL của chị trong `TEAM.md` (một việc đã làm, một điều học được), commit "TEAM: muc INDIVIDUAL (Sang)", push, nộp link fork trên LMS.
