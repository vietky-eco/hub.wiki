# Project Intake

**Dự án:** Website khám phá lịch sử và văn hóa Việt Nam  
**Môn học:** IE104 – Internet và Công nghệ Web  
**Mục đích trang:** Ghi lại bối cảnh, quyết định và giả thuyết **ban đầu** để nhóm bắt đầu học và làm. Đây không phải đặc tả yêu cầu cố định hoặc cổng phê duyệt trước Discovery.


## 1. Điều đã biết và nguồn

Nhóm đã đề xuất đề tài và nhận phản hồi từ giảng viên cho phép tiếp tục nghiên cứu, phát triển hướng này. Điều đó **không xác nhận toàn bộ feature hoặc scope**. Buổi họp nhóm ngày 23/09/2026 đã thống nhất một số hướng ban đầu về dữ liệu, tính năng và kỹ thuật.

| Nguồn được bản Intake cũ nhắc tới | Vai trò | Kiểm chứng từ Wiki hiện tại |
|---|---|---|
| IE104 Project Guide | Yêu cầu môn học và tiêu chí đánh giá | Chưa có link/file trong Wiki |
| Initial Project Proposal | Ý tưởng ban đầu | Chưa có link/file trong Wiki |
| Lecturer Feedback | Cho phép tiếp tục hướng đề tài | Chưa có link/file trong Wiki |
| Meeting Minutes #1, 23/09/2026 | Quyết định ban đầu của nhóm | Chưa có link/file trong Wiki |

Các nguồn được nói là lưu ở Project Hub Repository; URL chưa được ghi trong Wiki. Những ràng buộc bên dưới là **điều bản Intake cũ ghi nhận**, cần đối chiếu với IE104 Project Guide khi có link chính thức.

### Ràng buộc học phần đã ghi nhận

- Sử dụng HTML, CSS, JavaScript; tập trung vào Vanilla HTML/CSS/JavaScript.
- Không dùng Bootstrap, jQuery, Tailwind hoặc template có sẵn.
- Backend là tùy chọn; website chạy trên trình duyệt và có tương tác bằng JavaScript.
- Nhóm 3 người; website tối thiểu 3 trang; source code trên GitHub và repository có README.
- Có sản phẩm demo, báo cáo và thuyết trình cuối kỳ. Bản Intake cũ còn liệt kê video demo/report, technical report và slide; yêu cầu chính xác của từng deliverable cần đối chiếu nguồn môn học.

## 2. Mục tiêu và giả thuyết sản phẩm

Nhóm muốn giúp người dùng khám phá lịch sử và văn hóa Việt Nam bằng **mối liên hệ giữa thời kỳ, sự kiện, nhân vật, địa danh và nội dung văn hóa**, thay vì chỉ đọc từng bài riêng lẻ. Hướng data-driven cho phép đi từ một entity sang entity liên quan.

**Giả thuyết vấn đề:** nội dung lịch sử rời rạc có thể khiến người dùng khó theo mạch thời gian, địa điểm và nhân vật.  
**Giả thuyết giải pháp:** Timeline, trang chi tiết dùng dữ liệu chung và liên kết nội dung có thể giúp khám phá tốt hơn; Knowledge Graph là một cách thể hiện cần thử nghiệm, chưa phải giá trị đã được chứng minh.  
**Người dùng chính:** chưa xác định. Học sinh/sinh viên và người trẻ quan tâm lịch sử là nhóm dễ tiếp cận để lấy phản hồi ban đầu, không mặc định là primary user cuối cùng.

Các nhận định trên là **hypothesis**, không phải fact hoặc yêu cầu đã xác nhận. Hướng đề tài cũng được chọn vì nhóm muốn thử một sản phẩm khác website nội dung thông thường và có thể làm portfolio; giá trị với user vẫn cần kiểm chứng.

## 3. Phạm vi ban đầu, có thể điều chỉnh

Trong buổi họp đầu, nhóm chọn nội dung lịch sử từ **Đại Cồ Việt (968–1054)** và **Đại Việt (1054–1400)** làm giới hạn thử nghiệm. Bản cũ ghi Nhà Đinh, Tiền Lê, giai đoạn đầu Nhà Lý, Nhà Lý và Nhà Trần trong phạm vi này. Việc mở rộng thời kỳ được hoãn cho tới khi dữ liệu và trải nghiệm hiện tại đủ tốt.

| Phân loại đã ghi ở Intake cũ | Capability | Ý nghĩa |
|---|---|---|
| Core Baseline đã được nhóm thống nhất ban đầu | Event Timeline; Knowledge Graph; Dynamic Detail Page; Related Content; Shared JSON Data Layer | Hướng tính năng nhóm chọn trong buổi họp đầu; chưa phải cam kết hoàn thành bất kể kết quả kiểm chứng |
| Supporting, có thể giảm | Search; Filter | Thêm khi phục vụ luồng khám phá và còn sức làm |
| Để sau | Quiz; Bookmark; Recently Viewed; Story Mode; Timeline nhiều tầng; animation phức tạp; giao diện riêng cho từng thời kỳ; gamification; Exploration Route | Không nằm trong mục tiêu gần |
| Ngoài phạm vi hiện tại | Historical Map; Interactive SVG Map | Không dựa vào Map API cho kế hoạch hiện tại |

**Đề xuất đang chờ nhóm quyết định:** vì Knowledge Graph có rủi ro kỹ thuật và giá trị với user chưa được xác minh, làm prototype nhỏ trước khi cam kết bản đầy đủ. Đây là đề xuất từ audit, **chưa thay đổi Core Baseline đã ghi nhận**. “Đã thống nhất” là hướng ban đầu, không phải lời hứa phải triển khai đủ bất kể kết quả Discovery. Khi nhóm thật sự đổi scope, cập nhật bảng trên và ghi lý do ở mục 8; các issue liên quan vẫn nằm trong Jira, không duy trì hai backlog.

### Ước lượng dataset ban đầu

| Loại dữ liệu | Đại Cồ Việt | Đại Việt |
|---|---:|---:|
| Tổng quan thời kỳ | 1 | 1 |
| Sự kiện | 6–8 | 10–14 |
| Nhân vật | 4–6 | 8–10 |
| Địa danh | 3–5 | 5–7 |
| Nội dung văn hóa | 2–4 | 4–6 |
| Relationship | 15–20 | 25–35 |

Đây là **ước lượng để thử tính khả thi**, không phải chỉ tiêu bắt buộc. Có thể giảm dataset, miễn phần còn lại đủ chính xác và có quan hệ để kiểm tra trải nghiệm cốt lõi.

### Hướng kỹ thuật ban đầu

Nhóm dự kiến tách dữ liệu khỏi HTML, dùng JSON cho period, event, person, place, culture và relation; liên kết entity bằng ID. Cấu trúc file và data model cụ thể **chưa chốt**. Kiểm tra bằng một sample dataset và các prototype nhỏ trước khi nhân rộng.

## 4. Rủi ro cần xử lý sớm

| ID, mức ban đầu | Rủi ro đã nhận diện | Bước kiểm chứng hoặc ứng phó gần nhất |
|---|---|---|
| R-01, Critical | Thiếu nguồn lịch sử đáng tin cậy hoặc relationship không đủ ý nghĩa | Tìm và trích nguồn cho sample dataset; thử một hành trình khám phá hoàn chỉnh |
| R-02, High | Công biên soạn dữ liệu vượt sức 3 người | Đo thời gian làm mẫu, rồi giảm số entity hoặc số thời kỳ nếu cần |
| R-03, High | Knowledge Graph tự triển khai có độ phức tạp cao | Làm technical spike nhỏ trước khi cam kết triển khai đầy đủ |
| R-04, High | Phạm vi vượt thời gian học kỳ | Bảo vệ trải nghiệm nhỏ chạy được; hoãn supporting và deferred feature |
| R-05, High | Nội dung lịch sử sai, thiếu nguồn hoặc diễn giải thiếu cẩn trọng | Lưu nguồn cho nội dung, review các dữ kiện quan trọng |
| R-06, Medium | Media không có quyền sử dụng rõ ràng | Kiểm tra giấy phép và lưu attribution trước khi dùng |
| R-07, Medium | Data model không hỗ trợ các capability chung | Thử dữ liệu mẫu với Detail, Timeline và Related Content trước |
| R-08, Medium | Workload không đều hoặc một người thành bottleneck | Xem board và blocker cùng nhau; phân lại việc khi cần |
| R-09, Medium | Hướng sản phẩm dựa nhiều vào giả thuyết chưa kiểm chứng | Lấy feedback sớm, điều chỉnh backlog theo điều học được |

Không cần duy trì một Risk Register thứ hai lúc này. Khi một rủi ro cần người xử lý, tạo issue Jira với hành động rõ ràng. Chỉ tách trang Risk Register nếu nhóm thật sự cần theo dõi nhiều rủi ro mở qua nhiều sprint.

## 5. Việc chưa biết, cần học tiếp

- Primary user là ai, họ hiện khám phá lịch sử/văn hóa thế nào, và liên kết nội dung giải quyết khó khăn thật nào?
- Timeline và Knowledge Graph có dễ hiểu, có giúp khám phá hơn không?
- Nguồn dữ liệu và hình ảnh nào đủ tin cậy, có thể sử dụng hợp pháp và trích dẫn được?
- Mức dữ liệu nhỏ nhất nào cho thấy mối liên hệ có ý nghĩa? Mô hình JSON nào hỗ trợ luồng đó?
- Phạm vi nào team 3 người hoàn thành được trong thời gian môn học? Nền tảng triển khai là gì?

Ưu tiên các câu hỏi có thể thay đổi quyết định sản phẩm. Discovery ban đầu có thể timebox khoảng **5 ngày lịch như kế hoạch cũ**, nếu phù hợp thời gian thực tế; không cần trả lời hết mọi câu hỏi trước khi bắt đầu xây một increment nhỏ. Kết quả nghiên cứu nên cập nhật backlog, phạm vi hoặc một quyết định cụ thể.

## 6. Nhóm và công cụ

| Thành viên | Focus area đã ghi nhận |
|---|---|
| Trần Đức Mạnh — 24521044 | Project Coordination / Product & BA / DevOps |
| Võ Hữu Bảo Long — 24521024 | Application Logic / Data Development / Technical Implementation |
| Phạm Đại Quốc Nguyên — 24521202 | Frontend Development / UI-UX Design / QA & Technical Review |

Mọi người có thể tham gia research, design, development, testing và review; focus area không phải quyền phê duyệt độc quyền. Jira quản lý backlog và tiến độ; GitHub quản lý code/PR; Wiki này quản lý thông tin dự án còn hiệu lực; Figma quản lý thiết kế; Discord dùng để trao đổi. Google Drive/Docs và Project Hub chỉ giữ tài liệu gốc, artifact hoặc file nộp khi cần. Xem bảng nguồn thông tin chính ở [[Home]].

Tài liệu cũ **chưa xác định** ai chốt thứ tự ưu tiên backlog hoặc nhịp sprint. [[Team Workflow]] có quy ước tạm thời để bắt đầu; đó là đề xuất mới, không sửa lại quyết định lịch sử. Người chốt ưu tiên không quyết định thay người làm cách triển khai từng task.

## 7. Bắt đầu làm việc

Intake đủ dùng khi nhóm hiểu cùng một mục tiêu ban đầu, biết đâu là giả thuyết, biết rủi ro lớn và có vài việc kiểm chứng được trong Jira. Review tài liệu là hữu ích, nhưng **không phải gate** ngăn nghiên cứu, prototype hoặc trao đổi với user. Quyết định quan trọng sau này được ghi ngắn với ngày, lý do và ảnh hưởng; không cần tạo thêm một quy trình phê duyệt tài liệu.

## 8. Quyết định thay đổi định hướng sau Intake

Chỉ ghi quyết định ảnh hưởng đến mục tiêu, phạm vi, data strategy hoặc cách làm chung. Ghi **ngày – quyết định – lý do/bằng chứng – issue liên quan** trong vài dòng, rồi sửa phần mô tả hiện hành ở trang phù hợp. Quyết định về từng task vẫn nằm ở Jira hoặc PR. Hiện chưa có quyết định mới được cung cấp để ghi vào mục này.
