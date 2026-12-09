# TEAM · Track 5 · Day 08

- **Tên nhóm**: BaChiEm
- **Lớp** L3 - Track 5
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi**: Nhóm onlyVSF

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @nguyenkhoinguyen07122005-cpu | Nguyễn Khôi Nguyên | 2A202603453 | Lượt 1 (Chu trình 1, bậc EU) · Lượt 4 (Lab 8 bước 1–2: vai, bậc EU trong ma trận) · Lượt 7 (Lab 8 bước 6: ghi chép lab-8.md) |
| 2 | @ngocsangnguyen | Nguyễn Ngọc Sang | 2A202603444 | Lượt 2 (Chu trình 2, so sánh hai luật) · Lượt 5 (Lab 8 bước 3–4: mức Việt Nam, nghĩa vụ, quyết định) · Lượt 8 (Capstone: xếp loại rủi ro) |
| 3 | @daothithuphuong-1801 | Đào Thị Thu Phương | 2A202603457 | Lượt 3 (Chu trình 3, NIST AI RMF) · Lượt 6 (Lab 8 bước 5: hai ca biên) · Lượt 9 (Capstone: mục Tuân thủ pháp luật về AI của Charter) |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen | @daothithuphuong-1801 |
| Chu trình 2 · Luật AI Việt Nam | @ngocsangnguyen | @daothithuphuong-1801 | @nguyenkhoinguyen07122005-cpu |
| Chu trình 3 · NIST AI RMF | @daothithuphuong-1801 | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen |
| Lab 8 | @nguyenkhoinguyen07122005-cpu (lượt 4, 7) · @ngocsangnguyen (lượt 5, 8) · @daothithuphuong-1801 (lượt 6, 9) | @ngocsangnguyen (lượt 4, 7) · @daothithuphuong-1801 (lượt 5, 8) · @nguyenkhoinguyen07122005-cpu (lượt 6, 9) | @daothithuphuong-1801 (lượt 4, 7) · @nguyenkhoinguyen07122005-cpu (lượt 5, 8) · @ngocsangnguyen (lượt 6, 9) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenkhoinguyen07122005-cpu

- Việc đã làm: Lập fork, phân công và hướng dẫn cho nhóm. Gõ và commit 3 lượt: lượt 1 xếp bậc EU cho 6 tình huống E1–E6 (2 CAM, 2 CAO, 1 MINH_BACH, 1 TOI_THIEU) có căn cứ Điều 5, Phụ lục III điểm 4(a), 5(b), Điều 50; lượt 4 xác định vai của CaseCo và bậc EU cho 10 thẻ, nhận ra CaseCo là bên triển khai với FaceCheck, Robotaxi, quảng cáo và xếp NGOAI_PHAM_VI (Điều 2) cho 3 hệ thống chỉ dùng ở Việt Nam; lượt 7 viết ghi chép lab-8.md (MoodCam EU CAM nhưng VN THAP, chọn EU-DG cho DriverFast dựa trên tỷ số duyệt 0,66 và 0,77).
- Điều học được: Qua bài tập, tôi hiểu rằng việc phân loại AI không chỉ dựa vào mức độ rủi ro mà còn phụ thuộc vào mục đích sử dụng và vai trò của từng bên. Tôi cũng học được cách đối chiếu tình huống thực tế với điều luật cụ thể để đưa ra kết luận có căn cứ.

### @ngocsangnguyen

- Việc đã làm: Phụ trách lượt 2 so sánh ba hệ thống S1–S3 theo hai luật; lượt 5 hoàn thiện mức Việt Nam, căn cứ, nghĩa vụ, quyết định và điều kiện cho 10 thẻ U01–U10; lượt 8 xếp loại 10 hệ thống trong danh mục Ngày 7 của nhóm, gồm bốn công cụ shadow A11–A14, xác định nghĩa vụ ưu tiên, chức danh chịu trách nhiệm và hạn hoàn thành. Kết quả được kiểm tra bằng script của lab; các giả định về thị trường và điểm cần Pháp chế xác nhận được ghi trong bài.
- Điều học được: Tôi hiểu rằng tác động nội bộ cao không tự động đồng nghĩa rủi ro cao theo luật; cần xét đúng mục đích, danh mục và phạm vi thị trường. Ví dụ SafeScore và DriverFast được xếp CAO theo EU nhưng THAP theo khung Việt Nam của lab. Tôi cũng nhận ra rằng có người xem lại không mặc nhiên được miễn rủi ro cao, nghĩa vụ phải khớp vai nhà cung cấp hoặc bên triển khai, còn script chỉ kiểm hình thức chứ không thay thế lập luận pháp lý.

### @daothithuphuong-1801

- Việc đã làm: Phụ trách và commit lượt 3, 6, 9. Lượt 3 xếp 8 hoạt động N1–N8 vào bốn chức năng của NIST AI RMF, mỗi chức năng 2 hoạt động; lượt 6 trình bày lập luận hai phía cho SafeScore (U02) và Phát hiện gian lận (U06), kết luận cả hai là CAO theo Phụ lục III điểm 4(b), kèm giả định và câu hỏi cho Pháp chế; lượt 9 hoàn thiện mục "Tuân thủ pháp luật về AI" của Charter, gồm 3 hệ thống rủi ro cao theo EU (A05, A08, A10), 0 theo luật Việt Nam và ba nghĩa vụ ưu tiên có hạn.
- Điều học được: Với ca biên, kết luận phụ thuộc vào giả định nên phải ghi giả định ra. Ví dụ SafeScore là rủi ro cao nếu tài xế có quan hệ liên quan đến công việc với CaseCo; khi đó việc lập hồ sơ (profiling) từng tài xế làm mất ngoại lệ Điều 6(3), dù có người duyệt cuối. Tôi cũng hiểu rằng ngoại lệ phát hiện gian lận ở điểm 5(b) chỉ thuộc phần tín dụng, không tự động áp dụng cho điểm 4.
