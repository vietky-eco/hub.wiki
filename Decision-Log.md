## Quyết định từ Meeting #01

| ID | Ngày | Quyết định | Lý do / căn cứ ghi trong biên bản | Ảnh hưởng |
|---|---|---|---|---|
| D-01 | 23/09/2026 | Tiếp tục đề tài Website khám phá lịch sử và văn hóa Việt Nam theo hướng kết nối các nội dung có quan hệ, thay vì trình bày như một kho bài viết riêng lẻ. | Nhóm rà soát định hướng sau phản hồi của giảng viên và xác định điểm khác biệt của sản phẩm. | Định hướng trải nghiệm và [[Product Specification]]; link Jira chưa có. |
| D-02 | 23/09/2026 | Sử dụng năm nhóm dữ liệu chính: thời kỳ, sự kiện, nhân vật, địa danh và văn hóa. | Các nhóm dữ liệu tạo cơ sở để liên kết và khám phá nội dung. | Định hướng mô hình dữ liệu ở [[Technical Design]]; link Jira chưa có. |
| D-03 | 23/09/2026 | Giới hạn nội dung ban đầu ở Đại Cồ Việt (968–1054) và Đại Việt (1054–1400). | Hai giai đoạn liên tục về thời gian và có nhiều nội dung có thể liên kết. | Phạm vi biên soạn ở [[Project Intake]]; link Jira chưa có. |
| D-04 | 23/09/2026 | Chọn Event Timeline và Knowledge Graph làm hai hình thức thể hiện trực quan trọng tâm. | Biên bản nêu rõ hai chức năng này trong phần quyết định cuối buổi. | Định hướng F-01 và F-04 ở [[Product Specification]]; link Jira chưa có. |
| D-05 | 23/09/2026 | Không triển khai Historical Map hoặc Interactive SVG Map trong phạm vi hiện tại. | Biên bản ghi quyết định loại khỏi phạm vi; chưa ghi lý do cụ thể. | Phạm vi ở [[Project Intake]]; link Jira chưa có. |
| D-06 | 23/09/2026 | Dùng dataset JSON chung cho các chức năng; triển khai bằng HTML, CSS và JavaScript thuần. | Biên bản ghi đây là định hướng kỹ thuật đã thống nhất. | Hướng kỹ thuật ở [[Technical Design]]; schema và cấu trúc file chưa chốt. |
| D-07 | 23/09/2026 | Nội dung lịch sử phải được biên soạn và có nguồn. | Biên bản yêu cầu nguồn cho nội dung; dữ kiện quan trọng hoặc có nhiều cách diễn giải cần được đối chiếu thêm. | Quy tắc nội dung ở [[Product Specification]] và kiểm tra ở [[Testing and QA]]. |
| D-08 | 23/09/2026 | Chỉ mở rộng chức năng sau khi phần cốt lõi hoạt động ổn định. | Quyết định được ghi ở cuối biên bản; tiêu chí xác định “ổn định” chưa được chốt. | Thứ tự ưu tiên backlog trong Jira; link Jira chưa có. |

## Quyết định từ cuộc họp lần 2

| ID | Ngày | Quyết định | Lý do / căn cứ ghi trong biên bản | Ảnh hưởng |
|---|---|---|---|---|
| D-09 | 02/10/2026 | Áp dụng [[Team Workflow]] làm quy ước phối hợp chung theo hướng Scrum-inspired; có thể điều chỉnh theo kết quả sử dụng. | Biên bản lần 2 thống nhất nơi quản lý thông tin và trách nhiệm phối hợp. | Quy trình làm việc của nhóm; tên người giữ vai trò đầu mối sản phẩm và điều phối chưa được ghi nhận. |
| D-10 | 02/10/2026 | Quản lý issue trong Jira bằng các trạng thái To Do, In Progress, In Review, Done hoặc tên tương đương; áp dụng điều kiện Ready và Definition of Done trong [[Team Workflow]]. | Biên bản lần 2 thống nhất đường đi của issue từ làm rõ đến xác minh. | Cấu hình Jira và cách chuyển trạng thái; link Jira chưa có. |
| D-11 | 02/10/2026 | Bắt đầu với sprint một tuần và xem lại độ dài sau hai sprint. | Biên bản lần 2, mục nhịp sprint; chưa ghi nhận lý do chi tiết. | Lập kế hoạch sprint trong Jira; ngày bắt đầu sprint chưa được ghi nhận. |
| D-12 | 02/10/2026 | Thay đổi mã nguồn hoặc dữ liệu trong repository đi qua branch và Pull Request; một thành viên khác tác giả review trước merge. | Biên bản lần 2 thống nhất cách kiểm tra chéo thay đổi. | Quy tắc repository và mẫu PR; link repository chưa có. |
| D-13 | 02/10/2026 | Ghi kết quả kiểm tra thực tế trong PR hoặc Jira và chỉ đánh dấu Done khi tiêu chí chấp nhận đạt, kết quả được xác minh. | Biên bản lần 2, mục code, review và kiểm thử. | Definition of Done và bằng chứng kiểm tra trong [[Team Workflow]]. |
| D-14 | 02/10/2026 | Sử dụng mẫu Jira issue, bug, branch, commit và Pull Request ở [[Templates]]. | [[Meeting Minutes 2]] ghi nhận nhóm đã phổ biến cách dùng các mẫu và thống nhất áp dụng cho công việc tiếp theo. | Cách tạo issue, đặt tên branch/commit và mô tả PR. |
| D-15 | 02/10/2026 | Issue nghiên cứu, thiết kế hoặc tài liệu không sửa repository được xác minh bằng tiêu chí chấp nhận và link kết quả trong Jira; không bắt buộc PR. | Biên bản lần 2 phân biệt cách xác minh theo loại công việc. | Điều kiện Done cho issue không sửa repository. |

### Nội dung được phổ biến, chưa chốt thành quyết định

Cuộc họp lần 2 giới thiệu các hoạt động trong [[Project Lifecycle]]: định hướng, khám phá và đặc tả, chọn việc, thiết kế và xây dựng cùng kiểm tra, demo lấy phản hồi, rồi bàn giao. [[Meeting Minutes 2]] không ghi nhận lịch hoặc thời hạn riêng cho từng giai đoạn, nên nội dung này không có ID quyết định.

## Nội dung chưa được chốt thành quyết định từ cuộc họp lần 1

- Số lượng bản ghi cho từng thời kỳ được **đề xuất** tại cuộc họp; chưa có quyết định dùng các con số đó làm tiêu chí bàn giao.
- Tách dữ liệu thành các file JSON cụ thể, liên kết bản ghi bằng ID và schema mới là hướng tổ chức để thử nghiệm; chốt sau dataset mẫu.
- Search và Filter được thảo luận, nhưng phạm vi triển khai chi tiết chưa được chốt.
- Làm prototype Knowledge Graph trước bản đầy đủ là đề xuất cần nhóm quyết định; **không thay đổi Core Baseline ban đầu**.

**Chưa ghi nhận ở cuộc họp lần 2:** tên người giữ vai trò đầu mối sản phẩm/điều phối, tên các thành viên tham dự, người ghi biên bản và lịch họp tiếp theo. Giờ, hình thức và số lượng người tham dự/vắng mặt đã có trong [[Meeting Minutes 2]]. Không điền hồi tố khi chưa có nguồn.

Khi có quyết định mới, thêm một dòng với **ngày thực tế, nội dung, căn cứ và ảnh hưởng**; dẫn link biên bản hoặc Jira nếu có. Nếu đảo một quyết định, thêm dòng mới tham chiếu ID cũ, không xóa lịch sử.
