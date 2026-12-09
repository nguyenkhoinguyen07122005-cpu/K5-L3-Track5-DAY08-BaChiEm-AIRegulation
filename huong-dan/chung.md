# Ngày 8 · Phân công và quy trình chung · Nhóm BaChiEm

> File tạm để nhóm làm bài; xóa trước khi nộp (giống Ngày 7). Hướng dẫn **cách làm** và câu hỏi dẫn đường, **không có đáp án**.
> Xếp bậc, mức nào là phán đoán của nhóm, phải dẫn điều luật hoặc dòng danh mục lấy từ `du-lieu/eu-ai-act-tom-tat.md`,
> `du-lieu/luat-ai-vn-tom-tat.md` hoặc văn bản gốc. Không đoán số điều.

## Thứ tự 9 lượt (xoay vòng Nguyên → Sang → Phương)

| Lượt | Người gõ + commit | Đọc | Chạy | Việc | File |
|---:|---|---|---|---|---|
| 1 | **Nguyên** | Sang | Phương | Chu trình 1 · Bậc EU cho 6 tình huống | `ngay-08/bac-eu.csv` |
| 2 | **Sang** | Phương | Nguyên | Chu trình 2 · 3 hệ thống theo hai luật | `ngay-08/so-sanh.csv` |
| 3 | **Phương** | Nguyên | Sang | Chu trình 3 · 8 hoạt động vào NIST AI RMF | `ngay-08/nist.csv` |
| 4 | **Nguyên** | Sang | Phương | Lab 8 bước 1–2 · Vai, bậc EU cho 10 thẻ | `ngay-08/ma-tran.csv` (4 cột đầu) |
| 5 | **Sang** | Phương | Nguyên | Lab 8 bước 3–4 · Mức VN, nghĩa vụ, quyết định | `ngay-08/ma-tran.csv` (6 cột còn lại), `ket-qua/ma-tran-nghia-vu.md` |
| 6 | **Phương** | Nguyên | Sang | Lab 8 bước 5 · Hai ca biên | `ngay-08/tranh-luan.md` |
| 7 | **Nguyên** | Sang | Phương | Lab 8 bước 6 · Ghi chép, tự kiểm | `ngay-08/lab-8.md` |
| 8 | **Sang** | Phương | Nguyên | Capstone · Xếp loại rủi ro danh mục AI | `capstone/khung-ai/xep-loai-rui-ro.csv` (+ `danh-muc-ai.csv`) |
| 9 | **Phương** | Nguyên | Sang | Capstone · Mục "Tuân thủ pháp luật về AI" | `capstone/van-hanh/charter-v0.md` |

Sau lượt 9: mỗi người tự điền mục INDIVIDUAL của mình trong `TEAM.md`, commit, push, nộp link fork trên LMS.

## Chuẩn bị (một lần)

Máy đã cài Git, Python, VS Code từ Ngày 7 thì bỏ qua phần cài. Mỗi người:

```powershell
cd $HOME\Documents
```

```powershell
git clone https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY08-BaChiEm-AIRegulation.git
```

```powershell
cd K5-L3-Track5-DAY08-BaChiEm-AIRegulation; $env:PYTHONUTF8 = "1"; python check_setup.py
```

Phải thấy `Sẵn sàng`. `git config user.name` và `user.email` đã đặt ở Ngày 7 thì Git nhớ (nếu đặt bằng `--global`); nếu chưa,
đặt lại như Ngày 7. Email phải là email đã thêm vào tài khoản GitHub, nếu không commit không hiện tên mình.

## Năm thao tác mỗi lượt

```powershell
cd $HOME\Documents\K5-L3-Track5-DAY08-BaChiEm-AIRegulation; $env:PYTHONUTF8 = "1"
```

1. `git pull` (lấy bài người trước)
2. `code <file>` để sửa (VS Code, không dùng Excel)
3. Chạy script của lượt tới khi **không còn ✗**; đọc mọi `!`
4. `git add <file của lượt>` rồi `git commit -m "Luot N: <noi dung> (<ten>)"`
5. `git push`, nhắn nhóm "đã push lượt N"

`git push` báo `rejected` thì `git pull` rồi push lại. `git pull` báo conflict thì dừng, nhắn Nguyên.

## Quy tắc khi sửa

- Xóa hết `…` ở ô mình điền. Ô có dấu phẩy bọc trong `"…"`. Nhiều giá trị nối bằng `;`.
- Mã chép đúng:
  - `bac_eu`: `CAM`, `CAO`, `MINH_BACH`, `TOI_THIEU`, `NGOAI_PHAM_VI`
  - `muc_vn`: `CAO`, `TRUNG_BINH`, `THAP`, `CAM`
  - `vai`, `vai_caseco`: `NHA_CUNG_CAP`, `BEN_TRIEN_KHAI`, `CA_HAI`
  - `quyet_dinh`: `TIEP_TUC`, `TIEP_TUC_CO_DIEU_KIEN`, `DUNG`
  - `chuc_nang`: `GOVERN`, `MAP`, `MEASURE`, `MANAGE`
  - Mã nghĩa vụ: cột `ma` của `du-lieu/nghia-vu.csv` (ví dụ dạng `EU-RM;EU-HO`)
- **Căn cứ phải nhắc điều luật**: ví dụ dạng `Phụ lục III điểm 4(a)`, `Điều 50(1)`, `Điều 5`, `QĐ 33/2026: <lĩnh vực>`. Script báo `!` nếu căn cứ chung chung.
- Owner là chức danh nghiệp vụ, không phải IT hay Data Engineering.
- Hệ thống xếp `CAM` thì `quyet_dinh` bắt buộc là `DUNG`.
- Không sửa `du-lieu/`. Chỗ chưa chắc: ghi thành câu hỏi cho Pháp chế, không đoán.
- Điều luật nào do trợ lý AI đưa ra: kiểm lại với bản tóm tắt và ghi nguồn trong `ngay-08/lab-8.md` (RULES.md).

## Bốn câu hỏi để xếp một hệ thống (handout 20)

1. **Có dùng ở EU không?** Không đưa ra thị trường EU và đầu ra không dùng ở EU → `NGOAI_PHAM_VI`.
2. **Có thuộc hành vi bị cấm không?** Điều 5 (EU), Điều 7 (Việt Nam).
3. **Mục đích có nằm trong Phụ lục III (EU) hay danh mục QĐ 33/2026 (VN) không?** Đọc đúng điểm, đúng lĩnh vực; xem cả ngoại lệ Điều 6(3) và ngoại lệ trong từng điểm.
4. **Người dùng có thể không biết đang tương tác với AI hay nội dung do AI tạo không?** EU: Điều 50. VN: mức trung bình.

Đi **đúng thứ tự 1 → 4**. Câu 1 trả lời "không" thì dừng ở `NGOAI_PHAM_VI` (EU). Câu 2–4: dừng ở câu đầu tiên trả lời "có".
Không câu nào "có" thì là bậc thấp nhất (`TOI_THIEU` ở EU, `THAP` ở VN). Ghi căn cứ cho đúng câu đã dừng.
