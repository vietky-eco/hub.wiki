# Project Lifecycle

Trang này mô tả **đồ án đi từ đề tài đến bản nộp**. Các hoạt động khám phá, thiết kế, phát triển và kiểm tra được lặp lại theo từng phần sản phẩm; bảng dưới không phải các giai đoạn phải hoàn tất lần lượt. Lịch và mốc cụ thể nằm ở [[Project-Plan|Project Plan]]; nhịp làm việc hằng tuần nằm ở [[Team-Workflow|Team Workflow]].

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

## Khi nào chuyển hướng

- **Từ ý tưởng sang việc làm:** không chờ hoàn thành toàn bộ nghiên cứu. Nhóm có thể chọn một phần nhỏ khi biết cần kiểm chứng điều gì, có dữ liệu đầu vào và issue đủ rõ để kiểm tra kết quả.
- **Trong lúc làm:** nếu thiếu nguồn, thiết kế hoặc cách triển khai chưa khả thi, ghi blocker trong Jira và quay lại khám phá/đặc tả phần liên quan. Không tiếp tục code dựa trên một giả định đang chặn việc.
- **Sau demo:** phản hồi không tự động đổi phạm vi. Nhóm đánh giá tác động, cập nhật [[Product-Specification|Product Specification]] nếu chấp nhận, rồi sắp lại backlog trong Jira. Quyết định có ảnh hưởng chung được ghi ở [[Decision-Log|Decision Log]].
- **Trước khi nộp:** chỉ chốt bản bàn giao sau khi luồng và tài liệu yêu cầu đã được kiểm tra theo [[Release-and-Handover|Release and Handover]]. Phần chưa hoàn thành hoặc giới hạn còn lại được nêu rõ, không đánh dấu Done để khớp kế hoạch.

## Áp dụng vào đồ án hiện tại

Luồng đầu tiên để kiểm chứng là **Timeline → chi tiết sự kiện → nội dung liên quan** với dữ liệu mẫu có nguồn, theo [[Product-Specification|Product Specification]]. Nhóm có thể thiết kế, xây dựng và kiểm tra luồng này trong khi tiếp tục tìm hiểu người dùng và thử tính khả thi của Knowledge Graph. Seminar dự kiến **22/10/2026** là mốc trình bày prototype và tiến độ thực tế, không phải mốc hoàn thành toàn bộ sản phẩm; đầu ra cụ thể ở [[Project-Plan|Project Plan]].

**Phân biệt hai cấp:** Project Lifecycle cho biết đồ án đang tạo và kiểm chứng những đầu ra nào. [[Team-Workflow|Team Workflow]] quy định cách chọn, theo dõi, review và hoàn tất từng issue trong mỗi sprint. Một sprint có thể chứa việc khám phá, thiết kế, code và kiểm tra cùng lúc.
