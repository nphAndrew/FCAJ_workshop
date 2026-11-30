---
title: "Worklog Tuần 10"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Chủ đề:** Kiểm thử notebook, chuẩn hóa schema và đóng gói prompt  
**Thời gian:** 16/11/2026 – 22/11/2026

### Mục tiêu tuần 10

* Tự làm tại nhà, kiểm thử và rà soát toàn bộ notebook cá nhân.
* Kiểm tra tính nhất quán giữa JSON, prompt, schema, rule và công thức; chuẩn bị gói sản phẩm bàn giao.

### Các công việc đã làm trong tuần

*Làm việc tại nhà trong tuần 10 (16–22/11).*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| Tại nhà | **Kiểm thử toàn bộ pipeline (4.1–4.5):** rà soát việc chọn file, gán mã, theo dõi trùng dữ liệu, trích xuất nội dung, chia điều khoản, xuất JSON và chỉ mục. Kiểm tra dữ liệu bị thiếu, văn bản có định dạng khác nhau, trường hợp không phải hợp đồng và các bản ghi cần review. **Kiểm thử rule và phép tính (4.5b-test):** chạy kiểm thử offline trên dữ liệu mô phỏng, đối chiếu các trường hợp tìm dấu hiệu bằng regex, rule thiếu mục, điều khoản trùng và phép tính điểm; rà soát kết quả để phát hiện hồi quy. Không đánh giá đây là độ chính xác của mô hình ngôn ngữ. **Chuẩn hóa schema và validator:** rà soát đầu ra Extraction, Risk verdict và Risk score; đối chiếu khóa, kiểu dữ liệu, trường bắt buộc, ID, trích dẫn, công thức, giới hạn điểm và tình huống chưa đủ bằng chứng. Kiểm tra dữ liệu mẫu có phù hợp với schema và yêu cầu prompt hay không. **Kiểm tra bộ ví dụ và đóng gói:** chạy bước tạo ví dụ từ tập hợp đồng hiện tại; tổng hợp JSON, chỉ mục, policy, schema, bốn file prompt và manifest kiểm tra hash vào một gói ZIP, bảo đảm có thể chuyển giao để nhóm tham khảo/tích hợp. **Tổng kết kết quả notebook:** ghi nhận số lượng hợp đồng, điều khoản, trạng thái kiểm duyệt, số ca kiểm thử và giới hạn thực nghiệm để phục vụ báo cáo. | 16/11/2026 | 22/11/2026 |

### Kết quả đạt được tuần 10

* Kết quả lưu trong `ContractGuard.ipynb`: **100 hợp đồng mẫu, 3.234 điều khoản**; 92 tài liệu ở trạng thái needs_review, 8 completed. Completed chỉ là trạng thái xử lý dữ liệu, không chứng minh hợp đồng đã được duyệt pháp lý; nhãn vẫn chưa sẵn sàng cho huấn luyện.
* Kết quả lưu sẵn của 4.5b-test ghi **55 ca regex đạt**, đồng thời kiểm thử chấm điểm và tạo báo cáo đạt. Đây là kiểm thử offline trên dữ liệu mô phỏng.
* Có **4 file prompt** cho Extraction Agent và Risk Agent, **6 ví dụ** được tạo từ tập mẫu (3 cho mỗi vai trò), schema và policy phục vụ bàn giao; các ví dụ tự động chưa được kiểm duyệt không được coi là kết luận chuẩn.
* Notebook đã xuất gói ZIP chứa JSON, chỉ mục, prompt, policy, schema và manifest. Không gọi LLM API, không tạo embedding thực và không chứng minh kiểm thử E2E trên AWS.

### Liên hệ với kiến trúc tổng thể

Đóng góp phục vụ **Document processing**, chức năng **Classification** và **Risk Scoring** ở luồng số 5–6. Schema, dữ liệu và prompt là sản phẩm nghiên cứu hỗ trợ nhóm đối chiếu khi tích hợp, không xác nhận đã tích hợp với LangGraph hay Worker/S3/SQS ở luồng số 7. Đây là kiểm thử notebook riêng, không phải kiểm thử hệ thống triển khai của nhóm.
