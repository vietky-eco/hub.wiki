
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
| Hoạt động | Cần thực hiện | Đầu ra |
|---|---|---|
| **Khởi tạo** | Xác định yêu cầu học phần, mục tiêu, giới hạn công nghệ và các vấn đề chưa rõ. | [[Project Intake]], [[Project Plan]], Jira issue. |
| **Khám phá** | Kiểm chứng nhu cầu người dùng, luồng sử dụng, nguồn dữ liệu và tính khả thi kỹ thuật. | [[Discovery Report]]. |
| **Xác định sản phẩm** | Chốt phạm vi, chức năng ưu tiên, Acceptance Criteria và backlog. | [[Product Specification]], Jira, [[Decision Log]]. |
| **Thiết kế & phát triển** | Thiết kế UI/UX, cấu trúc dữ liệu và triển khai chức năng; review qua PR. | Figma, [[UI UX Design]], [[Technical Design]], GitHub. |
| **Kiểm tra & phản hồi** | Kiểm thử theo Acceptance Criteria, kiểm tra dữ liệu, demo và ghi nhận phản hồi. | Jira/PR, [[Testing and QA]]. |
| **Phát hành & bàn giao** | Hoàn thiện demo, kiểm tra phạm vi nộp và chuẩn bị tài liệu cuối. | [[Release and Handover]], phiên bản code cuối trên GitHub. |
