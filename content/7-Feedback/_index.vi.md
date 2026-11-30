---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-01-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Kỳ thực tập ba tháng tại AWS Việt Nam trong chương trình First Cloud AI Journey (14/09/2026 – 14/12/2026) là một giai đoạn rất giá trị cho cả việc học lẫn định hướng nghề nghiệp. Phần này tổng hợp các nhận định chính, những điều làm tốt, những điều có thể cải thiện và một số góp ý cho các khóa sau.

### Cảm nhận về chương trình thực tập FCAJ

#### 1. Môi trường làm việc

Môi trường làm việc tại văn phòng Bitexco mang đến không gian chuyên nghiệp, hiện đại và thuận lợi cho việc học tập cũng như phối hợp nhóm. Văn phòng được trang bị đầy đủ tiện nghi, tạo điều kiện để các thành viên tập trung hoàn thành công việc. Tuy nhiên, giá trị lớn nhất đối với tôi là cơ hội được trực tiếp tiếp cận và thực hành với các dịch vụ AWS thông qua tài khoản sử dụng và khoản tín dụng AWS được cung cấp.

Khác với môi trường đại học, nơi kiến thức về điện toán đám mây thường được tiếp cận thông qua lý thuyết và ví dụ minh họa, kỳ thực tập cho phép tôi thử nghiệm trực tiếp trên các tài nguyên thực tế. Chẳng hạn, chỉ một cấu hình quyền IAM chưa chính xác cũng có thể khiến một dịch vụ không thể truy cập tài nguyên cần thiết. Việc tìm hiểu nguyên nhân và khắc phục những lỗi như vậy giúp tôi hiểu rõ hơn cách các dịch vụ cloud hoạt động trong thực tế.

#### 2. Người hướng dẫn và Ban tổ chức

Trong suốt chương trình thực tập, các mentor luôn khuyến khích thực tập sinh chủ động tìm hiểu và tự giải quyết vấn đề thay vì đưa ra đáp án ngay lập tức. Khi gặp khó khăn về kỹ thuật, chúng tôi thường được định hướng thông qua những câu hỏi liên quan đến thông báo lỗi, quyền truy cập của IAM Role và thông tin được ghi lại trong hệ thống logs.

Ban đầu, phương pháp này có thể khiến quá trình xử lý vấn đề mất nhiều thời gian hơn. Tuy nhiên, qua từng lần thực hành, tôi dần hình thành tư duy troubleshooting có hệ thống: đọc và phân tích lỗi, kiểm tra CloudWatch Logs, theo dõi luồng xử lý và xác định nguyên nhân cốt lõi trước khi đưa ra giải pháp.

Bên cạnh đó, Ban tổ chức cũng xây dựng chương trình với kế hoạch và các cột mốc cụ thể, kết hợp những buổi đánh giá tiến độ và hoạt động cộng đồng. Điều này giúp quá trình thực tập diễn ra có định hướng và duy trì được tinh thần học hỏi của các thành viên.

#### 3. Mối liên hệ với kiến thức chuyên ngành

Kỳ thực tập giúp tôi mở rộng cách nhìn nhận về việc ứng dụng Trí tuệ nhân tạo trong các hệ thống thực tế. Trước đây, tôi chủ yếu tiếp cận AI thông qua việc xây dựng mô hình, xử lý dữ liệu và đánh giá kết quả trên Python Notebook. Tuy nhiên, quá trình tham gia phát triển ContractGuard cho thấy một sản phẩm AI hoàn chỉnh cần nhiều thành phần hơn là chỉ một mô hình có độ chính xác cao.

Cụ thể, hệ thống phải xử lý nhiều công đoạn liên tiếp, từ tiếp nhận tài liệu hợp đồng thông qua cơ chế upload an toàn, trích xuất văn bản, phân chia điều khoản, đưa tác vụ vào hàng đợi cho đến thực thi các AI Agent và đánh giá mức độ rủi ro. Sau đó, kết quả cần được lưu trữ và hiển thị trên giao diện web, đồng thời phải đảm bảo tính bảo mật và khả năng khôi phục khi xảy ra sự cố.

Những trải nghiệm này giúp tôi kết nối kiến thức về AI và xử lý dữ liệu đã học tại trường với các lĩnh vực như Cloud Computing và Software Engineering. Qua đó, tôi nhận ra rằng việc triển khai một ứng dụng AI trong thực tế đòi hỏi sự phối hợp chặt chẽ giữa mô hình, hạ tầng và các thành phần trong hệ thống.

#### 4. Kiến thức và kỹ năng đạt được

Trong thời gian thực tập, tôi có cơ hội tiếp thu và phát triển nhiều kiến thức cũng như kỹ năng khác nhau:

- **Kiến thức kỹ thuật:** Có thêm kinh nghiệm thực hành với các dịch vụ AWS như IAM, VPC, Private Subnets, VPC Endpoints, S3, SQS, Dead-Letter Queues, DynamoDB Conditional Writes, ECS Fargate, CloudFront, Secrets Manager, Systems Manager Session Manager và CloudWatch Logs.
- **Tư duy thiết kế hệ thống:** Nâng cao khả năng đọc hiểu kiến trúc cloud và đánh giá các lựa chọn kỹ thuật dựa trên sáu trụ cột của AWS Well-Architected Framework, bao gồm bảo mật, độ tin cậy, hiệu suất và tối ưu vận hành.
- **Nhận thức về chi phí:** Biết cách cân nhắc chi phí khi triển khai tài nguyên cloud, lựa chọn các dịch vụ phù hợp, tận dụng Free Tier và hạn chế phát sinh chi phí không cần thiết bằng cách tắt môi trường demo khi không sử dụng.
- **Kỹ năng làm việc nhóm:** Cải thiện khả năng phối hợp với các thành viên trong việc thống nhất giao diện giao tiếp và định dạng dữ liệu giữa các thành phần frontend, backend và AI.
- **Kỹ năng viết tài liệu:** Có kinh nghiệm xây dựng tài liệu hướng dẫn workshop bằng cả tiếng Anh và tiếng Việt, trình bày các bước triển khai rõ ràng để người khác có thể thực hành theo.

#### 5. Làm việc nhóm và hoạt động cộng đồng

Quá trình làm việc cùng các thành viên giúp tôi trải nghiệm một môi trường có tính hợp tác và cởi mở. Mỗi thành viên đều có cơ hội đóng góp ý tưởng, trao đổi phương án kỹ thuật và chia sẻ kiến thức. Khi phát sinh lỗi hoặc vấn đề ngoài dự kiến, cả nhóm tập trung phân tích nguyên nhân và tìm hướng giải quyết thay vì quy trách nhiệm cho cá nhân.

Ngoài các hoạt động phát triển dự án, tôi còn tham gia ba sự kiện cộng đồng gồm Buildrathon Kickoff, Cloud and AI Day Watch Party và Cloud Mastery 1. Đây là cơ hội để tiếp xúc với các kỹ sư, chuyên gia công nghệ và những người học tập trong nhiều lĩnh vực khác nhau. Các sự kiện cũng giúp tôi cập nhật thêm kiến thức về xu hướng công nghệ, thực tiễn trong ngành và cách ứng dụng Cloud cũng như AI vào các bài toán thực tế.

#### 6. Chính sách và quyền lợi

Chương trình thực tập cung cấp nhiều điều kiện thuận lợi nhằm hỗ trợ quá trình học tập và phát triển chuyên môn của thực tập sinh. Các quyền lợi bao gồm quyền sử dụng văn phòng, tài liệu học tập trên AWS Skill Builder, AWS Credits để thực hành và cơ hội tham gia miễn phí một số sự kiện công nghệ.

Những nguồn lực này giúp thực tập sinh có thể chủ động thử nghiệm các dịch vụ AWS mà không phải quá lo lắng về chi phí phát sinh trong từng lần thực hành. Đồng thời, việc được tiếp cận với tài nguyên học tập và môi trường triển khai thực tế cũng khuyến khích tôi tiếp tục tự nghiên cứu, củng cố kiến thức và phát triển kỹ năng kỹ thuật ngoài phạm vi những nhiệm vụ được giao.

### Mức độ hài lòng

Chọn một mức (thay `☐` thành `✅`):

| Rất hài lòng | Hài lòng | Bình thường | Chưa hài lòng |
| --- | --- | --- | --- |
| ✅ | ☐ | ☐ | ☐ |

Một trong những dấu mốc đáng nhớ nhất trong kỳ thực tập là lần đầu tiên ContractGuard xử lý thành công một hợp đồng xuyên suốt toàn bộ quy trình của hệ thống. Tài liệu được tải lên từ ứng dụng web, tiếp nhận thông qua hàng đợi xử lý và lần lượt phân tích bởi ba AI Agent. Sau khi hoàn tất, hệ thống trả về kết quả bao gồm các điều khoản được trích xuất, những phát hiện về rủi ro, trích dẫn nguyên văn từ hợp đồng, nguồn tham chiếu pháp lý và điểm đánh giá rủi ro. Toàn bộ quy trình được vận hành trên hạ tầng AWS do nhóm xây dựng. Sau nhiều tuần phát triển và hoàn thiện từng thành phần riêng lẻ, việc chứng kiến tất cả kết nối và hoạt động thành công như một hệ thống thống nhất là một trải nghiệm rất đáng tự hào, đồng thời khiến những khó khăn trong suốt quá trình thực hiện trở nên xứng đáng.

### Những điểm cần cải thiện

Những đề xuất dưới đây được đưa ra dựa trên các khó khăn và vấn đề thực tế mà nhóm gặp phải trong quá trình thực hiện dự án. Đây cũng là những điểm có thể được cân nhắc cải thiện nhằm nâng cao trải nghiệm học tập và làm việc cho các khóa thực tập tiếp theo:

- **Bổ sung các buổi thực hành AI sớm hơn.** Trong những tuần đầu, chương trình tập trung xây dựng nền tảng về các dịch vụ AWS, đặc biệt là Networking và Computing như VPC và EC2. Đây là những kiến thức cần thiết, tuy nhiên, nếu có thêm một buổi thực hành vào khoảng tuần 3–4 về cách tích hợp dịch vụ AI thông qua Lambda hoặc môi trường Container, các nhóm có định hướng AI sẽ có thể tiếp cận và triển khai những chức năng cốt lõi của dự án sớm hơn.

- **Thông báo trước về giới hạn sử dụng dịch vụ AWS.** Các tài khoản AWS mới thường có hạn mức mặc định khá thấp đối với một số dịch vụ. Việc yêu cầu tăng hạn mức đôi khi mất nhiều ngày để được phê duyệt, gây ảnh hưởng đến tiến độ triển khai. Vì vậy, chương trình nên cung cấp thông tin về vấn đề này ngay từ những tuần đầu, đồng thời hướng dẫn các phương án thay thế để các nhóm có thể chủ động xây dựng kế hoạch phù hợp.

- **Tổ chức các buổi hỗ trợ kỹ thuật định kỳ.** Chương trình có thể triển khai các buổi trao đổi trực tuyến hằng tuần, kéo dài khoảng 45–60 phút, nhằm giải đáp những vướng mắc phổ biến trong quá trình thực hành. Một số nội dung có thể tập trung vào lỗi phân quyền IAM, cấu hình CORS hoặc các vấn đề liên quan đến kết nối mạng. Điều này sẽ giúp các nhóm xử lý khó khăn nhanh hơn và hạn chế việc mất quá nhiều thời gian cho những lỗi kỹ thuật tương tự.

- **Tăng cường hoạt động chia sẻ giữa các nhóm.** Có thể tổ chức một buổi trao đổi vào giữa chương trình, trong đó mỗi nhóm trình bày tổng quan kiến trúc hệ thống, những quyết định kỹ thuật quan trọng và các khó khăn đã gặp phải. Hoạt động này không chỉ tạo cơ hội học hỏi kinh nghiệm lẫn nhau mà còn giúp thực tập sinh tiếp cận nhiều phương pháp thiết kế và triển khai dự án khác nhau.

### Có giới thiệu chương trình cho bạn bè không? Vì sao?

**Có, rất nên**. Chương trình kết hợp thực hành AWS thật, một dự án nhóm trọn vẹn từ thiết kế đến triển khai, những mentor dạy cách tư duy và một cộng đồng mạnh. Với sinh viên, rất hiếm khi tìm được tất cả những điều đó ở cùng một nơi. FCAJ cũng đã được giới thiệu tới các bạn sinh viên khóa dưới.

### Hướng đi tiếp theo

Sau kỳ thực tập, AWS Skill Builder sẽ được dùng để chuẩn bị cho chứng chỉ AWS Certified Cloud Practitioner và AWS Certified AI Practitioner, đồng thời tiếp tục cải thiện những phần của ContractGuard chưa có tính sẵn sàng cao. Xin gửi lời cảm ơn chân thành tới ban tổ chức FCAJ, các mentor AWS Việt Nam, nhóm ContractGuard và nhà trường vì cơ hội này.
