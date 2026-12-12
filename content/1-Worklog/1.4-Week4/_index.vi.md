---
title: "Worklog Tuần 4"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Chủ đề:** Trích xuất văn bản và chia điều khoản bằng Google Colab  
**Thời gian:** 05/10/2026 – 11/10/2026

### Mục tiêu tuần 4

* Xây dựng môi trường thử nghiệm và chuẩn bị bộ hợp đồng mẫu.
* Trích xuất dữ liệu văn bản, chia điều khoản và bảo toàn thông tin để có thể đối chiếu với nguồn.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 4 | **Xây dựng notebook chuẩn bị dữ liệu:** Thiết lập môi trường làm việc cá nhân trên Google Colab và tạo notebook `ContractGuard.ipynb` để phục vụ quá trình nghiên cứu, thử nghiệm ban đầu. Tiến hành xây dựng cơ chế lựa chọn tài liệu theo danh sách có sẵn hoặc lấy mẫu ngẫu nhiên với quy mô từ 10 đến 100 tệp. Mỗi tài liệu được gán một mã định danh theo định dạng HD-xxx, đồng thời lưu lại tên tệp và mã hash nhằm thuận tiện cho việc quản lý, đối chiếu và tái sử dụng dữ liệu. Kiểm tra các mẫu đã được xử lý trước đó để hạn chế tình trạng trùng lặp trong quá trình thử nghiệm. **Đọc và xử lý nội dung hợp đồng:** Tìm hiểu cách trích xuất văn bản từ nhiều định dạng tài liệu như TXT, PDF và DOCX. Thực hiện chuẩn hóa nội dung sau khi trích xuất, đồng thời cố gắng giữ lại vị trí dòng và ký tự ban đầu để có thể truy xuất ngược về tài liệu nguồn. Ghi nhận riêng những trường hợp tệp bị lỗi, nội dung không đầy đủ hoặc chất lượng văn bản chưa đảm bảo để kiểm tra thêm. **Phân tách và tổ chức điều khoản:** Nghiên cứu cấu trúc thường gặp trong hợp đồng tiếng Việt và tiếng Anh, chú ý đến tiêu đề, số thứ tự và cách đánh dấu từng điều khoản. Thử nghiệm phương pháp chia nội dung thành các phần nhỏ hơn, gán mã riêng và phân loại sơ bộ dựa trên tiêu đề cũng như nội dung của từng phần. Đối với những điều khoản chưa đủ cơ sở để xác định nhóm phù hợp, tạm thời giữ ở danh mục chưa phân loại để tránh gán nhãn thiếu chính xác. **Kiểm tra và hoàn thiện kết quả:** Chạy thử notebook với một số tài liệu mẫu, đối chiếu nội dung đã xử lý với tệp ban đầu nhằm phát hiện đoạn văn bị thiếu, ranh giới điều khoản chưa hợp lý hoặc vị trí tham chiếu chưa chính xác. Tiến hành ghi chú các lỗi phát hiện được, điều chỉnh một số bước xử lý và tổng hợp những vấn đề cần tiếp tục cải thiện trong các buổi làm việc tiếp theo. | 10/07/2026 | 10/07/2026 |

### Kết quả đạt được tuần 4

* Hoàn thiện bước đầu quy trình xử lý tài liệu trên Google Colab, từ khâu tiếp nhận các tệp hợp đồng đến trích xuất và sắp xếp nội dung thành dữ liệu có cấu trúc phục vụ những công đoạn tiếp theo.
* Tổ chức các phần nội dung hợp đồng thành từng bản ghi riêng biệt, giúp việc tra cứu, quản lý và chuyển giao thông tin cho các thành phần khác trong hệ thống ContractGuard trở nên thuận tiện hơn.
* Ghi nhận những hạn chế ban đầu liên quan đến khả năng đọc tài liệu, bảo toàn nội dung và phân loại điều khoản tự động. Nhận thấy kết quả phân loại hiện tại vẫn cần được kiểm tra thủ công và cải thiện thêm trước khi sử dụng làm dữ liệu đánh giá chính thức.

### Liên hệ với kiến trúc tổng thể

**Chuẩn bị và xử lý tài liệu – luồng 5:** xây dựng quy trình thử nghiệm độc lập nhằm đọc nội dung từ các tệp PDF và DOCX, chia văn bản thành những phần nhỏ hơn và chuẩn bị dữ liệu cho các bước xử lý tiếp theo của AI Agent. Phiên bản hiện tại được chạy trên các tài liệu mẫu bằng Google Colab, phục vụ mục đích nghiên cứu và thử nghiệm. Quy trình này chưa kết nối với hàng đợi SQS và không thay thế hay triển khai dịch vụ OCR của nhóm. Bên cạnh đó, bước phân loại điều khoản ban đầu giúp chuẩn bị dữ liệu có cấu trúc để cung cấp đầu vào cho chức năng Classification.
