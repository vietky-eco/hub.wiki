# Project Lifecycle

Trang này mô tả các hoạt động trong vòng đời đồ án; [[Team Workflow]] quy định cách làm việc hằng tuần. Nhóm lặp lại các hoạt động SDLC theo kết quả thực tế.

```mermaid
flowchart LR
    A[Định hướng ban đầu] --> B[Khám phá nhu cầu và rủi ro]
    B --> C[Chọn phần nhỏ tiếp theo]
    C --> D[Thiết kế, xây dựng, kiểm tra]
    D --> E[Demo và lấy phản hồi]
    E --> C
    E -. Cần tìm hiểu thêm .-> B
    E --> F[Bàn giao học phần]
```

| Hoạt động | Nhóm cần làm gì? |
|---|---|
| Định hướng | Ghi mục tiêu, phạm vi ban đầu, ràng buộc và điểm cần xác nhận ở [[Project Intake]]. |
| Khám phá và đặc tả | Kiểm tra nhu cầu, nguồn dữ liệu và tính khả thi; ghi kết luận ở [[Discovery]], cập nhật hành vi trong [[Product Specification]]. |
| Chọn việc | Sắp Product Backlog trong Jira; làm rõ Acceptance Criteria của các issue sắp thực hiện và liên kết tới đặc tả. |
| Làm sản phẩm | Thiết kế ở [[UX Design]], chốt cấu trúc chung ở [[Technical Design]], code, kiểm thử và review từng phần nhỏ trong cùng vòng làm việc. |
| Phản hồi | Demo kết quả, học từ user/giảng viên khi có thể, rồi điều chỉnh backlog hoặc scope. |
| Bàn giao | Ổn định demo và chuẩn bị các đầu ra trong [[Release Checklist]]. |

Kết quả thử nghiệm và phản hồi có thể làm thay đổi phạm vi. Ghi quyết định ở [[Decision Log]] và cập nhật việc ở Jira.
