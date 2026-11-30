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
| 3 | **Hoàn thiện mode verify_clause:** rà soát rule ứng viên, điều kiện xác nhận/bác bỏ và cách biểu diễn dấu hiệu bổ sung; đảm bảo verdict gắn với đúng điều khoản, đúng rule và bằng chứng nguyên văn. **Hoàn thiện mode score_contract:** thiết kế hướng dẫn tổng hợp các verdict đã kiểm chứng theo hợp đồng, áp dụng policy để tính điểm theo nhóm và tổng điểm, phân biệt điểm đã xác nhận với phần chưa chắc chắn. Trong notebook, Python đóng vai trò tính tham chiếu và hậu kiểm để phát hiện sai số, không dùng điểm regex tạm như kết luận đã xác minh. **Chuẩn hóa công thức và ví dụ:** đối chiếu cách tính với các trường hợp rule lặp, rule thiếu mục, điều khoản cần review và giới hạn điểm; rà soát các ví dụ nhằm tránh dạy agent kết luận vượt quá bằng chứng. **Chốt bộ prompt:** hoàn thiện hai file prompt Extraction và hai file prompt Risk, thống nhất vai trò, ràng buộc, schema và yêu cầu công thức; chuẩn bị bàn giao sang bước kiểm thử offline. | 10/11/2026 | 10/11/2026 |

### Kết quả đạt được tuần 9

* Hoàn thiện bộ bốn file prompt và phương pháp đánh giá thử nghiệm cho hai vai trò.
* Có cơ chế kiểm tra độc lập điểm Risk bằng Python và quy tắc xử lý kết quả chưa chắc chắn.
* Chốt giai đoạn hoàn thiện prompt/công thức chung của tuần 8–9 vào 10/11/2026.

### Liên hệ với kiến trúc tổng thể

**Risk Scoring** là chức năng chính được hỗ trợ. Cần phân biệt thiết kế thử nghiệm và kiến trúc nhóm: notebook xây prompt để Risk Agent tính điểm, Python hậu kiểm; hệ thống nhóm trong Summary sử dụng code để tính điểm tất định sau khi xác minh rule. Công trình cá nhân là nghiên cứu/thử nghiệm, không khẳng định cơ chế notebook đã được đưa nguyên vẹn vào hệ thống.
