
**Điều kiện Bắt đầu:** có Jira issue đủ rõ → tạo branch từ nhánh mặc định → thay đổi và tự kiểm tra → commit, push → mở PR → đồng đội review → merge → kiểm tra trên nhánh mặc định → cập nhật Jira. Với việc không sửa repository, chỉ cần gắn kết quả trong Jira theo [[Team Workflow]].

`IE104-123` trong các ví dụ là mã giả định; dùng mã Jira thật trong tình huống thực tế.

## Branch

**Mẫu:** `loai/MA-ISSUE-ten-ngan`. `MA-ISSUE` là mã Jira thật; `ten-ngan` dùng chữ thường, không dấu, nối bằng `-`.

| Loại branch | Dùng khi | Ví dụ |
|---|---|---|
| `feature` | Thêm hoặc cải thiện chức năng người dùng. | `feature/IE104-123-related-people` |
| `fix` | Sửa lỗi đã phát hiện trong code hoặc dữ liệu. | `fix/IE104-124-timeline-order` |
| `docs` | Chỉ sửa tài liệu trong repository, như README hoặc hướng dẫn chạy. | `docs/IE104-125-update-readme` |
| `spike` | Thử một hướng kỹ thuật để trả lời câu hỏi trước khi chốt cách triển khai. | `spike/IE104-126-graph-prototype` |

Chỉ tạo branch khi issue cần sửa repository. Công việc nghiên cứu chỉ ghi kết luận trong Jira/[[Discovery Report]] thì không cần branch.

## Commit

**Mẫu:** `loai: thay doi cu the (MA-ISSUE)`

| Loại commit | Dùng khi | Ví dụ |
|---|---|---|
| `feat` | Commit thêm hành vi hoặc chức năng. | `feat: show related people on event page (IE104-123)` |
| `fix` | Commit sửa một lỗi. | `fix: sort timeline events by year (IE104-124)` |
| `docs` | Commit chỉ thay đổi tài liệu. | `docs: clarify local setup (IE104-125)` |
| `chore` | Commit bảo trì cấu trúc hoặc công cụ, không đổi hành vi sản phẩm. | `chore: organize image assets (IE104-126)` |

Chọn loại commit theo **nội dung thay đổi**, không bắt buộc trùng tên loại branch. Ghi điều commit đã thay đổi; một issue có thể có nhiều commit. Chỉ thêm đoạn giải thích phía dưới khi tiêu đề chưa đủ rõ. Với chỉnh sửa rất nhỏ không thuộc issue nào, có thể bỏ mã issue.

## Pull Request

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


## Luồng review và merge

```mermaid
flowchart TD
    A[Issue Jira đủ rõ] --> B[Tạo branch từ nhánh mặc định]
    B --> C[Sửa và tự kiểm tra]
    C --> D[Commit, push, mở PR]
    D --> E{Đồng đội review}
    E -- Cần sửa --> C
    E -- Approve và kiểm tra đạt --> F[Merge PR]
    F --> G[Kiểm tra trên nhánh mặc định]
    G --> H{Đạt Definition of Done?}
    H -- Có --> I[Chuyển Jira sang Done]
    H -- Có lỗi chặn --> B
```

**Điều kiện merge:** một đồng đội khác tác giả review theo Acceptance Criteria, thử hành vi bị ảnh hưởng và xem nguồn dữ kiện/media. Tác giả xử lý góp ý; reviewer đồng ý và các kiểm tra bắt buộc đạt thì mới merge. Không push trực tiếp vào nhánh mặc định.

**Mức kiểm tra mặc định:**

- Giao diện/luồng chính: thử trường hợp thành công và trạng thái trống/lỗi liên quan trên Chrome, Firefox desktop; xem bố cục mobile ở 390 px bằng Chrome DevTools.
- Dữ liệu: kiểm tra link và nguồn của bản ghi vừa sửa.
- Ghi kết quả **thực tế** trong PR. Nếu repository có kiểm tra tự động, PR phải chạy đạt trước merge. Các tình huống chung nằm ở [[Testing and QA]].

Nếu phát hiện lỗi chặn sau merge, giữ issue ở **In Progress** và sửa bằng PR mới. Điều kiện Done nằm ở [[Team Workflow]].

## Checklist ví dụ — IE104-123

*Giả định issue F-03: hiển thị nhân vật liên quan trên trang sự kiện. Đây là cách làm mẫu, không phải kết quả đã thực hiện.*

- [ ] **Trước khi code:** issue có Acceptance Criteria cho trường hợp có nhân vật liên quan và trường hợp không có; dữ liệu mẫu đủ để thử.
- [ ] **Khi làm:** tạo `feature/IE104-123-related-people` từ nhánh mặc định; commit thay đổi với mã issue.
- [ ] **Trước PR:** tự thử đúng các trường hợp trên theo mức kiểm tra mặc định; kiểm tra ID quan hệ không hợp lệ và nguồn dữ liệu liên quan.
- [ ] **Khi mở PR:** gắn link issue, mô tả thay đổi, ghi kết quả kiểm tra thật và ảnh giao diện nếu cần; chuyển Jira sang **In Review**.
- [ ] **Trước merge:** một đồng đội review và approve; góp ý đã xử lý, các kiểm tra bắt buộc đạt.
- [ ] **Sau merge:** kiểm tra lại trên nhánh mặc định; chỉ chuyển Jira sang **Done** khi đạt Definition of Done trong [[Team Workflow]].

