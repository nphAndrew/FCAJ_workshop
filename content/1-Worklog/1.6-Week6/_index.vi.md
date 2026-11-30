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
| 6 | **Thiết kế role và đầu vào (4.5a):** định nghĩa nhiệm vụ Extraction Agent là nhận điều khoản đã có ID và category để trích xuất thông tin thực tế (facts), chẳng hạn giá trị, thời hạn, nghĩa vụ và điều kiện xuất hiện trong văn bản. Agent không phân loại lại điều khoản, không chấm điểm và không tự bổ sung thông tin không có trong nguồn. **Ràng buộc prompt:** yêu cầu đầu ra theo cấu trúc JSON; thông tin và trích dẫn bằng chứng phải lấy từ điều khoản gốc, giữ nguyên ngôn ngữ nguồn. Thiết kế cách đánh dấu trường hợp không chắc chắn và các giới hạn để giảm kết quả trùng hoặc không hợp lệ. **Schema và validator:** xây dựng cấu trúc dữ liệu cho facts, kiểm tra kiểu trường, thông tin bắt buộc, tính nguyên văn của bằng chứng và tính nhất quán giữa giá trị trích xuất với đoạn dẫn chứng. **Khung đánh giá rủi ro (4.5b):** xây dựng bộ rule phát hiện dấu hiệu rủi ro theo điều khoản và trường hợp thiếu mục; tổ chức theo các nhóm rủi ro, xác định trọng số/ngưỡng thử nghiệm và công thức tham chiếu Python. Kết quả regex ban đầu chỉ là tín hiệu cần xác minh. | 23/10/2026 | 23/10/2026 |

### Kết quả đạt được tuần 6

* Có prompt Extraction Agent, ví dụ minh họa, schema và validator hỗ trợ trích xuất có căn cứ.
* Có khung rule/policy gồm các dấu hiệu theo điều khoản và các mục cần kiểm tra khi thiếu; bản notebook sử dụng sáu nhóm rủi ro thử nghiệm.
* Có phương pháp tính điểm bằng Python để làm chuẩn đối chiếu cho bước phát triển Risk Agent. Các trọng số/ngưỡng chưa được hiệu chuẩn pháp lý.

### Liên hệ với kiến trúc tổng thể

**3 AI agents – Classification và Risk Scoring:** Extraction Agent trong notebook đóng góp vào chức năng trích facts/metadata của Classification, còn khung rule và công thức là nghiên cứu phục vụ Risk Scoring. Notebook thực hiện phần chuẩn bị prompt và kiểm tra offline, không phải một lời gọi Gemini hay bản triển khai agent trên EC2.
