
```mermaid
flowchart TD
    A[Khởi tạo đồ án] --> B[Khám phá và xác định sản phẩm]
    B --> C[Chọn phần nhỏ cần làm trong Jira]
    C --> D[Thiết kế và phát triển]
    D --> E[Kiểm tra, demo, lấy phản hồi]
    E --> C
    E -->|Cần tìm hiểu thêm| B
    E -->|Đủ điều kiện nộp| F[Phát hành và bàn giao]
```

## Các hoạt động và đầu ra

| Hoạt động | Nhóm cần làm rõ hoặc thực hiện | Đầu ra và nơi lưu |
|---|---|---|
| **Khởi tạo** | Xác nhận yêu cầu học phần, mục tiêu đồ án, giới hạn công nghệ, mốc đã biết và những điểm chưa xác định. | [[Project-Intake|Project Intake]] giữ bối cảnh; [[Project-Plan|Project Plan]] giữ mốc và lịch; câu hỏi cần xử lý thành Jira issue. |
| **Khám phá** | Kiểm tra giả thuyết về người dùng, luồng khám phá, nguồn lịch sử và tính khả thi kỹ thuật bằng mẫu nhỏ hoặc phản hồi thật. | [[Discovery-Report|Discovery Report]] ghi kết quả kèm bằng chứng. Vấn đề chưa được kiểm chứng vẫn là giả thuyết. |
| **Xác định sản phẩm** | Chọn luồng cần làm trước, mô tả hành vi và phạm vi; chia thành issue có kết quả và Acceptance Criteria kiểm tra được. | [[Product-Specification|Product Specification]] giữ yêu cầu chung; Jira giữ backlog, ưu tiên và issue. Thay đổi phạm vi quan trọng ghi ở [[Decision-Log|Decision Log]]. |
| **Thiết kế và phát triển** | Thiết kế tương tác và dữ liệu đủ cho phần đang làm; triển khai bằng công nghệ được phép, review thay đổi qua PR. | Figma và [[UI-UX-Design|UI UX Design]] giữ thiết kế; [[Technical-Design|Technical Design]] giữ quyết định kỹ thuật chung; GitHub giữ code và PR. |
| **Kiểm tra và phản hồi** | Đối chiếu Acceptance Criteria, thử luồng liên quan, kiểm tra dữ kiện/nguồn, demo phần đã chạy được và thu phản hồi. | Kết quả từng issue nằm ở Jira/PR; tình huống chung ở [[Testing-and-QA|Testing and QA]]. Phản hồi mới thành issue hoặc cập nhật đặc tả khi nhóm nhận thay đổi. |
| **Phát hành và bàn giao** | Ổn định bản demo, kiểm tra phạm vi nộp, chuẩn bị báo cáo/slide/video, xác nhận link và quyền truy cập. | [[Release-and-Handover|Release and Handover]] giữ checklist và link bản cuối; GitHub giữ phiên bản code được nộp. |

