> **Content Scope:** Đại Cồ Việt (968–1054) và Đại Việt (1054–1400)  
> Phạm vi **968–1400** là planning baseline được xác định trước Discovery. User Research hiện khảo sát lịch sử và văn hóa Việt Nam nói chung, nên chưa có bằng chứng cho thấy đây là giai đoạn người dùng quan tâm nhất.

---

## 1. Executive Summary

Discovery cho thấy vấn đề chính không phải là Internet thiếu thông tin lịch sử – văn hóa Việt Nam, mà là thông tin thường **phân tán giữa nhiều nguồn**, khiến người dùng phải tự tổng hợp, tự xây dựng bối cảnh và trong nhiều trường hợp tự kiểm tra độ tin cậy.

Ba hướng có bằng chứng tốt nhất là:

- **Summary** — giúp người dùng tiếp cận chủ đề nhanh hơn;
- **Context** — giúp hiểu bối cảnh và thứ tự sự kiện;
- **Source Transparency** — giúp truy lại và đánh giá nguồn.

Từ kết quả Discovery, nhóm chốt:

- **Primary User:** giới trẻ vãng lai có nhu cầu tìm hiểu lịch sử – văn hóa Việt Nam;
- **Timeline** và **Related Content** là Core Feature;
- **Knowledge Graph** và **Interactive Map** được giữ như hướng tiếp cận và trực quan hóa mở rộng, không thuộc Core hiện tại.

`Quiz`, `Gamification` và các hình thức Exploration phức tạp khác chưa được ưu tiên.

Tài liệu hỗ trợ:

- Dữ liệu khảo sát: [[Discovery – Survey Data]]
- Nguồn dữ liệu và Data Model: [[Discovery – Data Research]]
- Competitive Research và UX pattern: [[Discovery – UX Research]]

---

## 2. Key Findings

| ID | Phát hiện chính | Bằng chứng | Hàm ý |
| --- | --- | --- | --- |
| F-01 | Quá trình tìm hiểu thường bị phân mảnh giữa nhiều nguồn | 32/41 dùng từ 2 loại nguồn trở lên; 11/41 gặp khó khi tổng hợp | Product nên giảm công sức tổng hợp thay vì chỉ cung cấp thêm article |
| F-02 | Summary là lựa chọn nổi bật nhất nhưng không phải lựa chọn của đa số | 19/55 chọn Summary; 12/55 chọn Context/Timeline | Summary và Context nên được thể hiện rõ trong Core Experience |
| F-03 | Người dùng thường tiếp tục tìm hiểu sau thông tin đầu tiên | 15/41 xem thêm nguồn khác; 8/41 tìm nội dung liên quan | Related Content được chọn làm Core để hỗ trợ quá trình khám phá tiếp |
| F-04 | Kiểm tra độ tin cậy là một phần thực tế của hành vi tìm hiểu | 23/41 có hành vi Verification; 7/41 gặp vấn đề về nguồn đáng tin | Source Transparency được tiếp tục |
| F-05 | Phần lớn người dùng chưa kết thúc quá trình tìm kiếm với thông tin đầy đủ | 28/41 tìm được thiếu một phần, rất ít hoặc không tìm được | Product cần hỗ trợ tổng hợp và tạo cái nhìn có cấu trúc |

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

### Problem Statement

> Người muốn tìm hiểu lịch sử và văn hóa Việt Nam có thể tiếp cận nhiều nguồn thông tin, nhưng thường phải tự tổng hợp chúng, tự xây dựng bối cảnh và trong nhiều trường hợp tự kiểm tra độ tin cậy trước khi hiểu tương đối đầy đủ một chủ đề.

Problem Statement không giả định trước một UI hoặc cách triển khai cụ thể.

---

## 4. Target User & Existing Alternatives

| Nội dung | Kết luận hiện tại |
| --- | --- |
| Primary User | Giới trẻ vãng lai có nhu cầu tìm hiểu lịch sử – văn hóa Việt Nam |
| Hành vi chính | Truy cập khi cần tìm hiểu, học tập, kiểm tra hoặc tò mò về một chủ đề |
| Sample Bias | Mẫu khảo sát hiện nghiêng mạnh về sinh viên |
| Tourist | Chưa được xem là nhóm người dùng chính |
| Existing Alternatives | Search, AI, Video, Social Media, website, sách/tài liệu, bảo tàng và nguồn trực tiếp |

Product Definition cần làm rõ:

> Website tạo giá trị gì để người dùng chọn nó thay vì hoặc bổ sung cho Search và AI?

Chi tiết dữ liệu mẫu:

> [[Discovery – Survey Data]]

---

## 5. Discovery Recommendation

| Hướng | Trạng thái | Hành động tiếp theo |
| --- | --- | --- |
| Summary | Core Direction | Carry forward |
| Context | Core Direction | Carry forward |
| Source Transparency | Core Direction | Carry forward |
| Timeline | Core Feature | Define trong Product Specification |
| Related Content | Core Feature | Define trong Product Specification |
| Search | Conditional | Xác định theo nhu cầu và Dataset |
| Filter | Conditional | Phụ thuộc quy mô Dataset |
| Knowledge Graph | Exploration Direction | Không thuộc Core hiện tại |
| Interactive Map | Exploration Direction | Không thuộc Core hiện tại |
| Quiz / Gamification / Scrollytelling | Deferred | Chưa ưu tiên |

Cơ sở UX:

> [[Discovery – UX Research]]

### Technical Enablers

Các thành phần sau được xem là **Technical Enablers**:

- Structured Dataset;
- Shared Data Layer;
- Dynamic Detail Page.

Chi tiết về nguồn, Data Model và Dataset Feasibility:

> [[Discovery – Data Research]]

---

### Supporting Documents

- [[Discovery – Survey Data]]
- [[Discovery – Data Research]]
- [[Discovery – UX Research]]