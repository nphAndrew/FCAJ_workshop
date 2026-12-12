---
title: "Worklog Tuần 7"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Chủ đề:** Phát triển prompt Risk Agent và kiểm chứng rule  
**Thời gian:** 26/10/2026 – 01/11/2026

### Mục tiêu tuần 7

* Phát triển prompt xác minh dấu hiệu rủi ro dựa trên khung rule đã xây dựng.
* Xác định cách biểu diễn kết quả kiểm chứng, bằng chứng và trường hợp chưa đủ thông tin.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 4 | **Thiết kế đầu vào cho Risk Agent (4.5c):** xây dựng cấu trúc prompt để Risk Agent phân tích từng điều khoản dựa trên nội dung, nhóm điều khoản và các quy tắc tiềm năng được đề xuất từ bước nhận diện ban đầu. Tập trung đánh giá ý nghĩa và ngữ cảnh của điều khoản thay vì chỉ dựa vào việc khớp từ khóa. **Đánh giá quy tắc:** thiết lập ba kết quả xử lý gồm confirmed (xác nhận), rejected (bác bỏ) và needs_review (cần xem xét thêm). Yêu cầu mỗi kết luận phải có dẫn chứng trích nguyên văn từ hợp đồng, đồng thời ngăn việc đưa ra nhận định thiếu căn cứ, tự tạo lý do hoặc xem các trường hợp chưa chắc chắn là vi phạm đã được xác nhận. **Kiểm tra kết quả:** xây dựng cấu trúc đầu ra và các quy tắc kiểm định nhằm xác minh mã quy tắc, tính phù hợp giữa các nhóm điều khoản, mã định danh điều khoản và bằng chứng đi kèm. Những trường hợp chưa có đủ căn cứ được tách riêng để tiếp tục rà soát. **Tổng hợp mức độ rủi ro hợp đồng:** phác thảo cách tổng hợp kết quả đánh giá từ từng điều khoản thành nhận định rủi ro ở cấp độ toàn hợp đồng, đồng thời phân biệt rõ bước xác minh từng điều khoản với bước chấm điểm tổng thể, làm cơ sở để tiếp tục hoàn thiện công thức tính điểm trong Tuần 8–9. | 10/27/2026 | 10/27/2026 |

### Kết quả đạt được tuần 7

* Xây dựng bộ hướng dẫn và cấu trúc phản hồi cho Risk Agent nhằm phân biệt các rủi ro đã được xác nhận, quy tắc bị bác bỏ và những trường hợp cần xem xét thêm.
* Bổ sung nguyên tắc đánh giá dựa trên bằng chứng, bảo đảm mỗi kết luận đều có căn cứ từ nội dung hợp đồng gốc và không đưa ra cảnh báo thiếu cơ sở.
* Thiết kế các bước kiểm tra đầu ra để phát hiện dữ liệu bị thiếu, mã quy tắc không nhất quán, mã điều khoản sai lệch và dẫn chứng không phù hợp.
* Hoàn thiện cách tổ chức hai luồng xử lý verify_clause và score_contract trong notebook, tách biệt việc xác minh từng điều khoản với quá trình tổng hợp rủi ro toàn hợp đồng.
* Rà soát kết quả đầu ra và điều chỉnh logic xử lý, tạo cơ sở cho các bước kiểm thử, sửa lỗi và tích hợp Risk Agent tiếp theo.

### Liên hệ với kiến trúc tổng thể

**Quy trình đánh giá rủi ro – luồng 6:** tập trung nghiên cứu và hoàn thiện logic phục vụ việc nhận diện, đánh giá và xác minh các rủi ro tiềm ẩn trong hợp đồng thuộc kiến trúc ba AI Agent. Quy trình thử nghiệm thực hiện đối chiếu từng điều khoản với các quy tắc đã được thiết lập, sau đó kiểm tra xem nội dung hợp đồng có cung cấp đủ bằng chứng để đưa ra nhận định rủi ro hay không. Đồng thời, phân biệt những kết quả đã có căn cứ xác nhận với các trường hợp còn thiếu thông tin hoặc cần được xem xét thêm. Đây là cơ sở thử nghiệm ban đầu cho chức năng Risk Scoring trong quy trình xử lý AI tổng thể. Tuy nhiên, phạm vi hiện tại vẫn giới hạn ở việc thử nghiệm các quy tắc và kiểm tra kết quả offline trên dữ liệu hợp đồng mẫu, chưa triển khai giao tiếp MCP, tích hợp dịch vụ truy xuất dữ liệu pháp lý, kết nối cơ sở dữ liệu Qdrant hoặc thực thi LLM thực tế.
