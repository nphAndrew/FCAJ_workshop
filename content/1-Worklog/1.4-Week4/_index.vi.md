---
title: "Worklog Tuần 4"
date: 2026-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Chủ đề:** Trích xuất văn bản và chia điều khoản bằng Google Colab  
**Thời gian:** 05/10/2026 – 11/10/2026

### Mục tiêu tuần 4

* Xây dựng môi trường thử nghiệm và chuẩn bị bộ hợp đồng mẫu.
* Trích xuất dữ liệu văn bản, chia điều khoản và bảo toàn thông tin để có thể đối chiếu với nguồn.

### Các công việc đã làm trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 4 | **Chuẩn bị dữ liệu (4.1):** xây dựng notebook cá nhân `ContractGuard.ipynb` trên Google Colab; thiết kế hai chế độ lựa chọn hợp đồng theo tên hoặc ngẫu nhiên với phạm vi 10–100 file. Gán mã định danh HD-xxx, lưu danh sách file và hash để tái lập, theo dõi mẫu đã sử dụng và hạn chế trùng nội dung. **Trích xuất văn bản (4.2):** nghiên cứu đọc TXT, PDF, DOCX và các định dạng văn bản hỗ trợ; chuẩn hóa nội dung đã trích xuất, duy trì số dòng và vị trí ký tự để truy vết. Xác định các trường hợp cần xem xét khi chất lượng dữ liệu không đảm bảo. **Chia điều khoản (4.3):** nhận diện tiêu đề, mục, Điều/Khoản và Article/Section/Clause; tách nội dung thành các đơn vị điều khoản, gán mã định danh riêng và phân loại sơ bộ dựa trên tín hiệu tiêu đề/nội dung. Giữ nhóm other cho điều khoản chưa rõ thay vì ép nhãn. **Rà soát đầu ra:** kiểm tra tính liên tục và khả năng đối chiếu nguyên văn, tránh bỏ sót đoạn quan trọng; ghi nhận trường hợp nhãn hoặc vị trí cần kiểm duyệt thêm. | 07/10/2026 | 07/10/2026 |

### Kết quả đạt được tuần 4

* Xây dựng được quy trình nhận dữ liệu, trích xuất văn bản và chia điều khoản trong notebook.
* Mỗi điều khoản có mã định danh, nội dung, nhóm sơ bộ và thông tin nguồn phục vụ xử lý tiếp theo.
* Nhận biết giới hạn của trích xuất văn bản và nhãn heuristic; chưa xem dữ liệu phân loại sơ bộ là dữ liệu chuẩn đã được duyệt.

### Liên hệ với kiến trúc tổng thể

**Document processing – luồng số 5:** phần notebook này tương ứng về chức năng với đọc tài liệu và chunking trước khi chuyển nội dung sang AI agents. Phiên bản thử nghiệm chạy trên Colab xử lý file mẫu; không nhận job qua SQS, không tự triển khai OCR của nhóm. Phân loại sơ bộ còn hỗ trợ việc chuẩn bị đầu vào cho **Classification**.
