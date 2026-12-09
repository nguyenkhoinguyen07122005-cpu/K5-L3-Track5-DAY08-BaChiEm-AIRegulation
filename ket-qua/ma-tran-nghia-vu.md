# Ma trận nghĩa vụ của CaseCo

| Mã | Hệ thống | Vai CaseCo | EU | Việt Nam | Nghĩa vụ EU | Nghĩa vụ VN | Quyết định |
|---|---|---|---|---|---|---|---|
| U01 | DriverFast | CA_HAI | CAO | THAP | EU-RM, EU-DG, EU-TD, EU-LOG, EU-TR, EU-HO, EU-ACC, EU-QMS, EU-AR, EU-CA, EU-REG, EU-PMM, EU-INC, EU-D-USE, EU-D-HO, EU-D-LOG, EU-D-WORK, EU-D-INFO | VN-PL, VN-TC | TIEP_TUC_CO_DIEU_KIEN |
| U02 | SafeScore | CA_HAI | CAO | THAP | EU-RM, EU-DG, EU-TD, EU-LOG, EU-TR, EU-HO, EU-ACC, EU-QMS, EU-AR, EU-CA, EU-REG, EU-PMM, EU-INC, EU-D-USE, EU-D-HO, EU-D-LOG, EU-D-WORK, EU-D-INFO | VN-PL, VN-TC | TIEP_TUC_CO_DIEU_KIEN |
| U03 | Chatbot hỗ trợ khách | CA_HAI | MINH_BACH | TRUNG_BINH | EU-T50-1, EU-T50-2 | VN-PL, VN-MB | TIEP_TUC_CO_DIEU_KIEN |
| U04 | FaceCheck | BEN_TRIEN_KHAI | TOI_THIEU | THAP | — | VN-TC | TIEP_TUC_CO_DIEU_KIEN |
| U05 | MoodCam | CA_HAI | CAM | THAP | — | — | DUNG |
| U06 | Phát hiện gian lận | CA_HAI | CAO | THAP | EU-RM, EU-DG, EU-TD, EU-LOG, EU-TR, EU-HO, EU-ACC, EU-QMS, EU-AR, EU-CA, EU-REG, EU-PMM, EU-INC, EU-D-USE, EU-D-HO, EU-D-LOG, EU-D-WORK, EU-D-INFO | VN-PL, VN-TC | TIEP_TUC_CO_DIEU_KIEN |
| U07 | Định giá động | CA_HAI | NGOAI_PHAM_VI | THAP | — | VN-PL, VN-TC | TIEP_TUC_CO_DIEU_KIEN |
| U08 | PayLater | NHA_CUNG_CAP | NGOAI_PHAM_VI | CAO | — | VN-PL, VN-SC, VN-CA, VN-HS, VN-HO, VN-GT | TIEP_TUC_CO_DIEU_KIEN |
| U09 | Robotaxi | BEN_TRIEN_KHAI | NGOAI_PHAM_VI | CAO | — | VN-SC, VN-HO, VN-GT | TIEP_TUC_CO_DIEU_KIEN |
| U10 | Quảng cáo “tài xế ảo” | BEN_TRIEN_KHAI | MINH_BACH | TRUNG_BINH | EU-T50-4 | VN-MB | TIEP_TUC_CO_DIEU_KIEN |

EU: CAM 1 · CAO 3 · MINH_BACH 2 · TOI_THIEU 1 · NGOAI_PHAM_VI 3
Việt Nam: CAO 2 · TRUNG_BINH 2 · THAP 6
Tổng số nghĩa vụ: EU 57, Việt Nam 21

## Hai luật xếp rất khác nhau

- U01 DriverFast (EU CAO, VN THAP)
- U02 SafeScore (EU CAO, VN THAP)
- U05 MoodCam (EU CAM, VN THAP)
- U06 Phát hiện gian lận (EU CAO, VN THAP)

## Ghi chú phạm vi và cách đọc

- U05 chỉ được đề xuất thí điểm ở Ba Lan. Mã VN `THAP` là giá trị kỹ thuật do mẫu không hỗ trợ `NGOAI_PHAM_VI` cho cột Việt Nam, không phải kết luận phân loại hoặc cho phép triển khai tại Việt Nam. Cần Pháp chế xác nhận phạm vi áp dụng, kể cả hoạt động của CaseCo tại Việt Nam. Vì vậy không dùng U05 làm bằng chứng hai luật phân loại khác nhau; số `THAP 6` do script đếm có bao gồm dòng kỹ thuật này.
- Các trường hợp khác biệt có thể dùng để thảo luận trên giả định của nhóm là U01, U02 và U06. Giả định quan hệ làm việc và profiling ở U02, U06 cần được làm rõ trong lập luận ca biên.
- `VN-TC` là khuyến nghị áp dụng tiêu chuẩn tự nguyện, không phải nghĩa vụ bắt buộc. Tổng số mã do script đếm không đồng nghĩa tổng số nghĩa vụ bắt buộc.
- Các mốc trong cột `dieu_kien` lấy từ hai bản tóm tắt của lab. Hạn chuyển tiếp Việt Nam chỉ áp dụng khi chứng minh được hệ thống đã vận hành trước 15/8/2026 và đủ điều kiện, không mặc định áp dụng cho hệ thống mới.
- Nguồn nội bộ: [tóm tắt EU](../du-lieu/eu-ai-act-tom-tat.md), [tóm tắt Việt Nam](../du-lieu/luat-ai-vn-tom-tat.md), [mã nghĩa vụ](../du-lieu/nghia-vu.csv). Báo cáo phục vụ tình huống giả lập của lab.
- Phần bảng và thống kê được script sinh tự động; phần ghi chú này được bổ sung khi làm lượt 5 và cần giữ lại nếu tái sinh báo cáo.

