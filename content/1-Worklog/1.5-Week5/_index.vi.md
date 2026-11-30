---
title: "Worklog Tuần 5"
date: 2026-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Chủ đề:** Chuẩn hóa JSON, xây dựng chỉ mục và chuẩn bị dữ liệu prompt  
**Thời gian:** 12/10/2026 – 18/10/2026

### Mục tiêu tuần 5

* Chuẩn hóa cấu trúc dữ liệu đầu ra của bước trích xuất và chia điều khoản.
* Xây dựng bộ dữ liệu kiểm duyệt riêng và chỉ mục điều khoản phục vụ thiết kế prompt.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 4 | **Chuẩn hóa JSON (4.3):** thiết kế đầu ra giản lược gồm mã hợp đồng, trạng thái xử lý và danh sách sections chứa loại/nội dung. Xuất JSON riêng cho từng hợp đồng và tập tổng hợp để dễ kiểm tra, trao đổi dữ liệu và tái sử dụng. **Dữ liệu kiểm duyệt (QA):** tách thông tin phục vụ kiểm tra chất lượng khỏi JSON đầu ra, gồm mã điều khoản, hash nguồn, dòng/offset, độ tin cậy heuristic, lý do cần review và nhãn đề xuất. Không tự coi các nhãn gợi ý là nhãn chuẩn dùng để huấn luyện. **Chỉ mục điều khoản (4.4):** xây dựng cấu trúc chỉ mục gồm ID, nhóm điều khoản, vị trí, hash văn bản và cờ chất lượng. Chuẩn bị trường dành cho embedding ở trạng thái pending; chưa tạo vector hoặc kết nối vector database. **Chuẩn bị dữ liệu prompt:** xác định các trường cần cung cấp cho hai vai trò Extraction và Risk; chọn mẫu nguyên văn có định danh và thông tin nguồn để sử dụng khi thiết kế ví dụ và kiểm tra kết quả. | 14/10/2026 | 14/10/2026 |

### Kết quả đạt được tuần 5

* Có đầu ra JSON thống nhất, đọc được bằng chương trình và bộ QA riêng để rà soát chất lượng dữ liệu.
* Có cấu trúc chỉ mục tra cứu theo định danh điều khoản và dữ liệu chuẩn bị cho prompt.
* Xác định rõ giới hạn: chỉ mục hợp đồng cá nhân chưa chứa vector, chưa phải kho pháp luật hay dữ liệu được duyệt để huấn luyện.

### Liên hệ với kiến trúc tổng thể

Liên quan đến đường chuyển dữ liệu từ **Document processing** sang **3 AI agents** ở luồng số 5: chuẩn hóa đơn vị điều khoản và dữ liệu phục vụ thiết kế prompt. Chỉ mục này dành cho hợp đồng mẫu, không phải khối **Processing & indexing** của Legal data pipeline, Qdrant Cloud hoặc MCP/RAG trong kiến trúc nhóm.
