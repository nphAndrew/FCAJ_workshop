---
title: "Worklog Tuần 8"
date: 2026-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Chủ đề:** Hoàn thiện prompt, công thức  
**Thời gian:** 02/11/2026 – 08/11/2026

**Mốc hoàn thành chung:** 10/11/2026 (tuần 8–9).

### Mục tiêu tuần 8

* Tiếp tục hoàn thiện cách tổ chức prompt và các ràng buộc của hai vai trò.
* Đồng bộ hướng dẫn đầu vào, đầu ra và ví dụ với schema/validator.

### Các công việc đã làm trong tuần

*Bắt đầu từ ngày lên công ty 03/11 và tiếp tục hoàn thiện đến mốc chung ngày 10/11.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 5 | **Hoàn thiện tài liệu hướng dẫn cho các Agent (4.5d):** tiến hành sắp xếp và hệ thống hóa tài liệu làm việc của Extraction Agent và Risk Agent thành các phần riêng biệt, bao gồm quy trình thực hiện, giới hạn xử lý, định dạng đầu ra và logic đánh giá. Rà soát nhiệm vụ cũng như trình tự hoạt động của từng Agent để bảo đảm việc trích xuất thông tin hợp đồng được phân tách rõ ràng với quá trình nhận diện và đánh giá rủi ro. **Điều chỉnh Prompt:** cập nhật nội dung hướng dẫn nhằm làm rõ dữ liệu đầu vào, kết quả mong đợi và cách xử lý trong từng tình huống. Đối chiếu các chỉ dẫn với cấu trúc JSON và logic kiểm tra dữ liệu để phát hiện những điểm chưa thống nhất. Bổ sung yêu cầu giữ nguyên nội dung trích dẫn từ hợp đồng, hạn chế thông tin trùng lặp, không tự suy diễn khi thiếu căn cứ và xử lý phù hợp đối với các trường hợp chưa rõ ràng. **Chuẩn bị dữ liệu ví dụ (4.5e):** tìm hiểu và xây dựng cách tạo các ví dụ tham khảo từ những hợp đồng được lựa chọn trong mỗi lần chạy notebook. Bảo đảm dữ liệu ví dụ đi kèm mã hợp đồng, mã điều khoản và thông tin nguồn để thuận tiện cho việc truy xuất và đối chiếu. **Kiểm tra và rà soát nội dung:** so sánh kết quả mẫu với hướng dẫn của hai Agent, nhận diện những tình huống có thể gây nhầm lẫn và điều chỉnh lại các chỉ dẫn chưa rõ nghĩa. Đồng thời, sắp xếp các tài liệu sau khi cập nhật và ghi lại những nội dung cần tiếp tục kiểm chứng trong các buổi phát triển tiếp theo. | 11/03/2026 | 11/10/2026 |

### Kết quả đạt được tuần 8

* Hoàn thiện cấu trúc tài liệu hướng dẫn với bốn tệp prompt riêng biệt, trong đó mỗi Agent có hai tệp phụ trách các nội dung khác nhau. Đồng thời, xây dựng quy trình tạo dữ liệu ví dụ từ những hợp đồng được lựa chọn trong mỗi lần chạy notebook.
* Rà soát và đồng bộ nội dung prompt, yêu cầu đầu ra, cấu trúc JSON và các quy tắc kiểm định nhằm hạn chế sai lệch giữa các thành phần, chuẩn bị cho việc hoàn thiện công thức chấm điểm rủi ro trong Tuần 9.
* Tổng hợp các nội dung đã điều chỉnh và ghi lại những vấn đề cần tiếp tục xử lý, đánh dấu giai đoạn hoàn thiện này theo cột mốc kết thúc Tuần 9 vào ngày 10/11/2026.

### Liên hệ với kiến trúc tổng thể

**Chuẩn bị quy trình hoạt động cho AI Agent – Classification và Risk Scoring:** xây dựng hệ thống hướng dẫn có cấu trúc nhằm xác định cách các thành phần AI tiếp nhận, xử lý và trả về thông tin hợp đồng. Làm rõ các trường dữ liệu đầu vào, trình tự xử lý, định dạng kết quả và điều kiện kiểm tra để hỗ trợ quá trình phân loại điều khoản và đánh giá rủi ro được nhất quán. Bên cạnh đó, tổ chức dữ liệu trung gian và các thông tin tham chiếu cần thiết cho việc chuyển giao kết quả giữa những tác vụ liên quan đến từng Agent, qua đó chuẩn bị cơ sở cho sự phối hợp trong kiến trúc ba AI Agent. Tuy nhiên, phần công việc này mới dừng ở thiết kế dữ liệu và quy trình hỗ trợ phối hợp; notebook chưa triển khai workflow hoặc cơ chế điều phối Agent bằng LangGraph.
