# 4 · Lịch rà soát và khám nghiệm trước

## A · Lịch rà soát

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | ≥ 100 lượt có nhãn và 10/10 ca kiểm quyền đạt | Tiếp tục với nguồn được phép nếu đạt. Nếu lỗi quyền, khóa nhập nguồn thật và dùng ca giả lập. | Người phụ trách dữ liệu và chất lượng |
| Ngày 60 | ≥ 95% trong 30 lượt xác minh đúng trong 2 phút, bộ đề đủ 200 lượt, chi trực tiếp ≤ 300.000 đồng | Giao Mức 0 nếu đạt. Dừng mở rộng và giữ duyệt 100% nếu thiếu mẫu hoặc dưới ngưỡng chất lượng. | Chủ sản phẩm |
| Ngày 90 | Cổng Mức 1 đạt 0 lỗi nghiêm trọng trên ≥ 500 ca đủ điều kiện tự ghi và chuyển đúng ≥ 95% trên ≥ 60 ca mơ hồ | Bật Mức 1 nếu đạt. Nếu thiếu mẫu thì giữ Mức 0. Nếu có lỗi nghiêm trọng thì sửa và chạy lại. | Chủ sản phẩm ký sau khi người phụ trách chất lượng xác nhận |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | 0 lỗi nghiêm trọng trên 200 ca hồi quy, chi phí không cao hơn 10% so với mô hình hiện tại | Thử mô hình thay thế ở chế độ mô phỏng. Chạy lại cổng tương ứng trước khi cho tự ghi, hoặc dùng quy trình thủ công nếu mô hình cũ ngừng trước. | Người phụ trách kỹ thuật |
| Giá mô hình thay đổi | Chi phí mô hình mỗi lượt thay đổi ≥ 20% hoặc biên Mức 1 dưới 60% | Tính lại dự toán, so lựa chọn khác và giữ mức duyệt hiện tại trong khi thử. | Chủ sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Trên 30 lượt đối chiếu, công cụ có sẵn đạt ≥ 95% đúng trong 2 phút và cho kiểm nguồn, phân quyền và hoàn tác | So tổng chi phí và cân nhắc mua kết nối hoặc dùng tính năng có sẵn nếu đáp ứng điều kiện. | Chủ sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Có ≥ 1 yêu cầu áp dụng chưa có biện pháp kiểm soát trước hạn | Tắt luồng đọc nguồn bị ảnh hưởng, ghi người phụ trách và mốc xử lý trước khi mở lại. | Người phụ trách dữ liệu |

## B · Khám nghiệm trước

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI chốt sai hạn từ biên bản khi tin nhắn sau họp cập nhật một hạn khác, kéo theo một việc phụ thuộc bị trễ. | Điều kiện dừng | Dòng 8 tầng Bây giờ và Tiếp theo. |
| 2 | Thành viên không đồng ý cho đọc chat hoặc không biết thu hồi quyền, làm nhóm mất dữ liệu để thử. | Việc tầng Bây giờ | Việc #3 trong gói chuẩn bị ở dòng 1, theo dõi quyền tại Ngày 30. |
| 3 | Nền tảng họp có sẵn một tính năng tương đương, người dùng không còn muốn nhập nguồn vào Mimir. | Rủi ro theo dõi | Dòng đối thủ hoặc nền tảng lớn ở mục A và quyết định cho việc #6. |
