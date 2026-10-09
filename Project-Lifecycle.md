```mermaid
flowchart LR
    A[Định hướng] --> B[Khám phá và đặc tả]
    B --> C[Chọn việc trong Jira]
    C --> D[Thiết kế, code, kiểm tra]
    D --> E[Demo và phản hồi]
    E --> C
    E -. Cần kiểm chứng thêm .-> B
    E --> F[Bàn giao]
```

| Hoạt động | Nơi ghi kết quả |
|---|---|
| Định hướng | [[Project-Intake|Project Intake]] |
| Khám phá và yêu cầu | [[Discovery-Report|Discovery Report]] · [[Product-Specification|Product Specification]] |
| Thiết kế và xây dựng | [[UI-UX-Design|UI UX Design]] · [[Technical-Design|Technical Design]] · GitHub |
| Chọn việc, theo dõi và kiểm tra | Jira · [[Team-Workflow|Team Workflow]] · [[Testing-and-QA|Testing and QA]] |
| Mốc và bàn giao | [[Project-Plan|Project Plan]] · [[Release-and-Handover|Release and Handover]] |

Ngày thực hiện nằm ở [[Project-Plan|Project Plan]]; quy trình một tuần nằm ở [[Team-Workflow|Team Workflow]].
