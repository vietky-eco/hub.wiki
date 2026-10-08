# Team Workflow

Quy trình này áp dụng Agile theo hướng **Scrum-inspired** cho nhóm 3 người. Jira quản lý backlog và tiến độ; GitHub quản lý code và Pull Request; Wiki giữ quy tắc chung. [[Project Lifecycle]] mô tả vòng đời đồ án.

**Đọc nhanh:** *Product Backlog* là danh sách việc được ưu tiên trong Jira; *Sprint Goal* là kết quả nhóm muốn đạt trong sprint; *Acceptance Criteria* là điều kiện kiểm tra một issue; *PR* là đề nghị đưa thay đổi từ branch vào nhánh mặc định để đồng đội review.

## Trách nhiệm

| Việc cần quyết định | Trách nhiệm |
|---|---|
| Thứ tự Product Backlog và thay đổi phạm vi | Một thành viên được nhóm chỉ định làm **đầu mối sản phẩm**; tham khảo ý kiến nhóm và chốt khi có bất đồng. |
| Lượng việc và cách thực hiện trong sprint | Cả nhóm cùng chọn việc; người phụ trách issue tự tổ chức cách làm và cập nhật Jira. |
| Chất lượng thay đổi | Tác giả tự kiểm tra; một thành viên khác review PR. |
| Nhịp làm việc và blocker | Người điều phối hỗ trợ sắp lịch, làm rõ vấn đề và kết nối người cần phối hợp. |

Nhóm xác nhận ai giữ đầu mối sản phẩm và người điều phối trước sprint đầu tiên; một người có thể kiêm hai trách nhiệm. Ghi người phụ trách tại Jira. Người điều phối không duyệt mọi task hay phân việc hằng ngày; người làm chịu trách nhiệm chủ động làm rõ và hoàn tất việc mình nhận.

## Từ yêu cầu đến sản phẩm

1. **Làm rõ:** ý tưởng mới vào Jira backlog. Đầu mối sản phẩm kiểm tra giá trị và phạm vi; nếu ảnh hưởng hành vi hoặc quy tắc chung, cập nhật [[Product Specification]]. Nếu chưa biết cách làm, tạo issue nghiên cứu/prototype trước và ghi kết luận ở [[Discovery]].
2. **Sẵn sàng:** trước khi kéo issue vào sprint, nhóm kiểm tra điều kiện *Ready* bên dưới. Việc còn mơ hồ được làm rõ hoặc chia nhỏ.
3. **Thực hiện:** assignee tự chọn cách làm, cập nhật trạng thái và nêu blocker. Thay đổi code hoặc dữ liệu đi qua branch và PR. Issue liên kết đặc tả và Figma; PR liên kết issue.
4. **Xác minh:** tác giả tự kiểm tra theo Acceptance Criteria và ghi kết quả trong PR. Đồng đội review code/nội dung và thử luồng bị ảnh hưởng. Lỗi chặn tiêu chí chấp nhận được sửa trước khi merge.
5. **Tích hợp và phản hồi:** merge khi review đạt. Assignee kiểm tra thay đổi trên nhánh mặc định, cập nhật Jira sang Done khi đạt điều kiện bên dưới. Demo phần chạy được vào cuối sprint; phản hồi vào Jira, quyết định về phạm vi hoặc quy tắc chung vào Wiki.

**Truy vết công việc:** đặc tả → Jira issue → PR → kết quả kiểm tra/demo.

### Ready: điều kiện nhận issue vào sprint

- Kết quả cần đạt và ID yêu cầu liên quan đã rõ; issue nghiên cứu/thiết lập không có ID chức năng thì ghi `Không áp dụng`.
- Acceptance Criteria mô tả điều có thể kiểm tra, gồm ít nhất một trường hợp thành công và trường hợp lỗi/trống liên quan nếu có.
- Link Figma, dữ liệu mẫu và phụ thuộc được gắn khi cần; thiếu đầu vào chặn việc thì xử lý trước.
- Nhóm thấy việc đủ nhỏ để hoàn thành, review và kiểm tra trong một sprint; nếu không, chia issue.

## Một sprint

**Độ dài khởi đầu:** 1 tuần. Sau hai sprint, nhóm có thể điều chỉnh sang 2 tuần nếu lịch học không phù hợp.

1. **Lập kế hoạch:** xem Product Backlog trong Jira; chọn một Sprint Goal và vài issue vừa sức đã đạt điều kiện *Ready*. Mẫu ngắn ở [[Templates]].
2. **Thực hiện:** người làm cập nhật Jira khi bắt đầu, chờ review và hoàn tất. Báo blocker ngay trong issue và cho nhóm. Check-in ngắn khi cần để điều chỉnh kế hoạch theo Sprint Goal.
3. **Review kết quả:** demo phần chạy được hoặc kết quả nghiên cứu, đối chiếu Sprint Goal và Acceptance Criteria, lấy phản hồi rồi cập nhật backlog. Tóm tắt tiến độ tuần từ kết quả này khi lớp yêu cầu báo cáo; mời người dùng hoặc giảng viên khi có thể.
4. **Cải tiến cách làm:** chọn một điều cụ thể để thử trong sprint tiếp theo. Issue chưa Done trở lại backlog để được cân nhắc, không tự động chuyển thành cam kết mới.

Sprint Goal và các issue được chọn nằm **trong Jira**.

### Trạng thái issue

| Trạng thái | Khi nào chuyển vào | Ai cập nhật |
|---|---|---|
| To Do | Chưa bắt đầu hoặc trở lại backlog sau sprint | Assignee hoặc người điều phối |
| In Progress | Bắt đầu làm; quay lại đây khi review yêu cầu sửa đáng kể | Assignee |
| In Review | Đã tự kiểm tra, PR sẵn sàng cho đồng đội review; với việc không có PR, kết quả sẵn sàng được xác minh | Assignee |
| Done | Review và điều kiện Done đạt; thay đổi code đã merge và được kiểm tra trên nhánh mặc định | Assignee |

Dùng tên tương đương nếu Jira đã cấu hình khác. Blocker được ghi trong issue.

## Code, PR và Definition of Done

Với thay đổi code hoặc dữ liệu trong repository: tạo branch từ nhánh mặc định, commit rõ nghĩa, mở PR có link Jira issue, tóm tắt thay đổi, kết quả kiểm tra và ảnh nếu giao diện thay đổi. Không push trực tiếp vào nhánh mặc định. Một thành viên khác tác giả review code/nội dung và thử hành vi chính của PR; tác giả xử lý góp ý. Khi reviewer đồng ý và các kiểm tra đạt, người có quyền trên repo merge PR. Tên branch, commit và mẫu PR xem [[Templates]].

**Mức kiểm tra thủ công mặc định:** với thay đổi giao diện hoặc luồng chính, thử đường đi thành công và trường hợp trống/lỗi liên quan trên Chrome và Firefox desktop; kiểm tra bố cục mobile bằng Chrome DevTools ở độ rộng 390 px. Với thay đổi dữ liệu, kiểm tra link và nguồn của bản ghi vừa sửa. Tình huống kiểm tra chung nằm ở [[Testing and QA]]. Ghi kết quả thật trong PR, kể cả mục chưa kiểm tra được. Nếu có kiểm tra tự động trong repository, PR phải chạy đạt các kiểm tra đó trước merge. Nhóm có thể đổi bộ trình duyệt/kích thước sau khi thử và ghi quyết định ở [[Decision Log]].

Một phần sản phẩm chỉ được đánh dấu **Done** khi:

- Acceptance Criteria đạt và kết quả kiểm tra được ghi trong PR hoặc Jira theo mức kiểm tra ở trên;
- PR được review, góp ý cần thiết đã xử lý, các kiểm tra bắt buộc đạt và thay đổi đã merge;
- thay đổi đã được assignee kiểm tra trên nhánh mặc định; không còn lỗi **Blocker** hoặc **Major** liên quan chưa sửa;
- dữ kiện lịch sử có nguồn truy lại được (tên nguồn, tác giả/đơn vị xuất bản và URL hoặc trang/mục); nếu nguồn mâu thuẫn hoặc chưa chắc chắn, nội dung nêu rõ giới hạn đó; media có nguồn, quyền sử dụng và attribution phù hợp;
- README hoặc Wiki được cập nhật khi cách cài đặt, sử dụng, kiến trúc hoặc quy tắc chung thay đổi.

Với issue nghiên cứu, thiết kế hoặc tài liệu không sửa code, điều kiện hoàn thành là Acceptance Criteria riêng của issue và kết quả được liên kết trong Jira; không yêu cầu PR. Không đánh dấu Done chỉ vì sprint kết thúc.

**Phân loại lỗi:** *Blocker* làm luồng chính không chạy hoặc không thể demo; *Major* làm một Acceptance Criterion hay chức năng chính không đạt; *Minor* là lỗi không chặn các điều trên. Lỗi Minor được ghi thành Jira bug, nêu ảnh hưởng và mức ưu tiên; issue gốc có thể Done nếu Acceptance Criteria vẫn đạt. Reviewer và assignee không thống nhất mức lỗi thì đầu mối sản phẩm cùng nhóm chốt.

### Kiểm tra trước khi demo hoặc bàn giao

Một thành viên chạy lại luồng chính trên bản sẽ trình bày, thành viên khác quan sát và ghi lỗi nếu có. Dùng [[Testing and QA]] cho các tình huống chung và [[Release Checklist]] cho đầu ra nộp môn. Lỗi còn mở ở Jira phải có mức ảnh hưởng rõ để nhóm quyết định sửa trước demo hay chấp nhận giới hạn và nêu trong báo cáo. Không đánh dấu issue lỗi là Done chỉ vì đã chấp nhận giới hạn. Tạo tag trên GitHub khi cần giữ đúng phiên bản đã demo. Kiểm tra này không thay thế kiểm tra trong từng PR.

## Khi yêu cầu thay đổi

Ghi yêu cầu mới vào Jira. Đầu mối sản phẩm cùng nhóm đánh giá giá trị, công sức, phần thiết kế/dữ liệu bị ảnh hưởng và tác động tới Sprint Goal. Nếu nhận thay đổi, cập nhật [[Product Specification]] khi hành vi sản phẩm đổi, cập nhật [[Project Intake]] khi phạm vi tổng quan đổi, rồi sửa hoặc tạo issue có Acceptance Criteria mới. Điều chỉnh việc trong sprint nếu vẫn giữ được Sprint Goal; nếu không, sắp lại backlog và trao đổi với nhóm. Quyết định ảnh hưởng chung được ghi ở [[Decision Log]].

**Tham chiếu:** [Scrum Guide](https://scrumguides.org/scrum-guide.html). Nhóm áp dụng Scrum-inspired theo quy trình trên.

## Lead checklist

| Khi nào | Điều cần bảo đảm |
|---|---|
| Trước sprint | Backlog có thứ tự; Sprint Goal rõ; issue được chọn đạt điều kiện *Sẵn sàng*; nhóm tự chọn lượng việc vừa sức. |
| Trong sprint | Nhìn Jira để phát hiện blocker, việc chờ review và nguy cơ lệch Sprint Goal; hỗ trợ gỡ vướng, không yêu cầu báo cáo từng giờ. |
| Khi review PR/kết quả | Có liên kết issue, bằng chứng kiểm tra, reviewer khác tác giả và Acceptance Criteria đạt. |
| Cuối sprint | Demo phần thực sự chạy được, lấy phản hồi, cập nhật backlog và chọn một cải tiến cho cách làm. |
| Khi yêu cầu đổi | Cùng nhóm xét tác động, cập nhật đặc tả/phạm vi nếu cần, rồi điều chỉnh Jira; báo rõ ảnh hưởng tới Sprint Goal. |
