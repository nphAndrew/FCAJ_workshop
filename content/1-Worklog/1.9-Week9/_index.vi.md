---
title: "Worklog Tuần 9"
date: 2026-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Chủ đề:** Hoàn thiện prompt, công thức  
**Thời gian:** 09/11/2026 – 15/11/2026

**Mốc hoàn thành chung:** 10/11/2026 (tuần 8–9).

### Mục tiêu tuần 9

* Hoàn thiện hai chế độ hoạt động của Risk Agent và phương pháp tính điểm toàn hợp đồng.
* Rà soát và chốt bộ bốn prompt, công thức và ràng buộc đầu ra.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 4 | **Hoàn thiện quy trình xác minh điều khoản (verify_clause):** rà soát lại cơ chế đối chiếu quy tắc và điều chỉnh các điều kiện để xác nhận, bác bỏ hoặc đánh dấu những trường hợp có dấu hiệu vi phạm cần được xem xét thêm. Kiểm tra mối liên hệ giữa kết quả đánh giá, điều khoản tương ứng và mã quy tắc, đồng thời bảo đảm phần dẫn chứng được trích chính xác từ hợp đồng gốc. **Phát triển quy trình chấm điểm hợp đồng (score_contract):** hoàn thiện hướng dẫn tổng hợp kết quả xác minh ở cấp độ điều khoản thành điểm rủi ro theo từng nhóm và cho toàn bộ hợp đồng. Làm rõ cách tính điểm đối với các rủi ro đã được xác nhận và cách tách biệt những kết quả còn chưa chắc chắn. Rà soát các bước tính toán bằng Python và kiểm tra dữ liệu sau xử lý trong notebook nhằm phát hiện giá trị không hợp lệ hoặc kết quả thiếu nhất quán; đồng thời xác định rõ các kết quả khớp regex ban đầu chỉ mang tính chất nhận diện, chưa phải kết luận rủi ro đã được xác minh. **Rà soát công thức và dữ liệu ví dụ:** kiểm tra cách xử lý quy tắc trùng lặp, các điều khoản hoặc nội dung còn thiếu, những trường hợp cần xem xét thêm và giới hạn điểm số. Điều chỉnh các tình huống minh họa để tránh việc Agent đưa ra kết luận vượt quá những bằng chứng hiện có. **Hoàn thiện bộ Prompt:** hoàn tất bốn tài liệu hướng dẫn, gồm hai tệp dành cho Extraction Agent và hai tệp dành cho Risk Agent. Đối chiếu lại vai trò, giới hạn xử lý, cấu trúc đầu ra và yêu cầu tính điểm giữa các tài liệu, chuẩn bị cho giai đoạn kiểm thử offline tiếp theo. | 11/10/2026 | 11/10/2026 |

### Kết quả đạt được tuần 9

* Hoàn thiện bốn tài liệu prompt dành cho Extraction Agent và Risk Agent, đồng thời xây dựng phương pháp đánh giá rủi ro thử nghiệm ở cả cấp độ điều khoản và toàn bộ hợp đồng.
* Xây dựng quy trình kiểm tra điểm số độc lập bằng Python nhằm đối chiếu kết quả tính toán, xử lý các trường hợp chưa đủ căn cứ và hạn chế việc đưa những phát hiện chưa được xác minh vào điểm rủi ro chính thức.
* Tổng hợp các nội dung đã hoàn thiện về prompt và logic chấm điểm, đánh dấu hoàn thành cột mốc phát triển chung của Tuần 8–9 vào ngày 10/11/2026.

### Liên hệ với kiến trúc tổng thể

**Nghiên cứu triển khai chức năng Risk Scoring:** tập trung tìm hiểu phương pháp chuyển đổi các kết quả đánh giá rủi ro đã được xác minh thành điểm số cụ thể. Trong notebook cá nhân, Risk Agent được hướng dẫn phân tích các kết quả đầu vào và đưa ra điểm đánh giá, sau đó Python thực hiện kiểm tra và tính toán đối chiếu nhằm phát hiện những giá trị không hợp lệ hoặc kết quả thiếu nhất quán. Cách tiếp cận thử nghiệm này có sự khác biệt so với kiến trúc được mô tả trong tài liệu Summary của nhóm. Theo thiết kế chung, AI Agent chịu trách nhiệm xác minh các quy tắc áp dụng trước, còn việc tính điểm rủi ro theo cơ chế xác định được thực hiện riêng bằng mã nguồn của hệ thống. Vì vậy, notebook được xem là môi trường nghiên cứu và thử nghiệm độc lập các phương pháp đánh giá rủi ro. Cơ chế chấm điểm trong notebook chưa thể được xem là một phần của hệ thống tích hợp chính thức hoặc mặc định đã được chuyển giao nguyên trạng vào quy trình vận hành của nhóm.