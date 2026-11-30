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
| 3 | **Đầu vào Risk Agent (4.5c):** thiết kế prompt nhận điều khoản, nhóm điều khoản và các rule ứng viên do bộ phát hiện sơ bộ đề xuất. Yêu cầu agent xét ý nghĩa và ngữ cảnh thay vì chỉ dựa vào từ khóa. **Kiểm chứng rule:** quy định kết quả xác nhận, bác bỏ hoặc cần xem xét thêm (confirmed, rejected, needs_review). Chỉ chấp nhận nhận định có trích dẫn nguyên văn phù hợp từ điều khoản; không tự tạo căn cứ hoặc biến trường hợp chưa rõ thành vi phạm đã xác nhận. **Kiểm tra kết quả:** chuẩn hóa danh sách verdict và các dấu hiệu bổ sung theo schema; kiểm tra mã rule, category phù hợp, ID điều khoản và bằng chứng. Tách riêng những mục chưa đủ căn cứ để chuyển sang bước review. **Bước tính điểm toàn hợp đồng:** xây dựng hướng xử lý tổng hợp verdict theo hợp đồng, tách chế độ kiểm chứng từng điều khoản và chế độ tính điểm; chuẩn bị cho bước hoàn thiện công thức tuần 8–9. | 27/10/2026 | 27/10/2026 |

### Kết quả đạt được tuần 7

* Có prompt và cấu trúc đầu ra kiểm chứng rule theo từng điều khoản, phân biệt rõ rủi ro đã xác nhận với tín hiệu cần xem xét.
* Xác định nguyên tắc kiểm tra bằng chứng và xử lý kết quả không hợp lệ.
* Có thiết kế hai bước verify_clause và score_contract để tiếp tục hoàn thiện trong notebook.

### Liên hệ với kiến trúc tổng thể

**Risk Scoring (luồng số 6):** phần này liên quan trực tiếp đến chức năng nhận diện, xác minh rủi ro trong khối 3 AI agents. Kiểm chứng được nghiên cứu trên văn bản hợp đồng và rule có sẵn; không tuyên bố đã tích hợp MCP, tra cứu văn bản luật, Qdrant hay gọi LLM.
