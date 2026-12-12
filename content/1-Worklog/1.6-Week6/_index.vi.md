---
title: "Worklog Tuần 6"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Chủ đề:** Xây dựng prompt Extraction Agent và khung đánh giá rủi ro  
**Thời gian:** 19/10/2026 – 25/10/2026

### Mục tiêu tuần 6

* Thiết kế prompt trích xuất thông tin có cấu trúc từ từng điều khoản.
* Xây dựng khung quy tắc đánh giá rủi ro và phương pháp tính điểm tham chiếu trong Python.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | **Thiết kế chức năng Extraction Agent:** Tập trung xác định nhiệm vụ và cách thức hoạt động của Extraction Agent trong quy trình xử lý của ContractGuard. Xây dựng yêu cầu đầu vào dựa trên các điều khoản hợp đồng đã được nhận diện và phân loại từ những bước trước. Nghiên cứu cách Agent có thể thu thập các thông tin quan trọng như giá trị tiền tệ, ngày tháng, nghĩa vụ và điều kiện ràng buộc, đồng thời đảm bảo mọi dữ liệu trích xuất đều có thể đối chiếu với nội dung tài liệu gốc. Phân định rõ phạm vi hoạt động của Agent, không để thành phần này tự ý thay đổi phân loại điều khoản, đánh giá mức độ rủi ro hoặc bổ sung những thông tin không tồn tại trong hợp đồng. **Xây dựng prompt và kiểm soát kết quả đầu ra:** Bắt đầu soạn thảo các chỉ dẫn nhằm định hướng Agent trả về kết quả theo cấu trúc JSON thống nhất. Chú trọng yêu cầu giữ nguyên ngôn ngữ ban đầu của hợp đồng và cung cấp đoạn trích dẫn làm căn cứ cho từng thông tin được thu thập. Tìm hiểu cách xử lý những trường hợp dữ liệu không đầy đủ, nội dung khó xác định hoặc không xuất hiện trong tài liệu. Đồng thời bổ sung các quy tắc nhằm hạn chế thông tin trùng lặp và những kết quả không có căn cứ. **Xây dựng cấu trúc dữ liệu và kiểm tra tính hợp lệ:** Thiết kế các cấu trúc dữ liệu ban đầu để lưu trữ thông tin đã trích xuất, kết hợp xây dựng những bước kiểm tra các trường bắt buộc, kiểu dữ liệu và mối liên hệ giữa giá trị được nhận diện với đoạn trích dẫn tương ứng. Tiến hành xem xét mức độ khớp giữa bằng chứng văn bản và điều khoản nguồn, đồng thời ghi chú những trường hợp cần được xác minh thêm. **Nghiên cứu phương pháp đánh giá rủi ro:** Chuyển sang tìm hiểu thành phần Risk Assessment, tập trung nghiên cứu cách nhận diện những vấn đề tiềm ẩn ở cấp độ từng điều khoản. Xây dựng danh sách chỉ báo rủi ro ban đầu, xem xét các trường hợp hợp đồng thiếu những mục quan trọng và sắp xếp các vấn đề liên quan thành từng nhóm. Thử nghiệm một số trọng số, ngưỡng đánh giá và công thức tính toán tham khảo bằng Python để tìm hiểu cách kết hợp các chỉ báo thành kết quả đánh giá tổng thể. **Kiểm tra thử nghiệm và ghi nhận kết quả:** Xem xét một số trường hợp mẫu để quan sát cách các quy tắc trích xuất và chỉ báo rủi ro hoạt động với những dạng dữ liệu khác nhau. Ghi lại các hạn chế của phương pháp hiện tại, đặc biệt là những kết quả được nhận diện bằng Regex cần được kiểm tra thủ công trước khi xem là bằng chứng rủi ro có giá trị. Tổng hợp các kết quả nghiên cứu và ghi chú kỹ thuật để tiếp tục trao đổi, điều chỉnh cùng nhóm trong những giai đoạn tiếp theo. | 10/23/2026 | 10/23/2026 |

### Kết quả đạt được tuần 6

* Hoàn thiện bộ thiết kế ban đầu cho Extraction Agent, bao gồm hệ thống chỉ dẫn, các ví dụ tham khảo, cấu trúc dữ liệu đầu ra và cơ chế kiểm tra nhằm đảm bảo thông tin trích xuất có căn cứ từ nội dung hợp đồng gốc.
* Xây dựng khung đánh giá sơ bộ dựa trên các quy tắc nhận diện dấu hiệu bất thường ở từng điều khoản và kiểm tra những nội dung quan trọng có khả năng bị thiếu trong hợp đồng. Tổ chức các chỉ báo thử nghiệm thành sáu nhóm rủi ro trong notebook.
* Xây dựng các công thức tính toán tham chiếu bằng Python, tạo cơ sở ban đầu cho việc phát triển logic chấm điểm của Risk Agent trong các giai đoạn tiếp theo. Các trọng số và ngưỡng đánh giá hiện vẫn mang tính thử nghiệm, chưa được hiệu chỉnh hoặc kiểm chứng theo tiêu chuẩn pháp lý chuyên môn.

### Liên hệ với kiến trúc tổng thể

**Chức năng của ba AI Agent – Classification và Risk Scoring:** các nội dung được phát triển trong notebook đóng vai trò hỗ trợ thử nghiệm cho hai chức năng quan trọng trong kiến trúc gồm ba AI Agent. Extraction Agent được thiết kế để nhận diện, trích xuất và sắp xếp các thông tin thực tế cùng metadata từ từng điều khoản hợp đồng, qua đó cung cấp dữ liệu đầu vào cần thiết cho quá trình Classification. Song song đó, bộ quy tắc đánh giá và các công thức chấm điểm sơ bộ được xây dựng nhằm nghiên cứu phương pháp phát hiện và xác định mức độ rủi ro tiềm ẩn trong hợp đồng. Notebook cũng tích hợp các cấu hình prompt và bước kiểm tra bằng Python để đánh giá cấu trúc, tính nhất quán của kết quả trong môi trường offline. Những thành phần này hiện vẫn thuộc phạm vi phát triển và thử nghiệm, chưa thực hiện gọi Gemini thông qua API và chưa được triển khai thành các AI Agent độc lập trên EC2.
