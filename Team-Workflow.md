- Sprint: **1 tuần**.
- Xem lại độ dài sprint sau **2 sprint**.
- Cuối sprint: review kết quả, nhận feedback, chọn Sprint Goal tiếp theo và điểm cần cải thiện.
- Giữa sprint: cập nhật Jira và báo blocker ngay tại cmt khi có phát sinh.
- Không yêu cầu báo cáo hằng ngày.

Lịch cụ thể: [[Project Plan]]

---

## Luồng issue

```text
Backlog → To Do → In Progress → In Review → Done
```

| Trạng thái | Khi dùng |
| --- | --- |
| **To Do** | Issue đã rõ và được chọn vào sprint. |
| **In Progress** | Đang thực hiện hoặc sửa sau review. |
| **In Review** | Đã tự kiểm tra và sẵn sàng để review. |
| **Done** | Đạt Definition of Done. |

Assignee chịu trách nhiệm cập nhật trạng thái và ghi blocker trong issue.

Hướng dẫn tiếp nhận và xử lý task:

> [Slide tiếp nhận task](https://canva.link/a9xszu2srg6iahn)

---

## Ready

Issue chỉ nhận vào sprint khi:

- Có **kết quả mong muốn** rõ ràng.
- Có **Acceptance Criteria** kiểm tra được.
- Có Figma, dữ liệu, nguồn hoặc issue phụ thuộc nếu cần.
- Đủ nhỏ để hoàn thành trong một sprint.
- Yêu cầu không áp dụng thì ghi `Không áp dụng`.

---

## Definition of Done

Issue chỉ chuyển sang **Done** khi:

- Đạt Acceptance Criteria.
- Có bằng chứng hoặc link kết quả trong Jira/PR.
- Được ít nhất **một thành viên khác xác minh**.
- Không còn lỗi **Blocker** hoặc **Major** liên quan.
- Lỗi nhỏ còn lại đã được tạo Jira bug.

Nếu sửa repository:

- Có Pull Request.
- PR đã được review.
- Các kiểm tra bắt buộc đạt.
- Đã merge.
- Assignee kiểm tra lại trên nhánh mặc định.

Chi tiết:

> [[Development Workflow]]

Nếu liên quan nội dung:

- Dữ kiện lịch sử phải có nguồn.
- Media phải có nguồn và quyền sử dụng phù hợp.
- README/Wiki được cập nhật nếu thay đổi cách chạy, sử dụng hoặc quy tắc chung.

Issue không sửa repository chỉ cần kết quả và bằng chứng trong Jira, không bắt buộc PR.

> Kết thúc sprint không tự động biến issue thành Done.

---

## Khi yêu cầu thay đổi

1. Ghi yêu cầu vào Jira.
2. Đánh giá ảnh hưởng tới phạm vi, effort và Sprint Goal.
3. Nếu chấp nhận, cập nhật Acceptance Criteria, backlog và tài liệu liên quan.
4. Nếu ảnh hưởng Sprint Goal, nhóm điều chỉnh lại phạm vi sprint.

Thay đổi lớn về phạm vi hoặc quy tắc chung:

> [[Decision Log]]

---

## Mẫu Jira issue

**Summary**

```text
[Động từ + kết quả cụ thể]
```

Ví dụ:

```text
Hiển thị nhân vật liên quan trên trang sự kiện
```

**Description**

```text
Kết quả mong muốn:
[Người dùng làm được gì hoặc nhóm cần đạt được gì?]

Yêu cầu liên quan:
[F-01/F-02/... hoặc Không áp dụng]

Acceptance Criteria:
1. [Điều có thể kiểm tra]
2. [Trường hợp trống/lỗi nếu có]

Link đầu vào:
[Figma, dữ liệu, nguồn hoặc issue phụ thuộc]
```

### Bug

```text
Cách tái hiện:
...

Kết quả hiện tại:
...

Kết quả mong đợi:
...

Bằng chứng:
...
```

Assignee, Priority và Status dùng trực tiếp field của Jira, không ghi lại trong Description.