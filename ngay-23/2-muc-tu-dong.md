# 3 · Các mức tự động và cổng đánh giá

Phạm vi là cập nhật người nhận, hạn bàn giao và trạng thái đầu việc sau họp. Một ca là một lượt đối chiếu một đầu việc với nguồn được phép. Gán sai người nhận hoặc sai hạn đã công bố được tính là lỗi nghiêm trọng. Các tỷ lệ duyệt là ước lượng vận hành, gồm ca mơ hồ và mẫu ngẫu nhiên. Nếu số ca cần người xử lý vượt tỷ lệ dự kiến, ưu tiên duyệt đủ.

## A · Bốn mức tự động của sản phẩm

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Trích người nhận, hạn và nguồn, gắn cờ nếu thiếu hoặc mâu thuẫn | Đối chiếu, sửa hoặc bỏ và duyệt từng mục trước khi lưu | Không cần: điểm xuất phát | Dữ liệu giả lập hoặc được phép dùng, hiển thị đề xuất của AI và nguồn gốc, có người phụ trách bảng việc | 100% | Nhóm trưởng hoặc nhóm phó |
| Mức 1 · Hỗ trợ có duyệt | Tự ghi các mục đơn giản có lời nhận trực tiếp và hạn rõ, chuyển mục mơ hồ vào hàng chờ | Duyệt toàn bộ ca mơ hồ và mẫu ngẫu nhiên của mục rõ trước khi chốt bảng | 0 lỗi nghiêm trọng trên ≥ 500 ca độc lập đủ điều kiện tự ghi ở chế độ mô phỏng (xấp xỉ dưới 0,6% theo quy tắc ba). Chuyển đúng ≥ 95% trên ít nhất 60 ca mơ hồ riêng. Người phụ trách chất lượng xác nhận. | Bộ đề có nhãn và nguồn được phép, hàng chờ và nhật ký, người dùng biết phạm vi AI đọc, nhóm phó có thể chặn chốt bảng | 50% | Nhóm phó, nhóm trưởng thay ca |
| Mức 2 · Tự động một phần | Tự ghi phần lớn mục đúng phạm vi, chuyển ngoại lệ và giữ lịch sử để hoàn tác | Xử lý hàng chờ, kiểm ngẫu nhiên và tạm tắt nếu lỗi tăng | Trên ≥ 1.000 ca đủ điều kiện tự ghi có 0 lỗi nghiêm trọng (xấp xỉ dưới 0,3%). Đánh giá dễ kiểm tra đạt ≥ 80% trên ít nhất 30 người dùng trả lời. Người phụ trách chất lượng và chủ sản phẩm xác nhận. | Hoàn tất phân loại rủi ro và kiểm soát quyền, theo dõi tỷ lệ lỗi và thử nút tắt lẫn hoàn tác, chỉ định người xử lý ngoại lệ | 25% | Nhóm phó và người phụ trách chất lượng |
| Mức 3 · Tự động có giám sát | Xử lý trọn luồng cập nhật từ nguồn được phép trong phạm vi đã xác nhận, gắn cờ ngoại lệ | Theo dõi bảng chỉ số, kiểm mẫu, xử lý ngoại lệ và lùi mức khi vượt ngưỡng | Trên ≥ 3.000 ca đủ điều kiện tự ghi có 0 lỗi nghiêm trọng (xấp xỉ dưới 0,1%). ≥ 95% trong ít nhất 500 ca ngoại lệ được chuyển đúng. Chủ sản phẩm và người phụ trách dữ liệu xác nhận. | Có cảnh báo và nhật ký kiểm tra, diễn tập khôi phục và thu hồi quyền, có người trực khi cần dừng hoặc lùi mức | 10% | Người phụ trách vận hành và nhóm phó khi có ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

- Chi phí mô hình mỗi việc: 150 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 50 đồng
- Số phút mỗi lần duyệt: 1 phút
- Chi phí một giờ của người duyệt: 60.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 2.000 đồng
- Nguồn các số trên: Ước lượng cá nhân để lập kế hoạch. Tạm dự trù 150 đồng cho lượt mô hình đọc đoạn trích và 50 đồng cho lưu vết, kiểm tra và xử lý nền. Giả định mất 1 phút để duyệt một mục, định giá thời gian 60.000 đồng/giờ và đặt 2 phút tiết kiệm mỗi lượt làm giả định giá trị (2 ÷ 60 × 60.000 = 2.000 đồng). Đo lại bằng thao tác tay so với có AI và nhật ký sử dụng trong đợt thử.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.200 | 40% |
| Mức 1 | 50% | 700 | 65% |
| Mức 2 | 25% | 450 | 78% |
| Mức 3 | 10% | 300 | 85% |

- Kết luận từ bảng C: Theo giá trị thời gian giả định, Mức 0 có biên 40% nên dùng để thử. Mức 1 đạt 65%, là mức đầu tiên đạt mục tiêu 60% và là đích gần. Mức 2 và 3 chỉ cân nhắc khi đạt cổng và đo lại chi phí. Đây là biên trên giá trị thời gian ước lượng, chưa có doanh thu xác nhận.
