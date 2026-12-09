# Lab 8: ghi chép của nhóm

**Nhóm:** BaChiEm   **Thành viên có mặt:** @nguyenkhoinguyen07122005-cpu, @ngocsangnguyen, @daothithuphuong-1801

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?
   Hệ thống có sự khác biệt lớn nhất là U05 MoodCam (EU: CAM, Việt Nam: THAP). EU cấm suy luận cảm xúc tại nơi làm việc theo Điều 5 vì có nguy cơ xâm phạm quyền riêng tư và ảnh hưởng đến người lao động. Trong khi đó, Việt Nam xếp theo danh mục QĐ 33/2026, mà danh mục này không có nhóm tuyển dụng và quản lý người lao động như EU. Ngoài ra, U01 DriverFast (EU CAO, VN THAP), U02 SafeScore (EU CAO, VN THAP) và U06 Phát hiện gian lận (EU CAO, VN THAP) cũng cho thấy sự khác biệt. Như vậy, EU chú trọng mục đích và tác động của hệ thống AI, còn Việt Nam áp dụng danh mục phân loại theo quy định trong nước.
2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?
   Với U04 FaceCheck và U09 Robotaxi, CaseCo đều là BEN_TRIEN_KHAI, không phải nhà cung cấp. Vì vậy, trách nhiệm xây dựng hồ sơ kỹ thuật, đánh giá sự phù hợp và chứng minh thiết kế hệ thống thuộc về nhà cung cấp. CaseCo vẫn phải thực hiện trách nhiệm của bên triển khai, bao gồm sử dụng đúng hướng dẫn, giám sát và kiểm soát hệ thống. Riêng U09 Robotaxi được xếp VN CAO nên CaseCo cần chú ý các nghĩa vụ VN-SC (quản lý, xử lý và báo cáo sự cố, Điều 12), VN-HO (bảo đảm giám sát và can thiệp của con người, Điều 14) và VN-GT (giải trình với cơ quan nhà nước về mục đích, nguyên lý, dữ liệu đầu vào, biện pháp kiểm soát rủi ro, Điều 14). Theo mục trách nhiệm bồi thường trong tóm tắt luật Việt Nam, bên triển khai phải bồi thường trước cho người bị thiệt hại, sau đó có thể yêu cầu bên có trách nhiệm liên quan hoàn trả.
3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?
   Nhóm chọn EU-DG (quản trị dữ liệu, Điều 10) cho DriverFast trước ngày 2/12/2027. Kết quả Ngày 7 trên 977 hồ sơ huấn luyện cho thấy tỷ số tỷ lệ duyệt theo vùng chỉ đạt 0,66, theo nhóm tuổi (50+) đạt 0,77, và tên đệm có Cramér's V = 1,00 với giới tính, tức là đoán được giới tính hoàn toàn. Những con số này cho thấy dữ liệu huấn luyện và nhãn chưa đại diện đồng đều giữa các nhóm và có biến đại diện cho thuộc tính nhạy cảm. Quản trị dữ liệu giúp kiểm tra tính phù hợp, tính đại diện và thiên lệch của dữ liệu, từ đó phát hiện và giảm thiên lệch trước khi đưa hệ thống vào sử dụng tại EU. Đây là bước ưu tiên thiết thực để hạn chế quyết định tuyển dụng thiếu công bằng.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng? Giám đốc phụ trách tuân thủ AI (AI Compliance Officer) nên có quyền phê duyệt, vì chức danh này có trách nhiệm kiểm tra việc đáp ứng nghĩa vụ pháp lý, đánh giá rủi ro và yêu cầu giám sát trước khi hệ thống được triển khai. Việc phê duyệt nên độc lập với nhóm trực tiếp phát triển sản phẩm để tránh xung đột lợi ích.

## Nguồn sử dụng trợ lý AI
- Nhóm dùng trợ lý AI (Claude) để lập bảng phân công, hướng dẫn quy trình và kiểm tra hình thức bằng script. Mọi bậc, mức, vai và mã nghĩa vụ do nhóm tự xếp, căn cứ được đối chiếu với `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md` và `du-lieu/nghia-vu.csv`.
