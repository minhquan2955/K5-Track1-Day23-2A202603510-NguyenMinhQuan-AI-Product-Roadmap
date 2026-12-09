# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Hiển thị trích dẫn ngay cạnh hạn bàn giao cho nhóm trưởng và nhóm phó | Chốt đúng bảng việc nhanh hơn | Ta tin rằng đặt trích dẫn và nguồn mâu thuẫn cạnh hạn AI đề xuất sẽ giúp người theo dõi phát hiện hạn sai trước khi lưu. | Ngày 60, ít nhất 95% trong 30 lượt đối chiếu có trạng thái người nhận và hạn đúng trong 2 phút. |
| 2 | Xây bộ đề và ghi kết quả đánh giá cho người phụ trách chất lượng | Có căn cứ so sánh các phiên bản Mimir | Ta tin rằng gắn nhãn người nhận, hạn và nguồn cho tình huống sau họp sẽ giúp hai người chấm thống nhất cách xác định một cập nhật đúng. | Ngày 60, đủ 200 lượt gắn nhãn và ≥ 90% đồng thuận trên 30 lượt chấm độc lập. |
| 3 | Phân loại rủi ro và thiết kế quyền sử dụng dữ liệu cho thành viên nhóm | Kiểm soát nguồn chat và biên bản được đưa vào thử nghiệm | Ta tin rằng yêu cầu chọn nguồn và ghi sự đồng ý trước khi nhập sẽ giúp nhóm giới hạn dữ liệu ở các nguồn đã được phép. | Ngày 30, 100% trong 10 tình huống kiểm thử quyền truy cập cho kết quả đúng, gồm ca thiếu đồng ý và ca thu hồi quyền. |
| 4 | Chuyển ca nhận việc mơ hồ hoặc hạn mâu thuẫn sang hàng chờ của nhóm phó | Giảm gán nhầm người và hạn | Ta tin rằng đưa các cam kết thiếu căn cứ vào hàng chờ sẽ giúp nhóm phó xử lý ngoại lệ trước khi bảng việc thay đổi. | Ngày 90, ≥ 95% trong 60 ca mơ hồ được chuyển đúng hàng chờ khi chạy ở chế độ mô phỏng. |
| 5 | Thử tự ghi cập nhật có căn cứ rõ và lưu lịch sử cho người theo dõi | Giảm thời gian duyệt thủ công | Ta tin rằng tự ghi ca rõ trong phạm vi đã duyệt và giữ nút hoàn tác sẽ giúp người theo dõi tiết kiệm thời gian khi đủ bằng chứng an toàn. | Ngày 90, bản mô phỏng giảm ≥ 25% thời gian trung vị so với duyệt từng mục trên 30 lượt ghép cặp. |
| 6 | Khám phá kết nối nhập dữ liệu họp và chat cho nhóm trưởng | Giảm công chọn và nhập nguồn | Ta tin rằng kết nối chỉ đọc với các nguồn được phép sẽ giảm thời gian chuẩn bị buổi họp cho nhóm trưởng. | Ngày 180, kiểm chứng nhu cầu trên 10 buổi họp và chỉ xét lại nếu ≥ 30% thời gian chuẩn bị đang dành cho nhập nguồn. |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Đây là điểm cá nhân theo bằng chứng hiện có. Mức tự tin 0,8 của việc #1 dựa trên lỗi cài trong prototype và thay đổi được nhóm chọn ở Day 19. Mức 0,5 đánh dấu các giả thuyết chưa có số đo vận hành.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,4 | 0,3 | 0,2 | 6,08 | 1 | Tự làm | Day 19 chỉ ra rủi ro cụ thể ở dòng hạn bàn giao. Cách nối hạn với bằng chứng và ngữ cảnh nhóm là phần cần kiểm soát. |
| 2 | 5 | 5 | 0,5 | 2 | 0,3 | 0,2 | 0,1 | 3,71 | 2 | Tự làm | Sẵn sàng đánh giá mới 0,2. Bộ đề và tiêu chí chấm là điều kiện để quyết định có cho phép AI tự ghi hay không. |
| 3 | 5 | 5 | 0,5 | 2 | 0,2 | 0,2 | 0,1 | 3,56 | 3 | Tự làm | Quyền dùng dữ liệu còn thiếu. Xử lý trong cùng gói chuẩn bị với #2 trước khi thu bất cứ dữ liệu họp thật nào. |
| 4 | 4 | 5 | 0,5 | 3 | 0,3 | 0,3 | 0,2 | 1,95 | 4 | Tự làm | Các ca mơ hồ trong Day 19 cho thấy chuyển người xử lý là cần thiết, nhưng cỡ mẫu hiện tại chỉ đủ thiết kế bài thử. |
| 5 | 4 | 4 | 0,5 | 4 | 0,3 | 0,2 | 0,3 | 1,06 | 5 | Tự làm | Sẵn sàng đánh giá 0,2 và chi phí sai cao. Chỉ thử mô phỏng, giữ quyền bật và dừng sau khi đủ cổng. |
| 6 | 3 | 3 | 0,5 | 4 | 0,1 | 0,1 | 0,8 | 0,37 | 6 | Chờ | Quyền truy cập chưa rõ và nền tảng có thể cung cấp sẵn kết nối. Ngày 180 kiểm tra lại công nhập nguồn và khả năng dùng kết nối chỉ đọc. |

- Vì sao việc hạng 1 đứng đầu: Việc #1 có tác động 5/5 và công sức 2/5 vì cải thiện trực tiếp thao tác xác minh trên bảng việc. Tự tin 0,8 dựa trên lỗi trích dẫn quan sát được từ kịch bản Day 19 và lựa chọn của nhóm, còn mức sẵn sàng đánh giá 0,3 phản ánh việc chưa có bộ đề chuẩn.
