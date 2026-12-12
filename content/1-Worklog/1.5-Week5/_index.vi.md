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
| 3 | **Chuẩn hóa dữ liệu kết quả hợp đồng:** Tiếp tục phát triển quy trình xử lý dữ liệu bằng cách chuyển nội dung hợp đồng đã phân tách sang định dạng JSON có cấu trúc rõ ràng hơn. Xây dựng mẫu dữ liệu đơn giản cho từng tài liệu, bao gồm mã định danh hợp đồng, trạng thái xử lý và danh sách các phần nội dung kèm loại điều khoản tương ứng. Tiến hành xuất dữ liệu thành từng tệp JSON riêng biệt và một bộ dữ liệu tổng hợp để thuận tiện cho việc kiểm tra, trao đổi và sử dụng lại trong các giai đoạn phát triển tiếp theo. **Xây dựng dữ liệu phục vụ kiểm tra chất lượng:** Thiết kế một cấu trúc lưu trữ riêng để ghi nhận các vấn đề có thể phát sinh trong quá trình xử lý tài liệu. Bổ sung những thông tin cần thiết như mã điều khoản, mã hash của tệp nguồn, vị trí nội dung, mức độ tin cậy ước tính của kết quả phân loại và lý do cần xem xét lại. Ngoài ra, ghi nhận các nhãn phân loại được đề xuất nhằm hỗ trợ quá trình kiểm tra sau này, đồng thời phân biệt rõ chúng với những nhãn đã được xác minh và chấp thuận để sử dụng làm dữ liệu huấn luyện chính thức. **Thiết kế cấu trúc tra cứu điều khoản:** Xây dựng định dạng chỉ mục ban đầu nhằm hỗ trợ việc nhận diện và truy xuất từng điều khoản trong hợp đồng. Sắp xếp các trường thông tin quan trọng gồm mã định danh, nhóm điều khoản, vị trí trong tài liệu gốc, mã hash nội dung và các cờ đánh dấu chất lượng. Tìm hiểu khả năng mở rộng cấu trúc này cho các chức năng tìm kiếm trong tương lai, tuy nhiên phần embedding vẫn được để trống vì chưa triển khai tạo vector hoặc kết nối với cơ sở dữ liệu vector ở giai đoạn này. **Chuẩn bị dữ liệu đầu vào cho AI Agents:** Tìm hiểu những trường thông tin cần thiết mà các thành phần Extraction và Risk sẽ sử dụng trong những bước xử lý tiếp theo. Lựa chọn một số đoạn hợp đồng tiêu biểu, giữ nguyên nội dung gốc cùng mã định danh và thông tin nguồn để làm ví dụ xây dựng prompt cũng như phục vụ kiểm tra kết quả đầu ra. **Kiểm thử và trao đổi nhóm:** Thực hiện kiểm tra sơ bộ các tệp JSON sau khi xuất, đối chiếu một số bản ghi với nội dung hợp đồng ban đầu và ghi chú những điểm cần điều chỉnh. Đồng thời hệ thống hóa các ghi chú kỹ thuật và trao đổi với thành viên trong nhóm về cấu trúc dữ liệu dự kiến nhằm đảm bảo khả năng tương thích với các công đoạn tiếp theo của ContractGuard. | 10/14/2026 | 10/14/2026 |

### Kết quả đạt được tuần 5

* Hoàn thiện bước đầu việc tổ chức dữ liệu hợp đồng dưới dạng JSON có cấu trúc, đồng thời xây dựng phần lưu trữ riêng để theo dõi và đánh giá chất lượng dữ liệu.
* Thiết lập hệ thống tham chiếu điều khoản dựa trên mã định danh và chuẩn bị các mẫu hợp đồng cần thiết phục vụ quá trình xây dựng, thử nghiệm prompt cho AI Agents.
* Xác định rõ phạm vi sử dụng của cấu trúc dữ liệu hiện tại: mới dừng ở mức quản lý và lập chỉ mục cá nhân, chưa tích hợp vector embedding, chưa đóng vai trò cơ sở tri thức pháp lý và chưa được xác nhận là dữ liệu huấn luyện chính thức.

### Liên hệ với kiến trúc tổng thể

**Tổ chức dữ liệu điều khoản và chuẩn bị đầu vào cho AI Agent – luồng 5:** tiếp tục hoàn thiện dữ liệu đầu ra từ bước xử lý tài liệu bằng cách chuyển nội dung hợp đồng đã trích xuất thành các bản ghi riêng biệt theo từng điều khoản. Mỗi bản ghi được tổ chức với mã định danh, nhóm phân loại sơ bộ, nội dung gốc và thông tin tham chiếu đến tài liệu nguồn nhằm duy trì khả năng truy xuất trong các bước xử lý tiếp theo. Rà soát cách nhóm và sắp xếp các điều khoản thành dữ liệu đầu vào phù hợp cho ba AI Agent, bảo đảm thông tin quan trọng trong hợp đồng không bị mất hoặc sai lệch trong quá trình phân đoạn. Đồng thời, duy trì một danh mục chỉ mục điều khoản đơn giản để hỗ trợ tra cứu, đối chiếu và kiểm tra dữ liệu mẫu ngay trong notebook. Công việc này góp phần tạo ra luồng chuyển giao dữ liệu nhất quán giữa giai đoạn chuẩn bị tài liệu và giai đoạn phân tích bằng AI, đặc biệt phục vụ các chức năng phân loại và đánh giá rủi ro. Phần triển khai vẫn là thử nghiệm độc lập trên bộ hợp đồng mẫu bằng Google Colab, không thay thế hệ thống xử lý và lập chỉ mục dữ liệu pháp lý dùng chung của nhóm, đồng thời chưa bao gồm tích hợp Qdrant Cloud, MCP hoặc hệ thống RAG thực tế.
