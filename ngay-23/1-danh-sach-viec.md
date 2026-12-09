# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 300 ca tóm tắt và gắn thẻ ghi chú cho đội sản phẩm | Có cách đo tỷ lệ đúng trước khi bật cho khách | Ta tin rằng bộ đề 300 ca có đáp án chuẩn và 2 người chấm khớp sẽ cho phép đo tỷ lệ tóm tắt/gắn thẻ đúng trước khi mở rộng | 2 người chấm khớp ≥ 90% trên 300 ca trước ngày 30 |
| 2 | Tự tóm tắt và gắn thẻ ghi chú cuộc họp | Giảm 40% thời gian đọc lại ghi chú dài | Ta tin rằng tóm tắt đúng ý chính + gắn thẻ chủ đề sẽ giúp người dùng nắm nhanh nội dung mà không cần đọc toàn bộ | Tỷ lệ tóm tắt đúng ≥ 85% trên ≥ 200 ca, thời gian đọc trung bình giảm ≥ 40% trước ngày 90 |
| 3 | Tìm kiếm ngữ nghĩa trong kho ghi chú cho người dùng thường xuyên | Giảm thời gian tìm lại thông tin từ vài phút xuống dưới 30 giây | Ta tin rằng tìm theo nghĩa (không chỉ từ khóa) trên ghi chú đã gắn thẻ sẽ giúp tìm đúng thông tin nhanh hơn tìm thủ công | Thời gian tìm trung bình ≤ 30 giây trên ≥ 100 truy vấn thử, tỷ lệ tìm đúng ≥ 80% trước ngày 90 |
| 4 | Phân loại rủi ro và xin quyền dùng dữ liệu ghi chú cá nhân/họp nội bộ | Đủ điều kiện tuân thủ trước khi lên Mức 2 | Ta tin rằng phân loại rủi ro theo Luật AI và có cơ chế đồng ý rõ ràng sẽ cho phép xử lý dữ liệu an toàn | Tài liệu phân loại rủi ro hoàn tất 100% + form đồng ý có ≥ 20 người dùng thử ký, trưởng nhóm tuân thủ xác nhận trước ngày 45 |
| 5 | Gợi ý hành động tiếp theo từ ghi chú họp cho người chủ trì | Giảm số việc bị quên sau họp | Ta tin rằng AI trích xuất action item rõ ràng (ai – việc – hạn) sẽ giúp theo dõi việc tốt hơn ghi chú thủ công | Tỷ lệ action item được người dùng xác nhận ≥ 70% trên ≥ 100 cuộc họp trước ngày 90 |
| 6 | Tích hợp nguồn ghi chú từ chat và tài liệu cho người dùng đa kênh | Gom đủ nguồn để tóm tắt không bị thiếu | Ta tin rằng kết nối chat + tài liệu sẽ tăng độ bao phủ ghi chú và giảm bỏ sót | ≥ 70% người dùng thử kết nối ≥ 2 nguồn, tỷ lệ ghi chú thiếu nguồn < 15% trước ngày 120 |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 4 | 0,8 | 2 | 0,3 | 0,2 | 0,1 | 2,85 | 2 | Tự làm | Việc nền tảng: không có bộ đề thì không đo được chất lượng; rủi ro bị nuốt thấp vì bộ đề riêng |
| 2 | 5 | 5 | 0,8 | 3 | 0,4 | 0,3 | 0,4 | 3,60 | 1 | Tự làm | Việc cốt lõi tạo giá trị Sao Bắc Đẩu; dữ liệu ghi chú riêng giúp khác biệt với mô hình nền |
| 3 | 4 | 5 | 0,8 | 3 | 0,3 | 0,2 | 0,5 | 2,50 | 4 | Tự làm | Tìm kiếm ngữ nghĩa là điểm đau lớn; một phần có thể dùng vector DB sẵn nhưng logic gắn thẻ cần tự làm |
| 4 | 3 | 4 | 0,8 | 2 | 0,2 | 0,2 | 0,1 | 2,74 | 3 | Tự làm | Bắt buộc trước Mức 2 theo Luật AI; không thể mua ngoài vì liên quan dữ liệu nội bộ |
| 5 | 4 | 4 | 0,5 | 2 | 0,3 | 0,2 | 0,6 | 1,75 | 5 | Tự làm | Giá trị cao nhưng rủi ro bị nuốt vừa-cao; tự làm để kiểm soát chất lượng action item |
| 6 | 3 | 3 | 0,5 | 4 | 0,2 | 0,2 | 0,3 | 0,57 | 6 | Chờ | Công sức cao, phụ thuộc tích hợp; xem lại ngày 90 sau khi Mức 1 ổn định |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 2 (tự tóm tắt và gắn thẻ ghi chú họp) đứng đầu vì Độ phủ và Tác động đều 5 – đây là việc tạo trực tiếp giá trị Sao Bắc Đẩu (tiết kiệm thời gian đọc lại). Dù sẵn sàng dữ liệu/đánh giá còn thấp, hệ số AI vẫn giữ điểm cao hơn các việc nền tảng.