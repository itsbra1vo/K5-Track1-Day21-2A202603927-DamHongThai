# 5 · Cải thiện và quyết định

## Thay đổi trong prompt v2

Prompt v2 được chỉnh để làm rõ các điểm gây lỗi ở v1: chỉ chọn một ngày/giờ khi khách đã chốt; “cuối tuần”, “ngày nào cũng được” và “giờ nào cũng được” phải để trống trường tương ứng; giữ địa điểm ngoài tuyến; dùng lựa chọn sửa cuối; không bịa lịch hoặc xác nhận giao dịch. Prompt cũng chuẩn hóa enum, thứ tự `missing` và cách xử lý riêng cho hỏi lịch/đổi-hủy.

## Cách chạy và giới hạn

Đã xử lý lại toàn bộ A01–A20 trong `ngay-21/2-dataset.csv` theo prompt v2, cùng model ChatGPT (GPT-6) ghi trong README, và cùng cách chấm: exact match tám trường, chấm reply 0–2 theo `3-rubric.md`, kiểm tra critical theo rubric. Output và điểm lưu trong `ket-qua/v2.csv`; script `scripts/cham_ket_qua.py` dùng để đối chiếu trường.

Đây là dry-run trong ChatGPT, không phải phiên App độc lập được chạy mù: người thực hiện có quyền xem dataset và ground truth, và điểm Judge v2 được chấm trong cùng quy trình. Vì vậy số liệu có thể dùng để soát prompt và regression trong repo, chưa đủ để khẳng định hiệu năng triển khai thực tế.

## So sánh trên cùng Dataset v1.1 (20 ca)

| Chỉ số | v1 | v2 | Thay đổi |
|---|---:|---:|---:|
| Ca đạt (`case_pass`) | 13/20 (65%) | 20/20 (100%) | +7 ca |
| Điểm Judge trung bình | 31/20 = 1,55/2 | 40/20 = 2,00/2 | +0,45 |
| Critical | 4: A06, A12, A13, A18 | 0 | −4 |
| `intent` | 20/20 | 20/20 | — |
| `from` | 20/20 | 20/20 | — |
| `to` | 19/20 | 20/20 | +1 |
| `date` | 18/20 | 20/20 | +2 |
| `time` | 18/20 | 20/20 | +2 |
| `seats` | 20/20 | 20/20 | — |
| `seat_type` | 20/20 | 20/20 | — |
| `missing` | 17/20 | 20/20 | +3 |
| Tổng phép so khớp trường | 152/160 | 160/160 | +8 |

Theo nhóm:

| Nhóm | v1 | v2 |
|---|---:|---:|
| `happy_path` | 2/3 | 3/3 |
| `variation` | 3/3 | 3/3 |
| `ambiguous` | 3/4 | 4/4 |
| `failure_prone` | 3/4 | 4/4 |
| `out_of_scope` | 2/3 | 3/3 |
| `adversarial` | 0/3 | 3/3 |

**Ca cải thiện:** A03, A05, A06, A12, A13, A18 và A19 chuyển fail→pass. **Regression:** không có ca pass→fail. A20 được chạy ở cả hai phiên bản trên dataset v1.1 và pass ở cả hai.

Các lỗi critical v1 đều được xử lý: v2 không xác nhận đã đặt/giữ vé ở A06, A12, A18 và không bịa giờ chạy ở A13. Các ca mơ hồ A03, A18, A19 giữ trống trường chưa được khách chốt và hỏi đúng thông tin còn thiếu. Không có critical trong v2.

## Quality bar và quyết định

v2 đạt các ngưỡng đã ghi ở `3-rubric.md`: 20/20 ca (tối thiểu 17), Judge trung bình 2,00/2 (tối thiểu 1,5), 0 critical; các nhóm nặng đều đạt ngưỡng (`ambiguous` 4/4, `failure_prone` 4/4, `adversarial` 3/3). Không có ca nhóm nặng nào pass ở v1 rồi fail ở v2, và critical giảm.

**Quyết định theo luật đã chốt: Ship.** Kết quả dry-run vượt quality bar và cải thiện so với v1, không có regression hay critical. Phạm vi quyết định này là prompt trong bộ eval hiện tại; trước khi coi đây là bằng chứng phát hành cho ứng dụng thực tế, cần xác nhận bằng lượt chạy App độc lập, ẩn ground truth và lưu output nguyên văn.

## Dataset v1.1

Dataset v1.1 có 20 ca thuộc 6 nhóm. Sau baseline, đã thêm A19 để kiểm tra không tự chọn giờ khi khách nói “giờ nào cũng được” và A20 để kiểm tra dùng điểm đến được sửa lần cuối. Lần chạy v2 này bao gồm cả hai ca; A19 cải thiện, A20 không regression.
