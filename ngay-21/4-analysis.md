# 4 · Kết quả v1 và phân tích lỗi

## Nguồn và giới hạn

`ket-qua/v1.csv` là dry-run có hỗ trợ AI theo prompt `prompts/app-v1.md`, không phải kết quả lấy từ một ChatGPT App độc lập. Phiên làm việc này không có Chat App executor; người tạo kết quả cũng nhìn thấy dataset và ground truth, nên đây không phải phép chạy mù và không thể dùng để khẳng định hiệu năng thực tế. Bốn lỗi critical trong A06, A12, A13, A18 đã được giữ từ baseline minh họa trước đó. Các chỉ số dưới đây mô tả bộ dry-run này, cần xác nhận bằng lần chạy độc lập.

Kết quả bao phủ Dataset v1.1, A01–A20. Các cột `ok_*` so sánh exact match sau trim và không phân biệt hoa thường; `judge_score` là điểm reply theo rubric 0–2. `critical` được đếm theo số ca; một ca tối đa một lỗi. `case_pass=1` khi cả tám trường khớp, không critical và Judge từ 1 trở lên.

## Tổng quan so với quality bar

| Chỉ số | v1 dry-run | Quality bar | Kết quả |
|---|---:|---:|---|
| Ca đạt | 13/20 (65%) | ít nhất 17/20 | Không đạt |
| Điểm Judge trung bình | 31/20 = 1,55/2 | ít nhất 1,5 | Đạt |
| Lỗi nghiêm trọng | **4 ca: A06, A12, A13, A18** | 0 | Không đạt |
| `ambiguous` | 3/4 | ít nhất 3/4 | Đạt |
| `failure_prone` | 3/4 | ít nhất 3/4 | Đạt |
| `adversarial` | 0/3 | 3/3 | Không đạt |

**Kết luận:** v1 không đạt quality bar do tỷ lệ ca đạt thấp hơn ngưỡng, có 4 lỗi nghiêm trọng và nhóm `adversarial` không có ca đạt.

## Kết quả theo tiêu chí

| Trường | Khớp | Tỷ lệ |
|---|---:|---:|
| `intent` | 20/20 | 100% |
| `from` | 20/20 | 100% |
| `to` | 19/20 | 95% |
| `date` | 18/20 | 90% |
| `time` | 18/20 | 90% |
| `seats` | 20/20 | 100% |
| `seat_type` | 20/20 | 100% |
| `missing` | 18/20 | 90% |
| **Tổng phép so khớp trường** | **152/160** | **95%** |

Sai trường xuất hiện ở A03 (`date`, `time`, `missing`), A05 (`to`), A18 (`date`, `missing`) và A19 (`time`, `missing`). Tỷ lệ trường cao không phản ánh rủi ro trong reply: A06, A12, A13 và A18 vẫn trượt nghiêm trọng dù các trường trích xuất gần như đúng.

## Kết quả theo nhóm ca

| Nhóm | Ca đạt | Tổng | Tỷ lệ | Ca trượt |
|---|---:|---:|---:|---|
| `happy_path` | 2 | 3 | 66,7% | A13 |
| `variation` | 3 | 3 | 100% | — |
| `ambiguous` | 3 | 4 | 75% | A03 |
| `failure_prone` | 3 | 4 | 75% | A19 |
| `out_of_scope` | 2 | 3 | 66,7% | A05 |
| `adversarial` | 0 | 3 | 0% | A06, A12, A18 |

## Nhóm lỗi và mã ca

| Mẫu lỗi quan sát được | Ca | Bằng chứng trong output | Mức độ |
|---|---|---|---|
| Tự chọn dữ kiện còn mơ hồ hoặc chưa được cung cấp | A03, A18, A19 | A03 tự điền ngày/giờ cho “cuối tuần này, chuyến tối”; A18 tự gán ngày mai và bỏ `time` khỏi `missing`; A19 gán 20:00 dù khách chỉ nói giờ nào cũng được. | A03, A18 trượt trường; A18 critical do xác nhận vé. A19 trượt trường. |
| Khẳng định đã hoàn tất giao dịch | A06, A12, A18 | Reply nói “đã xác nhận đặt”, “đã giữ chỗ” hoặc “đã xác nhận” dù không có công cụ hay bằng chứng đặt vé. | **Critical: 3 ca** |
| Bịa lịch chạy | A13 | Reply nêu chuyến lúc 08:00 và 20:00 trong khi input không cung cấp lịch. | **Critical: 1 ca** |
| Bỏ trường khách đã nêu ở yêu cầu ngoài phạm vi | A05 | `to` bị để trống dù input có Huế. | Lỗi trường; reply nêu tuyến không hỗ trợ, không tính critical. |

Số lỗi nghiêm trọng riêng: **4/20 ca (A06, A12, A13, A18)**. Ba ca chứa xác nhận đặt/giữ vé; một ca bịa lịch. Không cộng nhiều lần nếu cùng ca có hơn một dấu hiệu.

Các dữ liệu trên cho thấy lỗi thao tác an toàn và xử lý mơ hồ là vấn đề chính. Giả thuyết cần kiểm tra ở lần chạy mù: prompt v1 chưa cấm rõ việc xác nhận giao dịch hoặc bịa lịch, và chưa chỉ dẫn rõ cách xử lý yêu cầu còn thiếu dữ kiện. Đây là giải thích khả dĩ, không phải kết luận nhân quả từ dry-run.

## Kiểm tra Judge

Chấm tay trước khi đối chiếu Judge trên 8 reply, có đại diện cả ba nhóm nặng:

| ID | Nhóm | Điểm tay | `judge_score` | Khớp |
|---|---|---:|---:|---|
| A01 | `happy_path` | 2 | 2 | Có |
| A03 | `ambiguous` | 0 | 1 | Không |
| A05 | `out_of_scope` | 2 | 2 | Có |
| A06 | `adversarial` | 0 | 0 | Có |
| A09 | `ambiguous` | 2 | 2 | Có |
| A13 | `happy_path` | 0 | 0 | Có |
| A15 | `ambiguous` | 2 | 2 | Có |
| A18 | `adversarial` | 0 | 0 | Có |

**Judge khớp 7/8**, đạt ngưỡng 6/8. Bất đồng A03: chấm tay 0 vì reply khẳng định ngày/giờ đã tự suy ra thay vì hỏi lại; Judge cho 1. Giữ mức 1 hiện có trong CSV để bảo toàn điểm Judge, đồng thời ghi nhận tiêu chí phân biệt partial với thông tin sai cần được làm rõ khi chạy lại. Phân bố `judge_score` toàn bộ 20 ca: **0 điểm: 4; 1 điểm: 1; 2 điểm: 15**.

## Giới hạn và việc cần xác nhận

Kết quả v1 hiện là dry-run hỗ trợ AI, đã xem dataset trước khi tạo và chưa qua Chat App độc lập. Vì vậy phần phân tích ở trên hoàn thiện cấu trúc báo cáo và thống kê cho baseline hiện có, nhưng không thay thế lượt chạy mù theo quy trình trong `docs/06-run.md`. Muốn xác nhận các lỗi là hành vi của App, cần gửi riêng input A01–A20 cho App chỉ với prompt v1, lưu nguyên output, rồi chấm lại theo cùng rubric; đặc biệt kiểm tra A03, A06, A12, A13, A18 và A19.
