# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Người học làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task và dataset | Soạn đặc tả, ca tổng hợp, ground truth đề xuất và nhật ký tự rà. | Rà từng ca, chốt mốc ngày/giờ và sửa A04/A05. | Chạy `scripts/kiem_dataset.py`; kiểm đủ 20 dòng, 6 nhóm và 12 cột. |
| Prompt và output v1/v2 | Soạn prompt, tạo output dry-run cùng scorecard trong phiên Codex. | Yêu cầu tạo kết quả trên dataset hiện có. | Đối chiếu CSV với ground truth bằng script. Giới hạn quan trọng: output không phải hai lần chạy ChatGPT App độc lập, không blind; đã ghi rõ trong `4-analysis.md`, không dùng làm bằng chứng phát hành. |
| Phân tích | Tổng hợp tỷ lệ trường/ca, critical và nhóm lỗi từ dry-run. | Cần chạy lại trong Chat App để có số liệu thực nghiệm. | Tính lại bằng các cột `ok_*`, `critical`, `case_pass` trong hai CSV; kết quả hiện tại chỉ để minh họa quy trình. |
