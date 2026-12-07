# 5 · Cải thiện và quyết định

## Thay đổi và bằng chứng

v2 bổ sung mốc ngày tham chiếu, cách để trống ngày/giờ mơ hồ, phân loại intent, quy tắc dùng nội dung sửa cuối, xử lý tuyến ngoài phạm vi và giới hạn không xác nhận giao dịch/lịch không có trong dữ liệu. Các điểm nhắm vào lỗi dry-run baseline v1 (A03, A05, A06, A12, A13, A18). Đây là mục tiêu thiết kế; lỗi chưa được quan sát qua lần chạy mù.

## So sánh v1.0

Dry-run trên cùng 18 ca A01–A18: v1 đạt 12/18 ca, 4 critical; v2 đạt 18/18, 0 critical. Ca fail→pass: A03, A05, A06, A12, A13, A18. Không có ca pass→fail trong dry-run. Chi tiết theo nhóm/trường tại `4-analysis.md`.

## Quyết định

**Iterate (chưa đủ bằng chứng phát hành).** Chênh lệch dry-run không phải kết quả chạy mù trong ChatGPT App và output được tạo khi người thực hiện đã thấy ground truth. Chưa áp dụng quality bar preregistered hoặc Judge độc lập; không dùng kết quả này để Ship. Cần chạy hai prompt trong chat mới, cùng model, ẩn đáp án và chấm theo rubric chốt trước.

## Dataset v1.1

Sau khi so sánh baseline v1.0, bổ sung hai ca mới vào cuối `ngay-21/2-dataset.csv`: **A19** kiểm tra không tự chọn giờ khi khách nói “giờ nào cũng được”; **A20** kiểm tra dùng điểm đến được khách sửa lần cuối. Dataset v1.1 có 20 ca thuộc 6 nhóm. Hai ca mới không đưa vào so sánh v1/v2 ở trên; chúng là regression cases cho lần chạy sau.
