````markdown
# Discovery – Data & UX Research

> **Status:** Draft for Team Review  
> **Related:** [[Discovery Report]]  
> **Purpose:** Tổng hợp kết quả nghiên cứu về nguồn dữ liệu, cấu trúc dữ liệu, sản phẩm tham khảo và các UX pattern phục vụ Discovery.

Trang này lưu các kết quả nghiên cứu hỗ trợ cho việc đánh giá **Data Feasibility** và các hướng UX ban đầu.

Các quyết định về phạm vi sản phẩm được trình bày tại [[Discovery Report]].

---

## 1. Research Scope

Data & UX Research tập trung vào hai nhóm câu hỏi:

### Data

- Có những nhóm nguồn nào có thể sử dụng cho nội dung lịch sử – văn hóa Việt Nam?
- Các nguồn có đủ để bắt đầu xây dựng Sample Dataset không?
- Những Entity nào cần được biểu diễn?
- Relationship giữa các Entity có thể được lưu như thế nào?
- Có thể xác nhận Full Dataset Feasibility ở giai đoạn Discovery hay chưa?

### UX

- Các sản phẩm tham khảo tổ chức nội dung lịch sử và khám phá nội dung như thế nào?
- Những pattern nào có thể hỗ trợ Context, chronology và Exploration?
- Pattern nào chỉ là Design Precedent và chưa có User Evidence?
- Những hướng nào cần Prototype trước khi đưa vào Core Scope?

---

## 2. Data Sources

Research hiện tại cho thấy có thể bắt đầu từ các nhóm nguồn sau:

| Nhóm nguồn | Vai trò tiềm năng |
| --- | --- |
| Bảo tàng | Thông tin về hiện vật, nhân vật, sự kiện, địa điểm |
| Viện nghiên cứu | Nội dung nghiên cứu và tư liệu chuyên môn |
| Journal học thuật | Bài nghiên cứu và luận cứ học thuật |
| Cơ quan di sản | Thông tin chính thức về di sản và địa điểm |
| Nguồn khảo cổ | Bổ sung dữ liệu về hiện vật, địa điểm và niên đại |

Các nhóm nguồn này không đồng đều về khả năng sử dụng.

---

## 3. Source Constraints

Các vấn đề chính cần tiếp tục kiểm tra:

| Yếu tố | Vấn đề |
| --- | --- |
| Coverage | Không phải nguồn nào cũng bao phủ đầy đủ giai đoạn 968–1400 |
| Accessibility | Một số nguồn có thể khó truy cập hoặc không có dữ liệu ở dạng dễ khai thác |
| Update | Mức độ cập nhật giữa các nguồn không đồng đều |
| License | Không phải nội dung hoặc media nào cũng có thể sử dụng lại |
| Scope Fit | Mức phù hợp với giai đoạn 968–1400 khác nhau |
| Structure | Dữ liệu từ nhiều nguồn có cách tổ chức và mức chi tiết khác nhau |

Discovery hiện chỉ đủ cơ sở để kết luận:

> **Có đủ nguồn để bắt đầu xây dựng Sample Dataset.**

Chưa đủ Evidence để kết luận:

> **Full Dataset Feasibility đã được xác nhận.**

Việc này cần được kiểm tra tiếp bằng Data Sampling và Effort Projection.

---

## 4. Candidate Entities

Từ phạm vi nội dung hiện tại, các Entity phù hợp để thử nghiệm gồm:

| Entity | Nội dung đại diện |
| --- | --- |
| Period | Giai đoạn lịch sử |
| Event | Sự kiện |
| Person | Nhân vật |
| Place | Địa điểm |
| Culture | Nội dung văn hóa |
| Source | Nguồn tham chiếu |

Các Entity này được dùng như **candidate data structure** cho Sample Dataset.

Chúng chưa phải Data Model cuối cùng.

---

## 5. Relationships

Các Entity có thể được liên kết thông qua ID thay vì lưu nội dung lặp lại.

Ví dụ:

```text
personIds
placeIds
relatedIds
sourceIds
```

Một Event có thể liên kết tới:

- Person liên quan;
- Place liên quan;
- Source hỗ trợ;
- các Event hoặc Entity liên quan khác.

Một Person có thể liên kết tới:

- Event;
- Place;
- Period;
- Source.

### Giới hạn diễn giải

Việc Data Model có thể biểu diễn Relationship chỉ chứng minh:

> **Relationship có thể được lưu và truy xuất trong dữ liệu.**

Nó không chứng minh:

> **Người dùng cần Knowledge Graph UI.**

`Knowledge Graph` vì vậy vẫn là một Solution có Evidence thấp ở thời điểm Discovery.

---

## 6. Data Model Direction

Cấu trúc dữ liệu ban đầu có thể theo hướng:

```text
Period
 ├── Event
 │    ├── Person
 │    ├── Place
 │    └── Source
 │
 ├── Person
 ├── Place
 ├── Culture
 └── Source
```

Đây chỉ là cách biểu diễn quan hệ ở mức khái niệm.

Discovery chưa xác nhận:

- schema cuối cùng;
- số lượng field cần thiết;
- mức độ normalization;
- cách xử lý conflicting facts;
- cách xử lý uncertain dates;
- cách quản lý version của content.

Các vấn đề này cần được tiếp tục xử lý trong Product Definition và Technical Design.

---

## 7. Sample Dataset

Sample Dataset cần được dùng để kiểm tra khả năng triển khai trước khi team cam kết với Full Dataset.

Các chỉ số cần theo dõi gồm:

| Yếu tố | Cần đo |
| --- | --- |
| Research Effort | Thời gian tìm và kiểm tra thông tin |
| Normalization Effort | Thời gian chuẩn hóa dữ liệu |
| Missing Fields | Tỷ lệ field không có đủ dữ liệu |
| Source Completeness | Mức độ mỗi Entity có Source hỗ trợ |
| Relationship Coverage | Mức độ Entity có thể liên kết với nhau |
| Citation Effort | Công sức tạo và duy trì citation |
| Media Availability | Khả năng tìm media phù hợp và có thể sử dụng |

Kết quả từ Sample Dataset sẽ được sử dụng để xác định:

> **Minimum Viable Dataset**

và:

> **Content Budget**

trong Product Definition.

---

## 8. Competitive & UX Research

Competitive Research được sử dụng để tìm:

- cách các sản phẩm khác tổ chức nội dung;
- các UX pattern phổ biến;
- cách hỗ trợ chronology và Exploration;
- cách hiển thị Relationship giữa nội dung.

Competitive Research không được xem là bằng chứng trực tiếp cho nhu cầu của người dùng trong dự án.

> **Competitive Pattern ≠ User Validation**

---

## 9. UX Patterns

Các pattern đáng chú ý từ Competitive Research:

| Pattern | Quan sát |
| --- | --- |
| Multiple Entry Points | Người dùng không nhất thiết phải bắt đầu từ Timeline |
| Chronological Presentation | Thứ tự thời gian có thể giúp hỗ trợ Context |
| Related Content | Cho phép chuyển sang Entity liên quan |
| Labeled Relationship | Relationship có giải thích rõ dễ hiểu hơn chỉ hiển thị tên |
| Content-first Mobile | Mobile nên ưu tiên nội dung và giảm Control không cần thiết |

Các pattern này chỉ được xem là **Design Precedent**.

Chúng cần được kết hợp với User Evidence trước khi trở thành Product Requirement.

---

## 10. Multiple Entry Points

Một sản phẩm lịch sử không nhất thiết phải buộc người dùng bắt đầu từ:

> Timeline

Các Entry Point có thể gồm:

- Event;
- Person;
- Place;
- Period;
- Culture;
- Search.

Điều này phù hợp với khảo sát hiện tại khi người dùng có nhiều mục tiêu và hành vi tìm hiểu khác nhau.

Tuy nhiên Discovery chưa xác định Entry Point nào nên là mặc định.

Việc này cần được quyết định trong Product Definition.

---

## 11. Timeline

Competitive Research cho thấy Timeline là một pattern có thể hỗ trợ:

- chronology;
- vị trí của Event trong một giai đoạn;
- mối quan hệ trước – sau.

User Research cũng cho thấy:

> **8/41 (19.5%)**

gặp khó khăn với Context hoặc thứ tự sự kiện.

Tuy nhiên câu hỏi preference trong Survey gộp:

> **Context và Timeline**

thành cùng một lựa chọn.

Do đó dữ liệu hiện tại không thể tách được:

- người dùng muốn Context;
- hay người dùng thực sự muốn Timeline.

### Kết luận hiện tại

Có Evidence cho:

> **Chronology Problem**

nhưng chưa đủ Evidence cho:

> **Timeline là Solution phù hợp nhất.**

Timeline cần được Prototype và kiểm chứng trước khi đưa vào Core Scope.

---

## 12. Related Content

Competitive Research cho thấy Related Content có thể hỗ trợ Exploration giữa các Entity.

Ví dụ:

```text
Event
  ↓
Person
  ↓
Place
  ↓
Period
```

User Survey hiện có hai tín hiệu liên quan:

- **8/41 (19.5%)** tìm Person / Event / Place liên quan sau khi có thông tin đầu tiên;
- **8/55 (14.5%)** muốn thấy Person / Event / Place liên quan đầu tiên.

Hai con số đến từ hai câu hỏi khác nhau và không được gộp thành một tỷ lệ chung.

### Kết luận hiện tại

`Related Content` có Evidence ban đầu nhưng chưa đủ để chứng minh một Exploration Flow cụ thể là hành vi phổ biến.

Hướng này cần được kiểm chứng bằng Prototype hoặc Usability Test.

---

## 13. Relationship Labels

Competitive Research cho thấy việc chỉ hiển thị tên Entity có thể thiếu Context.

Ví dụ:

> **Trần Hưng Đạo**

cung cấp ít thông tin hơn:

> **Trần Hưng Đạo — người chỉ huy**

Relationship nên được mô tả rõ khi có thể.

Ví dụ:

```text
Trần Hưng Đạo
→ chỉ huy
→ Trận Bạch Đằng 1288
```

thay vì chỉ:

```text
Trần Hưng Đạo
→ Trận Bạch Đằng 1288
```

Đây là Design Precedent cần được kiểm chứng khi xây Prototype.

---

## 14. Source Transparency

User Survey cho thấy:

> **23/41 (56.1%)**

thể hiện một hình thức Verification chủ động.

Trong đó:

- 15/41 so sánh thông tin từ nhiều nguồn;
- 8/41 xem tác giả, đơn vị đăng hoặc nguồn dẫn.

Tuy nhiên Preference trực tiếp cho Source ở câu hỏi nội dung muốn thấy đầu tiên chỉ là:

> **5/55 (9.1%)**

### Kết luận hiện tại

User Research cho thấy vấn đề về **Trust và Verification** tồn tại.

Nhưng dữ liệu chưa trực tiếp chứng minh người dùng muốn một cách hiển thị Source cụ thể.

`Source Transparency` vì vậy là một hướng có Evidence tốt để tiếp tục kiểm chứng, không phải UI Requirement đã được xác nhận.

---

## 15. Summary & Context

Trong Survey:

- Summary được chọn bởi **19/55 (34.5%)**;
- Context và Timeline được chọn bởi **12/55 (21.8%)**;
- 8/41 gặp khó khăn về Context hoặc thứ tự Event.

Summary là lựa chọn nhiều nhất nhưng không phải lựa chọn của đa số.

### Kết luận hiện tại

`Summary` có tín hiệu Preference rõ nhất trong các lựa chọn được khảo sát.

`Context` cũng có Evidence từ cả:

- preference;
- pain point.

Hai hướng này phù hợp để tiếp tục sang Product Definition và Prototype.

---

## 16. Interactive Map

Preference trực tiếp cho Map / Location là:

> **4/55 (7.3%)**

Đây là lựa chọn thấp nhất trong câu hỏi First Content Preference.

Map vẫn có thể hữu ích với một số use case liên quan đến địa điểm hoặc du lịch.

Tuy nhiên Discovery hiện chưa có đủ Evidence để ưu tiên:

> **Interactive Map**

trong Core Scope.

---

## 17. Knowledge Graph

Data Model có thể biểu diễn Relationship giữa các Entity.

Competitive Research cũng cho thấy Relationship có thể hỗ trợ Exploration.

Tuy nhiên Discovery hiện không có Direct User Evidence cho:

> **Knowledge Graph UI**

Do đó Knowledge Graph chưa được xem là Core Feature.

Khả năng biểu diễn Relationship trong dữ liệu không được dùng làm bằng chứng cho nhu cầu về Graph UI.

---

## 18. Mobile Considerations

Competitive Research cho thấy giao diện mobile nên ưu tiên:

- nội dung chính;
- Summary;
- Context;
- navigation đơn giản;
- giảm Control không cần thiết.

Các Feature có mật độ tương tác cao như:

- Timeline phức tạp;
- Knowledge Graph;
- Interactive Map;

cần được kiểm tra riêng trên màn hình nhỏ trước khi đưa vào Core Scope.

Đây là UX consideration, chưa phải Requirement đã được validated.

---

## 19. Evidence by Solution

| Hướng | Evidence hiện tại | Đánh giá |
| --- | --- | --- |
| Summary | 19/55 muốn thấy đầu tiên | Promising |
| Context | 12/55 chọn Context/Timeline + 8/41 Pain Point | Promising |
| Source Transparency | 23/41 có Verification Behavior | Strong Support |
| Related Content | 8/41 Behavior + 8/55 Preference + Design Precedent | Needs Validation |
| Timeline | Chronology Problem + Design Precedent | Needs Validation |
| Search | Có Search Behavior bên ngoài | Conditional |
| Filter | Phụ thuộc Dataset size | Conditional |
| Knowledge Graph | Không có Direct User Evidence | Deferred |
| Interactive Map | 4/55 Preference | Deferred |

### Ghi chú

`Strong Support` không có nghĩa Feature đã được validated.

Nó chỉ thể hiện rằng Problem hoặc hành vi liên quan có Evidence tốt hơn các hướng khác.

Các Solution vẫn cần được kiểm tra ở mức phù hợp trước khi trở thành Requirement.

---

## 20. Technical Enablers

Các thành phần sau được xem là **Technical Enablers**:

- Structured Dataset;
- Shared Data Layer;
- Dynamic Detail Page.

Chúng hỗ trợ nhiều Feature nhưng không phải Product Opportunity tự thân.

Ví dụ:

```text
Sample Dataset
      ↓
Shared Data Layer
      ↓
Dynamic Detail Page
      ↓
Representative User Flow
```

Các thành phần này cần được kiểm chứng bằng một Vertical Slice.

---

## 21. Vertical Slice

Vertical Slice cần trả lời các câu hỏi:

| Yếu tố | Câu hỏi |
| --- | --- |
| Implementation Effort | Mất bao nhiêu công sức để triển khai một flow hoàn chỉnh? |
| Reuse | Data và component có thể tái sử dụng ở mức nào? |
| Maintainability | Cập nhật content có gây nhiều duplication hoặc rework không? |
| Data Consistency | Relationship và Source có giữ được tính nhất quán không? |
| Complexity | Kiến trúc có phù hợp với team 3 người không? |

Vertical Slice không nhằm chứng minh User Value.

Nó chỉ kiểm tra:

> **Technical Feasibility**

User Value vẫn cần được kiểm chứng riêng qua Prototype và User Testing.

Chi tiết được quản lý tại:

> [[Validation Plan]]

---

## 22. Current Data Conclusion

Discovery hiện hỗ trợ các kết luận sau:

- có đủ nhóm nguồn để bắt đầu Sample Dataset;
- Candidate Entity ban đầu có thể biểu diễn nội dung trong scope;
- Relationship có thể được lưu thông qua ID;
- chưa xác nhận Full Dataset Feasibility;
- chưa biết Minimum Viable Dataset cần lớn đến đâu;
- chưa biết Content Effort có phù hợp với team 3 người hay không;
- cần Vertical Slice trước khi xác nhận Technical Feasibility.

---

## 23. Current UX Conclusion

Discovery hiện hỗ trợ các kết luận sau:

- Summary và Context đáng được tiếp tục kiểm chứng;
- Trust và Verification là vấn đề có Evidence;
- Related Content có tín hiệu nhưng chưa được validated;
- Timeline là một Solution Hypothesis cho chronology problem;
- Knowledge Graph chưa có Direct User Evidence;
- Interactive Map có Preference thấp trong khảo sát hiện tại;
- Competitive Pattern chỉ được dùng làm Design Precedent.

Các kết luận về Core Scope được quản lý tại:

> [[Discovery Report]]

---

## 24. Research Limitations

| Limitation | Ảnh hưởng |
| --- | --- |
| Data Source chưa được sampling đầy đủ | Chưa xác nhận coverage của Full Dataset |
| License chưa được kiểm tra toàn bộ | Chưa biết media hoặc nội dung nào có thể sử dụng lại |
| Chưa có Sample Dataset đủ lớn | Chưa xác định được Content Effort thực tế |
| Chưa có Vertical Slice | Technical Feasibility chưa được xác nhận |
| Competitive Research không phải User Research | Pattern quan sát được không chứng minh User Need |
| Chưa có Prototype | Chưa kiểm chứng Timeline, Related Content và các UI Solution |
| User Survey có Sample Bias | Không thể suy rộng UX preference cho toàn bộ population |

---

## 25. Handoff

Các vấn đề Data cần tiếp tục xử lý:

- Minimum Viable Dataset;
- Content Budget;
- Source completeness;
- Relationship coverage;
- conflicting facts;
- uncertain dates;
- media license.

Các vấn đề UX cần tiếp tục kiểm chứng:

- Summary;
- Context;
- Source Transparency;
- Related Content;
- Timeline.

Các vấn đề Technical cần kiểm chứng:

- Shared Data Layer;
- Dynamic Detail Page;
- Vertical Slice;
- maintainability;
- implementation effort.

Chi tiết được quản lý tại:

> [[Validation Plan]]

Các câu hỏi chưa được giải quyết:

> [[Open Questions]]

Các giả định liên quan:

> [[Assumption Register]]

````