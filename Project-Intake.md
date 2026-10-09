## Tổng quan

Đây là điểm xuất phát để nhóm nghiên cứu và triển khai, không phải đặc tả cố định hay bước phê duyệt trước [[Discovery]]. Những điều chưa có bằng chứng được giữ ở trạng thái giả thuyết.

## 1. Source of Truth (SoT) và Decisions

### SoT cho bối cảnh ban đầu

| Source | Docs| 
|---|---|
| Yêu cầu và tiêu chí học phần | [IE104 Project Guide](https://drive.google.com/file/d/1J92InOLdc_IEuGYv3qVu4UJ__Eo70k0f/view?usp=drive_link) | 
| Ý tưởng đề tài ban đầu | Initial Project Proposal | 
| Phản hồi của giảng viên | [Lecturer Feedback](https://drive.google.com/file/d/1zqraH8cuXq638RftCOO5rA8m38vH9Lxj/view?usp=drive_link) | 
| Nội dung họp ngày 23/09/2026 | [Meeting #01](https://docs.google.com/document/d/1Kzc3VTYBIP5q8s7pXQY-kbOb04r7b9ZaVd1Nt9e6Ilc/edit?usp=sharing) | 

### Decisions đã ghi nhận

- Giảng viên cho phép nhóm tiếp tục nghiên cứu và phát triển hướng đề tài; phản hồi này **không xác nhận toàn bộ tính năng hoặc phạm vi**.
- Theo ghi nhận buổi họp **23/09/2026**, nhóm chọn phạm vi lịch sử, hướng dữ liệu và Core Baseline trình bày ở mục 3. Quyết định này được tóm tắt trong [[Decision Log]]; link biên bản họp vẫn cần bổ sung.
- Làm prototype Knowledge Graph trước bản đầy đủ hiện là **đề xuất**, chưa phải quyết định thay đổi Core Baseline.

### Ràng buộc học phần

- Website dùng HTML, CSS và JavaScript thuần; không dùng Bootstrap, jQuery, Tailwind hoặc template có sẵn. Backend là tùy chọn.
- Nhóm có 3 thành viên. Website chạy trên trình duyệt, có tương tác và ít nhất 3 trang: trang chủ, nội dung chính, giới thiệu hoặc liên hệ.
- Mã nguồn được quản lý trên GitHub và có README. Link repository nộp cho môn phải mở được công khai.
- Nhóm cần demo, nộp video, file thông tin nhóm, báo cáo PDF và slide, đồng thời thuyết trình cuối kỳ. Chi tiết và mốc thực tế nằm ở [[Release Checklist]].

## 2. Mục tiêu và giả thuyết sản phẩm

Nhóm muốn xây dựng một website cho phép người xem đi từ **thời kỳ hoặc sự kiện** đến **nhân vật, địa danh và nội dung văn hóa liên quan**, thay vì chỉ đọc từng bài riêng lẻ.

- **Giả thuyết về vấn đề:** nội dung lịch sử rời rạc có thể khiến người xem khó theo mạch thời gian và mối liên hệ giữa các nội dung.
- **Giả thuyết về giải pháp:** Timeline, trang chi tiết dùng dữ liệu chung và liên kết nội dung có thể giúp người xem khám phá dễ hơn. Giá trị của Knowledge Graph cần được kiểm chứng.
- **Giả thuyết về tệp người dùng chính:** Người trẻ và khách du lịch quan tâm đến lịch sử, văn hóa Việt Nam được xác định là nhóm người dùng trọng tâm dự kiến. Đồng thời hướng đến học sinh, sinh viên có nhu cầu học tập lịch sử Việt Nam. 

> Xuất phát từ mong muốn thử nghiệm một hướng tiếp cận khác với website nội dung thông thường, nhóm lựa chọn đề tài này. **Chưa phải bằng chứng về nhu cầu người dùng**. Kết quả quan sát và phản hồi sẽ được ghi ở [[Discovery]].

## 3. Phạm vi ban đầu

Buổi họp đầu chọn **Đại Cồ Việt (968–1054)** và **Đại Việt (1054–1400)** làm giới hạn thử nghiệm, với nội dung thuộc thời Đinh, Tiền Lê, Lý và Trần trong giai đoạn này. Việc mở rộng thời kỳ được để sau khi nhóm đánh giá dữ liệu và trải nghiệm của phạm vi hiện tại.

| Phân loại | Nội dung | Cách hiểu |
|---|---|---|
| Core Baseline ban đầu | Event Timeline; Knowledge Graph; Dynamic Detail Page; Related Content; Shared JSON Data Layer | Hướng tính năng nhóm đã chọn, có thể điều chỉnh khi có bằng chứng mới |
| Có thể bổ sung hoặc giảm | Search; Filter | Xem xét sau khi luồng khám phá chính chạy tốt |
| Để sau | Quiz; Bookmark; Recently Viewed; Story Mode; Timeline nhiều tầng; animation phức tạp; giao diện riêng cho từng thời kỳ; gamification; Exploration Route | Chưa thuộc mục tiêu gần |
| Ngoài phạm vi hiện tại | Historical Map; Interactive SVG Map | Không dựa vào Map API cho kế hoạch hiện tại |

**Knowledge Graph vẫn thuộc Core Baseline ban đầu.** Do rủi ro kỹ thuật và giá trị sử dụng chưa được xác minh, có đề xuất làm prototype nhỏ trước khi triển khai bản đầy đủ. Nhóm **chưa quyết định** đề xuất này. Nếu thay đổi phạm vi, nhóm ghi quyết định ở [[Decision Log]], rồi cập nhật bảng trên, [[Product Specification]] và Jira.

### Ước lượng dữ liệu

| Loại dữ liệu | Đại Cồ Việt | Đại Việt |
|---|---:|---:|
| Tổng quan thời kỳ | 1 | 1 |
| Sự kiện | 6–8 | 10–14 |
| Nhân vật | 4–6 | 8–10 |
| Địa danh | 3–5 | 5–7 |
| Nội dung văn hóa | 2–4 | 4–6 |
| Quan hệ giữa nội dung | 15–20 | 25–35 |

Đây là **ước lượng để thử tính khả thi**, không phải số lượng bắt buộc phải bàn giao. Có thể giảm dữ liệu nếu phần còn lại đủ chính xác và có quan hệ để thử luồng khám phá.

### Hướng kỹ thuật ban đầu

Nhóm dự kiến tách dữ liệu khỏi HTML, dùng JSON cho thời kỳ, sự kiện, nhân vật, địa danh, nội dung văn hóa và quan hệ; các bản ghi liên kết bằng ID. Cấu trúc file và schema **chưa chốt**. Dataset mẫu và kết quả thử được dùng để quyết định mô hình ở [[Technical Design]].

## 4. Rủi ro cần kiểm chứng sớm

| ID, mức ban đầu | Rủi ro | Việc gần nhất |
|---|---|---|
| R-01, Critical | Thiếu nguồn lịch sử đáng tin cậy hoặc quan hệ không đủ ý nghĩa | Trích nguồn cho dữ liệu mẫu và thử một hành trình khám phá hoàn chỉnh |
| R-02, High | Công biên soạn dữ liệu vượt sức nhóm 3 người | Đo thời gian làm mẫu; giảm số bản ghi hoặc thời kỳ nếu cần |
| R-03, High | Knowledge Graph bằng JavaScript thuần khó triển khai | Thử một prototype kỹ thuật nhỏ trước khi chốt cách làm |
| R-04, High | Phạm vi vượt thời gian học kỳ | Ưu tiên một luồng chạy được; hoãn phần bổ trợ khi cần |
| R-05, High | Dữ kiện lịch sử sai, thiếu nguồn hoặc diễn giải thiếu cẩn trọng | Lưu nguồn và review dữ kiện quan trọng |
| R-06, Medium | Ảnh hoặc media không rõ quyền sử dụng | Kiểm tra giấy phép và ghi nguồn/attribution trước khi dùng |
| R-07, Medium | Mô hình dữ liệu không hỗ trợ các chức năng chung | Thử JSON mẫu với Timeline, trang chi tiết và nội dung liên quan |
| R-08, Medium | Khối lượng việc không đều hoặc một người thành điểm nghẽn | Cùng xem Jira board và blocker; phân lại việc khi cần |
| R-09, Medium | Hướng sản phẩm dựa nhiều vào giả thuyết chưa kiểm chứng | Lấy phản hồi sớm và điều chỉnh backlog |

Đây là đánh giá ban đầu, chưa phải trạng thái rủi ro hiện tại. Khi cần người xử lý hoặc hạn hoàn thành, tạo Jira issue với hành động rõ ràng.

## 5. Câu hỏi cần trả lời tiếp

- Ai là người dùng chính, họ đang tìm hiểu lịch sử/văn hóa theo cách nào và gặp khó khăn gì?
- Timeline và Knowledge Graph có dễ hiểu, có giúp họ khám phá hơn không?
- Nguồn dữ kiện và media nào đủ tin cậy, được phép sử dụng và có thể trích dẫn?
- Dataset nhỏ nhất nào đủ cho một hành trình có ý nghĩa? Mô hình JSON nào hỗ trợ hành trình đó?
- Nhóm 3 người có thể hoàn thành phạm vi nào trong thời gian học kỳ? Website sẽ được triển khai ở đâu?

Ưu tiên câu hỏi có thể làm thay đổi quyết định sản phẩm. Nhóm có thể giới hạn đợt Discovery ban đầu khoảng **5 ngày lịch** nếu phù hợp, nhưng không cần trả lời hết mọi câu hỏi trước khi làm một phần sản phẩm nhỏ. Bằng chứng và kết luận được ghi ở [[Discovery]].

## 6. Nhóm và nơi làm việc

| Thành viên | Lĩnh vực tập trung ban đầu |
|---|---|
| Trần Đức Mạnh — 24521044 | Điều phối dự án; sản phẩm và phân tích yêu cầu; DevOps |
| Võ Hữu Bảo Long — 24521024 | Logic ứng dụng; dữ liệu; triển khai kỹ thuật |
| Phạm Đại Quốc Nguyên — 24521202 | Frontend; UI/UX; kiểm thử và review kỹ thuật |

Mọi người có thể cùng nghiên cứu, thiết kế, phát triển, kiểm thử và review; lĩnh vực tập trung không trao quyền phê duyệt độc quyền. Jira giữ backlog và tiến độ, GitHub giữ code/PR, Wiki giữ thông tin dự án, Figma giữ thiết kế, Discord dùng để trao đổi. Google Drive/Docs và Project Hub giữ tài liệu gốc hoặc file nộp khi cần.

Nhóm chưa ghi nhận ai chốt thứ tự ưu tiên backlog hoặc nhịp sprint. [[Team Workflow]] là quy ước đề xuất để bắt đầu và có thể được điều chỉnh khi nhóm thống nhất.

