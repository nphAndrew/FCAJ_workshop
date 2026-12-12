---
title: "Worklog Tuần 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Chủ đề:** Chốt phương án đề tài ContractGuard  
**Thời gian:** 28/09/2026 – 04/10/2026

### Mục tiêu tuần 3

* Tham gia trao đổi, chốt đề tài và tìm hiểu vấn đề cần giải quyết của dự án.
* Tiếp nhận nhiệm vụ cá nhân được nhóm phân công.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 6 | **Thảo luận và định hướng dự án:** Tham gia trao đổi cùng các thành viên để xem xét những ý tưởng có thể triển khai và thống nhất lựa chọn ContractGuard làm đề tài chung. Đây là ứng dụng hỗ trợ phân tích hợp đồng bằng AI, hướng đến việc phát hiện các điều khoản và nội dung có khả năng tiềm ẩn rủi ro cần được xem xét kỹ hơn. **Tìm hiểu quy trình xử lý:** Dành thời gian phân tích các công đoạn chính của hệ thống, bao gồm tiếp nhận tài liệu hợp đồng, phân tách nội dung thành từng điều khoản, phân loại thông tin, trích xuất dữ liệu quan trọng, đánh giá mức độ rủi ro và tổng hợp kết quả phân tích. **Nghiên cứu và chuẩn bị kỹ thuật:** Bắt đầu tìm hiểu các phương pháp xử lý dữ liệu hợp đồng trên Google Colab, đồng thời phác thảo cấu trúc notebook để phục vụ quá trình thử nghiệm. Tìm hiểu cách xây dựng prompt nhằm định hướng hoạt động của các AI Agent và bước đầu đề xuất phương pháp kiểm tra độ chính xác, tính nhất quán của kết quả đầu ra. **Trao đổi và phối hợp nhóm:** Thống nhất nhiệm vụ cá nhân với các thành viên, tìm kiếm tài liệu kỹ thuật liên quan và ghi chép những nội dung quan trọng để chuẩn bị cho các giai đoạn nghiên cứu, phát triển và hoàn thiện dự án tiếp theo. | 10/01/2026 | 10/01/2026 |

### Kết quả đạt được tuần 3

* Nắm được định hướng phát triển tổng thể của ContractGuard, mục tiêu mà hệ thống hướng đến và phạm vi công việc cá nhân trong quá trình triển khai dự án.
* Xây dựng kế hoạch sơ bộ cho giai đoạn nghiên cứu và thử nghiệm, tập trung vào chuẩn bị dữ liệu hợp đồng, tìm hiểu phương pháp xử lý phù hợp, thiết kế hướng dẫn cho AI Agents, xác định định dạng kết quả đầu ra và ghi nhận kết quả kiểm thử để phục vụ việc điều chỉnh sau này.

### Liên hệ với kiến trúc tổng thể

Trong hệ thống ContractGuard, phần công việc của tôi tập trung chủ yếu vào tầng xử lý AI, đặc biệt là quy trình tiếp nhận và xử lý tài liệu, phân loại điều khoản và đánh giá mức độ rủi ro thông qua ba AI Agent. Các hoạt động phát triển và thử nghiệm được thực hiện độc lập trên notebook Google Colab cá nhân. Notebook này đóng vai trò là môi trường nghiên cứu và phát triển riêng, không thuộc hạ tầng AWS đã triển khai và cũng không phải một dịch vụ đang vận hành trên EC2.
