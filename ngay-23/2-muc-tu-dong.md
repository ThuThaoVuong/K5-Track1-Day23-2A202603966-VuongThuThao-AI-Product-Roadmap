# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn sẵn bản tóm tắt và danh sách thẻ đề xuất từ ghi chú thô | Đọc, sửa, chấp nhận hoặc từ chối mọi bản tóm tắt trước khi lưu | Không cần: điểm xuất phát | Bộ đề tối thiểu 50 ca để quan sát; thông báo người dùng đang dùng AI; nhật ký cơ bản | 100% | Người dùng cuối (chủ ghi chú) |
| Mức 1 · Hỗ trợ có duyệt | Tự tạo tóm tắt + gắn thẻ cho ghi chú họp đơn giản (≤ 30 phút, 1 chủ đề chính) | Duyệt mẫu 25% và mọi ca AI đánh dấu không chắc; sửa khi cần | Tỷ lệ người phải sửa < 20% trên ≥ 300 ca; lỗi nghiêm trọng (sai ý chính) = 0; trưởng nhóm sản phẩm xác nhận | Bộ đề ≥ 300 ca; quyền dùng dữ liệu ghi chú thử nghiệm; form đồng ý cơ bản; hàng chờ duyệt | 25% | Người dùng cuối + trưởng nhóm sản phẩm (mẫu) |
| Mức 2 · Tự động một phần | Tự tóm tắt + gắn thẻ hầu hết ghi chú họp và chat; tự chuyển người khi độ tin cậy thấp | Xử lý ca chuyển lên; kiểm tra ngẫu nhiên 10% | Tỷ lệ đúng ≥ 90% trên ≥ 500 ca bộ đề; thời gian tìm lại trung bình ≤ 40 giây trên ≥ 100 truy vấn; trưởng nhóm sản phẩm + người phụ trách tuân thủ xác nhận | Bộ đề ≥ 500 ca; phân loại rủi ro hoàn tất; nhật ký đầy đủ + bảng giám sát; quyền dừng hệ thống | 10% | Người phụ trách ca chuyển lên |
| Mức 3 · Tự động có giám sát | Tự tóm tắt, gắn thẻ, gợi ý action item và lưu vào kho tìm kiếm cho hầu hết nguồn | Theo dõi bảng số liệu hàng tuần; xử lý ngoại lệ và khiếu nại | Tỷ lệ đúng ≥ 95% trên ≥ 1.000 ca; 0 lỗi nghiêm trọng trên 1.000 ca (lỗi thật < 0,3%); so sánh nhóm có/không dùng; lãnh đạo sản phẩm xác nhận | Dữ liệu tự cập nhật; kế hoạch giữ kỹ năng người duyệt; biện pháp kiểm soát theo Luật AI; đường lùi về Mức 2 | 5% | Lãnh đạo sản phẩm (giám sát) |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120
- Chi phí hạ tầng, công cụ khác mỗi việc: 80
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 80.000
- Doanh thu hoặc giá trị mỗi việc: 2.500
- Nguồn các số trên: ước lượng của nhóm: mô hình ≈ 120 đ/lượt tóm tắt ngắn; hạ tầng (lưu trữ + embedding) ≈ 80 đ; duyệt 1,5 phút × 80.000 đ/giờ; giá trị = ước lượng 3–4 phút tiết kiệm × 80.000 đ/giờ ≈ 2.500 đ

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 2.200 | 12% |
| Mức 1 | 25% | 700 | 72% |
| Mức 2 | 10% | 400 | 84% |
| Mức 3 | 5% | 300 | 88% |

- Kết luận từ bảng C: Biên ≥ 60% chỉ đạt từ Mức 1 trở đi (72%). Mức 0 chỉ 12% nên phải ngắn và nhỏ (chỉ để thu thập dữ liệu và thói quen người dùng). Đích chính là Mức 2 (biên 84%) khi đã qua cổng chất lượng; Mức 3 là mục tiêu dài hạn khi giám sát ổn định.