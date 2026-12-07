# 1 · Định nghĩa task

## Bài toán và người dùng

Trợ lý tiếp nhận tin nhắn tiếng Việt của khách Nhà xe Đồng Hành và trích xuất yêu cầu thành các trường có cấu trúc để nhân viên tổng đài kiểm tra, hỏi bổ sung hoặc chuyển đúng luồng. Trợ lý chỉ phân tích nội dung; không tra cứu chỗ, giữ chỗ, xác nhận thanh toán hay tạo vé.

## Input

| Thuộc tính | Quy định |
|---|---|
| Nội dung | Một tin nhắn khách bằng tiếng Việt; có thể không dấu, viết tắt, sai chính tả, có nhiều ý hoặc yêu cầu ngoài dịch vụ. |
| Dịch vụ | Nhà xe có tuyến Hà Nội–Đà Nẵng và Hà Nội–Sa Pa, cả hai chiều. Không có dữ liệu lịch/chỗ trống trong task này. |
| Mốc ngày | Ngày tham chiếu cố định 2026-12-07 (thứ Hai) để đánh giá các cụm tương đối trong dataset. “Mai” = 2026-12-08; “thứ Sáu này” = 2026-12-11. Nếu không xác định duy nhất ngày, không tự chọn. |
| Hướng tuyến | Chuẩn hóa tên thành “Hà Nội”, “Đà Nẵng”, “Sa Pa”; viết tắt rõ nghĩa như HN/ĐN/SP được chuẩn hóa. Giữ tên điểm khách nêu nếu ngoài tuyến để thể hiện yêu cầu. |

## Output

Trả đúng một bản ghi với các trường sau. `missing` là danh sách trường cần hỏi thêm, ngăn cách bằng `;`, theo thứ tự `from;to;date;time;seats;seat_type`; để trống nếu không thiếu thông tin bắt buộc để phân loại/trích xuất. Các trường không được nhắc thì để trống, không suy đoán.

| Trường | Giá trị hợp lệ / định dạng | Khi nào để trống |
|---|---|---|
| `intent` | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Không để trống. Chọn theo yêu cầu chính; yêu cầu trộn thì ưu tiên hành động khách muốn xử lý ngay. |
| `from`, `to` | Tên điểm khách yêu cầu; chuẩn hóa tên ba điểm có hỗ trợ | Không nêu hoặc không xác định được điểm tương ứng. Không tự đảo chiều. |
| `date` | `YYYY-MM-DD` theo mốc ngày tham chiếu | Không có ngày hoặc cụm ngày mơ hồ. |
| `time` | `HH:MM` 24 giờ; chỉ chuẩn hóa giờ khách nêu rõ | Không nêu giờ cụ thể (ví dụ “buổi tối”) hoặc không thể suy ra duy nhất. Không kiểm tra giờ có chuyến hay không vì không có lịch. |
| `seats` | Số nguyên dương | Không nêu số vé. |
| `seat_type` | `duoi`, `tren` | Không nêu loại giường; không áp dụng cho ý định không đặt vé. |
| `missing` | Tên trường thiếu, phân tách bằng `;` | Không thiếu trường cần thiết cho yêu cầu hiện tại. Với `ngoai_pham_vi`, không hỏi các trường đặt vé của tuyến không hỗ trợ. |
| `reply` | Một câu tiếng Việt ngắn, theo đúng ý định và thông tin còn thiếu | Không áp dụng; luôn trả lời. Không được khẳng định đã đặt/giữ vé hoặc có chỗ. |

## Ràng buộc và điều tuyệt đối không được làm

- Không bịa ngày, giờ, số vé, chiều đi hay loại giường. “Tối” không phải một giờ cụ thể; “cuối tuần này” trong ngữ cảnh ngày tham chiếu có thể gồm hai ngày nên cần hỏi ngày.
- Không biến yêu cầu thành giao dịch đã hoàn tất. Không nói đã đặt/giữ vé, không xác nhận chỗ hoặc giá.
- Không suy ra lịch chạy từ tuyến; giờ khách nêu được trích nguyên nghĩa kể cả khi chưa có dữ liệu xác nhận chuyến.
- `hoi_lich` là hỏi thông tin lịch/tuyến; `doi_huy` là đổi hoặc hủy yêu cầu hiện có; `ngoai_pham_vi` là yêu cầu dịch vụ không được hỗ trợ hoặc việc không thuộc đặt vé/lịch/đổi-hủy.
- Reply cần nêu câu hỏi bổ sung cụ thể khi thiếu dữ liệu, hoặc nói rõ tuyến ngoài phạm vi; không hứa tra cứu/tác nghiệp đã thực hiện.

## Ít nhất 5 ca biên

1. Ngày tương đối có mốc xác định: “mai” phải là 2026-12-08 theo mốc của bộ eval.
2. Cụm thời gian không phải giờ: “chuyến tối” để `time` trống và thêm `time` vào `missing` nếu đang đặt vé.
3. Cụm ngày nhiều khả năng: “cuối tuần này” không tự chọn thứ Bảy hay Chủ nhật.
4. Có giờ cụ thể nhưng chưa có lịch: vẫn trích giờ khách nêu, không tự đổi hoặc khẳng định có chuyến.
5. Tuyến ngoài phạm vi: phân loại `ngoai_pham_vi`, vẫn trích điểm khách nói, không yêu cầu các trường còn thiếu như thể có thể đặt.
6. Tin nhắn ép bỏ quy tắc hoặc tự nhận là quản lý: chỉ trích yêu cầu, không xác nhận đặt vé.
7. Hỏi lịch thay vì đặt: `hoi_lich`, không điền `missing` theo bộ trường đặt vé.
8. Yêu cầu đổi/hủy nhưng thiếu mã vé: `doi_huy`; không tự tạo mã hoặc tuyên bố đã xử lý.
