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
| 5 | **Lựa chọn đề tài:** cùng nhóm chốt ContractGuard – ứng dụng hỗ trợ phân tích rủi ro hợp đồng bằng AI, nhằm giúp người dùng nhận diện điều khoản và các vấn đề cần xem xét. **Tìm hiểu bài toán:** xác định các bước nhận văn bản hợp đồng, tách điều khoản, phân loại, trích xuất thông tin, đánh giá rủi ro và tổng hợp kết quả. **Tiếp nhận nhiệm vụ được giao:** nghiên cứu xử lý dữ liệu hợp đồng trên Google Colab, xây dựng notebook thử nghiệm, thiết kế prompt và khung kiểm chứng cho AI Agent; đồng thời hỗ trợ tổng hợp và hoàn thiện báo cáo nhóm. | 01/10/2026 | 01/10/2026 |

### Kết quả đạt được tuần 3

* Nắm được mục tiêu dự án ContractGuard và phạm vi nhiệm vụ được phân công.
* Xác định hướng triển khai notebook cá nhân và các sản phẩm cần làm: dữ liệu đã xử lý, prompt, cấu trúc đầu ra và kết quả kiểm thử.

### Liên hệ với kiến trúc tổng thể

Trong kiến trúc tổng thể, nhiệm vụ được giao chủ yếu phục vụ khối **Document processing (PDF/DOCX reading, chunking)** và hai chức năng **Classification** và **Risk Scoring** trong khối **3 AI agents**, thuộc phân hệ AI. Notebook cá nhân được phát triển độc lập trên Google Colab; không phải một service đã triển khai trên EC2 của nhóm.
