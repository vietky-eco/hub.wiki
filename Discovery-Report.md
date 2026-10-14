> **Content Scope:** Đại Cồ Việt (968–1054) và Đại Việt (1054–1400)  
> Phạm vi **968–1400** là planning baseline được xác định trước Discovery. User Research hiện khảo sát lịch sử và văn hóa Việt Nam nói chung, nên chưa có bằng chứng cho thấy đây là giai đoạn người dùng quan tâm nhất.

---

## 1. Executive Summary

Discovery cho thấy vấn đề chính không phải là Internet thiếu thông tin lịch sử – văn hóa Việt Nam, mà là thông tin thường **phân tán giữa nhiều nguồn**, khiến người dùng phải tự tổng hợp, tự xây dựng bối cảnh và trong nhiều trường hợp tự kiểm tra độ tin cậy.

Ba hướng có bằng chứng tốt nhất để tiếp tục sang Product Definition là:

- **Summary** — giúp người dùng tiếp cận chủ đề nhanh hơn;
- **Context** — giúp hiểu bối cảnh và thứ tự sự kiện;
- **Source Transparency** — giúp truy lại và đánh giá nguồn.

`Timeline` và `Related Content` có tín hiệu tích cực nhưng vẫn cần Prototype và Usability Test trước khi xem là Core Feature.

`Knowledge Graph`, `Interactive Map`, `Quiz`, `Gamification` và các hình thức Exploration phức tạp hơn hiện chưa có đủ bằng chứng để ưu tiên.

Tài liệu hỗ trợ:

- Dữ liệu khảo sát: [[Discovery – Survey Data]]
- Nguồn dữ liệu và Data Model: [[Discovery – Data Research]]
- Competitive Research và UX pattern: [[Discovery – UX Research]]

---

## 2. Key Findings

| ID | Phát hiện chính | Bằng chứng | Hàm ý |
| --- | --- | --- | --- |
| F-01 | Quá trình tìm hiểu thường bị phân mảnh giữa nhiều nguồn | 32/41 dùng từ 2 loại nguồn trở lên; 11/41 gặp khó khi tổng hợp | Product nên giảm công sức tổng hợp thay vì chỉ cung cấp thêm article |
| F-02 | Summary là lựa chọn nổi bật nhất nhưng không phải lựa chọn của đa số | 19/55 chọn Summary; 12/55 chọn Context/Timeline | Summary và Context đáng tiếp tục kiểm chứng; Timeline vẫn là Solution Hypothesis |
| F-03 | Người dùng thường tiếp tục tìm hiểu sau thông tin đầu tiên | 15/41 xem thêm nguồn khác; 8/41 tìm nội dung liên quan | `Related Content` có tín hiệu ban đầu nhưng chưa đủ để xác nhận một Exploration Flow cụ thể |
| F-04 | Kiểm tra độ tin cậy là một phần thực tế của hành vi tìm hiểu | 23/41 có hành vi Verification; 7/41 gặp vấn đề về nguồn đáng tin | `Source Transparency` có bằng chứng tốt để tiếp tục |
| F-05 | Phần lớn người dùng chưa kết thúc quá trình tìm kiếm với thông tin đầy đủ | 28/41 tìm được thiếu một phần, rất ít hoặc không tìm được | Vấn đề nằm ở khả năng tổng hợp và tạo một cái nhìn có cấu trúc, không chỉ ở việc tìm Search Result |

Dữ liệu chi tiết:

> [[Discovery – Survey Data]]

---

## 3. Core User Problem

Discovery xác định ba vấn đề chính:

| ID | Vấn đề | Ưu tiên |
| --- | --- | --- |
| P-01 | Người dùng phải tự tổng hợp thông tin từ nhiều nguồn | High |
| P-02 | Một bộ phận người dùng khó hiểu bối cảnh và thứ tự sự kiện | Medium |
| P-03 | Người dùng phải tự đánh giá độ tin cậy của thông tin | Medium–High |

`Related Content` chưa được xem là một User Problem riêng vì bằng chứng trực tiếp còn hạn chế và có phần chồng lấn với P-01 và P-02.

### Problem Statement

> Người muốn tìm hiểu lịch sử và văn hóa Việt Nam có thể tiếp cận nhiều nguồn thông tin, nhưng thường phải tự tổng hợp chúng, tự xây dựng bối cảnh và trong nhiều trường hợp tự kiểm tra độ tin cậy trước khi hiểu tương đối đầy đủ một chủ đề.

Problem Statement không giả định trước `Timeline`, `Knowledge Graph`, `Map` hoặc một UI cụ thể.

---

## 4. Target User & Existing Alternatives

| Nội dung | Kết luận hiện tại |
| --- | --- |
| Target Segment | Students và young self-directed learners có nhu cầu học tập hoặc tự tìm hiểu lịch sử – văn hóa Việt Nam |
| Trạng thái | Provisional |
| Sample Bias | Mẫu hiện nghiêng mạnh về sinh viên |
| Tourist | Bằng chứng hiện còn yếu |
| Existing Alternatives | Search, AI, Video, Social Media, website, sách/tài liệu, bảo tàng và nguồn trực tiếp |

Hiện chưa đủ cơ sở để kết luận:

> **Primary User = Sinh viên**

Một câu hỏi quan trọng cần Product Definition trả lời là:

> Website tạo giá trị gì để người dùng chọn nó thay vì hoặc bổ sung cho Search và AI?

Chi tiết dữ liệu mẫu:

> [[Discovery – Survey Data]]

---

## 5. Discovery Recommendation

| Hướng | Trạng thái | Hành động tiếp theo |
| --- | --- | --- |
| Source Transparency | Strong Support | Carry forward |
| Summary | Promising | Carry forward |
| Context | Promising | Carry forward |
| Related Content | Needs Validation | Prototype / Usability Test |
| Timeline | Needs Validation | Prototype / Usability Test |
| Search | Conditional | Xác định nhu cầu trong Product Definition |
| Filter | Conditional | Phụ thuộc quy mô Dataset |
| Knowledge Graph | Deferred | Không ưu tiên Core |
| Interactive Map | Deferred | Không ưu tiên Core |
| Quiz / Gamification / Scrollytelling | Deferred | Không ưu tiên Core |

Cơ sở UX cho các hướng trên:

> [[Discovery – UX Research]]

### Technical Enablers

Các thành phần sau được xem là **Technical Enablers**, không phải Product Opportunity:

- Structured Dataset;
- Shared Data Layer;
- Dynamic Detail Page.

Chúng cần được kiểm chứng bằng Vertical Slice trước khi chốt kiến trúc.

Chi tiết về nguồn, Data Model và Dataset Feasibility:

> [[Discovery – Data Research]]

Chi tiết kế hoạch kiểm chứng:

> [[Validation Plan]]

---

## 6. Research Limitations

| Limitation | Ảnh hưởng |
| --- | --- |
| Non-probability, self-selected sample | Không thể xem kết quả là đại diện cho toàn bộ người dùng |
| Sample nghiêng mạnh về sinh viên | Khó suy rộng sang các nhóm khác |
| Tourist và international responses ít | Chưa đủ cơ sở xác định đây là Target Segment quan trọng |
| Qualitative responses hạn chế | Chưa giải thích sâu được nguyên nhân phía sau một số hành vi |
| Recall bias | Hành vi dựa trên trải nghiệm người tham gia tự nhớ lại |
| Chưa có Prototype / Usability Test | Chưa thể xác nhận các Solution như Timeline hoặc Related Content |
| Competitive pattern chỉ là Design Precedent | Không được xem là User Validation |
| Scope 968–1400 chưa được User Research validate | Đây vẫn là planning baseline |
| Chưa kiểm chứng Full Dataset | Data Feasibility vẫn còn mở |
| Chưa có Vertical Slice | Technical Feasibility chưa được xác nhận |

Chi tiết liên quan:

- Sampling và User Evidence: [[Discovery – Survey Data]]
- Data Feasibility: [[Discovery – Data Research]]
- Competitive / UX Evidence: [[Discovery – UX Research]]

---

## 7. Handoff to Product Definition

Product Definition cần chốt:

1. Primary User và Value Proposition.
2. MVP Problem Scope.
3. Candidate Core và Out of Scope.
4. Validation Criteria cho Summary, Context, Related Content và Timeline.
5. Minimum Viable Dataset và Content Budget.
6. Source / Content Policy.
7. Technical Enablers sau Vertical Slice.
8. Implementation Scope phù hợp với team 3 người.

### Supporting Documents

User Evidence:

> [[Discovery – Survey Data]]

Data Feasibility:

> [[Discovery – Data Research]]

UX / Competitive Evidence:

> [[Discovery – UX Research]]

Các vấn đề đang mở:

> [[Open Questions]]

Các giả định:

> [[Assumption Register]]

Các quyết định:

> [[Decision Log]]

Các rủi ro:

> [[Risk Register]]

Kế hoạch kiểm chứng:

> [[Validation Plan]]

---

## Status

> **Ready for Team Review**

Sau khi team thống nhất các kết luận Discovery và cập nhật các trang liên quan:

> **Discovery Complete → Proceed to Product Definition**