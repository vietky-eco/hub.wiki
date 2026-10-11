**Trạng thái:** đang xây dựng. Các mục **chưa xác định** được làm rõ trước khi triển khai phần liên quan. Mục tiêu, phạm vi và ràng buộc môn học nằm ở [[Project Intake]].

## Người dùng và luồng chính

**Người dùng mục tiêu:** chưa xác định. **Đăng nhập:** chưa có yêu cầu.

**Increment đầu:** mở Timeline → chọn sự kiện → xem trang chi tiết → mở một nội dung liên quan. Đây là luồng cần demo được trước khi mở rộng dữ liệu hoặc triển khai Knowledge Graph.

## Cấu trúc trang

| Trang hoặc loại trang | Vai trò | Trạng thái |
|---|---|---|
| Trang chủ | Giới thiệu website và dẫn vào nội dung chính. | Cần thiết theo guide; nội dung cụ thể chưa xác định |
| Trang nội dung chính | Cho phép bắt đầu khám phá sự kiện theo thời gian. | Hướng thiết kế dự kiến |
| Trang chi tiết nội dung | Hiển thị thông tin và liên kết liên quan. | Hướng thiết kế dự kiến; URL chưa xác định |
| Trang giới thiệu/liên hệ | Giới thiệu nhóm/đồ án hoặc cách liên hệ. | Cần thiết theo guide; nội dung cụ thể chưa xác định |

Guide yêu cầu ít nhất ba trang: trang chủ, nội dung chính và giới thiệu/liên hệ. Wireframe/mockup nằm ở Figma.

## Yêu cầu chức năng ở mức sản phẩm

**Trạng thái:** *Core Baseline ban đầu* là hướng tính năng nhóm thống nhất tại buổi họp ngày 23/09/2026, không phải cam kết hoàn thành bất kể kết quả nghiên cứu. Thay đổi phạm vi cần quyết định của nhóm và được ghi ở [[Decision Log]].

| ID | Chức năng | Hành vi mong đợi | Trạng thái | Điểm cần làm rõ |
|---|---|---|---|---|
| F-01 | Event Timeline | Người xem thấy sự kiện theo thứ tự thời gian và mở được một sự kiện. | Core Baseline ban đầu | Cách chia thời kỳ và xử lý sự kiện cùng năm |
| F-02 | Dynamic Detail Page | Người xem mở được chi tiết sự kiện, nhân vật, địa danh hoặc nội dung văn hóa từ dữ liệu chung. | Core Baseline ban đầu | Trường dữ liệu bắt buộc cho từng loại nội dung |
| F-03 | Related Content | Trang chi tiết hiển thị các nội dung có quan hệ và cho phép đi tới nội dung đó. | Core Baseline ban đầu | Loại quan hệ, cách đặt tên và kiểm tra link hỏng |
| F-04 | Knowledge Graph | Người xem có thể khám phá một số quan hệ qua biểu diễn trực quan. | Core Baseline ban đầu; đề xuất prototype trước bản đầy đủ đang chờ quyết định | Tính khả thi, khả năng sử dụng và phạm vi |

Search và Filter được xem xét sau luồng chính. Các chức năng hoãn hoặc loại khỏi phạm vi nằm ở [[Project Intake]]. Đề xuất làm prototype F-04 trước bản đầy đủ cần nhóm chốt; kết quả thử, nếu thực hiện, ghi ở [[Discovery]]. Chỉ khi nhóm quyết định giảm hoặc hoãn F-04 mới đổi trạng thái tại đây, ghi lý do trong [[Decision Log]] và cập nhật Jira.

### Kiểm tra increment đầu

Chuẩn bị dữ liệu mẫu có ít nhất một sự kiện liên kết với nội dung khác và một sự kiện không có liên kết. Kiểm tra:

1. Người xem vào trang nội dung chính và thấy một số sự kiện trên Timeline.
2. Người xem chọn một sự kiện và mở trang chi tiết đúng sự kiện đó.
3. Trang chi tiết hiển thị nội dung liên quan có trong dữ liệu mẫu; người xem chọn nội dung đó để đi tiếp.
4. Với sự kiện không có liên kết, trang vẫn dùng được và không hiện link hỏng.

Trước khi triển khai, nhóm chốt cách xử lý ID không tìm thấy, quan hệ trỏ tới nội dung chưa có và nhiều sự kiện cùng năm. Các Jira issue chia nhỏ luồng trên và ghi Acceptance Criteria chi tiết; PR chứa kết quả kiểm tra.

## Dữ liệu và quy tắc nội dung

- Hướng kỹ thuật hiện tại: dữ liệu JSON dùng chung; mỗi nội dung có ID ổn định để liên kết. Schema, cách tải dữ liệu và cấu trúc file: **chưa xác định**; chốt sau khi thử dataset nhỏ.
- Nội dung lịch sử cần nguồn có thể truy lại. Khi các nguồn khác nhau hoặc dữ kiện chưa chắc chắn, cách diễn đạt phải phản ánh giới hạn đó. Ảnh/media cần ghi nguồn và quyền sử dụng.
- Dữ liệu trống, quan hệ không tồn tại và link hỏng cần được xử lý dễ hiểu; cách hiển thị cụ thể xác định trong issue triển khai.

## Yêu cầu chất lượng

| Mặt chất lượng | Điều cần đạt | Cách kiểm tra |
|---|---|---|
| Tương thích | Website hoạt động trên trình duyệt theo yêu cầu đồ án. | Kiểm tra theo mức mặc định ở [[Team Workflow]] |
| Responsive | Luồng chính dùng được trên màn hình desktop và mobile. | Kiểm tra theo mức mặc định ở [[Team Workflow]] |
| Khả dụng | Điều hướng, nội dung và trạng thái tương tác dễ hiểu; thao tác cơ bản dùng được bằng bàn phím. | Thử luồng chính và ghi lỗi quan sát được |
| Chất lượng code | HTML/CSS/JavaScript thuần, code đọc được, không dùng thư viện/framework hoặc template có sẵn bị guide cấm. | Review PR và kiểm tra trước demo |
| Nội dung | Dữ kiện và media có nguồn phù hợp. | Đối chiếu nguồn khi thêm dữ liệu và khi review |

**Ngưỡng hiệu năng:** chưa xác định. Phạm vi kiểm tra thủ công mặc định nằm ở [[Team Workflow]].

## Từ đặc tả đến phần việc

Mỗi Jira issue triển khai ghi **ID yêu cầu liên quan**, kết quả mong muốn và Acceptance Criteria kiểm tra được. Issue dẫn tới Figma nếu có thiết kế; PR dẫn tới issue và ghi cách kiểm tra. Đặc tả giữ **hành vi và quy tắc chung**; Jira giữ phần việc cụ thể; GitHub giữ code và bằng chứng review. Cách làm chi tiết nằm ở [[Team Workflow]] và mẫu ở [[Templates]].

Người đề xuất thay đổi cập nhật nội dung liên quan sau khi nhóm chốt hướng xử lý; đầu mối sản phẩm chịu trách nhiệm giữ phạm vi nhất quán. Quyết định thêm, giảm hoặc bỏ yêu cầu được ghi ở [[Decision Log]] và liên kết Jira issue liên quan khi đã có.


## Nghiên cứu UX tham khảo — chờ nhóm review

Báo cáo [[Website Research]] ngày 11/10/2026 phân tích Dòng Lịch Sử, HistoryMaps, Timeline History, Bảo tàng Lịch sử Quốc gia và Bảo vật quốc gia. Có ảnh desktop/mobile, tiêu chí C1–C9 và đề xuất phù hợp HTML/CSS/JavaScript thuần.

Các hướng đưa ra review: giữ năm/bộ lọc khi quay lại Timeline; đặt quan hệ có nhãn gần tóm tắt; gắn hiện vật với sự kiện và nguồn; thu gọn điều hướng mobile. Map, tuyến khám phá, quiz và cách prototype F-04 được trình bày như phương án, chưa tự động trở thành yêu cầu đã chốt. Kết quả nghiên cứu đầy đủ nằm ở [[Discovery]] và bản Google Docs liên kết trong báo cáo.

**Review nhóm:** chưa có bằng chứng. Nhóm ghi người review, ngày và các insight được chọn; quyết định làm đổi phạm vi được cập nhật tại đây và [[Decision Log]].
