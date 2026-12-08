# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Tìm từ khóa và gợi ý hướng chọn case | Gợi ý một số sự cố AI nổi bật trong ngành Mobility / autonomous driving và từ khóa tra cứu báo cáo NTSB, NHTSA | Tự chọn 2 case có báo cáo chính thức miễn phí (Uber ATG tại Tempe 2018 và điều tra Tesla Autopilot EA22-002 / 23V-838), tự tìm đường dẫn gốc trên `ntsb.gov` và `nhtsa.gov` | Em đã mở trực tiếp báo cáo `NTSB/HAR-19/03`, hồ sơ `EA22-002` và trang thu hồi `23V-838` để xác nhận tên báo cáo, ngày ban hành và đường dẫn hoạt động |
| Tóm tắt báo cáo kỹ thuật tiếng Anh dài | Hỗ trợ tóm lược các mốc thời gian và cấu trúc mục lục trong báo cáo điều tra NTSB và hồ sơ NHTSA | Tự đọc lại phần kết luận, số liệu chính trong tài liệu gốc và tự viết Brief Case, Harm Map Worksheet | Em đã đối chiếu lại các con số trực tiếp với nguồn gốc; tự giữ nguyên `Chưa đủ dữ liệu để đánh giá` cho Probability và Frequency vì nguồn không có mẫu số dặm vận hành |
| Giải thích thuật ngữ và rà soát cấu trúc bảng | Giải thích ngắn gọn một số thuật ngữ tiếng Anh chuyên ngành (action suppression, ODD, automation complacency) và nhắc kiểm tra định dạng bảng Markdown | Tự đánh giá các mức độ trong Industry Risk Snapshot, tự phân loại 8 failure modes, 4 layers và tổng hợp với thành viên cùng bàn | Em đã đối chiếu lại định nghĩa 8 kiểu lỗi, 4 lớp hệ thống với slide ngày 22, tách rõ phần nào có căn cứ và phần nào là giả thuyết, rồi tự chạy script `kiem_nop_bai.py` để kiểm tra hình thức |
