# Project Intake

> **Project:** Website khám phá lịch sử và văn hóa Việt Nam  
> **Course:** IE104 – Internet và Công nghệ Web  
> **Status:** In Review  
> **Version:** v0.4  
> **Owner:** Trần Đức Mạnh  
> **Reviewers:** Võ Hữu Bảo Long, Phạm Đại Quốc Nguyên  
> **Created:** 02/10/2026  
> **Last Updated:** 02/10/2026  

---

## 1. Purpose

Project Intake ghi nhận trạng thái ban đầu của project trước khi chuyển sang Discovery.

Tài liệu này nhằm đảm bảo toàn bộ team có cùng cách hiểu về:

- bối cảnh và mục tiêu ban đầu;
- các requirement và constraint đã biết;
- các decision đã được team chốt;
- target audience, problem và product hypothesis;
- planning baseline dùng để kiểm soát scope;
- các assumption và open question cần được kiểm chứng;
- các dependency và risk ban đầu;
- cách tổ chức team và project tooling;
- điều kiện để chuyển sang phase tiếp theo.

Project Intake **không phải** Product Definition hoặc Requirements Specification hoàn chỉnh.

Nội dung trong tài liệu được phân biệt thành:

- **Confirmed Decision:** team đã thống nhất và đang dùng làm baseline;
- **Provisional Decision:** quyết định tạm thời, có thể thay đổi khi có evidence mới;
- **Hypothesis / Assumption:** chưa được kiểm chứng và cần được validate trong Discovery.

---

## 2. Project Background

Project được thực hiện trong khuôn khổ môn **IE104 – Internet và Công nghệ Web**.

Nhóm tự đề xuất đề tài:

**Website khám phá lịch sử và văn hóa Việt Nam**

Nhóm đã gửi định hướng ban đầu cho giảng viên phụ trách và nhận được phản hồi cho phép tiếp tục triển khai hướng đề tài.

> Hướng đề tài ban đầu đã được chấp nhận để nhóm tiếp tục nghiên cứu và phát triển.

Việc chấp nhận hướng đề tài **không đồng nghĩa** toàn bộ feature, scope hoặc requirement đã được giảng viên xác nhận cố định.

Trong buổi họp nhóm lần 1 ngày **23/09/2026**, team đã thống nhất một số baseline quan trọng về:

- hướng sản phẩm data-driven;
- các nhóm entity chính;
- phạm vi nội dung lịch sử ban đầu;
- các capability trọng tâm;
- cấu trúc dữ liệu JSON;
- các feature chưa ưu tiên;
- hướng nghiên cứu kỹ thuật ban đầu.

---

## 3. Initial Project Objective

Nhóm dự kiến xây dựng một website giúp người dùng khám phá lịch sử và văn hóa Việt Nam thông qua **mối liên hệ giữa các nội dung**, thay vì chỉ tiếp cận từng bài viết riêng biệt.

Website được định hướng theo mô hình **data-driven**, trong đó nội dung được tổ chức thành các entity có quan hệ với nhau.

### Core Entity Types

- Thời kỳ;
- Sự kiện;
- Nhân vật;
- Địa danh;
- Văn hóa.

Project hướng tới trải nghiệm cho phép người dùng:

- xem tiến trình lịch sử theo thời gian;
- mở nội dung chi tiết của một entity;
- xem các entity liên quan;
- tiếp tục khám phá từ entity hiện tại sang entity khác;
- nhìn thấy mối quan hệ giữa các nội dung trong cùng bối cảnh lịch sử.

---

## 4. Project Motivation

Nhóm lựa chọn đề tài với mong muốn thử sức với một hướng phát triển mới lạ hơn so với website nội dung thông thường.

Sau quá trình tham khảo ban đầu và cân nhắc một số hướng khác nhau, nhóm quyết định tiếp tục với đề tài lịch sử và văn hóa Việt Nam do nhận thấy hướng này:

- có không gian để thử nghiệm cách tổ chức và liên kết thông tin;
- có thể khai thác Timeline và relationship giữa các entity;
- có nhiều hướng phát triển về UI/UX và information architecture;
- phù hợp để xây dựng thành một portfolio project nghiêm túc;
- có khả năng giới hạn dataset và feature scope để phù hợp với phạm vi môn học.

Các nhận định liên quan đến giá trị đối với user vẫn cần được kiểm chứng trong Discovery.

---

## 5. Sources & References

| Source | Purpose |
|---|---|
| IE104 Project Guide | Yêu cầu môn học, technical constraints, deliverables và tiêu chí đánh giá |
| Initial Project Proposal | Định hướng đề tài và các feature idea ban đầu của team |
| Lecturer Feedback | Xác nhận team có thể tiếp tục triển khai hướng đề tài |
| Meeting Minutes #1 — 23/09/2026 | Ghi nhận các quyết định ban đầu về scope, data, feature và technical direction |

Các file nguồn và tài liệu tham khảo được lưu tại **Project Hub Repository**.

---

## 6. Course Requirements & Constraints

### 6.1 Technical Constraints

Theo yêu cầu hiện tại của môn học:

- sử dụng HTML;
- sử dụng CSS;
- sử dụng JavaScript;
- tập trung vào Vanilla HTML/CSS/JavaScript;
- không sử dụng Bootstrap;
- không sử dụng jQuery;
- không sử dụng Tailwind hoặc template có sẵn;
- backend là phần tùy chọn, không phải yêu cầu bắt buộc;
- website phải hoạt động trên trình duyệt;
- website phải có các tương tác được xử lý bằng JavaScript.

### 6.2 Project Constraints

- Team có 3 thành viên.
- Website tối thiểu phải có 3 trang.
- Source code phải được quản lý trên GitHub.
- Repository cần có README.
- Sản phẩm phải có demo.
- Nhóm phải thực hiện báo cáo và thuyết trình cuối kỳ.
- Thời gian phát triển bị giới hạn trong phạm vi học kỳ.

### 6.3 Current Development Constraint

Do project tập trung vào frontend và xử lý phía trình duyệt, các chức năng cần được thiết kế sao cho có thể hoạt động hiệu quả mà không phụ thuộc bắt buộc vào backend riêng.

---

## 7. Expected Deliverables

Các deliverable hiện đã biết gồm:

- working website;
- source code repository;
- README;
- project management workspace;
- project documentation;
- video report/demo;
- technical report;
- presentation slides;
- final presentation;
- product demo.

Các deliverable cụ thể sẽ tiếp tục được cập nhật khi có thêm thông tin chính thức từ môn học.

---

## 8. Quality Target & Scope Control

Project hướng đến mức:

**Portfolio-grade / Polished demo**

Mục tiêu chất lượng bao gồm:

- UI/UX có định hướng rõ ràng;
- responsive tốt;
- interaction hoàn chỉnh;
- code có tổ chức;
- dữ liệu được cấu trúc hợp lý;
- Git workflow rõ ràng;
- có code review;
- có testing;
- deployment ổn định;
- documentation được duy trì;
- presentation chuyên nghiệp.

### Scope Control Principle

Quality được ưu tiên hơn số lượng feature.

Khi thời gian hoặc nguồn lực không đủ, team sẽ:

1. hoãn các feature thuộc **Deferred / Non-core**;
2. giảm phạm vi các supporting capability;
3. giảm quy mô dataset nếu cần nhưng phải giữ đủ relationship để core experience còn có ý nghĩa;
4. giữ ổn định các capability thuộc **Core Baseline**;
5. không thêm feature mới nếu chưa đánh giá impact lên timeline và core scope.

Quality target **không được phép làm scope vượt quá năng lực của team hoặc thời gian môn học**.

---

## 9. Initial Target Audience Hypothesis

Target audience hiện tại chưa được xác nhận thông qua user research.

### Product Audience Hypothesis

Các nhóm audience đang được cân nhắc:

1. người muốn tiếp cận và khám phá lịch sử, văn hóa Việt Nam;
2. khách du lịch muốn tìm hiểu lịch sử, địa danh và văn hóa vùng miền;
3. người yêu thích lịch sử;
4. học sinh, sinh viên.

> **Status:** Unvalidated

### Validation Cohort

Do nguồn lực và thời gian có hạn, **học sinh/sinh viên và người trẻ quan tâm đến lịch sử – văn hóa** được ưu tiên làm nhóm tiếp cận ban đầu cho interview, survey hoặc usability feedback vì dễ tiếp cận và phù hợp để kiểm chứng sớm các assumption.

Validation cohort **không đồng nghĩa** với Primary User cuối cùng.

Một trong các mục tiêu chính của Discovery là xác định **Primary User** thực tế của sản phẩm.

---

## 10. Initial Problem Hypothesis

Qua quá trình tham khảo ban đầu, nhóm nhận thấy nội dung lịch sử thường được trình bày dưới dạng các bài riêng biệt về:

- nhân vật;
- sự kiện;
- địa danh;
- thời kỳ.

Nhóm đặt giả thuyết rằng cách trình bày này có thể khiến người dùng khó nhận ra mối liên hệ giữa các nội dung khi muốn khám phá lịch sử theo một mạch liên tục.

Ví dụ, khi xem một sự kiện, người dùng có thể muốn biết:

- sự kiện diễn ra vào thời gian nào;
- diễn ra ở đâu;
- thuộc thời kỳ nào;
- liên quan đến những nhân vật nào;
- những sự kiện nào xảy ra trước và sau;
- địa điểm đó còn gắn với những câu chuyện nào khác.

### Problem Statement — Draft

> Người dùng có thể tiếp cận nhiều nội dung lịch sử và văn hóa riêng lẻ nhưng thiếu một trải nghiệm giúp họ dễ dàng lần theo mối liên hệ giữa thời gian, địa điểm, sự kiện, nhân vật và bối cảnh văn hóa.

> **Status:** To Be Validated

---

## 11. Initial Product Hypothesis

Nhóm đặt giả thuyết rằng việc tổ chức nội dung lịch sử và văn hóa theo dạng **các entity có relationship**, kết hợp với Timeline và Knowledge Graph, có thể tạo ra trải nghiệm khám phá tự nhiên hơn.

Concept hiện tại:

```text
Discover
   ↓
Timeline / Search
   ↓
Entity
   ↓
Dynamic Detail
   ↓
Related Content / Knowledge Graph
   ↓
Related Entity
   ↓
Continue Exploring
```

Điểm khác biệt dự kiến của sản phẩm không nằm ở việc có số lượng bài viết lớn nhất, mà nằm ở:

> **Cách tổ chức, kết nối và dẫn dắt người dùng khám phá dữ liệu lịch sử và văn hóa.**

> **Status:** To Be Validated

---

## 12. Confirmed & Provisional Planning Scope

Phần này phản ánh các decision đã được team chốt trong buổi họp lần 1 và các planning decision tạm thời đang được sử dụng để kiểm soát scope.

### 12.1 Confirmed Content Scope

Phạm vi nội dung ban đầu tập trung vào hai giai đoạn:

#### Đại Cồ Việt — 968–1054

Bao gồm:

- Nhà Đinh;
- Nhà Tiền Lê;
- giai đoạn đầu Nhà Lý.

#### Đại Việt — 1054–1400

Bao gồm:

- Nhà Lý;
- Nhà Trần.

> **Decision Status:** Confirmed Baseline

Việc mở rộng ra ngoài hai giai đoạn này chỉ được xem xét sau khi core experience và dataset hiện tại hoạt động ổn định.

---

### 12.2 Core Baseline

#### Event Timeline

Hiển thị các sự kiện lịch sử theo thứ tự thời gian và cho phép chuyển sang nội dung chi tiết liên quan.

#### Knowledge Graph

Thể hiện relationship giữa:

- thời kỳ;
- sự kiện;
- nhân vật;
- địa danh;
- văn hóa.

#### Dynamic Detail Page

Sử dụng template chung để hiển thị nhiều entity khác nhau dựa trên dữ liệu và ID thay vì tạo thủ công một HTML page riêng cho từng nội dung.

#### Related Content

Hiển thị các entity có relationship với nội dung người dùng đang xem và cho phép tiếp tục khám phá.

#### Shared JSON Data Layer

Các capability chính sử dụng chung dataset JSON thay vì hard-code dữ liệu trực tiếp vào từng page.

> **Decision Status:** Confirmed Baseline

---

### 12.3 Supporting Capabilities

#### Search

Tìm kiếm theo entity hoặc nội dung.

#### Filter

Lọc theo loại dữ liệu, thời kỳ hoặc tiêu chí phù hợp.

> **Decision Status:** Supporting / Planned

---

### 12.4 Deferred / Non-core

Các feature sau chưa được ưu tiên triển khai trước khi core hoạt động ổn định:

- Quiz;
- Bookmark;
- Recently Viewed;
- Story Mode;
- Timeline nhiều tầng;
- animation phức tạp;
- giao diện riêng hoàn toàn cho từng thời kỳ;
- gamification.

`Exploration Route` hiện **không thuộc Core Baseline** và cần được đánh giá lại sau Discovery nếu team muốn tiếp tục theo hướng này.

---

### 12.5 Explicitly Out of Current Scope

- Historical Map;
- Interactive SVG Map.

> **Decision Status:** Explicitly Removed from Current Scope

---

## 13. Initial Dataset Baseline

Team đã xác định một dataset baseline ban đầu để ước lượng effort và kiểm tra khả năng tạo đủ relationship giữa các entity.

### 13.1 Đại Cồ Việt — 968–1054

| Data Type | Initial Target |
|---|---:|
| Tổng quan thời kỳ | 1 |
| Sự kiện | 6–8 |
| Nhân vật | 4–6 |
| Địa danh | 3–5 |
| Nội dung văn hóa | 2–4 |
| Relationship | 15–20 |

### 13.2 Đại Việt — 1054–1400

| Data Type | Initial Target |
|---|---:|
| Tổng quan thời kỳ | 1 |
| Sự kiện | 10–14 |
| Nhân vật | 8–10 |
| Địa danh | 5–7 |
| Nội dung văn hóa | 4–6 |
| Relationship | 25–35 |

Các con số trên là **planning baseline**, không phải final requirement.

Discovery cần kiểm tra:

- effort thực tế để thu thập và biên soạn;
- chất lượng và độ tin cậy của source;
- relation density có đủ để core experience hoạt động có ý nghĩa hay không;
- có cần giảm hoặc điều chỉnh dataset để phù hợp nguồn lực hay không.

---

## 14. Initial Data Direction

Team hiện định hướng tách dữ liệu khỏi HTML và lưu dưới dạng JSON.

Cấu trúc dự kiến:

```text
data/
├── periods.json
├── events.json
├── people.json
├── places.json
├── cultures.json
└── relations.json
```

Các entity dự kiến được liên kết bằng ID.

Cấu trúc này được xem là **technical baseline tạm thời** và phải tiếp tục được validate bằng:

- sample dataset;
- Dynamic Detail Page prototype;
- Timeline prototype;
- Knowledge Graph prototype;
- Search / Filter prototype.

> **Status:** Provisional Technical Direction

---

## 15. Assumption Register

Các assumption dưới đây chưa được xem là fact hoặc requirement.

| ID | Assumption | Validation Method | Status |
|---|---|---|---|
| A-01 | Người dùng gặp khó khăn khi nội dung lịch sử được trình bày thành các bài riêng biệt | User Research / Competitive Research | Unvalidated |
| A-02 | Liên kết các entity giúp trải nghiệm khám phá tốt hơn | User Research / Prototype | Unvalidated |
| A-03 | Event Timeline giúp người dùng hiểu quan hệ thời gian tốt hơn | Prototype / User Feedback | Unvalidated |
| A-04 | Knowledge Graph giúp người dùng hiểu relationship giữa các entity và hỗ trợ khám phá | Prototype / User Feedback | Unvalidated |
| A-05 | Dataset baseline có thể được thu thập, biên soạn và chuẩn hóa trong khả năng của team | Data Sampling / Effort Estimation | Unvalidated |
| A-06 | Có nguồn dữ liệu lịch sử và văn hóa đủ đáng tin cậy để xây dựng nội dung | Source Review / Data Research | Unvalidated |
| A-07 | Dynamic Detail Page và shared JSON data giúp giảm đáng kể công sức duy trì nội dung | Prototype / Technical Evaluation | Unvalidated |

---

## 16. Open Questions

| ID | Question | Owner | Status |
|---|---|---|---|
| Q-01 | Primary User thực sự là ai? | Team | Open |
| Q-02 | User hiện tìm hiểu lịch sử và văn hóa như thế nào? | Team | Open |
| Q-03 | Các sản phẩm hiện tại đã giải quyết việc liên kết nội dung đến mức nào? | Team | Open |
| Q-04 | Event Timeline có thực sự giải quyết pain point không? | Team | Open |
| Q-05 | Knowledge Graph có dễ hiểu và mang lại giá trị cho user không? | Team | Open |
| Q-06 | Dữ liệu lịch sử và văn hóa sẽ được lấy từ đâu? | Team | Open |
| Q-07 | Dataset baseline hiện tại có quá lớn so với nguồn lực không? | Team | Open |
| Q-08 | Dữ liệu cần được chuẩn hóa như thế nào? | Team | Open |
| Q-09 | Relation density tối thiểu nào đủ để trải nghiệm liên kết có ý nghĩa? | Team | Open |
| Q-10 | Cấu trúc JSON hiện tại có phù hợp với Dynamic Detail, Timeline, Graph, Search và Related Content không? | Team | Open |
| Q-11 | Cần xử lý độ chính xác, nguồn tham khảo và các cách diễn giải lịch sử như thế nào? | Team | Open |
| Q-12 | Scope nào thực tế nhất để hoàn thành đúng hạn với team 3 người? | Team | Open |

---

## 17. Stakeholders

| Stakeholder | Relationship | Interest / Contribution |
|---|---|---|
| Giảng viên IE104 | Academic Reviewer / Evaluator | Đưa ra yêu cầu môn học, feedback và đánh giá kết quả |
| Project Team | Product & Development Team | Research, design, development, testing và delivery |
| Target Users | Intended End Users | Cung cấp insight và validation cho problem, nhu cầu và trải nghiệm sử dụng |

---

## 18. Team Model

Nhóm vận hành theo mô hình **cross-functional**.

Các thành viên cùng tham gia vào:

- research;
- planning;
- design;
- development;
- review;
- testing;
- decision making.

Mỗi thành viên có các focus area dựa trên thế mạnh và định hướng phụ trách chính, nhưng không bị giới hạn chỉ làm công việc thuộc các focus area đó.

| Thành viên | Focus Area / Strengths |
|---|---|
| Trần Đức Mạnh — 24521044 | Project Coordination / Product & BA / DevOps |
| Võ Hữu Bảo Long — 24521024 | Application Logic / Data Development / Technical Implementation |
| Phạm Đại Quốc Nguyên — 24521202 | Frontend Development / UI-UX Design / QA & Technical Review |

---

## 19. Project Tooling

| Area | Tool |
|---|---|
| Project Management | Jira |
| Source Control | GitHub |
| Project Documentation | GitHub Wiki |
| Project References & Artifacts | Project Hub Repository |
| UI/UX | Figma |
| Report / Slide / Submission Files | Google Drive |
| Communication | Discord |
| Meetings | Discord |

### Source of Truth Principle

Mỗi công cụ có một vai trò riêng.

Thông tin quan trọng không được tồn tại duy nhất trong Discord.

Nếu một cuộc trao đổi tạo ra decision ảnh hưởng đến product, technical direction hoặc process, kết quả cuối cùng phải được cập nhật vào tài liệu hoặc hệ thống quản lý tương ứng.

Task assignment, deadline và trạng thái thực thi được quản lý trên **Jira**, không duy trì song song trong Project Intake.

---

## 20. Initial Dependencies

| Dependency | Current Status | Why It Matters |
|---|---|---|
| Nguồn dữ liệu lịch sử và văn hóa | Unconfirmed | Ảnh hưởng trực tiếp đến khả năng xây dựng entity và relationship |
| Nguồn hình ảnh / media | Unconfirmed | Ảnh hưởng UI, content quality và copyright |
| Data model / relationship model | Provisional | Là nền tảng dùng chung cho Timeline, Graph, Search, Detail và Related Content |
| Deployment platform | Unconfirmed | Cần xác định trước release |
| Lecturer feedback | Available when needed | Có thể ảnh hưởng scope hoặc technical direction |

Historical Map đã bị loại khỏi current scope nên project hiện **không phụ thuộc Map API**.

---

## 21. Initial Risk Register

Risk được ưu tiên theo **Impact** và mức độ ảnh hưởng đến viability của concept.

| Priority | ID | Risk / Concern | Impact | Initial Response |
|---|---|---|---|---|
| Critical | R-01 | Không có đủ dữ liệu đúng, đáng tin cậy và đủ relationship để tạo trải nghiệm khám phá có ý nghĩa | Core concept có thể không hoạt động dù UI hoàn chỉnh | Research nguồn dữ liệu sớm, xây sample dataset và kiểm tra relation density |
| High | R-02 | Khối lượng thu thập, biên soạn, chuẩn hóa và liên kết dữ liệu vượt quá khả năng của team 3 người | Có thể chiếm phần lớn thời gian project | Validate dataset baseline sớm và giảm content scope nếu cần |
| High | R-03 | Knowledge Graph tự triển khai bằng Vanilla JavaScript tạo technical complexity cao | Có thể gây chậm tiến độ hoặc interaction không ổn định | Technical spike với sample graph trước khi commit implementation đầy đủ |
| High | R-04 | Scope vượt quá nguồn lực của team | Ảnh hưởng tiến độ và chất lượng | Bảo vệ Core Baseline, hoãn Deferred feature và giảm supporting scope trước |
| High | R-05 | Nội dung lịch sử có sai sót, thiếu nguồn, thiên lệch hoặc liên quan chủ đề nhạy cảm | Ảnh hưởng độ tin cậy của sản phẩm | Xác định source policy, lưu citation và review nội dung quan trọng |
| Medium | R-06 | Hình ảnh hoặc media không có quyền sử dụng phù hợp | Có thể phải thay asset muộn | Ưu tiên nguồn có license rõ ràng và lưu attribution |
| Medium | R-07 | Data model ban đầu không hỗ trợ tốt các capability dùng chung | Có thể gây refactor lớn khi development | Validate bằng sample dataset và prototype trước |
| Medium | R-08 | Mức sẵn sàng và thời gian của thành viên không đồng đều | Có thể tạo bottleneck hoặc workload imbalance | Theo dõi workload trên Jira, cross-review và redistribute task khi cần |
| Medium | R-09 | Product direction dựa quá nhiều vào assumption chưa kiểm chứng | Có nguy cơ xây feature không giải quyết nhu cầu | Timebox Discovery và ưu tiên validate assumption có impact cao |

Các risk cần theo dõi lâu dài sẽ được duy trì tại [[Risk Register]].

---

## 22. Discovery Timebox

Discovery được thực hiện theo timebox để tránh kéo dài research mà không tạo ra decision.

### Timebox

**Tối đa 5 ngày lịch kể từ khi Project Intake được Approved.**

Trong timebox này, team ưu tiên kiểm chứng những assumption có ảnh hưởng trực tiếp đến viability của product.

### Research Priorities

#### User & Problem

- Primary User;
- current behavior;
- pain point;
- motivation khi tiếp cận lịch sử và văn hóa;
- nhu cầu đối với Timeline, relationship và connected exploration.

#### Competitive & Experience

Benchmark sớm các sản phẩm/nền tảng có cách tổ chức hoặc liên kết nội dung tương tự, ví dụ:

- encyclopedia / knowledge platforms;
- history and culture websites;
- museum / tourism platforms;
- timeline-based experiences;
- graph / related-content experiences.

Mục tiêu là xác định:

- vấn đề nào đã được giải quyết;
- pattern nào đã tồn tại;
- cách các sản phẩm khác thể hiện relationship;
- khoảng trống nào còn đáng theo đuổi;
- concept nào không cần tự phát minh lại.

#### Data & Technical

Ưu tiên cao nhất:

- source availability;
- source reliability;
- dataset baseline;
- relation density;
- effort thu thập và chuẩn hóa dữ liệu;
- JSON data model;
- Dynamic Detail feasibility;
- Event Timeline feasibility;
- Knowledge Graph feasibility;
- Search / Filter feasibility.

### Discovery Exit

Discovery kết thúc khi team có đủ evidence để đưa ra decision về:

- Primary User;
- Problem Statement;
- Product Direction;
- Core Baseline được giữ, sửa hoặc loại;
- minimum viable dataset;
- data strategy;
- technical direction;
- các assumption quan trọng được **Validated / Invalidated / Deferred**.

Chi tiết kế hoạch và ownership được quản lý tại [[Discovery Overview]].

---

## 23. Intake Completion Criteria

Project Intake được xem là hoàn thành khi:

- [ ] Team thống nhất project context và initial objective.
- [ ] Các requirement và constraint đã biết được ghi nhận.
- [ ] Các decision từ Meeting #1 đã được phản ánh chính xác.
- [ ] Content Scope 968–1400 đã được thống nhất làm baseline.
- [ ] Core Baseline đã được thống nhất.
- [ ] Historical Map đã được ghi nhận là out of current scope.
- [ ] Dataset baseline đã được ghi nhận.
- [ ] Initial Target Audience Hypothesis đã được xác định.
- [ ] Initial Problem Hypothesis đã được xác định.
- [ ] Initial Product Hypothesis đã được xác định.
- [ ] Assumption và confirmed decision đã được phân biệt rõ.
- [ ] Các Open Question quan trọng đã được ghi nhận.
- [ ] Team Model và Project Tooling đã được thống nhất.
- [ ] Data risk đã được xác định là risk ưu tiên cao nhất.
- [ ] Discovery đã có timebox rõ ràng.
- [ ] Tất cả thành viên đã review tài liệu.

Khi các điều kiện cần thiết được đáp ứng:

**Project Intake → Approved → Discovery**

---

## 24. Approval

| Member | Review Status | Reviewed On |
|---|---|---|
| Trần Đức Mạnh | Approved | 02/10/2026 |
| Võ Hữu Bảo Long | Pending | — |
| Phạm Đại Quốc Nguyên | Approved | 06/10/2026 |

**Document Status:** In Review
