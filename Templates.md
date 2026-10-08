# Mẫu dùng khi làm việc

**Thứ tự:** tạo issue trong Jira → lấy mã issue Jira cấp → dùng mã đó cho branch và commit. `IE104-123` bên dưới là mã ví dụ; thay bằng mã thật.

## 1. Jira issue

Điền tên việc ở **Summary**. Copy phần sau vào **Description** và thay nội dung trong `[ngoặc vuông]`:

```text
Kết quả mong muốn:
[Người dùng làm được gì, hoặc nhóm cần tìm ra điều gì?]

Yêu cầu liên quan:
[ID F-01/F-02... trong Product Specification, hoặc "không áp dụng"]

Tiêu chí chấp nhận:
1. [Điều có thể kiểm tra thứ nhất]
2. [Điều có thể kiểm tra thứ hai]

Link liên quan (nếu có):
[Figma, dữ liệu mẫu, nguồn tham khảo hoặc issue phụ thuộc]
```

**Ví dụ:** Summary là `Hiển thị nhân vật liên quan trên trang sự kiện`. Description:

```text
Kết quả mong muốn:
Người đọc một sự kiện có thể mở các nhân vật liên quan.

Yêu cầu liên quan:
F-03

Tiêu chí chấp nhận:
1. Trang sự kiện hiển thị nhân vật liên quan từ dữ liệu mẫu.
2. Chọn một nhân vật sẽ mở đúng trang chi tiết của người đó.
3. Sự kiện không có nhân vật liên quan không hiển thị link hỏng.

Link liên quan (nếu có):
Không áp dụng nếu chưa có bản thiết kế riêng.
```

Với **bug**, dùng cấu trúc ngắn dưới đây thay cho mô tả tính năng:

```text
Cách tái hiện:
1. [Mở trang nào, dùng dữ liệu nào?]
2. [Thao tác gây lỗi]

Kết quả hiện tại: [Điều đã xảy ra]
Kết quả mong đợi: [Điều đúng phải xảy ra]
Bằng chứng: [Ảnh/video hoặc link nếu có]
```

Ví dụ: “Timeline hiển thị năm 1054 trước năm 1010”; kết quả mong đợi là sự kiện được sắp đúng thứ tự. Với **research**, tiêu chí là bằng chứng và kết luận; ví dụ: “thử Knowledge Graph trên dữ liệu mẫu, ghi khó khăn và đề xuất giữ/giảm/hoãn”. Assignee, priority và trạng thái dùng các trường Jira, không gõ lại trong Description.

## 2. Branch

**Mẫu:** `loai/MA-ISSUE-ten-ngan`. `MA-ISSUE` là mã Jira thật; `ten-ngan` dùng chữ thường, không dấu, nối bằng `-`.

| Loại branch | Dùng khi | Ví dụ |
|---|---|---|
| `feature` | Thêm hoặc cải thiện chức năng người dùng. | `feature/IE104-123-related-people` |
| `fix` | Sửa lỗi đã phát hiện trong code hoặc dữ liệu. | `fix/IE104-124-timeline-order` |
| `docs` | Chỉ sửa tài liệu trong repository, như README hoặc hướng dẫn chạy. | `docs/IE104-125-update-readme` |
| `spike` | Thử một hướng kỹ thuật để trả lời câu hỏi trước khi chốt cách triển khai. | `spike/IE104-126-graph-prototype` |

Chỉ tạo branch khi issue cần sửa repository. Công việc nghiên cứu chỉ ghi kết luận trong Jira/[[Discovery]] thì không cần branch.

## 3. Commit

**Mẫu:** `loai: thay doi cu the (MA-ISSUE)`

| Loại commit | Dùng khi | Ví dụ |
|---|---|---|
| `feat` | Commit thêm hành vi hoặc chức năng. | `feat: show related people on event page (IE104-123)` |
| `fix` | Commit sửa một lỗi. | `fix: sort timeline events by year (IE104-124)` |
| `docs` | Commit chỉ thay đổi tài liệu. | `docs: clarify local setup (IE104-125)` |
| `chore` | Commit bảo trì cấu trúc hoặc công cụ, không đổi hành vi sản phẩm. | `chore: organize image assets (IE104-126)` |

Chọn loại commit theo **nội dung thay đổi**, không bắt buộc trùng tên loại branch. Ghi điều commit đã thay đổi; một issue có thể có nhiều commit. Chỉ thêm đoạn giải thích phía dưới khi tiêu đề chưa đủ rõ. Với chỉnh sửa rất nhỏ không thuộc issue nào, có thể bỏ mã issue.

## 4. Pull Request

Copy phần sau vào mô tả PR. Nếu mục nào không áp dụng, ghi ngắn `Không áp dụng`; đừng để trống khiến reviewer phải đoán.

```text
Jira issue: [link]

Thay đổi:
- [Đã thêm/sửa gì và vì sao?]

Kiểm tra:
- [Luồng đã chạy, trình duyệt/kích thước màn hình nếu liên quan, kết quả]

Bằng chứng (nếu có):
- [Ảnh trước/sau, link Figma hoặc dữ liệu kiểm tra]

Cần reviewer chú ý:
- [Rủi ro, giới hạn hoặc chỗ cần quyết định; nếu không có ghi "Không có"]
```

**Ví dụ mô tả PR** cho issue `IE104-123` (thay dữ liệu kiểm tra bằng kết quả thực tế):

```text
Jira issue: [URL của IE104-123]

Thay đổi:
- Hiển thị nhân vật liên quan trên trang sự kiện từ dữ liệu mẫu.
- Không tạo liên kết khi sự kiện không có nhân vật liên quan.

Kiểm tra:
- Chrome desktop: mở sự kiện có nhân vật, đi tới đúng trang chi tiết — đạt.
- Firefox desktop: thử cùng luồng và sự kiện không có nhân vật — đạt.
- Chrome DevTools 390 px: danh sách và trạng thái trống hiển thị đúng — đạt.

Bằng chứng:
- [Link ảnh chụp giao diện hoặc "Không áp dụng"]

Cần reviewer chú ý:
- Kiểm tra quan hệ trỏ tới ID nhân vật không tồn tại.
```

Reviewer xem: thay đổi có đúng Acceptance Criteria không; luồng liên quan có hỏng không; nội dung lịch sử/ảnh có nguồn không; code có dễ hiểu và tuân thủ giới hạn công nghệ không. Nếu phát hiện vấn đề, góp ý ngay trong PR để tác giả sửa; nếu đã đạt thì approve. Không yêu cầu lead review mọi PR.

Quy trình review, kiểm thử và điều kiện Done nằm ở [[Team Workflow]].

## 5. Đi hết một issue đầu tiên

Ví dụ dưới đây dùng **issue giả định `IE104-123`** để thành viên mới tập đúng thứ tự:

1. Mở [[Product Specification]] và đọc F-03. Trong Jira, xem issue `IE104-123` có kết quả mong muốn, ba Acceptance Criteria ở ví dụ trên và dữ liệu mẫu cần dùng. Nếu thiếu dữ liệu hoặc chưa rõ cách hiển thị trạng thái trống, hỏi nhóm và cập nhật issue trước khi nhận vào sprint.
2. Nhận issue, chuyển Jira sang **In Progress**. Tạo branch `feature/IE104-123-related-people` từ nhánh mặc định; code, tự kiểm tra và commit `feat: show related people on event page (IE104-123)`.
3. Push branch lên GitHub. Trong mục **Pull requests** của repository, tạo PR với nhánh mặc định làm đích và branch của mình làm nguồn. Dán mẫu ở mục 4, gắn link Jira, ghi **kết quả kiểm tra thật**, rồi gửi review cho một đồng đội. Chuyển Jira sang **In Review**.
4. Reviewer đối chiếu ba Acceptance Criteria, thử luồng và góp ý trên PR. Tác giả sửa rồi báo lại reviewer; nếu phải sửa đáng kể, chuyển issue về **In Progress** trong lúc sửa.
5. Sau khi reviewer approve, merge PR. Assignee kiểm tra lại trên nhánh mặc định và chuyển Jira sang **Done** khi đạt Definition of Done trong [[Team Workflow]]. Nếu phát hiện lỗi chặn sau merge, giữ issue ở **In Progress**, tạo thay đổi sửa lỗi qua một PR mới rồi kiểm tra lại.
6. Cuối sprint, demo phần đã chạy được. Phản hồi mới được ghi vào Jira; không sửa lại Acceptance Criteria của issue đã Done để che thay đổi phạm vi.
