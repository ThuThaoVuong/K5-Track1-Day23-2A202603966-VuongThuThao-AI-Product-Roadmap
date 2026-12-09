# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Tiến độ bộ đề (≥ 150/300 ca); tỷ lệ khớp 2 người chấm (≥ 85%); số người dùng thử đang dùng Mức 0 | Tiếp tục / tăng tốc thu thập ca / điều chỉnh tiêu chí chấm | Trưởng nhóm sản phẩm |
| Ngày 60 | Tỷ lệ người phải sửa bản tóm tắt (< 25% trên ≥ 150 ca); lỗi nghiêm trọng; phản hồi định tính từ 10–15 người dùng | Có đủ điều kiện thử cổng Mức 1 hay chưa; có cần thêm dữ liệu không | Trưởng nhóm sản phẩm + người phụ trách đánh giá |
| Ngày 90 | Tỷ lệ tóm tắt đúng ≥ 85% trên ≥ 200 ca; thời gian đọc giảm ≥ 40%; đã qua cổng Mức 1 chưa | Đi tiếp lên Mức 1 mở rộng / sửa prompt + bộ đề / đổi hướng / dừng mở rộng | Lãnh đạo sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 300–500 ca; chi phí mỗi việc và biên theo mức mới | Đổi mô hình / giữ mô hình cũ / điều chỉnh mức tự động | Trưởng nhóm kỹ thuật + sản phẩm |
| Giá mô hình thay đổi | Chi phí mô hình mỗi việc; biên lợi nhuận Mức 1–2 | Hạ/tăng mức duyệt; xem xét lên mức sớm hơn hoặc tạm dừng mở rộng | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Rủi ro bị nuốt của việc tóm tắt và tìm kiếm; điểm khác biệt (dữ liệu riêng, action item) | Bỏ việc bị nuốt / chuyển sang Mua một phần / đẩy mạnh phần khác biệt | Lãnh đạo sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Phân loại rủi ro còn hiệu lực không; form đồng ý và nhật ký có đủ không | Bổ sung biện pháp kiểm soát; tạm dừng lên mức nếu thiếu bằng chứng tuân thủ | Người phụ trách tuân thủ + lãnh đạo sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Tỷ lệ tóm tắt đúng không vượt 70% dù đã thử nhiều prompt và mô hình, người dùng không thấy giá trị | Điều kiện dừng | Dòng 8 tầng Bây giờ (NẾU hết ngày 90 tỷ lệ đúng < 70% … THÌ dừng mở rộng) |
| 2 | Thiếu bộ đề chuẩn và quy trình chấm thống nhất nên không đo được chất lượng, không dám lên mức | Việc tầng Bây giờ | Việc 1 (xây bộ đề 300 ca) và điều kiện cần tầng Bây giờ |
| 3 | Nền tảng lớn (Google, Microsoft, Notion) ra tính năng tóm tắt + tìm kiếm ghi chú miễn phí hoặc tích hợp sẵn, khách bỏ đi | Rủi ro theo dõi | Dòng rà soát "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" |