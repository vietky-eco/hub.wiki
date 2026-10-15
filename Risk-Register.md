| ID | Rủi ro | Mức hiện tại | Cách giảm thiểu gần nhất | Trạng thái |
| --- | --- | --- | --- | --- |
| R-01 | Nguồn dữ liệu không đồng đều hoặc không đủ cho toàn bộ phạm vi 968–1400 | Medium | Bắt đầu bằng Sample Dataset, kiểm tra coverage và nguồn trước khi mở rộng | Monitoring |
| R-02 | Công biên soạn và chuẩn hóa dữ liệu vượt khả năng nhóm 3 người | High | Đo effort trên Sample Dataset và xác định Minimum Viable Dataset trước khi mở rộng | Open |
| R-03 | Knowledge Graph hoặc Interactive Map tiêu tốn nhiều effort nhưng giá trị chưa tương xứng | Low | Không xem là Core Feature; chỉ đánh giá lại sau khi Timeline và Related Content ổn định | Reduced |
| R-04 | Phạm vi sản phẩm vượt thời gian và nguồn lực của học kỳ | High | Giữ Core Scope nhỏ, ưu tiên Timeline và Related Content; phần mở rộng phải qua review phạm vi | Open |
| R-05 | Dữ kiện lịch sử sai, thiếu nguồn hoặc diễn giải thiếu cẩn trọng | High | Mỗi nội dung cần nguồn tham chiếu; giữ traceability và review các dữ kiện quan trọng | Open |
| R-06 | Hình ảnh hoặc media không rõ quyền sử dụng | Medium | Chỉ sử dụng tài nguyên có license hoặc điều kiện sử dụng rõ ràng và ghi attribution khi cần | Open |
| R-07 | Data Model không hỗ trợ tốt Timeline, Related Content và Detail Page | Medium | Kiểm chứng schema bằng Sample Dataset và một Vertical Slice trước khi mở rộng dữ liệu | Monitoring |
| R-08 | Khối lượng công việc phân bổ không đều hoặc một thành viên trở thành bottleneck | Medium | Theo dõi Jira board, blocker và workload; phân lại issue khi cần | Monitoring |
| R-09 | Sản phẩm không tạo đủ giá trị khác biệt so với Search hoặc AI | Medium | Tập trung Value Proposition vào giảm fragmentation, liên kết ngữ cảnh và minh bạch nguồn | Reduced |
| R-10 | Primary User và nhu cầu đã xác định nhưng bằng chứng Discovery còn hạn chế | Medium | Tiếp tục đối chiếu phản hồi khi test prototype hoặc demo; tránh xem kết luận hiện tại là tuyệt đối | Open |
| R-11 | Phạm vi 968–1400 được dùng để lập kế hoạch nhưng chưa được xác nhận là phạm vi phù hợp nhất với người dùng | Medium | Giữ đây là Planning Baseline và chỉ mở rộng hoặc thu hẹp khi có bằng chứng hoặc ràng buộc mới | Monitoring |
| R-12 | Sample Dataset hoạt động nhưng không đại diện được độ phức tạp của Full Dataset | Medium | Chọn mẫu có nhiều loại entity và relation; kiểm tra lại trước khi nhân rộng cấu trúc dữ liệu | Open |

Khi mức độ hoặc trạng thái rủi ro thay đổi, cập nhật trực tiếp tại đây. Các thay đổi ảnh hưởng đến phạm vi, Core Feature hoặc hướng sản phẩm phải được ghi tại [[Decision Log]].
```