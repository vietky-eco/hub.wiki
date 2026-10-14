> Phạm vi **968–1400** là planning baseline đã được xác định trước Discovery. User Research hiện khảo sát lịch sử và văn hóa Việt Nam nói chung, vì vậy chưa có Evidence cho thấy đây là giai đoạn người dùng quan tâm nhất.

---

## 1. Executive Summary

Discovery được thực hiện nhằm kiểm tra các giả định ban đầu về cách người dùng tìm hiểu lịch sử – văn hóa Việt Nam, những khó khăn họ gặp phải và các hướng Product có khả năng tạo giá trị.

User Survey thu được **55 responses**. Trong đó, **41 người** đã tìm hiểu lịch sử hoặc văn hóa Việt Nam ít nhất một lần trong 6 tháng gần đây và được sử dụng làm Behavior Sample.

Kết quả cho thấy vấn đề nổi bật nhất không phải là thiếu thông tin trên Internet, mà là:

- information thường nằm ở nhiều Source;
- người dùng phải tự tổng hợp để hiểu một chủ đề;
- Context và chronology đôi khi khó hình dung;
- quá trình Verification vẫn cần được thực hiện thủ công.

Discovery hiện cung cấp Evidence tốt nhất cho ba hướng:

1. **Summary** — giúp người dùng bắt đầu nhanh hơn.
2. **Context** — giúp đặt information vào bối cảnh.
3. **Source Transparency** — giúp người dùng truy lại và đánh giá Source.

Các Solution như **Timeline** và **Related Content** có tín hiệu tích cực nhưng vẫn cần Prototype và Usability Test.

**Knowledge Graph, Interactive Map, Quiz, Gamification và các hình thức Exploration phức tạp hơn chưa có đủ Evidence để ưu tiên trong Core Scope.**

---

## 2. Key Findings

### F-01 — Quá trình tìm hiểu thường bị phân mảnh giữa nhiều Source

Trong 41 người có trải nghiệm tìm hiểu gần đây:

- 32/41 (**78.0%**) sử dụng từ hai loại Source trở lên;
- Google/Search được 32/41 (**78.0%**) sử dụng;
- Social Media và Video cùng đạt 22/41 (**53.7%**);
- AI như ChatGPT được 19/41 (**46.3%**) sử dụng;
- 11/41 (**26.8%**) cho biết khó khăn chính là information nằm ở nhiều nơi và khó tổng hợp.

#### Finding

Người dùng thường phải kết hợp nhiều Source để tìm hiểu một chủ đề.

#### Implication

Có Evidence khá mạnh cho vấn đề **fragmentation**.

Product không nên giả định rằng chỉ cần cung cấp thêm nhiều article là đủ. Cơ hội nằm ở việc tổ chức information rõ ràng hơn và giảm công sức người dùng phải bỏ ra để tổng hợp.

Dữ liệu hiện tại chưa chứng minh người dùng muốn một website thay thế hoàn toàn Search, AI, Video hoặc Social Media.

---

### F-02 — Summary là Preference nổi bật nhất, nhưng không phải Majority Preference

Khi được hỏi nội dung muốn thấy đầu tiên, phân bố trên 55 responses là:

| Lựa chọn | Số người | Tỷ lệ |
| --- | ---: | ---: |
| Summary ngắn, dễ hiểu | 19 | 34.5% |
| Context và Timeline | 12 | 21.8% |
| Person/Event/Place liên quan | 8 | 14.5% |
| Hình ảnh minh họa | 7 | 12.7% |
| Source | 5 | 9.1% |
| Map/Location | 4 | 7.3% |

Summary là lựa chọn lớn nhất nhưng chỉ chiếm **19/55**, vì vậy đây là **relative plurality**, không phải Preference của đa số người tham gia.

Ngoài ra, trong Behavior Sample:

- 8/41 (**19.5%**) gặp khó khăn với Context hoặc thứ tự Event.

#### Finding

Có Evidence trực tiếp cho việc một nhóm đáng kể người dùng thích bắt đầu bằng Summary.

Nhu cầu về Context và chronology cũng tồn tại nhưng yếu hơn.

#### Implication

- Summary là Product Opportunity đáng tiếp tục kiểm chứng.
- Context nên được hỗ trợ.
- Timeline vẫn là **Solution Hypothesis**, chưa phải Requirement đã được validated.

---

### F-03 — Sau information đầu tiên, User Journey thường tiếp tục theo nhiều hướng

Trong 41 người có trải nghiệm gần đây:

| Hành động | Người | Tỷ lệ |
| --- | ---: | ---: |
| Xem thêm Source khác về cùng chủ đề | 15 | 36.6% |
| Kiểm tra information có chính xác không | 8 | 19.5% |
| Tìm Person/Event/Place liên quan | 8 | 19.5% |
| Dừng vì đã tìm được điều cần | 8 | 19.5% |
| Không nhớ | 2 | 4.9% |

Hành vi **xem thêm Source khác** và hành vi **Verification bằng cách so sánh nhiều Source** được khảo sát bằng hai câu hỏi riêng và không được xem là cùng một biến.

#### Finding

User Journey thường không kết thúc ngay sau kết quả đầu tiên.

Tuy nhiên, chỉ **8/41 (19.5%)** trực tiếp thể hiện hành vi tìm Related Content.

#### Implication

Related Content có initial Evidence nhưng chưa đủ mạnh để khẳng định một flow như:

> Event → Person → Place → Period

là User Behavior đã được chứng minh.

---

### F-04 — Trust là một phần thực tế của User Journey

Ở câu hỏi riêng về cách đánh giá độ tin cậy:

- 15/41 (**36.6%**) so sánh information từ nhiều Source;
- 8/41 (**19.5%**) kiểm tra tác giả, đơn vị đăng tải hoặc Source được dẫn.

Tổng cộng:

> **23/41 (56.1%)**

thể hiện một hình thức Verification chủ động.

Ngoài ra:

- 7/41 (**17.1%**) cho biết không biết Source nào đáng tin là một Pain Point.

#### Finding

Source và độ tin cậy có vai trò đáng kể trong User Journey.

#### Implication

**Source Transparency** có Evidence tốt để tiếp tục sang Product Definition.

---

### F-05 — Phần lớn người dùng không kết thúc quá trình tìm kiếm với information đầy đủ

Trong Behavior Sample:

- 10/41 (**24.4%**) tìm được đầy đủ;
- 20/41 (**48.8%**) tìm được nhưng còn thiếu;
- 5/41 (**12.2%**) chỉ tìm được rất ít;
- 3/41 (**7.3%**) không tìm được;
- 3/41 (**7.3%**) không nhớ.

Như vậy:

> **28/41 (68.3%)**

cho biết họ tìm thiếu một phần, rất ít hoặc không tìm được.

#### Finding

Problem không đơn giản là khả năng tìm được một Search Result, mà còn nằm ở việc hình thành được một cái nhìn đủ rõ và có cấu trúc sau quá trình tìm kiếm.

#### Implication

Problem không nên được framing thành:

> “Internet thiếu information về lịch sử Việt Nam.”

Cách diễn đạt phù hợp hơn là:

> Information tồn tại nhưng bị phân tán; người dùng phải tự tổng hợp, đặt vào Context và trong nhiều trường hợp tự Verification.

---

## 3. Core User Problems

Từ Discovery Findings, ba User Problem có Evidence rõ nhất là:

| ID | User Problem | Evidence | Priority |
| --- | --- | --- | --- |
| P-01 | Người dùng phải tổng hợp information từ nhiều Source | 32/41 dùng ≥2 loại Source; 11/41 gặp khó khi tổng hợp | High |
| P-02 | Một bộ phận người dùng khó hiểu Context và chronology | 8/41 gặp Pain Point; 12/55 muốn Context/Timeline đầu tiên | Medium |
| P-03 | Người dùng phải tự đánh giá độ tin cậy của information | 23/41 Verification chủ động; 7/41 gặp Trust Problem | Medium–High |

Related Content chưa được tách thành một Core User Problem độc lập vì direct Evidence hiện chỉ có 8/41 và có phần chồng lấn với P-01 và P-02.

### Problem Statement

> Người muốn tìm hiểu lịch sử và văn hóa Việt Nam có thể tiếp cận nhiều Source information, nhưng thường phải tự tổng hợp chúng, tự xây dựng Context và trong nhiều trường hợp tự kiểm tra độ tin cậy trước khi hiểu tương đối đầy đủ một chủ đề.

Problem Statement này không giả định trước Timeline, Knowledge Graph, Map hoặc một UI cụ thể.

---

## 4. Target User & Existing Alternatives

### Target User

Trong 55 responses:

- Sinh viên: 36/55 (**65.5%**);
- Học sinh: 7/55 (**12.7%**);
- Đang đi làm: 9/55 (**16.4%**);
- Giáo viên: 2;
- Đã nghỉ hưu: 1.

Sample nghiêng mạnh về sinh viên nên hiện chưa đủ cơ sở để kết luận:

> Primary User = Sinh viên

Nhóm được nghiên cứu tốt nhất hiện tại là:

> **Students và young self-directed learners có nhu cầu học tập hoặc tự tìm hiểu lịch sử – văn hóa Việt Nam.**

**Status:** Provisional Target Segment

Tourist hiện có Evidence yếu:

- chỉ 5/41 (**12.2%**) trường hợp tìm hiểu gần nhất liên quan đến chuẩn bị tham quan hoặc du lịch.

### Existing Alternatives

Người dùng hiện giải quyết nhu cầu bằng nhiều Alternative khác nhau:

- Google/Search;
- AI;
- Video;
- Social Media;
- báo/website;
- sách/tài liệu;
- bảo tàng và nguồn trực tiếp.

Đáng chú ý:

- 19/41 (**46.3%**) đã sử dụng AI như ChatGPT trong quá trình tìm hiểu gần đây.

Điều này tạo ra một câu hỏi Product quan trọng:

> Website cần tạo Value Proposition gì để người dùng chọn nó thay vì hoặc bổ sung cho Search và AI?

Một số hướng khác biệt cần tiếp tục kiểm chứng:

- Dataset ổn định và được biên soạn;
- Source có thể truy lại;
- Relationship được xác định rõ;
- cấu trúc nhất quán giữa các Entity;
- Exploration không phụ thuộc vào việc người dùng biết phải đặt prompt gì.

Đây là **Product Hypothesis**, chưa phải Discovery Finding.

---

## 5. Data & UX Synthesis

### 5.1 Data & Source

Research hiện tại cho thấy có thể bắt đầu từ các nhóm Source như:

- bảo tàng;
- viện nghiên cứu;
- journal học thuật;
- cơ quan di sản;
- nguồn khảo cổ.

Tuy nhiên các Source không đồng đều về:

- coverage;
- accessibility;
- update;
- license;
- mức phù hợp với giai đoạn 968–1400.

Discovery hiện chỉ đủ cơ sở để kết luận:

> **Có đủ Source để bắt đầu Sample Dataset.**

Chưa có đủ Evidence để xác nhận **Full Dataset Feasibility**.

Các Entity phù hợp để thử nghiệm gồm:

- Period;
- Event;
- Person;
- Place;
- Culture;
- Source.

Data Model có thể biểu diễn Relationship thông qua các ID như:

- `personIds`;
- `placeIds`;
- `relatedIds`;
- `sourceIds`.

Điều này chứng minh khả năng biểu diễn Relationship trong Data Model, không chứng minh User cần Knowledge Graph UI.

---

### 5.2 UX Findings

Competitive Research cho thấy một số Design Pattern đáng tham khảo:

- nhiều Entry Point thay vì bắt buộc bắt đầu từ Timeline;
- Timeline có thể hỗ trợ chronology;
- Related Content hỗ trợ chuyển sang Entity khác;
- Relationship nên được giải thích thay vì chỉ hiển thị tên;
- mobile cần ưu tiên Content và giảm Control không cần thiết.

Ví dụ:

> **Trần Hưng Đạo — người chỉ huy**

cung cấp nhiều Context hơn chỉ:

> **Trần Hưng Đạo**

Competitive Research được sử dụng như **Design Precedent**, không phải User Validation.

---

### 5.3 Current Evidence by Solution

| Solution | Evidence hiện tại | Interpretation |
| --- | --- | --- |
| Summary | Stated Preference: 19/55 | Promising |
| Context | 12/55 Preference + 8/41 Pain Point | Promising |
| Source Transparency | 23/41 Verification behavior | Strong support |
| Related Content | 8/41 direct behavior + Design Precedent | Needs Validation |
| Timeline | Chronology Problem + Design Precedent | Needs Validation |
| Search | Existing search behavior | Conditional |
| Filter | Phụ thuộc Dataset size | Conditional |
| Knowledge Graph | Không có direct User Evidence | Deferred |
| Map | 4/55 Preference | Deferred |

---

## 6. Product Recommendation

### 6.1 Carry Forward to Product Definition

#### Source Transparency

Lý do:

- 23/41 có Verification Behavior;
- Trust là Pain Point thực tế;
- Source Transparency có thể trực tiếp giảm effort Verification.

#### Summary

Lý do:

- là Preference lớn nhất trong survey;
- phù hợp với mục tiêu giảm effort ban đầu.

Tuy nhiên đây vẫn là relative plurality, không phải majority preference.

#### Context

Lý do:

- xuất hiện cả ở Stated Preference và Pain Point;
- phù hợp trực tiếp với Problem về fragmentation và chronology.

---

### 6.2 Validate Before Committing to Core

#### Related Content

Có initial Behavioral Evidence nhưng chưa đủ để xác nhận một Exploration Flow cụ thể.

#### Timeline

Chronology Problem có Evidence nhưng Timeline vẫn là Solution cần Prototype.

#### Search

User hiện sử dụng Search bên ngoài, nhưng Discovery chưa chứng minh Internal Search là Requirement bắt buộc.

---

### 6.3 Conditional

#### Filter

Chỉ có Value khi Dataset đủ lớn để Navigation thông thường trở nên khó sử dụng.

#### Contextual Artifact

Có Design Precedent nhưng chưa có direct User Evidence.

---

### 6.4 Technical Enablers

Các thành phần sau là Technical Enablers, không phải Product Opportunity:

- Structured Dataset;
- Shared JSON/Data Layer;
- Dynamic Detail Page.

Chúng cần được kiểm chứng bằng một Vertical Slice:

```text
Dataset
   ↓
Shared Data Layer
   ↓
Dynamic Detail Page
   ↓
Representative User Flow
```

Vertical Slice cần đánh giá:

- implementation effort;
- reuse;
- maintainability;
- data consistency;
- complexity.

Chi tiết technical validation được quản lý tại:

> [[Validation Plan]]

---

### 6.5 Deferred

Các Solution hiện chưa có đủ Evidence để ưu tiên:

- Knowledge Graph UI;
- Interactive Map;
- Quiz;
- Gamification;
- Scrollytelling;
- Era-based Visual Experience;
- Advanced Exploration Route.

Deferred không có nghĩa các Feature này không có Value.

Nó chỉ có nghĩa Discovery hiện tại chưa cung cấp đủ Evidence để ưu tiên chúng trong Core Scope.

---

## 7. Research Limitations

### Sampling

Survey được phát trên mạng xã hội tới nhóm người dùng mục tiêu trong khoảng một ngày.

Không có random sampling được ghi nhận, vì vậy Sample thuộc dạng:

> **non-probability, self-selected sample**

### Sample Bias

36/55 respondents là sinh viên.

Kết quả vì vậy có khả năng phản ánh nhóm Student mạnh hơn Population rộng.

### Tourist Evidence

Chỉ 5/41 recent cases liên quan đến travel.

### International Evidence

Chỉ có 4 English responses.

### Qualitative Depth

Open Questions thu được tương đối ít response nên Discovery hiện chủ yếu dựa vào Quantitative Pattern.

### Recall Bias

Behavior được ghi nhận dựa trên trải nghiệm người tham gia tự nhớ lại.

### Competitive Pattern ≠ User Validation

Pattern từ các Product khác chỉ được sử dụng như Design Precedent.

### Solution Validation

Chưa có Prototype hoặc Usability Test.

### Content Scope

User Research chưa validate việc chọn giai đoạn **968–1400** làm Content Scope.

### Existing Alternatives

Discovery chưa trực tiếp so sánh proposed Product với AI/Search trong cùng một User Task.

### Technical Feasibility

Architecture chưa được xác nhận bằng Vertical Slice.

---

## 8. Discovery Conclusion

### Product Hypothesis

> Nếu information lịch sử được trình bày ngắn gọn hơn, có Context, có Source rõ ràng và cung cấp những đường khám phá phù hợp giữa các nội dung, người dùng có thể giảm công sức tổng hợp và Verification so với hành trình hiện tại.

Hypothesis này cần được tiếp tục kiểm chứng trong Product Definition và Prototype.

### Key Conclusions

1. **Fragmentation** là User Problem có Evidence rõ nhất.
2. **Trust và Verification** cần được Product Definition xử lý.
3. **Summary** là Presentation Opportunity nổi bật nhất trong Stated Preference.
4. **Context** có Evidence từ cả Preference và Pain Point.
5. **Timeline** chưa được validated như một Solution.
6. **Related Content** có tín hiệu tích cực nhưng cần Usability Test.
7. **Knowledge Graph UI** và **Interactive Map** chưa có đủ Evidence để ưu tiên.
8. Có đủ Source để bắt đầu **Sample Dataset**, nhưng Full Dataset Feasibility chưa được xác nhận.
9. Primary User vẫn là **Provisional**.
10. AI và Search phải được xem là **Existing Alternatives**.
11. Phạm vi **968–1400** vẫn là Planning Baseline, không phải User-validated Scope.

Chi tiết Decision và rationale được quản lý tại:

> [[Decision Log]]

---

## 9. Handoff to Product Definition

Product Definition cần chốt:

1. Primary User và Value Proposition.
2. MVP Problem Scope.
3. Candidate Core và Out of Scope.
4. Validation Criteria cho Summary, Context, Related Content và Timeline.
5. Minimum Viable Dataset.
6. Content Budget.
7. Source / Content Policy.
8. Technical Enablers sau Vertical Slice.
9. Implementation Scope phù hợp với team 3 người.

Các vấn đề chưa được giải quyết được quản lý tại:

> [[Open Questions]]

Các Assumption cần theo dõi tại:

> [[Assumption Register]]

Các Project Risk tại:

> [[Risk Register]]

Các Validation Activity tại:

> [[Validation Plan]]

---

## Wiki Alignment

Current Wiki Home vẫn đang thể hiện initial flow:

> Timeline → Detail → Related

Trong khi Discovery hiện chỉ xác nhận Timeline và Related Content ở mức **Needs Validation**.

Product Definition cần đưa ra một trong hai Decision:

- giữ flow hiện tại sau khi có đủ Validation; hoặc
- thay đổi flow và đồng bộ lại Wiki Home, [[Project Intake]] và các Requirements document liên quan.

Không nên để Planning Baseline cũ và Discovery Conclusion cùng tồn tại như hai Source of Truth khác nhau.

---

## Status

> **Ready for Team Review**

Sau khi cả ba thành viên review, thống nhất Discovery Conclusion và cập nhật các trang liên quan:

> **Discovery Complete → Proceed to Product Definition**