## 1. Research Scope

Data Research tập trung vào các câu hỏi:

- Những nguồn nào có thể dùng cho nội dung trong phạm vi 968–1400?
- Mỗi nguồn phù hợp với loại thông tin nào?
- Khả năng truy cập, cập nhật và quyền sử dụng có hạn chế gì?
- Những loại dữ liệu nào cần được biểu diễn trong Dataset?
- Các trường dữ liệu ban đầu cần đủ để hỗ trợ Timeline, Detail Page và Relationship như thế nào?
- Có đủ cơ sở để bắt đầu Sample Dataset hay chưa?

Discovery không nhằm xác nhận Full Dataset ở giai đoạn này.

---

## 2. Candidate Sources

Năm nguồn được rà soát:

1. **Bảo tàng Lịch sử Quốc gia**  
   https://baotanglichsu.vn/vi

2. **Trung tâm Lưu trữ quốc gia I**  
   https://www.archives.org.vn/home.htm

3. **Cục Di sản văn hóa – Danh mục di sản văn hóa phi vật thể quốc gia**  
   https://dsvh.gov.vn/danh-muc-di-san-van-hoa-phi-vat-the-quoc-gia-1789

4. **Tạp chí Nghiên cứu Lịch sử trên VJOL**  
   https://vjol.info.vn/hists/vi/index/

5. **Viện Khảo cổ học**  
   http://www.khaocohoc.gov.vn/

---

## 3. Source Evaluation

| Nguồn | Độ tin cậy / phạm vi | Truy cập / cập nhật | Quyền sử dụng / lưu ý |
| --- | --- | --- | --- |
| Bảo tàng Lịch sử Quốc gia | Cao với nội dung do bảo tàng biên soạn; có nội dung phù hợp về Đinh, Hoa Lư và Lý–Trần | Trang truy cập được; có nội dung mới trong năm 2026; chưa xác nhận API hoặc dữ liệu tải hàng loạt | Chưa xác nhận giấy phép mở chung; nên tóm tắt bằng lời của nhóm và dẫn nguồn; ảnh, scan, video hoặc đoạn dài cần kiểm tra quyền riêng |
| Trung tâm Lưu trữ quốc gia I | Cao với nguồn gốc và mô tả tài liệu lưu trữ; mức khớp với 968–1400 chưa được xác nhận | Trang truy cập được; hồ sơ cụ thể có thể cần tra cứu sâu hơn; chưa xác nhận API hoặc bộ dữ liệu mở | Quyền tra cứu không đồng nghĩa quyền đăng lại ảnh số hóa, phiên âm hoặc bản dịch |
| Cục Di sản văn hóa | Cao để xác thực tên di sản, loại hình, địa điểm và quyết định ghi danh; không tự chứng minh một thực hành đã tồn tại trong giai đoạn 968–1400 | Danh mục truy cập được nhưng có dấu hiệu độ trễ cập nhật; một số địa danh dùng đơn vị hành chính cũ | Cần ghi nguồn; quyền ảnh và tệp đính kèm phải kiểm tra riêng |
| Tạp chí Nghiên cứu Lịch sử trên VJOL | Hữu ích để kiểm tra chéo diễn giải và dẫn chứng khi xét từng bài cụ thể | Có metadata và PDF tùy bài; đường dẫn cụ thể cần được xác minh trước khi nhập; chưa xác nhận API ổn định | Ghi đầy đủ tác giả, tên bài, tạp chí, số, năm, trang và URL; đọc PDF không đồng nghĩa được quyền tái đăng |
| Viện Khảo cổ học | Phù hợp với chứng cứ khai quật, địa tầng, hiện vật, kiến trúc và niên đại khảo cổ | URL nhóm cung cấp bị timeout trong lần kiểm tra 12/10/2026; chưa xác nhận nội dung, cập nhật hoặc API ở URL đó | Chưa xác nhận điều khoản bản quyền; phải kiểm tra từng tài sản trước khi sử dụng |

### Kết luận

Không có một nguồn duy nhất đáp ứng toàn bộ nhu cầu dữ liệu.

Các nguồn cần được sử dụng theo đúng vai trò và kiểm tra chéo khi nội dung quan trọng phụ thuộc vào nhiều loại bằng chứng.

---

## 4. Source Priority

| Hạng | Nguồn | Vai trò đề xuất |
| ---: | --- | --- |
| 1 | Bảo tàng Lịch sử Quốc gia | Nguồn bài nền cho giai đoạn, sự kiện, nhân vật và bối cảnh; dùng để kiểm tra chéo các luận điểm quan trọng |
| 2 | Viện Khảo cổ học | Bổ sung chứng cứ vật chất về địa danh, hiện vật, kiến trúc, địa tầng và niên đại sau khi xác minh được nguồn truy cập |
| 3 | Tạp chí Nghiên cứu Lịch sử trên VJOL | Kiểm tra luận giải, bổ sung bối cảnh và dẫn từng bài nghiên cứu cụ thể |
| 4 | Cục Di sản văn hóa | Metadata về tình trạng ghi danh hiện hành, quyết định và địa điểm; không dùng làm bằng chứng duy nhất cho niên đại cổ |
| 5 | Trung tâm Lưu trữ quốc gia I | Tra cứu bổ sung khi xác minh được hồ sơ có liên quan trực tiếp đến phạm vi dự án |

Thứ tự trên là **ưu tiên triển khai trong Dataset**, không phải xếp hạng tuyệt đối về độ tin cậy của các cơ quan.

---

## 5. Candidate Data Types

D202 đề xuất năm loại dữ liệu chính:

| Loại | Vai trò |
| --- | --- |
| Thời kỳ | Biểu diễn quốc hiệu, chính thể, triều đại hoặc giai đoạn biên tập |
| Sự kiện | Biểu diễn diễn biến theo thời gian và các liên kết tới nhân vật, địa điểm, thời kỳ |
| Nhân vật | Biểu diễn tên, vai trò, niên đại và các sự kiện liên quan |
| Địa danh | Biểu diễn tên lịch sử, biến thể, địa danh hiện hành và nội dung liên quan |
| Văn hóa | Biểu diễn loại hình, cộng đồng, địa điểm, mốc thời gian và trạng thái ghi danh nếu có |

`Source` được tham chiếu bằng `sourceIds` trong các bản ghi và cần có cách lưu metadata đủ để truy lại nguồn.

---

## 6. Proposed Core Attributes

### 6.1 Thời kỳ

```text
id
tên ưu tiên
tên khác
periodKind
mô tả ngắn
startYear
endYear
độ chính xác niên đại
thứ tự hiển thị
sourceIds
```

`periodKind` có thể phân biệt:

- quốc hiệu / chính thể;
- triều đại;
- giai đoạn biên tập.

---

### 6.2 Sự kiện

```text
id
tên
mô tả biên tập
dateText
calendar
datePrecision
sortYear
loại sự kiện
periodIds
personIds
placeIds
relatedIds
sourceIds
```

`dateText` giữ cách ghi của nguồn.

`datePrecision` có thể thể hiện:

```text
day
month
year
approximate
range
```

`sortYear` chỉ dùng khi có đủ căn cứ để xếp Timeline.

---

### 6.3 Nhân vật

```text
id
tên chuẩn
tên húy / tên hiệu / bí danh
năm sinh / mất
độ chính xác niên đại
vai trò theo giai đoạn
eventIds
placeIds
relatedIds
sourceIds
```

Vai trò của nhân vật có thể thay đổi theo giai đoạn nên không nên mặc định một nhãn duy nhất cho toàn bộ cuộc đời.

---

### 6.4 Địa danh

```text
id
tên ưu tiên
tên lịch sử / biến thể
loại địa điểm
địa danh hiện hành
địa danh lịch sử và khoảng hiệu lực
eventIds
cultureIds
relatedIds
sourceIds
```

Trong increment đầu:

> **Chưa cần tọa độ hoặc bản đồ.**

Việc thêm dữ liệu không gian chỉ nên thực hiện khi Map được xác nhận có giá trị đủ lớn.

---

### 6.5 Văn hóa

```text
id
tên
biến thể / tên cộng đồng nếu có nguồn
loại hình
mô tả
cộng đồng liên quan
địa điểm liên quan
mốc thời gian
relatedIds
sourceIds
thông tin trạng thái ghi danh nếu có
```

Nếu nguồn chỉ mô tả thực hành hiện nay, dữ liệu phải ghi rõ điều đó và không tự suy ngược về giai đoạn lịch sử của dự án.

---

## 7. Relationship Direction

Các Relationship ban đầu có thể được biểu diễn bằng ID:

```text
periodIds
eventIds
personIds
placeIds
cultureIds
relatedIds
sourceIds
```

Cách này cho phép một bản ghi liên kết với nội dung liên quan mà không phải lặp lại toàn bộ dữ liệu.

Ví dụ:

```text
Event
 ├── Period
 ├── Person
 ├── Place
 ├── Related Event
 └── Source
```

### Giới hạn diễn giải

Việc Relationship có thể được lưu trong Dataset chỉ chứng minh rằng:

> **mối quan hệ có thể được biểu diễn bằng dữ liệu.**


---

## 8. Data Integrity Rules

Từ các rủi ro đã ghi nhận, Dataset cần tuân thủ các nguyên tắc sau:

### Giữ nguyên dữ liệu gốc và chuẩn hóa riêng

Nếu nguồn sử dụng:

- tên lịch sử;
- địa giới cũ;
- cách ghi niên đại khác nhau;

thì giữ cách ghi của nguồn và thêm trường chuẩn hóa riêng khi cần.

### Ghi độ chính xác của niên đại

Không ép ngày hoặc năm chính xác khi nguồn chỉ cung cấp:

- khoảng thời gian;
- niên đại ước lượng;
- năm không chắc chắn.

### Không tự điền trường chưa xác minh

Nếu một field chưa có bằng chứng:

> đánh dấu chưa xác minh thay vì tự suy luận.

### Mỗi bản ghi phải truy lại được nguồn

Tối thiểu cần lưu:

- ID ổn định;
- tên bài hoặc tên cơ quan;
- tác giả nếu có;
- URL;
- ngày truy cập;
- vị trí dẫn chứng khi có thể.

---

## 9. Dataset Feasibility

Research hiện tại đủ để kết luận:

> **Có đủ nhóm nguồn để bắt đầu Sample Dataset.**

Nhưng chưa đủ để kết luận:

> **Full Dataset Feasibility đã được xác nhận.**

Sample Dataset cần được dùng để đo:

| Yếu tố | Cần kiểm tra |
| --- | --- |
| Research Effort | Thời gian tìm và kiểm tra dữ liệu cho mỗi bản ghi |
| Normalization Effort | Công sức chuẩn hóa tên, niên đại và địa danh |
| Missing Fields | Field nào thường xuyên không có dữ liệu |
| Source Completeness | Mỗi Entity có đủ nguồn hỗ trợ hay không |
| Relationship Coverage | Có đủ dữ liệu để tạo các liên kết cần thiết hay không |
| Citation Effort | Công sức duy trì dấu vết nguồn |
| Media Availability | Có asset phù hợp và đủ quyền sử dụng hay không |

Kết quả sẽ được dùng để xác định:

> **Minimum Viable Dataset**

và:

> **Content Budget**

trong Product Definition.
