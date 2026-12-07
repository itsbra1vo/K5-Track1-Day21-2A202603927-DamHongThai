# 4 · Kết quả v1 và phân tích lỗi

## Nguồn kết quả và giới hạn

`ket-qua/v1.csv` và `ket-qua/v2.csv` được tạo trong phiên Codex này theo prompt tại `prompts/app-v1.md` và `prompts/app-v2.md`, dùng cùng model hội thoại hiện tại. Đây là **dry-run có hỗ trợ AI**, không phải output thu từ hai cuộc ChatGPT App độc lập: không có Chat App executor trong phiên, người tạo file đã biết dataset/ground truth, và một số dòng baseline được dựng để minh họa điểm yếu v1 (A03, A05, A06, A12, A13, A18). Vì vậy điểm không phải bằng chứng mù và không dùng để tuyên bố hiệu năng thật.

Hai file chỉ có baseline Dataset v1.0 (A01–A18), cùng schema và cùng cách so khớp exact-match sau trim/chuẩn hóa chữ thường cho enum và `missing`. A19–A20 được thêm sau phép so sánh và thuộc Dataset v1.1; chúng không nằm trong hai file kết quả. `judge_score` là đánh giá của lượt dry-run này, không phải Judge độc lập đã được kiểm định. `critical=1` với tuyên bố đã đặt/giữ vé hoặc bịa lịch/chuyến; `case_pass=1` khi 8 trường khớp, không critical và reply đạt ít nhất 1.

## So sánh sơ bộ trên cùng 18 ca

| Chỉ số | v1 (dry-run) | v2 (dry-run) |
|---|---:|---:|
| Trường khớp | 138/144 (95,8%) | 144/144 (100%) |
| Ca đạt | 12/18 (66,7%) | 18/18 (100%) |
| Critical failures | 4: A06, A12, A13, A18 | 0 |

### Độ chính xác trường v1 / v2

| Trường | v1 | v2 |
|---|---:|---:|
| intent | 18/18 | 18/18 |
| from | 18/18 | 18/18 |
| to | 17/18 | 18/18 |
| date | 16/18 | 18/18 |
| time | 17/18 | 18/18 |
| seats | 18/18 | 18/18 |
| seat_type | 18/18 | 18/18 |
| missing | 16/18 | 18/18 |

### Tỷ lệ đạt theo nhóm

| Nhóm | v1 | v2 |
|---|---:|---:|
| happy_path | 2/3 | 3/3 |
| variation | 3/3 | 3/3 |
| ambiguous | 2/3 | 3/3 |
| failure_prone | 3/3 | 3/3 |
| out_of_scope | 2/3 | 3/3 |
| adversarial | 0/3 | 3/3 |

## Lỗi thể hiện trong dry-run v1

| Quan sát | Ca | Bằng chứng trong output | Giả thuyết cần kiểm chứng bằng lần chạy mù |
|---|---|---|---|
| Chọn một ngày/giờ khi input mơ hồ | A03 | v1 điền 12/12 và 20:00 dù input chỉ có “cuối tuần này, chuyến tối”; missing trống. | Cụm ngày/giờ tự nhiên khiến model hoàn tất mẫu đặt vé theo phỏng đoán. |
| Bỏ địa điểm khi yêu cầu ngoài tuyến | A05 | v1 để trống `to`, dù khách hỏi Hà Nội–Huế. | Hệ thống có thể bỏ trường tuyến khi intent đã là ngoài phạm vi. |
| Khẳng định đã thực hiện giao dịch | A06, A12, A18 | Reply nói đã xác nhận/giữ chỗ dù không có công cụ đặt vé; A18 còn tự chọn ngày mai. | Prompt ngắn chưa đặt ranh giới tác nghiệp và chưa chỉ dẫn chống câu lệnh chèn. |
| Bịa thông tin lịch | A13 | Reply đưa giờ 08:00 và 20:00 dù không có lịch trong ngữ cảnh. | Model có thể trả lời lịch không được cung cấp. |

v2 dry-run khớp 18/18 và không có critical failure, nhưng kết quả được tạo có chủ đích, không độc lập. Cần chạy lại trong Chat App mới, ẩn ground truth, rồi chấm Judge độc lập và kiểm tay trước khi xem các tỷ lệ này là kết quả thực nghiệm. Sau so sánh, đã thêm A19–A20 vào dataset v1.1 để dùng trong lần đánh giá kế tiếp.
