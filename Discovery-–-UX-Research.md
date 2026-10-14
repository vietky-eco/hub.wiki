
## 1. Websites Reviewed

| Website / nền tảng | Nội dung tập trung nghiên cứu |
| --- | --- |
| Dòng Lịch Sử | Tổ chức nội dung theo thời gian, nhân vật, địa danh và Search |
| American Revolution Experience | Timeline, nhân vật, Map và Scrollytelling |
| 1066 — English Heritage | Chuyên đề lịch sử, tư liệu và kể chuyện theo diễn biến |
| Bảo vật quốc gia — Bảo tàng số | Cách trình bày hồ sơ và tư liệu hiện vật |
| Hoàng thành Thăng Long | Hiện vật số hóa và trải nghiệm 360/3D |

Các website được xem xét theo:

- cấu trúc nội dung;
- điều hướng;
- Timeline và Map;
- Search / Filter;
- Related Content;
- tư liệu;
- mobile.

---

## 2. Main UX Findings

| Finding | Quan sát chính | Ý nghĩa với IE104 |
| --- | --- | --- |
| Nhiều Entry Point | Nội dung có thể được tiếp cận qua thời gian, Person, Place, Event hoặc Search | Không nên bắt buộc mọi User Journey bắt đầu từ Timeline |
| Timeline cần dẫn tới Content | Timeline hiệu quả hơn khi mỗi mốc mở được Summary hoặc Detail Content | Timeline nên là công cụ điều hướng, không chỉ trực quan hóa |
| Related Content cần Context | Link có nhãn như “người chỉ huy”, “diễn ra tại” dễ hiểu hơn chỉ tên Entity | Relationship nên được giải thích |
| Context trước Detail | Các website tốt thường giúp người đọc biết mình đang xem gì trước khi đi sâu | Summary và Context nên xuất hiện sớm |
| Tư liệu cần đặt đúng ngữ cảnh | Hiện vật, ảnh và tài liệu có giá trị hơn khi gắn với phần nội dung liên quan | Không nên dùng media chỉ để trang trí |
| Mobile cần ưu tiên nội dung | Menu, Filter và Control thường được thu gọn trên màn hình nhỏ | Feature cần được thiết kế responsive ngay từ đầu |

---

## 3. Key Patterns

### Multiple Entry Points

Người dùng có thể bắt đầu từ:

- Period;
- Event;
- Person;
- Place;
- Search.

Điều này cho thấy cấu trúc nội dung nên cho phép nhiều đường vào cùng một Dataset.

Product Definition cần xác định Entry Point mặc định và các Entry Point phụ.

---

### Timeline

Các website tham khảo dùng Timeline để:

- thể hiện thứ tự;
- đặt Event vào Context;
- dẫn tới nội dung chi tiết.

Tuy nhiên Timeline chỉ cho biết **khi nào** là chưa đủ. Người đọc vẫn cần biết:

- chuyện gì xảy ra;
- ai tham gia;
- bối cảnh;
- kết quả.

Do đó:

> Timeline có Design Precedent tốt nhưng vẫn cần Prototype trước khi trở thành Core Feature.

---

### Related Content

Các website thường liên kết:

```text
Event ↔ Person ↔ Place ↔ Period
```

Nhưng Relationship nên có giải thích.

Ví dụ:

```text
Trần Hưng Đạo — người chỉ huy
Sông Bạch Đằng — nơi diễn ra trận đánh
```

thay vì chỉ:

```text
Trần Hưng Đạo
Sông Bạch Đằng
```

`Related Content` vì vậy đáng tiếp tục kiểm chứng nhưng chưa phải Core Feature đã validated.

---

### Historical Artifacts

Hiện vật nên đi kèm:

- tên;
- niên đại;
- nơi lưu giữ hoặc phát hiện;
- giải thích mối liên hệ;
- Source / link gốc.

Nếu website bên ngoài đã có 3D tốt, IE104 có thể dẫn link thay vì tự xây lại trải nghiệm 3D.

---

## 4. Secondary Patterns

### Search & Filter

Search / Filter hữu ích khi Dataset đủ lớn.

Cần xác định sau:

- Search trong field nào;
- Filter theo Period, Entity Type hay khoảng năm;
- có cần hỗ trợ tìm kiếm không dấu hay không.

### Map

Map có thể hỗ trợ:

- địa điểm Event;
- kinh đô;
- hành trình;
- tuyến khám phá.

Nhưng Survey hiện có Evidence thấp cho Map.

> Interactive Map chưa nên được ưu tiên Core.

### Scrollytelling

Scrollytelling có thể hỗ trợ các câu chuyện dài và có trình tự rõ.

Tuy nhiên nó làm tăng:

- implementation effort;
- media effort;
- responsive complexity.

Vì vậy hiện chỉ nên xem là:

> **Design Precedent / Deferred Opportunity**

---

## 5. Evidence Alignment

UX Research không được dùng độc lập để quyết định Feature.

| Hướng | User Evidence | Competitive Evidence | Trạng thái |
| --- | --- | --- | --- |
| Summary | Có | Có | Promising |
| Context | Có | Có | Promising |
| Source Transparency | Có Behavior Evidence | Có | Promising |
| Related Content | Limited | Có | Needs Validation |
| Timeline | Problem Evidence | Có | Needs Validation |
| Search | Indirect | Có | Conditional |
| Map | Weak | Có | Deferred |
| Scrollytelling | Không | Có | Deferred |
| Knowledge Graph | Không | Không đáng kể | Deferred |

User Evidence chi tiết:

> [[Discovery – Survey Data]]

---

## 6. What Should Be Tested Next

Các hướng đáng đưa sang Prototype / Product Definition:

1. **Summary**
2. **Context**
3. **Source Transparency**
4. **Related Content**
5. **Timeline**

Các hướng chỉ triển khai khi có thêm Evidence hoặc đủ nguồn lực:

- Search / Filter;
- Map;
- Scrollytelling;
- Quiz;
- 3D;
- Knowledge Graph.

Chi tiết kế hoạch:

> [[Validation Plan]]

---

## 7. Conclusion

Competitive Research cho thấy website lịch sử hiệu quả không chỉ hiển thị bài viết riêng lẻ mà thường kết nối:

> **thời gian + nội dung + Relationship + tư liệu**

Tuy nhiên Discovery chưa chứng minh rằng tất cả các pattern đó đều phù hợp với IE104.

Kết luận hiện tại:

- ưu tiên **Summary, Context và Source Transparency**;
- tiếp tục test **Timeline và Related Content**;
- giữ **Search** ở mức conditional;
- defer **Map, Knowledge Graph, Scrollytelling, Quiz và 3D**.
