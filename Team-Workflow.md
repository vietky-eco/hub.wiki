## Trách nhiệm

Chỉ định **một người xếp ưu tiên backlog** và **một người điều phối lịch, hỗ trợ gỡ blocker**; một người có thể kiêm cả hai. Cả nhóm chọn mục tiêu và lượng việc cho sprint. Người nhận issue tự quyết cách làm, cập nhật Jira và nhờ đồng đội xác minh kết quả. Lead không duyệt từng task.

## Nhịp làm việc

Nhóm bắt đầu với **sprint một tuần** và xem lại độ dài sau hai sprint. Một buổi họp tuần dùng để xem kết quả vừa làm, lấy phản hồi, chọn mục tiêu tuần tiếp theo và một điều cần cải thiện. Lịch cụ thể ở [[Project Plan]]. Giữa tuần, cập nhật Jira và báo blocker ngay; không chờ đến buổi họp và không yêu cầu báo cáo hằng ngày.

## Luồng một issue

```text
Backlog → To Do → In Progress → In Review → Done
```

| Trạng thái Jira | Khi dùng |
|---|---|
| **To Do** | Việc đã rõ và được chọn, chưa bắt đầu. |
| **In Progress** | Đang thực hiện hoặc đang sửa sau review. |
| **In Review** | Đã tự kiểm tra; PR hoặc kết quả không sửa code sẵn sàng cho đồng đội xem. |
| **Done** | Đạt Definition of Done bên dưới. |

Người nhận issue cập nhật trạng thái. Dùng tên tương đương nếu Jira được cấu hình khác; blocker ghi ngay trong issue.

### Trước khi nhận vào sprint — Ready

- Issue nêu **kết quả cần đạt**, yêu cầu liên quan (ví dụ `F-03`) và **Acceptance Criteria** kiểm tra được. Việc thiết lập/nghiên cứu không có mã chức năng thì ghi `Không áp dụng`.
- Có link thiết kế, dữ liệu mẫu hoặc issue phụ thuộc nếu thiếu chúng sẽ chặn việc.
- Việc đủ nhỏ để hoàn thành và được kiểm tra trong một sprint; nếu không, chia nhỏ.

### Definition of Done — trước khi chuyển Done

- Acceptance Criteria đạt; kết quả kiểm tra hoặc link sản phẩm được ghi trong Jira/PR và đã được một thành viên khác xác minh.
- Nếu sửa repository: PR đã review, các kiểm tra bắt buộc đạt, đã merge và người nhận issue kiểm tra lại trên nhánh mặc định. Chi tiết ở [[Development Workflow]].
- Không còn lỗi **Blocker** (luồng chính không chạy) hoặc **Major** (tiêu chí chấp nhận/chức năng chính không đạt) liên quan chưa sửa. Lỗi nhỏ còn lại được ghi thành Jira bug.
- Dữ kiện lịch sử có nguồn truy lại được; media có nguồn và quyền sử dụng phù hợp. README/Wiki được cập nhật nếu thay đổi cách chạy, sử dụng hoặc quy tắc chung.

Việc không sửa repository chỉ cần kết quả và bằng chứng trong Jira, không cần PR. Kết thúc sprint không tự biến issue thành Done.

## Khi yêu cầu thay đổi

1. Ghi yêu cầu vào Jira và xem tác động tới phạm vi, công sức và Sprint Goal.
2. Nếu nhóm nhận thay đổi, cập nhật [[Product Specification]] hoặc [[Project Intake]] khi nội dung chung đổi; sửa Acceptance Criteria và thứ tự backlog trong Jira.
3. Nếu thay đổi làm lệch Sprint Goal, nhóm chọn lại việc và báo rõ ảnh hưởng. Quyết định về phạm vi/quy tắc chung ghi ở [[Decision Log]].

## Mẫu Jira issue

**Summary:** `[Động từ + kết quả cụ thể]`, ví dụ `Hiển thị nhân vật liên quan trên trang sự kiện`.

```text
Kết quả mong muốn: [Người dùng làm được gì, hoặc nhóm cần tìm ra điều gì?]
Yêu cầu liên quan: [F-01/F-02... hoặc Không áp dụng]
Tiêu chí chấp nhận:
1. [Điều có thể kiểm tra]
2. [Trường hợp trống/lỗi liên quan nếu có]
Link đầu vào: [Figma, dữ liệu mẫu, nguồn hoặc issue phụ thuộc nếu có]
```

**Ví dụ F-03:** trang sự kiện hiện nhân vật liên quan từ dữ liệu mẫu; bấm vào nhân vật mở đúng trang chi tiết; sự kiện không có nhân vật liên quan không tạo link hỏng.

**Bug:** ghi `Cách tái hiện` → `Kết quả hiện tại` → `Kết quả mong đợi` → `Bằng chứng nếu có`. Ví dụ: Timeline hiện năm 1054 trước năm 1010; đính kèm dữ liệu và ảnh màn hình. Assignee, priority và trạng thái dùng trường Jira, không gõ lại trong Description.
