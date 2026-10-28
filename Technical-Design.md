## 1. Mục tiêu, phạm vi và nguyên tắc

Việt Ký là website khám phá lịch sử, văn hóa Việt Nam theo hướng **Vietnamese Heritage · Editorial · Archival**. MVP dùng **HTML/CSS/Vanilla JavaScript**, dữ liệu JSON tĩnh; **không yêu cầu backend hay database**. Phạm vi dữ liệu lịch sử baseline: **968–1400**. Timeline, Detail, Search và nội dung liên quan là luồng ưu tiên; Map, Quiz, Story/Knowledge Graph là phần mở rộng theo tiến độ.

**Nguyên tắc:**

1. **Data-driven:** Nội dung đến từ JSON, không viết cứng từng sự kiện trong HTML/JS Renderer.
2. **Separation of concerns:** Page Controller điều phối; Core truy xuất; Features xử lý tính năng; Engine render.
3. **Single source of truth:** Entity/Article/Source là dữ liệu gốc; Catalog chỉ là chỉ mục.
4. **Deterministic IDs:** Phân giải file theo prefix và ID; **không dùng `registry.json`**.
5. **Graceful degradation:** Không có Article thì xử lý phù hợp, file lỗi không khiến trang trắng không lời giải thích.
6. **Source transparency:** Nội dung lịch sử phải có nguồn phù hợp và được kiểm chứng trước khi xuất bản.
7. **Native-first:** Không dùng thư viện ngoài giới hạn môn học.

## 2. Frontend Architecture

### 2.1. Các lớp kiến trúc

```text
USER
  │
  ▼
HTML PAGE (index.html | pages/*.html)
  │
  ▼
PAGE CONTROLLER (js/pages/*)
  ├──────────────────┐
  ▼                  ▼
DATA ACCESS       FEATURE LOGIC (js/features/*)
(js/core/*)          │
  │                  │
  ▼                  │
JSON CONTENT ────────┘
  │
  ▼
RENDERER (js/engine/* hoặc feature renderer)
  │
  ▼
DOM + CSS → USER
```

| Layer | Đường dẫn | Trách nhiệm | Không nên làm |
|---|---|---|---|
| Page | `js/pages/` | Khởi tạo, đọc URL, quản lý trạng thái trang | Hardcode data, tích hợp mọi logic vào một file |
| Core | `js/core/` | Phân giải ID, nạp/kiểm tra JSON, dịch vụ dùng chung | Render trực tiếp DOM của tính năng |
| Features | `js/features/` | Timeline, Search, Related Content | Tự viết lại cơ chế tải JSON |
| Engine | `js/engine/` | Article/Story/Landing render từ dữ liệu | Tự làm nguồn dữ liệu lịch sử |
| Data | `data/`, `schemas/` | Entity/Article/Source/Catalog và quy tắc | Chứa logic giao diện |
| Style | `css/` | Token, layout, component/page styles | Chứa dữ liệu lịch sử |

### 2.2. Các trang và luồng điều hướng

- `index.html`: giới thiệu, điểm bắt đầu hành trình, nội dung nổi bật.
- `pages/timeline.html`: liệt kê/lọc sự kiện theo thời gian.
- `pages/detail.html?id=<resource-id>`: hiển thị Entity và Article nếu có.
- `pages/search.html`: tìm kiếm Catalog và điều hướng đến Detail.
- Explore/Map/Quiz: phát triển sau theo phạm vi được duyệt.

**Luồng từ Timeline đến Detail:**

```text
Người dùng mở pages/timeline.html
  → js/pages/timeline.js
  → loadCatalog()
  → data/catalog.json
  → lọc record type=event
  → renderTimeline(container, events)
  → click một event: detail.html?id=evt0001
  → js/pages/detail.js đọc query param
  → loadContent('evt0001')
      ↳ resolveId('evt0001') → data/evt/evt0001.json
  → Entity Object
  → nếu Entity có articleId: loadContent(articleId)
  → renderArticle(container, entity, article)
  → người dùng đọc nội dung
```

**Không** tải toàn bộ Article ngay khi mở Timeline; ưu tiên tải dữ liệu khi cần.

### 2.3. URL và đường dẫn

- Trang gốc `index.html` và `pages/*.html` có cách viết đường dẫn HTML tương đối khác nhau.
- Module Core nên tạo URL dữ liệu theo chính `import.meta.url` để không phụ thuộc vị trí của trang gọi.

```js
// Ví dụ thiết kế bên trong js/core/id-resolver.js
const DATA_BASE_URL = new URL("../../data/", import.meta.url);
```

Ví dụ này **chưa phải triển khai đầy đủ**. HTML và các module cần được kiểm thử qua HTTP server; không dựa trên `file://`.

### 2.4. Thiết kế UI và styling

Nguồn Design Tokens đã có nội dung là `css/token.css`. CSS nền tảng theo các file `reset.css`, `base.css`, `typography.css`, `layout.css`; CSS component/trang tách biệt. Mọi hiệu ứng cần chú ý keyboard/focus và `prefers-reduced-motion`. Chi tiết quy tắc code nằm ở [[Development-Workflow]].

### 2.5. Landing/Story Engine — thiết kế mở rộng

Landing Engine dự kiến phục vụ **nhiều loại nội dung** (thời kỳ, sự kiện, nhân vật, địa danh, văn hóa), không chỉ thời kỳ. Article và Story được tách biệt:

- **Entity:** định danh, tóm tắt, quan hệ.
- **Article:** thông tin đọc theo section, bối cảnh/kết quả/nguồn.
- **Story:** scene, hiệu ứng, lời dẫn, trạng thái bản đồ theo hành trình kể chuyện.
- **Assets/Maps:** SVG/ảnh và tài nguyên minh họa theo ID.

Đây là hướng kiến trúc mở rộng; **không phải điều kiện để hoàn thành luồng MVP Timeline → Detail**.

## 3. Module API Contract (Proposed v1)

### 3.1. Mục đích và nguyên tắc chung

Contract quy định **export / input / output / lỗi / trách nhiệm** để các thành viên code song song. Bảng bên dưới là **đề xuất cần thống nhất với nhóm**, không khẳng định các module đang hoạt động trên `main`.

| Module | Export đề xuất | Input | Output | Trách nhiệm |
|---|---|---|---|---|
| `js/core/id-resolver.js` | `resolveId(id)` | `string` | `URL` | Xác định file từ ID |
| `js/core/content-loader.js` | `loadContent(id)` | `string` | `Promise<object>` | Tải/parse/kiểm tra JSON |
| `js/core/catalog-loader.js` | `loadCatalog()` | — | `Promise<Array>` | Tải chỉ mục Catalog |
| `js/features/timeline.js` | `renderTimeline(container, events)` | `Element`, `Array` | `void` | Render danh sách sự kiện |
| `js/features/search.js` | `searchCatalog(query, records)` | `string`, `Array` | `Array` | Lọc/tìm dữ liệu |
| `js/engine/article-renderer.js` | `renderArticle(container, entity, article)` | `Element`, objects | `void` | Render bài viết chi tiết |

### 3.2. ID Resolver

**Input:** `resolveId("evt0001")`. **Output:** đối tượng `URL` đến `data/evt/evt0001.json`.

- Kiểm tra đầu vào là chuỗi và đúng prefix + 4 chữ số.
- Prefix không hỗ trợ → ném lỗi rõ ràng.
- Không tải JSON (`fetch`), không parse, không thao tác DOM.
- Không suy ra URL ảnh/SVG như JSON nếu resource đó dùng quy ước asset riêng.

**Giải pháp đường dẫn:** định nghĩa bảng prefix → thư mục tường minh, dùng `new URL(..., import.meta.url)`. Không xây registry JSON.

### 3.3. Content Loader

**Input:** `loadContent("evt0001")`. **Output:** `Promise<object>` chứa Resource tương ứng.

- Dùng Resolver tìm URL, `fetch` và kiểm tra `response.ok`.
- Parse JSON; kiểm tra ID nhận được khớp ID yêu cầu, khi Resource có trường `id`.
- Lỗi định dạng, HTTP, parse hoặc ID mismatch → Promise reject có thông báo hữu ích.
- Không tự tạo HTML hay tự thay thế nội dung không tải được bằng dữ liệu giả.

### 3.4. Catalog Loader

**Input:** `loadCatalog()`. **Output:** `Promise<Array<CatalogRecord>>`.

- Chỉ tải chỉ mục từ `data/catalog.json`, kiểm tra dữ liệu là mảng.
- Không tự render Timeline/Search; không tải đồng loạt bài viết dài.
- Khi chưa có dữ liệu, `[]` là một Catalog hợp lệ; UI phải có Empty State.

### 3.5. Timeline Renderer

`renderTimeline(container, events)` nhận mảng Event Record được Page Controller chuẩn bị. Renderer xử lý DOM, có thể sắp xếp trên bản sao (`[...events].sort(...)`) để không sửa mảng đầu vào; liên kết chi tiết theo ID. Không tự hardcode nội dung và không tự tìm đường dẫn JSON.

### 3.6. Article Renderer

`renderArticle(container, entity, article)` dùng Entity để hiển thị tiêu đề/tóm tắt; nếu có Article sẽ dựng sections. Trạng thái chưa có Article phải được Page Controller/Renderer thống nhất: không tạo URL từ suy đoán số ID. Nội dung văn bản ưu tiên `textContent`; nếu hỗ trợ Markdown/rich text về sau phải thiết kế quy tắc xử lý an toàn.

### 3.7. Search Engine

`searchCatalog(query, records)` nhận chuỗi tìm và Catalog, trả về mảng record phù hợp. Không thao tác DOM, không điều hướng, không sửa mảng nguồn. Quy tắc chuẩn hóa tiếng Việt, xếp hạng và lọc nâng cao sẽ được chốt riêng trước khi triển khai.

### 3.8. Error Handling / Loading Contract

```text
Idle → Loading → Success → Render
               ├→ Empty → Empty State
               └→ Error → Error State
```

- Core trả dữ liệu hoặc ném lỗi; Page Controller chịu trách nhiệm phản hồi trên giao diện.
- Không để exception không được xử lý khiến cả trang trắng.
- Ghi lỗi hữu ích cho developer nhưng thông báo cho người dùng phải dễ hiểu.

### 3.9. Quy trình thay đổi Contract

1. Ghi thay đổi đề xuất và lý do trong Jira/PR.
2. Xác định module và thành viên bị ảnh hưởng.
3. Thống nhất tên export, input/output, error behavior trước khi đổi code.
4. Cập nhật trang này và kiểm thử tích hợp ở cùng đợt thay đổi.
5. Chỉ đổi trạng thái tài liệu thành `Approved` khi nhóm đã xác nhận.

## 4. Data Model

### 4.1. Content Repository

Dữ liệu lưu theo từng loại Resource; mỗi Resource JSON có file riêng. Ví dụ:

```text
data/
├── evt/evt0001.json
├── per/per0001.json
├── ppl/ppl0001.json
├── plc/plc0001.json
├── cul/cul0001.json
├── art/art0001.json
├── src/src0001.json
└── catalog.json
```

Có thể có thêm các loại `sty`, `tml` và tài nguyên `img`, `map` theo nhu cầu. Không dùng `registry.json`; Catalog chỉ phục vụ khám phá, tìm kiếm hoặc hiển thị danh sách.

### 4.2. Resource ID

Định dạng chuẩn: `<prefix><4 chữ số>`, không dấu gạch nối.

| Prefix | Nội dung | Ví dụ |
|---|---|---|
| `evt` | Event | `evt0001` |
| `per` | Period | `per0001` |
| `ppl` | Person | `ppl0001` |
| `plc` | Place | `plc0001` |
| `cul` | Culture | `cul0001` |
| `art` | Article | `art0001` |
| `sty` | Story | `sty0001` |
| `tml` | Timeline | `tml0001` |
| `src` | Source | `src0001` |
| `img` | Image | `img0001` |
| `map` | Map | `map0001` |

**Ràng buộc:** ID duy nhất; prefix khớp loại; tên file/ID thống nhất; các tham chiếu trỏ đến Resource thực sự tồn tại. Với media, cần quy tắc asset path phù hợp, không ép tất cả thành `.json`.

### 4.3. Entity (bản cấu trúc đề xuất)

Entity chứa danh tính và thông tin tóm tắt của thời kỳ/sự kiện/nhân vật/địa danh/văn hóa.

| Field | Kiểu | Vai trò |
|---|---|---|
| `id` | string | ID độc nhất (`evt0001`…) |
| `type` | string | `event`, `period`, `person`, `place`, `culture` |
| `title` | string | Tiêu đề |
| `year` | integer/null | Mốc năm nếu phù hợp với loại nội dung |
| `periodId` | string/null | Tham chiếu thời kỳ, nếu có |
| `summary` | string | Tóm tắt ngắn |
| `articleId` | string/null | **Đề xuất** liên kết bài viết chi tiết |
| `sourceIds` | string[] | Các nguồn liên quan |
| `relatedIds` | string[] | Các Resource liên quan |

**Ví dụ kỹ thuật chưa được duyệt xuất bản** (source IDs để trống nhằm tránh bịa nguồn):

```json
{
  "id": "evt0001",
  "type": "event",
  "title": "Đinh Bộ Lĩnh lên ngôi hoàng đế",
  "year": 968,
  "periodId": null,
  "summary": "Năm 968, Đinh Bộ Lĩnh lên ngôi hoàng đế và đặt quốc hiệu Đại Cồ Việt.",
  "articleId": null,
  "sourceIds": [],
  "relatedIds": []
}
```

**Không dùng ví dụ này như nội dung chính thức:** bản xuất bản cần nguồn được kiểm chứng. `articleId` là phần mở rộng đề xuất, phải thống nhất trước khi đưa vào Schema. Các loại nội dung không phù hợp với `year` đơn lẻ có thể cần trường đặc thù và Schema bổ sung.

### 4.4. Article

Article chứa nội dung đọc chi tiết, tách khỏi Entity để Timeline/Search không phải tải bài viết dài.

```json
{
  "id": "art0001",
  "entityId": "evt0001",
  "title": "Đinh Bộ Lĩnh lên ngôi hoàng đế",
  "context": "Bối cảnh đã được biên soạn và kiểm chứng...",
  "sections": [
    {
      "heading": "Bối cảnh",
      "body": "Nội dung đã được kiểm chứng nguồn..."
    }
  ],
  "sourceIds": []
}
```

Các chuỗi `context` và `sections.body` nêu trên **chỉ là placeholder kỹ thuật**. Sơ đồ quan hệ đề xuất: `Entity.articleId → Article.id`, `Article.entityId → Entity.id`, cần kiểm tra nhất quán cả hai chiều khi cùng tồn tại.

### 4.5. Source

Source đại diện cho tài liệu tham khảo có khả năng truy xuất. Trường tối thiểu đề xuất: `id`, `title`, `citation`; tùy loại có `author`, `publisher`, `publicationYear`, `url`.

- Không tạo Source giả cho đủ trường dữ liệu.
- Không coi JSON hợp lệ là bằng chứng lịch sử chính xác.
- Nhận định quan trọng phải đối chiếu nguồn phù hợp, có thông tin xuất bản/truy xuất khi sẵn có.

### 4.6. Story và Media

- **Story (`sty`)**: cấu hình `scenes`, lời dẫn, effect và trạng thái tương tác/bản đồ. Đây là lớp trình bày riêng, không thay thế Article.
- **Media (`img`, `map`)**: có thể là ảnh WebP/PNG/SVG và metadata riêng; phải có quy tắc xác định đường dẫn, bản quyền, credit/alt hợp lý.
- Landing Engine dùng renderer/scene tái sử dụng cho nhiều loại nội dung; không giới hạn chỉ thời kỳ.

### 4.7. Catalog

`data/catalog.json` là mảng record tóm tắt để Homepage/Timeline/Search sử dụng.

```json
[
  {
    "id": "evt0001",
    "type": "event",
    "title": "Đinh Bộ Lĩnh lên ngôi hoàng đế",
    "year": 968,
    "periodId": null,
    "summary": "Sự kiện lịch sử năm 968"
  }
]
```

**Quy tắc:** Catalog không giữ toàn bộ Article. Khi triển khai `scripts/build-catalog.js`, nên sinh Catalog từ Entity đã được validate để tránh cập nhật trùng ở hai nơi. Trong MVP có thể dùng Catalog mẫu thủ công được kiểm soát, nhưng phải đảm bảo bản ghi khớp với Entity nguồn.

### 4.8. JSON Schema và kiểm tra tham chiếu

| File | Trách nhiệm |
|---|---|
| `schemas/entity.schema.json` | Kiểu dữ liệu và trường bắt buộc Entity |
| `schemas/article.schema.json` | Cấu trúc Article/sections |
| `schemas/source.schema.json` | Cấu trúc Source |
| `schemas/story.schema.json` | Cấu trúc Story khi triển khai |
| `schemas/timeline.schema.json` | Cấu trúc Timeline khi triển khai |
| `scripts/validate-content.js` | Kiểm tra nội dung và tính toàn vẹn liên kết |
| `scripts/build-catalog.js` | Sinh chỉ mục Catalog khi triển khai |

JSON Schema hỗ trợ kiểm tra định dạng nhưng **không tự kiểm tra tất cả file được tham chiếu có tồn tại hay không**; cần script validation riêng cho ID uniqueness, references, ID/type mismatch và sự nhất quán Catalog. Những file 0 byte là placeholder, **không phải JSON hợp lệ**; CI giai đoạn đầu có thể nhận diện và báo chúng là chưa triển khai, nhưng không được coi chúng là nội dung đã xuất bản.

### 4.9. Quy trình xuất bản nội dung

```text
Chọn nội dung
   ↓
Tìm và đối chiếu nguồn
   ↓
Biên soạn + kiểm chứng
   ↓
Tạo/cập nhật Entity, Article, Source
   ↓
Schema Validation + Reference Validation
   ↓
Review nội dung và PR
   ↓
Sinh/cập nhật Catalog
   ↓
Publish/Deploy
```

Các quyết định biên tập phải phân biệt thông tin chắc chắn, tranh luận và diễn giải; không xuất bản nội dung chỉ vì script validation báo Pass.

## 5. Kiểm thử và tiêu chí chấp nhận kiến trúc

- Timeline dùng Catalog, không hardcode các event; mở được Detail qua ID.
- Resolver tạo URL đúng từ prefix; Loader xử lý 404/JSON lỗi/ID mismatch.
- Page Controller hiển thị được loading, empty và error.
- Renderer nhận data thay vì tự tải theo các đường dẫn hardcode.
- Entity/Article/Source có schema và tham chiếu nhất quán trước khi xuất bản.
- Không thêm framework bị hạn chế; các trang chạy được trên HTTP server.

**Tham chiếu:** [[Development-Workflow]] · [[Testing-and-QA]].
