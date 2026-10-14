## 1. Candidate Sources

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

## 2. Source Evaluation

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

## 3. Source Priority

| Hạng | Nguồn | Vai trò đề xuất |
| ---: | --- | --- |
| 1 | Bảo tàng Lịch sử Quốc gia | Nguồn bài nền cho giai đoạn, sự kiện, nhân vật và bối cảnh; dùng để kiểm tra chéo các luận điểm quan trọng |
| 2 | Viện Khảo cổ học | Bổ sung chứng cứ vật chất về địa danh, hiện vật, kiến trúc, địa tầng và niên đại sau khi xác minh được nguồn truy cập |
| 3 | Tạp chí Nghiên cứu Lịch sử trên VJOL | Kiểm tra luận giải, bổ sung bối cảnh và dẫn từng bài nghiên cứu cụ thể |
| 4 | Cục Di sản văn hóa | Metadata về tình trạng ghi danh hiện hành, quyết định và địa điểm; không dùng làm bằng chứng duy nhất cho niên đại cổ |
| 5 | Trung tâm Lưu trữ quốc gia I | Tra cứu bổ sung khi xác minh được hồ sơ có liên quan trực tiếp đến phạm vi dự án |

Thứ tự trên là **ưu tiên triển khai trong Dataset**, không phải xếp hạng tuyệt đối về độ tin cậy của các cơ quan.

---

## 4. Candidate Data Types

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

