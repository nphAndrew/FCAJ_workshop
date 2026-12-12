---
title: "Worklog Tuần 10"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Chủ đề:** Kiểm thử notebook, chuẩn hóa schema và đóng gói prompt  
**Thời gian:** 16/11/2026 – 22/11/2026

### Mục tiêu tuần 10

* Tự làm tại nhà, kiểm thử và rà soát toàn bộ notebook cá nhân.
* Kiểm tra tính nhất quán giữa JSON, prompt, schema, rule và công thức; chuẩn bị gói sản phẩm bàn giao.

### Các công việc đã làm trong tuần

*Làm việc tại nhà trong tuần 10 (16–22/11).*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| Tại nhà | **Rà soát quy trình xử lý trong Notebook (4.1–4.5):** kiểm tra lại toàn bộ luồng xử lý tài liệu, từ bước lựa chọn hợp đồng đến khi tạo dữ liệu đầu ra có cấu trúc. Thử nghiệm với nhiều tài liệu mẫu để kiểm tra việc nhận diện tệp, phát hiện dữ liệu trùng lặp, trích xuất văn bản, phân tách điều khoản và tạo JSON. Kiểm tra những trường hợp bị thiếu nội dung, định dạng chưa được hỗ trợ hoặc cấu trúc hợp đồng không rõ ràng, đồng thời ghi nhận các dữ liệu cần được xem xét thủ công. **Kiểm thử offline và đánh giá kết quả (4.5b-test):** thực hiện các tình huống kiểm thử trên bộ dữ liệu mẫu nhằm kiểm tra cơ chế nhận diện quy tắc, phát hiện nội dung còn thiếu, xử lý điều khoản trùng lặp và tính toán điểm rủi ro. Đối chiếu kết quả giữa các lần chạy để tìm ra những thay đổi bất thường hoặc sai lệch trong quá trình tính toán. **Kiểm tra và chuẩn hóa dữ liệu:** đối chiếu JSON được tạo ra với các schema tương ứng, tập trung vào tên trường, kiểu dữ liệu, mã điều khoản, nội dung dẫn chứng và giới hạn điểm số. So sánh kết quả thực tế với các yêu cầu trong prompt để phát hiện những điểm chưa thống nhất và các trường hợp chưa có đủ bằng chứng. **Tạo ví dụ và sắp xếp tài liệu dự án:** tạo lại dữ liệu ví dụ tham khảo từ bộ hợp đồng mới nhất, kiểm tra việc lưu giữ mã hợp đồng, mã điều khoản và thông tin nguồn. Tập hợp dữ liệu đã cập nhật, danh mục điều khoản, quy tắc đánh giá, schema và bốn tệp prompt thành một gói ZIP thống nhất để thuận tiện cho nhóm sử dụng và tích hợp ở giai đoạn tiếp theo. **Ghi nhận kết quả kiểm thử:** tổng hợp số lượng hợp đồng và điều khoản đã xử lý, kết quả kiểm tra dữ liệu, các trường hợp cần rà soát và những giới hạn phát hiện trong quá trình kiểm thử offline. Ghi lại các vấn đề còn tồn đọng để tiếp tục xử lý trong giai đoạn phát triển tiếp theo. | 11/16/2026 | 11/22/2026 |

### Kết quả đạt được tuần 10

* Hoàn thành một lượt xử lý dữ liệu trong notebook với 100 hợp đồng mẫu và 3.234 điều khoản được trích xuất. Kết quả ghi nhận 92 tài liệu ở trạng thái needs_review và 8 tài liệu ở trạng thái completed. Làm rõ rằng completed chỉ thể hiện quá trình xử lý đã hoàn tất, không đồng nghĩa với việc nội dung hợp đồng đã được phê duyệt về mặt pháp lý; các nhãn dữ liệu hiện tại vẫn cần được rà soát trước khi sử dụng để huấn luyện mô hình.
* Tổng hợp kết quả kiểm thử 4.5b-test với 55 trường hợp regex đạt yêu cầu. Các bài kiểm tra mô phỏng về tính điểm rủi ro và xây dựng báo cáo cũng hoàn thành thành công trong môi trường offline. Đây là kết quả kiểm tra logic xử lý trên dữ liệu giả lập, không phải đánh giá độ chính xác của mô hình AI.
* Chuẩn bị bốn tài liệu prompt cho hai vai trò Extraction và Risk, cùng sáu ví dụ tham khảo được tạo tự động, mỗi vai trò gồm ba ví dụ. Sắp xếp các schema và quy tắc đánh giá liên quan để phục vụ quá trình rà soát và bàn giao cho nhóm. Ghi nhận rằng các ví dụ được tạo tự động vẫn cần kiểm chứng thủ công và chưa thể xem là dữ liệu chuẩn đã được xác thực.
* Xuất một gói ZIP tổng hợp từ notebook, bao gồm các tệp JSON đã xử lý, danh mục điều khoản, tài liệu prompt, quy tắc đánh giá, schema và manifest quản lý tệp. Đồng thời ghi nhận rõ phạm vi hiện tại của sản phẩm: chưa thực hiện gọi LLM API, chưa tạo embedding thực tế và chưa tiến hành kiểm chứng end-to-end trên môi trường AWS.
### Liên hệ với kiến trúc tổng thể

Đóng góp phục vụ **Document processing**, chức năng **Classification** và **Risk Scoring** ở luồng số 5–6. Schema, dữ liệu và prompt là sản phẩm nghiên cứu hỗ trợ nhóm đối chiếu khi tích hợp, không xác nhận đã tích hợp với LangGraph hay Worker/S3/SQS ở luồng số 7. Đây là kiểm thử notebook riêng, không phải kiểm thử hệ thống triển khai của nhóm.
