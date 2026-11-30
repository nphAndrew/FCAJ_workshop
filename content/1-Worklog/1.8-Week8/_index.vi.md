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
| 3 | **Tổ chức bộ prompt (4.5d):** chia tài liệu của mỗi agent thành hai phần Quy trình và Ràng buộc, Cấu trúc và Công thức. Nội dung mô tả vai trò, các bước xử lý, dữ liệu nhận vào, cách trình bày kết quả và các hành vi không được thực hiện; giữ ranh giới giữa trích xuất facts và đánh giá rủi ro. **Đồng bộ cấu trúc:** rà soát cách mô tả JSON và constraints để tránh việc prompt yêu cầu một định dạng nhưng schema hoặc validator lại kiểm tra khác. Bổ sung yêu cầu bằng chứng nguyên văn, không trùng, không tự suy diễn và xử lý thông tin chưa chắc chắn. **Ví dụ minh họa (4.5e):** thiết kế cơ chế lấy trích đoạn từ chính hợp đồng đã chọn trong lần chạy, giữ mã hợp đồng, mã điều khoản và thông tin nguồn. Ví dụ chỉ minh họa cấu trúc, không tự gán verdict hoặc điểm chưa được kiểm chứng. **Rà soát nội dung:** đối chiếu câu chữ trong prompt Extraction/Risk với các trường hợp dữ liệu thực tế, sửa các hướng dẫn không nhất quán hoặc có thể gây hiểu sai. | 03/11/2026 | 10/11/2026 |

### Kết quả đạt được tuần 8

* Hình thành cấu trúc bốn file prompt (hai file cho mỗi vai trò) và cơ chế tạo ví dụ từ mẫu hiện tại.
* Các ràng buộc prompt được đối chiếu với schema và validator, chuẩn bị cho việc chốt công thức ở tuần 9.
* Đây là giai đoạn bắt đầu hoàn thiện bộ prompt, có mốc hoàn thành chung với tuần 9 ngày 10/11/2026.

### Liên hệ với kiến trúc tổng thể

Liên quan đến **Classification** và **Risk Scoring** trong khối 3 AI agents: prompt cung cấp hướng dẫn đầu vào, quy trình, đầu ra và kiểm chứng. Việc thiết kế dữ liệu bàn giao có thể hỗ trợ điều phối agent, nhưng notebook không triển khai **Orchestration LangGraph**.
