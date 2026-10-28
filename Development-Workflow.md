## 1. Git Workflow — Quy định hiện hành

**Điều kiện Bắt đầu:** có Jira issue đủ rõ → tạo branch từ nhánh mặc định → thay đổi và tự kiểm tra → commit, push → mở PR → đồng đội review → merge → kiểm tra trên nhánh mặc định → cập nhật Jira. Với việc không sửa repository, chỉ cần gắn kết quả trong Jira theo [[Team Workflow]].

`IE104-123` trong các ví dụ là mã giả định; dùng mã Jira thật trong tình huống thực tế.

### Branch

**Mẫu:** `loai/MA-ISSUE-ten-ngan`. `MA-ISSUE` là mã Jira thật; `ten-ngan` dùng chữ thường, không dấu, nối bằng `-`.

| Loại branch | Dùng khi | Ví dụ |
|---|---|---|
| `feature` | Thêm hoặc cải thiện chức năng người dùng. | `feature/IE104-123-related-people` |
| `fix` | Sửa lỗi đã phát hiện trong code hoặc dữ liệu. | `fix/IE104-124-timeline-order` |
| `docs` | Chỉ sửa tài liệu trong repository, như README hoặc hướng dẫn chạy. | `docs/IE104-125-update-readme` |
| `spike` | Thử một hướng kỹ thuật để trả lời câu hỏi trước khi chốt cách triển khai. | `spike/IE104-126-graph-prototype` |

Chỉ tạo branch khi issue cần sửa repository. Công việc nghiên cứu chỉ ghi kết luận trong Jira/[[Discovery Report]] thì không cần branch.

### Commit

**Mẫu:** `loai: thay doi cu the (MA-ISSUE)`

| Loại commit | Dùng khi | Ví dụ |
|---|---|---|
| `feat` | Commit thêm hành vi hoặc chức năng. | `feat: show related people on event page (IE104-123)` |
| `fix` | Commit sửa một lỗi. | `fix: sort timeline events by year (IE104-124)` |
| `docs` | Commit chỉ thay đổi tài liệu. | `docs: clarify local setup (IE104-125)` |
| `chore` | Commit bảo trì cấu trúc hoặc công cụ, không đổi hành vi sản phẩm. | `chore: organize image assets (IE104-126)` |

Chọn loại commit theo **nội dung thay đổi**, không bắt buộc trùng tên loại branch. Ghi điều commit đã thay đổi; một issue có thể có nhiều commit. Chỉ thêm đoạn giải thích phía dưới khi tiêu đề chưa đủ rõ. Với chỉnh sửa rất nhỏ không thuộc issue nào, có thể bỏ mã issue.

### Pull Request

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

### Luồng review và merge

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

### Checklist ví dụ — IE104-123

*Giả định issue F-03: hiển thị nhân vật liên quan trên trang sự kiện. Đây là cách làm mẫu, không phải kết quả đã thực hiện.*

- [ ] **Trước khi code:** issue có Acceptance Criteria cho trường hợp có nhân vật liên quan và trường hợp không có; dữ liệu mẫu đủ để thử.
- [ ] **Khi làm:** tạo `feature/IE104-123-related-people` từ nhánh mặc định; commit thay đổi với mã issue.
- [ ] **Trước PR:** tự thử đúng các trường hợp trên theo mức kiểm tra mặc định; kiểm tra ID quan hệ không hợp lệ và nguồn dữ liệu liên quan.
- [ ] **Khi mở PR:** gắn link issue, mô tả thay đổi, ghi kết quả kiểm tra thật và ảnh giao diện nếu cần; chuyển Jira sang **In Review**.
- [ ] **Trước merge:** một đồng đội review và approve; góp ý đã xử lý, các kiểm tra bắt buộc đạt.
- [ ] **Sau merge:** kiểm tra lại trên nhánh mặc định; chỉ chuyển Jira sang **Done** khi đạt Definition of Done trong [[Team Workflow]].

---

## 2. Coding Standards — Phần bổ sung

> **Trạng thái:** Đề xuất bổ sung; không thay đổi các quy định Branch, Commit hoặc PR ở Mục 1.

### 2.1. Nguyên tắc chung

- Viết mã nguồn rõ ràng, có phạm vi thay đổi phù hợp Jira issue.
- Sử dụng HTML5, CSS3, Vanilla JavaScript (ES Modules); không thêm framework/thư viện nằm ngoài phạm vi môn học.
- Chia trách nhiệm giữa `core/`, `features/`, `engine/` và `pages/`; không gộp tải dữ liệu, logic chức năng và dựng giao diện vào một module.
- Không hardcode nội dung lịch sử trong HTML hoặc renderer khi nội dung thuộc repository JSON.
- Không thay đổi cấu trúc JSON, API Contract hoặc Design Tokens đã chốt khi chưa thảo luận với thành viên phụ trách.
- Không commit secrets, dữ liệu nhạy cảm, file tạm hoặc build artifacts không cần thiết.

### 2.2. Định dạng và đặt tên

| Đối tượng | Quy ước đề xuất | Ví dụ |
|---|---|---|
| Encoding | UTF-8 | — |
| Thụt đầu dòng | 2 dấu cách | Không dùng tab để indent |
| Ký tự xuống dòng | LF, có newline cuối file | — |
| Tên biến/hàm JavaScript | `camelCase` | `loadCatalog`, `eventList` |
| Hằng số bất biến dùng chung | `UPPER_SNAKE_CASE` khi phù hợp | `DATA_BASE_URL` |
| Tên file JavaScript/CSS | `kebab-case` | `content-loader.js` |
| CSS class | `kebab-case`, ưu tiên `vk-` khi phù hợp | `.vk-timeline-item` |
| HTML ID | `kebab-case` | `article-container` |
| Resource ID | Prefix + 4 chữ số, không dấu `-` | `evt0001`, `src0001` |

Các quy tắc định dạng máy đọc được có thể cấu hình bằng `.editorconfig` tại repository `web`. **Không lưu `.editorconfig` trong GitHub Wiki**, vì trình soạn thảo cần đọc file ngay trong cây mã nguồn.

### 2.3. HTML

- Mỗi tài liệu HTML có `<!doctype html>`, `lang="vi"`, UTF-8, viewport và `<title>` rõ nghĩa.
- Dùng phần tử semantic: `header`, `nav`, `main`, `section`, `article`, `footer` đúng mục đích.
- Dùng liên kết `<a>` cho điều hướng, `<button>` cho hành động; không tạo click handler trên phần tử không tương tác khi có lựa chọn HTML phù hợp.
- Ảnh có mô tả `alt` thích hợp; ảnh thuần trang trí có thể dùng `alt=""`.
- Đảm bảo phần tử tương tác sử dụng được bằng bàn phím và có chỉ báo focus.

### 2.4. CSS

- Dùng `css/token.css` làm nguồn Design Tokens đang được triển khai; sử dụng `var(--vk-*)` thay vì rải màu, typography, spacing riêng nếu đã có token.
- `reset.css` chuẩn hóa mặc định; `base.css` giữ quy tắc chung; `typography.css` quản lý chữ; `layout.css` quản lý bố cục chung.
- CSS riêng thuộc `css/components/`, `css/pages/` hoặc `css/engine/` theo trách nhiệm.
- Hạn chế `!important`, selector quá rộng, hoặc các giá trị kích thước cố định gây tràn ngang.
- Tôn trọng `prefers-reduced-motion` và kiểm tra tương phản, keyboard focus khi triển khai giao diện.

```css
.vk-card {
  background: var(--vk-surface);
  color: var(--vk-text);
  border: 1px solid var(--vk-border);
}
```

### 2.5. JavaScript

- Sử dụng `import` / `export`; ưu tiên `const`, dùng `let` khi cần, tránh `var` trong code mới.
- `js/core/`: logic dùng chung và truy xuất dữ liệu; `js/features/`: chức năng; `js/engine/`: renderer; `js/pages/`: khởi tạo và điều phối trang.
- Kiểm tra `response.ok` khi `fetch()`; xử lý trường hợp lỗi mạng, file không tồn tại và JSON sai cú pháp theo trách nhiệm của module.
- Page Controller cần hiển thị loading, empty hoặc error state phù hợp.
- Tránh chèn dữ liệu chưa được tin cậy bằng `innerHTML`; ưu tiên `textContent` và DOM APIs.
- Không tự suy ra `art0001` từ `evt0001` bằng cách ghép phần số ID; dùng tham chiếu nội dung đã được chốt trong [[Technical-Design]].

```js
export function renderTitle(container, title) {
  if (!(container instanceof Element)) {
    throw new TypeError("Container không hợp lệ");
  }

  const heading = document.createElement("h2");
  heading.textContent = title;
  container.replaceChildren(heading);
}
```

### 2.6. JSON và nguồn lịch sử

- Resource ID theo quy tắc `evt`, `per`, `ppl`, `plc`, `cul`, `art`, `sty`, `tml`, `src`, `img`, `map` + bốn chữ số.
- JSON có nội dung phải đúng cú pháp, tuân thủ Schema tương ứng và có ID duy nhất.
- Kiểm tra `periodId`, `sourceIds`, `relatedIds`, `articleId` nếu tồn tại; không để tham chiếu đến tài nguyên không có thật.
- Dẫn nguồn lịch sử đúng bản ghi và kiểm chứng trước khi đưa vào bản phát hành.
- `catalog.json` là chỉ mục tìm kiếm/khám phá, không phải nguồn lưu toàn bộ bài viết.

---

## 3. Code Review Guidelines — Phần bổ sung

> **Nguồn quy trình chính:** Mục 1 của trang này. Những hướng dẫn dưới đây giúp reviewer thực hiện quy trình nhất quán, không thay thế điều kiện merge và mức kiểm tra mặc định đã chốt.

### 3.1. Người tạo PR (Author)

- Tự đọc `Files changed` trước khi yêu cầu review.
- Đối chiếu Acceptance Criteria trong Jira; thử luồng thành công, trạng thái trống/lỗi liên quan.
- Điền đủ năm mục PR: `Jira issue`, `Thay đổi`, `Kiểm tra`, `Bằng chứng`, `Cần reviewer chú ý`.
- Ghi chính xác những gì đã chạy, trình duyệt/viewport nào đã kiểm tra và kết quả thực tế.
- Phản hồi theo từng review thread, sửa và push lại khi có yêu cầu.

### 3.2. Người review (Reviewer)

| Nhóm kiểm tra | Câu hỏi cần trả lời |
|---|---|
| Scope | Thay đổi có đúng Issue và Acceptance Criteria không? |
| Code quality | Đặt tên rõ, trách nhiệm module đúng, không tạo logic trùng lặp? |
| Integration | `import`/`export`, đường dẫn, API Contract và dữ liệu có nhất quán? |
| HTML/CSS | Semantic HTML, token, cascade, responsive, focus và reduced motion có phù hợp? |
| JavaScript | Có xử lý input không hợp lệ, `fetch()` lỗi, loading/empty/error khi cần? |
| Data & content | JSON/ID/tham chiếu có hợp lệ; nguồn lịch sử, ảnh/media có được xác minh? |
| Security | Có lộ secret hoặc đưa dữ liệu chưa tin cậy vào DOM nguy hiểm? |
| Testing | Có bằng chứng thực tế theo mức kiểm tra mặc định ở Mục 1? |

Chỉ đánh giá tiêu chí liên quan đến phạm vi PR. Với mục không áp dụng, ghi rõ `Không áp dụng` thay vì yêu cầu kiểm thử không cần thiết.

### 3.3. Góp ý cụ thể và mức độ

| Mức độ | Ý nghĩa | Cách xử lý |
|---|---|---|
| **Blocker** | Lỗi ngăn tích hợp hoặc gây rủi ro nghiêm trọng | Phải sửa trước merge |
| **Major** | Lỗi chức năng, dữ liệu hoặc kiến trúc quan trọng | Phải sửa hoặc có quyết định rõ ràng được nhóm chấp nhận |
| **Minor** | Vấn đề nhỏ, không làm sai hành vi chính | Sửa trong PR hoặc theo dõi riêng nếu nhóm chấp thuận |
| **Suggestion** | Đề xuất cải thiện | Không mặc nhiên chặn merge |

Mỗi review comment nên có **vị trí → vấn đề → tác động → đề nghị xử lý**.

Ví dụ:

> `content-loader.js` chưa kiểm tra `response.ok`. Nếu server trả 404, `response.json()` có thể cố parse trang lỗi. Đề nghị kiểm tra HTTP status trước khi parse và đưa lỗi về Page Controller.

### 3.4. Kết quả review

- **Comment:** Góp ý hoặc trao đổi; **không** đồng nghĩa với chấp thuận.
- **Approve:** Đã kiểm tra và chấp thuận theo Acceptance Criteria.
- **Request changes:** Có vấn đề cần giải quyết trước khi merge.

Sau khi sửa, author báo lại trong PR để reviewer kiểm tra phần thay đổi mới. Chỉ merge khi đáp ứng **đúng điều kiện ở Mục 1**.

### 3.5. Bằng chứng kiểm thử

Có thể sử dụng:

- Ảnh desktop/mobile hoặc video ngắn khi thay đổi giao diện.
- Kết quả DevTools Console/Network khi kiểm tra lỗi import, HTTP 404.
- Log chạy script/CI khi kiểm tra JSON hoặc JavaScript.
- Danh sách tình huống đã thử và kết quả Pass/Fail/Blocked, kèm môi trường.
- Dẫn chứng nguồn lịch sử và các quan hệ dữ liệu được thay đổi.

Không ghi “đạt” khi chưa chạy thử. Kết quả chi tiết và cách quản lý lỗi xem [[Testing and QA]].

---

## 4. Tài liệu liên quan

- [[Team Workflow]] — Vai trò nhóm, trạng thái công việc và Definition of Done.
- [[Technical-Design]] — Kiến trúc frontend, Data Model, API Contract.
- [[Testing and QA]] — Test cases, kiểm thử và bằng chứng QA.
- [[Discovery Report]] — Kết quả nghiên cứu và xác minh giả thuyết sản phẩm.

**Ghi chú cập nhật:** Mục 1 giữ nguyên quy ước Git/PR hiện hành; Mục 2–3 là phần bổ sung cần team review. Nếu nhóm sửa quy trình Git, chỉnh trực tiếp Mục 1 sau khi ghi nhận quyết định, không tạo hai bộ quy định song song.
