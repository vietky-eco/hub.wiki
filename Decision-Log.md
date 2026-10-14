## D-01–D-08 · Hướng sản phẩm ban đầu — 23/09/2026

> **Source note:** Các quyết định dưới đây hiện được ghi nhận là baseline từ giai đoạn đầu dự án. Biên bản 23/09/2026 chưa thể hiện đầy đủ toàn bộ D-01–D-08, vì vậy nguồn gốc cần được đối chiếu trước khi dùng làm trích dẫn chính thức.

| ID | Quyết định ban đầu | Status |
| --- | --- | --- |
| D-01 | Tiếp tục đề tài website khám phá lịch sử và văn hóa Việt Nam, tập trung vào mối liên hệ giữa các nội dung. | Active |
| D-02 | Dùng năm nhóm dữ liệu: thời kỳ, sự kiện, nhân vật, địa danh và văn hóa. | Active |
| D-03 | Giới hạn nội dung ban đầu ở Đại Cồ Việt (968–1054) và Đại Việt (1054–1400). | Active as Planning Baseline |
| D-04 | Chọn Event Timeline và Knowledge Graph làm hai cách thể hiện trực quan chính. | Superseded by D-19, D-20 |
| D-05 | Chưa làm Historical Map và Interactive SVG Map. | Active |
| D-06 | Dùng dữ liệu JSON chung; xây dựng website bằng HTML, CSS và JavaScript thuần. | Partially Active |
| D-07 | Nội dung lịch sử phải được biên soạn và ghi nguồn. | Active |
| D-08 | Chỉ mở rộng chức năng sau khi phần cốt lõi hoạt động ổn định. | Active |

### Ghi chú sau Discovery

- D-02 vẫn phù hợp với hướng Data Model hiện tại; chi tiết tại [[Discovery – Data Research]].
- D-03 chỉ là **planning baseline**, chưa được User Research xác nhận là giai đoạn người dùng quan tâm nhất.
- Với D-06, HTML/CSS/JavaScript thuần là ràng buộc học phần; Shared JSON/Data Layer vẫn cần được kiểm chứng bằng Vertical Slice.
- D-04 không còn được dùng làm Current Product Direction.

---

## D-09–D-15 · Quy trình — 02/10/2026 ([Biên bản](https://docs.google.com/document/d/1b9fP2zQ2GiYRzlDdVq9w2uNYhTxmyDBGrThNvLAlbTQ/edit?tab=t.0))

| ID | Quyết định | Status |
| --- | --- | --- |
| D-09 | Dùng [[Team Workflow]] làm quy ước phối hợp; điều chỉnh khi cần. | Active |
| D-10 | Theo dõi issue trên Jira qua To Do, In Progress, In Review, Done hoặc các trạng thái tương đương. | Active |
| D-11 | Bắt đầu với sprint một tuần; xem lại sau hai sprint. | Active / Review when needed |
| D-12 | Thay đổi code hoặc dữ liệu phải qua branch và Pull Request, được thành viên khác review trước khi merge. | Active |
| D-13 | Chỉ chuyển issue sang Done khi đạt tiêu chí chấp nhận và đã được kiểm tra. | Active |
| D-14 | Dùng các mẫu issue, bug, branch, commit và Pull Request; nội dung hiện được trình bày trong [[Team Workflow]] và [[Development Workflow]]. | Active |
| D-15 | Việc không sửa repository chỉ cần gắn kết quả vào Jira để kiểm tra; không bắt buộc branch hoặc Pull Request. | Active |

Các giai đoạn đồ án được mô tả tại [[Project Lifecycle]]. Lịch triển khai hiện hành được quản lý tại [[Project Plan]].

---

## D-16–D-24 · Kết quả Discovery — 14/10/2026

> Cơ sở: [[Discovery Report]], [[Discovery – Survey Data]], [[Discovery – Data Research]] và [[Discovery – UX Research]].

| ID | Quyết định | Cơ sở |
| --- | --- | --- |
| D-16 | Xem **fragmentation** là User Problem có bằng chứng rõ nhất hiện tại. | 32/41 dùng từ hai loại nguồn trở lên; 11/41 gặp khó khi tổng hợp |
| D-17 | Chưa chốt Primary User. Students và young self-directed learners là segment được nghiên cứu tốt nhất hiện tại. | Sample nghiêng mạnh về sinh viên; chưa đủ bằng chứng để suy rộng |
| D-18 | Carry forward **Summary, Context và Source Transparency** sang Product Definition. | Có User Evidence từ preference, pain point và Verification Behavior |
| D-19 | `Timeline` và `Related Content` chưa phải Core Feature đã được xác nhận; cần Prototype / Usability Test. | Có tín hiệu từ User Research và Design Precedent nhưng Solution chưa được validated |
| D-20 | `Knowledge Graph` và `Interactive Map` không còn nằm trong Core Baseline hiện tại. | Knowledge Graph không có Direct User Evidence; Map có Evidence thấp |
| D-21 | Xem Search và AI là Existing Alternatives; Product Definition phải làm rõ Value Proposition so với các lựa chọn này. | Search và AI đã xuất hiện trong hành vi tìm hiểu hiện tại |
| D-22 | Giữ phạm vi **968–1400** làm Planning Baseline, không xem đây là User-validated Scope. | User Research khảo sát lịch sử và văn hóa Việt Nam nói chung |
| D-23 | Có đủ nguồn để bắt đầu **Sample Dataset**, nhưng chưa xác nhận Full Dataset Feasibility. | [[Discovery – Data Research]] |
| D-24 | Structured Dataset, Shared Data Layer và Dynamic Detail Page được xem là Technical Enablers; cần Vertical Slice trước khi chốt kiến trúc. | Technical Feasibility chưa được kiểm chứng bằng implementation thực tế |

---

## Current Product Direction

Các quyết định hiện hành sau Discovery có thể tóm tắt như sau:

### Carry forward

- Summary
- Context
- Source Transparency

### Validate before Core

- Timeline
- Related Content

### Conditional

- Search
- Filter

### Deferred

- Knowledge Graph
- Interactive Map
- Quiz
- Gamification
- Scrollytelling

Chi tiết reasoning và Evidence:

> [[Discovery Report]]

Phạm vi chính thức của sản phẩm sẽ được chốt tại:

> [[Product Specification]]