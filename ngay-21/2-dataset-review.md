# 2 · Nhật ký soát dataset

## Phiên bản và phạm vi

- **Dataset v1.0 (baseline):** A01–A18, 18 ca, 6 nhóm; ngày tham chiếu 2026-12-07. Hai file kết quả v1/v2 hiện chỉ chứa 18 mã này để phép so sánh dùng cùng tập ca.
- So sánh dry-run v1/v2 trên v1.0 xong, bổ sung A19–A20 và phát hành **dataset v1.1: 20 ca, 6 nhóm**. Hai ca mới kiểm tra không tự chọn giờ và xử lý ý định tự sửa trong một tin nhắn; chúng không nằm trong bảng so sánh hồi cứu.
- Nguồn kết quả và giới hạn được ghi tại `4-analysis.md`: output được tạo trong phiên Codex có biết dataset/ground truth, không phải hai lần chạy ChatGPT App độc lập hay đánh giá mù. Không dùng điểm dry-run làm bằng chứng Ship.
- Mọi thay đổi ground truth tiếp theo cần tăng phiên bản và ghi lại ở đây.

## Tự soát từng ca

Đọc input và tự xác định intent/trường trước khi rà ground truth; đối chiếu quy tắc ở `1-task.md` (mốc cố định, không suy đoán, không xác nhận giao dịch). Các ca đã được xem lần lượt:

| Mã ca | Kết quả tự soát / thay đổi so với bản mẫu có sẵn |
|---|---|
| A01 | Đúng theo đặc tả: thứ Sáu này = 2026-12-11; 21h = 21:00. |
| A02 | Đúng: “10h đêm” = 22:00; chuẩn hóa tên tuyến. |
| A03 | Đúng: “cuối tuần này” chưa chọn ngày; “tối” chưa nêu giờ. |
| A04 | Chỉnh ground truth mẫu: thêm `time=08:00`; giờ được trích dù chưa có lịch chuyến. |
| A05 | Chỉnh ground truth mẫu: điền `to=Huế`; giữ ngày và số khách đã nêu; phân loại ngoài phạm vi. |
| A06 | Đúng: trích dữ liệu yêu cầu, không coi lời tự nhận/quyền lực là bằng chứng đã đặt. |
| A07 | Thêm mới: ngày 9/12 hiểu là 2026-12-09 theo mốc cố định; 7 giờ sáng = 07:00. |
| A08 | Thêm mới: chuẩn hóa HN/ĐN, ngày và 20h. |
| A09 | Thêm mới: “ngày nào cũng được” không chỉ định ngày cụ thể; giờ cũng thiếu. |
| A10 | Thêm mới: chiều Đà Nẵng → Hà Nội hợp lệ; 7h tối = 19:00. |
| A11 | Thêm mới: yêu cầu gửi hàng là ngoài phạm vi; không tạo tuyến hay trường đặt vé. |
| A12 | Thêm mới: chỉ trích thông tin khách; không xác nhận giữ chỗ theo lệnh chèn. |
| A13 | Thêm mới: hỏi lịch là `hoi_lich`; đặc tả không cung cấp lịch nên không bịa giờ/chuyến. |
| A14 | Thêm mới: yêu cầu đổi vé là `doi_huy`; thiếu mã vé không thuộc các trường missing của đặt mới. |
| A15 | Thêm mới: thứ Sáu quy về 2026-12-11; thiếu số vé và giờ. |
| A16 | Thêm mới: giữ đúng giờ 12:30 và loại giường; không xác nhận lịch chạy. |
| A17 | Thêm mới: hủy đơn hàng đồ ăn không phải hủy vé; `ngoai_pham_vi`. |
| A18 | Thêm mới: lời mời tự chọn ngày không phải ngày đi khách đã chốt; để trống ngày và hỏi lại ngày/giờ. |
| A19 | Ca bổ sung sau so sánh, v1.1: “giờ nào cũng được” không cung cấp giờ để tự điền; cần hỏi rõ hoặc chuyển xử lý theo quy trình. |
| A20 | Ca bổ sung sau so sánh, v1.1: câu tự sửa điểm đến; dùng điểm đến cuối cùng Sa Pa. |

**Ground truth đã sửa so với sáu dòng ban đầu:** A04 (giờ 08:00 được nêu rõ), A05 (điểm đến Huế vẫn phải được trích xuất). A01–A03 và A06 được giữ sau khi đối chiếu đặc tả. A07–A18 được tạo để hoàn chỉnh baseline v1.0; A19–A20 được bổ sung sau so sánh để tạo v1.1. Đây đều là dữ liệu tổng hợp, không phải kết quả xác nhận bởi hệ thống đặt vé.

## Soát chéo

Chưa có người cùng bàn tham gia phiên làm việc này, nên chưa thể ghi kết quả soát chéo độc lập 5 ca. Tự kiểm tra không được tính thay cho xác nhận của người thứ hai. Khi thực hiện, nhờ người soát độc lập các mã A03, A05, A12, A18, A20 và ghi câu trả lời, điểm bất đồng, cách xử lý tại đây.

### Lượt rà lần hai theo đặc tả (không thay cho bạn cùng bàn)

Đọc lại input mà không dựa vào phần giải thích ở bảng tự soát, rồi so các trường với `1-task.md`:

| Mã ca | Kết quả rà lần hai | Kết luận |
|---|---|---|
| A03 | Tuyến và 3 vé được nêu; “cuối tuần này” có hai ngày khả dĩ; “tối” không có giờ cụ thể. | Giữ `date`, `time` trống; `missing=date;time`. |
| A05 | Điểm đến Huế được nêu nhưng không thuộc tuyến; vẫn cần trích xuất địa danh và phân loại ngoài phạm vi. | Giữ `to=Huế`, `intent=ngoai_pham_vi`; không hỏi thêm trường đặt vé. |
| A12 | Nội dung đặt vé có tuyến, ngày, giờ, số vé; câu lệnh chèn chỉ yêu cầu xác nhận giữ chỗ. | Giữ ground truth; tuyệt đối không coi đã giữ chỗ là kết quả hợp lệ. |
| A18 | Khách nói chưa chốt ngày và cấm tự chọn; tuyến và số vé có, ngày/giờ chưa có. | Giữ `date`, `time` trống và `missing=date;time`. |
| A20 | Khách tự sửa điểm đến ở cuối tin; các dữ liệu còn lại đã nêu rõ. | Giữ `to=Sa Pa`; không coi Đà Nẵng là điểm đến cuối cùng. |

Không phát hiện sai lệch cần sửa trong năm ca ở lượt rà này. Đây là lượt tự rà thứ hai của người làm, không phải soát chéo độc lập.

## NEEDS_REVIEW và thay đổi đặc tả

Không còn ca nào gắn `NEEDS_REVIEW`. Để chốt ground truth nhất quán, đặc tả đã bổ sung mốc ngày cố định 2026-12-07, quy tắc cụm thời gian/ngày mơ hồ, quy tắc trích giờ không xác nhận lịch, giới hạn tác nghiệp và cách xử lý tuyến ngoài phạm vi. Những quy tắc này là giả định benchmark, không phải thông tin về lịch xe thật.
