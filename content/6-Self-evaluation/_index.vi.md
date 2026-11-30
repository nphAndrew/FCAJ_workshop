---
title: "Tự đánh giá"
date: 2026-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---


## Tổng quan và đánh giá quá trình thực tập

Kỳ thực tập được thực hiện tại **Công ty TNHH Amazon Web Services Việt Nam** trong khuôn khổ **chương trình First Cloud AI Journey (FCAJ)**, từ **ngày 14/09/2026 đến 14/12/2026**. Trong thời gian này, thực tập sinh tham gia **dự án ContractGuard – Hệ thống phân tích rủi ro hợp đồng bằng AI trên nền tảng AWS**, với trọng tâm là phát triển hệ thống AI và các mô hình liên quan.

Ở giai đoạn đầu, kiến thức về điện toán đám mây chủ yếu dừng lại ở mức lý thuyết. Thông qua các bài thực hành và quá trình triển khai dự án, thực tập sinh dần tích lũy kinh nghiệm thực tế với các dịch vụ AWS và hiểu rõ hơn cách các thành phần trong một hệ thống phối hợp với nhau. Kiến trúc ContractGuard được chia thành hai phần trên hai tài khoản AWS riêng biệt: một tài khoản dành cho ứng dụng web và một tài khoản dành cho hệ thống AI. Hai phần giao tiếp với nhau thông qua Amazon S3 và Amazon SQS, với quyền truy cập được kiểm soát bằng IAM Cross-account.

Quá trình thực tập được chia thành ba giai đoạn chính:

1. **Tuần 1–2:** Tìm hiểu các kiến thức nền tảng về AWS, bao gồm IAM, VPC, EC2, S3, SQS và DynamoDB, đồng thời làm quen với kiến trúc và yêu cầu của dự án.

2. **Tuần 3–10:** Phát triển quy trình hoạt động của hệ thống AI gồm ba agent, xử lý tài liệu, xây dựng worker bất đồng bộ, triển khai Legal RAG, thiết kế prompt, chấm điểm rủi ro và tích hợp với ứng dụng web. Amazon CloudWatch và Langfuse được sử dụng để theo dõi và xử lý lỗi trong quá trình phát triển.

3. **Tuần 11–12:** Chuẩn bị môi trường triển khai, cấu hình VPC, triển khai hệ thống AI trên EC2 và hoàn thiện báo cáo thực tập cùng tài liệu hướng dẫn workshop.

Bên cạnh các công việc chuyên môn, thực tập sinh tuân thủ nội quy công ty, tham gia các sự kiện cộng đồng AWS tại Bitexco và duy trì worklog hằng tuần để ghi nhận tiến độ cũng như những khó khăn trong quá trình thực hiện.

Nhìn chung, kỳ thực tập đã giúp củng cố kiến thức thực tế về AWS, phát triển hệ thống AI, thiết kế kiến trúc Cloud và kỹ năng làm việc nhóm thông qua việc tham gia một dự án có tính ứng dụng thực tế.

Mỗi tiêu chí chọn **một** mức bằng cách thay `☐` thành `✅`, kèm nhận xét cụ thể.

| STT | Tiêu chí | Tốt | Khá | Trung bình | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức chuyên môn** | ☐ | ✅ | ☐ | Nắm vững các dịch vụ AWS cốt lõi được sử dụng trong dự án; tuy nhiên, cần tìm hiểu sâu hơn về mạng và bảo mật. |
| 2 | **Khả năng tự học & nghiên cứu** | ✅ | ☐ | ☐ | Chủ động tìm hiểu các dịch vụ AWS mới, tài liệu kỹ thuật và công cụ nhằm nâng cao kiến thức phục vụ dự án. |
| 3 | **Tính chủ động trong công việc** | ✅ | ☐ | ☐ | Chủ động nghiên cứu giải pháp, thử nghiệm các thành phần và hoàn thành những nhiệm vụ được giao. |
| 4 | **Kỷ luật & tuân thủ quy định** | ☐ | ✅ | ☐ | Nhìn chung tuân thủ các quy định của công ty, duy trì worklog hằng tuần và thực hiện đúng lịch trình được phân công. |
| 5 | **Kỹ năng giao tiếp** | ✅ | ☐ | ☐ | Giao tiếp hiệu quả với các thành viên trong nhóm, tích cực trao đổi về những vấn đề kỹ thuật và giải pháp xử lý. |
| 6 | **Làm việc nhóm (Teamwork)** | ☐ | ✅ | ☐ | Phối hợp với các thành viên trong quá trình phát triển và tích hợp hệ thống, đồng thời tiếp tục cải thiện khả năng phối hợp giữa các nhóm. |
| 7 | **Năng lực giải quyết vấn đề** | ☐ | ✅ | ☐ | 	Có khả năng xác định và xử lý lỗi thông qua CloudWatch Logs và Langfuse; tuy nhiên, những vấn đề phức tạp vẫn cần sự hướng dẫn. |
| 8 | **Đóng góp cho Workshop** | ✅ | ☐ | ☐ | Tham gia chuẩn bị workshop thông qua việc xây dựng tài liệu kỹ thuật và biên soạn tài liệu hướng dẫn song ngữ. |
| 9 | **Tổng thể** | ✅ | ☐ | ☐ | Có sự tiến bộ rõ rệt trong suốt kỳ thực tập, đồng thời xác định được những lĩnh vực cần tiếp tục cải thiện và phát triển. |

### Điểm cần cải thiện

| **Lĩnh vực cần cải thiện** | **Thực trạng** | **Kế hoạch cải thiện** |
| :--- | :--- | :--- |
| **Kiến thức về kiến trúc Cloud** | Khả năng hiểu và thiết kế kiến trúc AWS độc lập vẫn còn hạn chế. | Ôn tập kiến trúc ContractGuard và thực hành thiết kế một môi trường AWS tương tự từ đầu. |
| **Kỹ năng thuyết trình kỹ thuật** | Chưa thực sự tự tin khi trình bày các khái niệm kỹ thuật và giải thích quyết định triển khai trước nhiều người. | Luyện tập trình bày các thành phần của dự án và giải thích vấn đề kỹ thuật một cách rõ ràng, có hệ thống. |
| **Quản lý chi phí AWS** | Việc cân nhắc chi phí chưa được chú trọng đầy đủ trong giai đoạn đầu phát triển dự án. | Sử dụng AWS Pricing Calculator để ước tính chi phí và theo dõi mức sử dụng tài nguyên trong các dự án tiếp theo. |
| **Kỹ năng xử lý sự cố** | Một số lỗi kỹ thuật mất nhiều thời gian để tìm nguyên nhân do kinh nghiệm debug còn hạn chế. | Tăng cường thực hành debugging và chủ động tham khảo ý kiến từ các thành viên có kinh nghiệm khi gặp khó khăn. |
| **Độ ổn định của hệ thống** | Hệ thống triển khai vẫn còn hạn chế về khả năng chịu lỗi và tính sẵn sàng. | Tìm hiểu mô hình triển khai Multi-AZ, các phương pháp giám sát và cơ chế khôi phục để nâng cao độ tin cậy của hệ thống. |
