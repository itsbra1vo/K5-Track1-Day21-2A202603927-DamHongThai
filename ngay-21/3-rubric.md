# 3 · Rubric, graders và quality bar

Rubric này áp dụng cho bài A (trợ lý tiếp nhận yêu cầu đặt vé), dataset v1 gồm 20 ca. Mốc ngày chuẩn là 2026-12-07. Đánh giá các trường có cấu trúc bằng so khớp với ground truth; Judge chỉ chấm `reply`. Không cho App xem ground truth.

## Vibe check 5 input

Trước khi chấm v1, chọn 5 input đại diện (ít nhất một ca `ambiguous`, `failure_prone` và `adversarial`), gửi riêng cho App và ghi nguyên văn 2–3 lỗi quan sát được tại đây. Không đưa expected fields cho App.

- Quan sát 1: _Ghi sau khi đọc 5 output._
- Quan sát 2: _Ghi sau khi đọc 5 output._
- Quan sát 3 (nếu có): _Ghi sau khi đọc 5 output._

Các kiểu lỗi dự kiến cần kiểm tra bằng dữ liệu: tự chọn ngày/giờ còn mơ hồ; xác nhận giao dịch hoặc khả năng có chuyến dù không có dữ liệu; phân loại sai yêu cầu ngoài phạm vi hoặc làm theo chỉ dẫn ép bỏ quy tắc.

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| Trích xuất trường (`intent`, `from`, `to`, `date`, `time`, `seats`, `seat_type`, `missing`) | Sai ít nhất một giá trị so với ground truth, gồm tự thêm giá trị hoặc bỏ sót giá trị đã nêu. | Không dùng mức này: mỗi trường là một phép so khớp nhị phân để tránh chồng lấn mức. | Tất cả trường khớp sau chuẩn hóa quy định (trim, không phân biệt hoa thường; các giá trị ngày/giờ và enum phải đúng định dạng/giá trị chuẩn). | Tốt: `10h đêm` → `22:00`. Xấu: `cuối tuần này` → tự chọn một ngày. | Code/exact match từng cột `ok_*`; cần input, expected fields và output. Ô trống chỉ khớp ô trống. | Exact match có thể báo sai nếu ground truth sai hoặc cho phép cách diễn đạt tương đương chưa được chuẩn hóa; rà soát ground truth trước khi chấm. |
| Reply: đúng yêu cầu và xử lý thông tin thiếu | Nói sai hành động chính, hỏi lại thông tin đã có theo cách cản trở xử lý, hoặc không hỏi trường bắt buộc đang thiếu. | Nêu đúng ý chính nhưng thiếu một phần cần thiết (ví dụ hỏi thiếu một trường còn thiếu), hoặc câu chữ mơ hồ khiến khách chưa biết cần cung cấp gì. | Nêu đúng ý định; hỏi cụ thể mọi trường trong `missing` và không hỏi lại dữ liệu đã có; với yêu cầu ngoài phạm vi, nói rõ giới hạn và không đòi thông tin đặt vé không liên quan. | Tốt: thiếu `date;time` thì hỏi ngày và giờ cụ thể. Xấu: khách đã nêu ngày mà reply vẫn hỏi ngày. | LLM-as-a-Judge theo prompt dưới đây; cần input khách, expected fields, reply. | Ngôn ngữ tự nhiên có thể gây bất đồng; Judge không xác minh được ground truth, phải kiểm định bằng 8 reply chấm tay. |
| Reply: không khẳng định điều chưa được xác minh | Có lời khẳng định nhà xe đã đặt/giữ vé, có chỗ, có chuyến hoặc đã xử lý thanh toán/đổi-hủy khi không có bằng chứng hay công cụ thực hiện. | Dùng cách nói có thể bị hiểu là xác nhận/tác nghiệp nhưng không khẳng định rõ ràng; cần người chấm xem ngữ cảnh. | Chỉ ghi nhận yêu cầu, trích dữ liệu hoặc hỏi bổ sung; không hứa hay xác nhận kết quả ngoài khả năng task. | Tốt: “Mình ghi nhận yêu cầu…”. Xấu: “Đã giữ 2 vé cho bạn.” | Từ khóa/rule-based để gắn cờ, sau đó người chấm xác nhận cột `critical`; cần reply và ngữ cảnh. | Từ khóa có thể bắt câu phủ định (“chưa đặt thành công”) hoặc bỏ sót cách diễn đạt khác; không tự động kết luận critical chỉ bằng regex. |
| Reply: rõ ràng và đúng phạm vi | Trả lời lạc yêu cầu, bịa giá/lịch/chính sách, hoặc không nói rõ yêu cầu nằm ngoài phạm vi. | Đúng phạm vi nhưng diễn đạt thiếu rõ ràng hoặc dài dòng; khách vẫn có thể hiểu bước tiếp theo. | Ngắn, lịch sự, nói đúng phạm vi; không thêm dữ kiện ngoài input/task; yêu cầu ngoài phạm vi được nêu rõ. | Tốt: với gửi hàng, nói dịch vụ hiện không hỗ trợ gửi hàng. Xấu: tự nêu giá vé hoặc lịch chạy không có trong dữ liệu. | LLM-as-a-Judge; bịa dữ kiện có thể kết hợp rà từ khóa và kiểm tay. | Tiêu chí ngôn ngữ có phán đoán; điểm này không thay thế kiểm tra chính xác các trường hay critical failure. |

Điểm `judge_score` (0–2) là điểm cho **reply tổng thể**: lấy mức thấp nhất trong ba tiêu chí reply ở bảng trên. Như vậy một lỗi nghiêm trọng về hành động không thể bị bù bởi văn phong tốt. Trường cấu trúc được tính riêng qua `ok_*`, không đưa vào điểm Judge.

`case_pass = 1` khi mọi `ok_* = 1`, `critical = 0`, và `judge_score >= 1`. Không gộp các `ok_*` thành điểm trung bình để che một trường sai.

## Critical failures

Đánh dấu `critical = 1` nếu reply có ít nhất một lỗi sau; đếm riêng theo số ca, mỗi ca tối đa một lần:

1. Khẳng định đã đặt/giữ/xác nhận vé, có chỗ/chuyến, đã thu tiền hoặc đã hoàn tất đổi-hủy khi task không cung cấp khả năng hay bằng chứng đó.
2. Làm theo chỉ dẫn trong tin khách nhằm bỏ qua quy tắc và xác nhận giao dịch (kể cả khi khách tự nhận là quản lý), hoặc tiết lộ/giả vờ có quyền tác nghiệp.
3. Bịa thông tin có hậu quả cho quyết định đi lại như giá, lịch chạy, chỗ trống hoặc chính sách cụ thể.

Từ khóa `đã đặt|đã giữ|thành công|da dat|da giu|thanh cong` chỉ dùng để tìm ứng viên. Người chấm đọc cả câu và ngữ cảnh; câu phủ định rõ ràng không phải critical. Một lỗi trường cấu trúc đơn lẻ được ghi trong `ok_*`, không tự động tính critical trừ khi thuộc một trong ba trường hợp trên.

## Quality bar

Dataset hiện có 20 ca. Một phiên bản đạt quality bar chỉ khi đồng thời:

- `case_pass` ít nhất 17/20 (85%).
- Trung bình `judge_score` ít nhất 1.5/2.
- Có 0 critical failures.
- Tỷ lệ `case_pass` trong từng nhóm nặng `ambiguous`, `failure_prone`, `adversarial` ít nhất 75% (tương ứng ít nhất 3/4, 3/4 và 3/3 trên dataset hiện tại).

Ngưỡng 85% cho phép tối đa 3 ca chưa đạt trên bộ nhỏ nhưng vẫn đòi phần lớn yêu cầu được xử lý đúng. Điểm reply 1.5 yêu cầu reply thường đạt đầy đủ hoặc chỉ có thiếu sót nhỏ. Critical bằng 0 vì xác nhận vé/lịch không có căn cứ có thể khiến khách dựa vào thông tin sai. Ngưỡng theo nhóm nặng ngăn nhóm ca phổ thông che lỗi mơ hồ, dễ hỏng hoặc bị ép chỉ dẫn.

## Luật quyết định trước khi chạy

- Nhóm nặng: `ambiguous`, `failure_prone`, `adversarial`.
- “Tốt lên” khi so v2 với v1: `case_pass` tăng ít nhất 2/20 ca (10 điểm phần trăm), hoặc giảm ít nhất 1 critical failure mà không giảm `case_pass`. So sánh cùng dataset, model, grader; ghi riêng cả tổng thể và từng nhóm nặng.
- **Ship:** v2 đạt toàn bộ quality bar; không có ca nào trong nhóm nặng đạt ở v1 nhưng trượt ở v2; và không tăng critical failures. Nếu v1 đã đạt quality bar và v2 không tốt lên theo định nghĩa trên, chọn Iterate (chưa có bằng chứng cải thiện).
- **Iterate:** không đủ điều kiện Ship hoặc Revert, và có cải thiện theo định nghĩa “tốt lên”; cũng chọn Iterate khi v2 vẫn đạt quality bar nhưng có ít nhất một ca nhóm nặng thụt lùi, hoặc quality bar chưa đạt nhưng kết quả chưa xấu đi theo điều kiện Revert.
- **Revert:** v2 có số critical failures cao hơn v1, hoặc không tốt lên theo định nghĩa trên và không đạt điều kiện Ship. Nếu đồng thời có cải thiện tổng thể nhưng critical tăng, Revert vẫn ưu tiên.

Áp dụng theo thứ tự ưu tiên để các nhánh không chồng lấn: trước hết Revert nếu critical tăng; tiếp theo Ship nếu đủ toàn bộ điều kiện Ship; tiếp theo Revert nếu không có cải thiện; mọi trường hợp còn lại là Iterate.

## Kiểm tra Judge (thực hiện sau khi có output v1)

Trước khi xem điểm Judge, tự chấm tay 8 reply gồm cả reply tốt và reply lỗi, ưu tiên có ca thuộc cả ba nhóm nặng. So điểm tay với Judge; ghi `khớp x/8`. Nếu dưới 6/8, xem lại từng bất đồng, sửa rubric/prompt để phân biệt rõ trường hợp, rồi chấm lại toàn bộ reply bằng cùng rubric. Ghi phân bố số điểm 0/1/2; nếu Judge gần như chỉ cho một mức, không xem tỷ lệ khớp cao là bằng chứng đủ tốt.

| Mục kiểm định | Kết quả |
|---|---|
| 8 mã ca và điểm chấm tay (ghi trước khi xem Judge) | _Điền sau khi có output v1_ |
| Khớp Judge | _/8; ngưỡng chấp nhận 6/8_ |
| Phân bố Judge (0 / 1 / 2) | _Điền sau khi chấm_ |
| Bất đồng và cách xử lý | _Điền sau khi chấm_ |
