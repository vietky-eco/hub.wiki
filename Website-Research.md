# Nghiên cứu website tham khảo cho IE104

Website khám phá lịch sử và văn hóa Việt Nam · Phạm vi 968–1400

[Bản Google Docs](https://docs.google.com/document/d/14Bhk0Rg5-cIF5oNbuN2bw2XfvjQ3R1oAAVgrP63tNNI/edit) · [[Discovery]] · [[UX Design]]

Ngày quan sát: 11/10/2026. Trạng thái: đã thu thập và tổng hợp; chờ nhóm review. Các đề xuất dưới đây chưa phải quyết định thay đổi Product Specification.

## Mục lục

1. Mục tiêu, phạm vi và phương pháp
2. Danh sách website và lý do lựa chọn
3. Bộ tiêu chí so sánh
4. Phân tích từng website
5. Bảng so sánh tổng hợp
6. UX Insights và cơ hội cải thiện
7. Đề xuất áp dụng cho IE104
8. Dẫn chứng và ảnh quan sát
9. Nghiệm thu và review nhóm

## 1. Mục tiêu, phạm vi và phương pháp

Tìm cách giúp người xem lần theo một mạch lịch sử có bối cảnh: từ thời kỳ hoặc sự kiện đến nhân vật, địa danh và nội dung văn hóa liên quan. Nghiên cứu cả website lịch sử tương tác và nền tảng bảo tàng để học cách tổ chức dữ kiện, media và hoạt động củng cố kiến thức.

IE104 tập trung Đại Cồ Việt (968–1054) và Đại Việt (1054–1400). Guide trang 1 và 4 yêu cầu tự code bằng HTML/CSS/JavaScript thuần, không dùng thư viện/framework CSS/JS hoặc template có sẵn; backend không bắt buộc. Trang 2 cho phép Fetch API, JSON và lưu dữ liệu trong trình duyệt. Tham khảo cơ chế UX không đồng nghĩa sử dụng công nghệ của website được nghiên cứu.

Quan sát trên Chrome với desktop 1440 × 1000 và mobile 390 × 844 CSS px. Đã mở trang, thao tác một số bộ lọc, tìm kiếm, chi tiết và quiz; lưu ảnh và dữ liệu DOM theo từng trạng thái. Mobile là mô phỏng viewport, chưa phải kiểm tra trên điện thoại thật. Đây là nghiên cứu sản phẩm tham khảo và đánh giá chuyên gia, chưa phải usability test với người dùng. Không có số đo hiệu năng hay điểm chấm UX định lượng.

Quy ước bằng chứng: [O] đã quan sát/thao tác trong phiên nghiên cứu; [N] được mô tả trong hướng dẫn hoặc thấy tên chức năng nhưng chưa thử đủ; [D] nhận định của người phân tích hoặc đề xuất cần kiểm chứng. Dấu “—” nghĩa là chưa ghi nhận trong phạm vi trang và luồng đã thử, không khẳng định toàn website không có chức năng.

Các tác vụ chung: xác định lối vào khám phá; tìm một thời kỳ/sự kiện; mở nội dung; tìm đường sang nội dung liên quan; quan sát màn hình hẹp. Chỉ thử quiz ở sản phẩm có chức năng được tiếp cận. Không yêu cầu năm website có cùng toàn bộ tính năng.

## 2. Danh sách website và lý do lựa chọn

| Website | Phần nghiên cứu | Vai trò đối với IE104 |
|---|---|---|
| [Dòng Lịch Sử](https://donglichsu.com/) | Trang chủ, timeline, địa danh, câu chuyện, chi tiết Bạch Đằng, tìm kiếm | Đối chiếu cách tổ chức nội dung Việt Nam và các loại thực thể |
| [HistoryMaps](https://history-maps.com/timeline) | Timeline/map, nhập năm, tìm kiếm sự kiện, bố cục mobile | Học cách nối thời gian với vị trí và danh sách sự kiện |
| [Timeline History](https://timelinehistory.net/) | Bản đồ, điều khiển năm, trang quiz và phản hồi | Học quiz về niên đại và vòng lặp trả lời → xem lại nguồn |
| [Bảo tàng Lịch sử Quốc gia](https://baotanglichsu.vn/vi) | Trưng bày thường xuyên, trang Lý–Trần, điều hướng phân cấp | Học cách gắn thời kỳ với hiện vật, chất liệu và xuất xứ |
| [Bảo vật quốc gia](https://baovatquocgia.baotangso.com/) | Danh mục, lời giới thiệu, hồ sơ Chuông Vân Bản | Học cách phân lớp thông tin và media cho một hiện vật |

Hai trang bảo tàng thuộc cùng một cơ quan nhưng phục vụ hai trải nghiệm khác nhau: website thông tin/trưng bày và nền tảng chuyên đề về hiện vật. Không xem chúng là hai nguồn lịch sử độc lập khi đối chiếu dữ kiện.

## 3. Bộ tiêu chí so sánh

| Mã | Tiêu chí | Câu hỏi quan sát thống nhất |
|---|---|---|
| C1 | Cấu trúc thông tin | Nội dung chia theo thời kỳ, chủ đề hay loại thực thể? Người mới biết bắt đầu từ đâu? |
| C2 | Điều hướng | Có biết mình đang ở đâu, quay lại đâu, đi tiếp thế nào? Liên kết sâu có giữ ngữ cảnh không? |
| C3 | Timeline | Thấy năm và thời kỳ không? Phân biệt điểm sự kiện với khoảng kéo dài? Có cách chọn năm không cần kéo? |
| C4 | Bản đồ | Địa điểm có gắn với nội dung? Có nói rõ loại bản đồ? Mật độ điểm có gây khó đọc? |
| C5 | Tìm kiếm và lọc | Phạm vi tìm kiếm có rõ? Bộ lọc và số kết quả có phản hồi? Có cách xóa điều kiện? |
| C6 | Nội dung liên kết | Liên kết có tên quan hệ và lý do đọc tiếp? Quan hệ trực tiếp có khác việc xảy ra cùng thời? |
| C7 | Media và nguồn | Ảnh, niên đại, hiện vật và nguồn có giúp hiểu nội dung? Có chỉ dẫn xuất xứ? |
| C8 | Quiz | Câu hỏi, yêu cầu chọn và phản hồi có rõ? Có đưa người xem trở lại nội dung cần học? |
| C9 | Desktop/mobile | Bố cục có thích nghi? Điều hướng hoặc overlay có chiếm chỗ đọc? Điều khiển có dễ tiếp cận? |

## 4. Phân tích từng website

### 4.1. Dòng Lịch Sử

[O] Điều hướng chia thành timeline, nhân vật, địa danh, bộ sưu tập, dữ liệu và câu chuyện. Lọc “Đại Việt độc lập” rồi nhập “Bạch Đằng” cho phản hồi số kết quả và có nút xóa bộ lọc. Tìm toàn bộ atlas bằng “tran hung dao” trả về nhân vật cùng các mục liên quan. Địa danh có bản đồ nền hiện đại; phần ghi chú nói rõ không biểu diễn biên giới lịch sử. Bạch Đằng mở trong bảng chi tiết, có “Những kết nối” và nguồn. Câu chuyện được chia thành chặng. Dẫn chứng: E01, A01–A04.

[O] Desktop timeline dùng cột thời kỳ, dải thời gian, thẻ nội dung và bảng bối cảnh. Mobile chuyển thành một cột với bộ lọc thu gọn. Ở chi tiết Bạch Đằng, phần văn bản dài xuất hiện trước các kết nối; không có ảnh dẫn trong phần đầu màn hình đã chụp.

[D] Điểm mạnh là nội dung có nhiều lối vào và truy lại được nguồn. Điểm còn yếu với mục tiêu IE104 là quan hệ chưa được đưa thành hành động khám phá nổi bật; mật độ chữ trong chi tiết cao. Nhận định này dựa trên mẫu Bạch Đằng, chưa đại diện mọi hồ sơ. Nên học cấu trúc dữ liệu, đồng thời thử bản tóm tắt, ảnh liên quan và quan hệ có nhãn ngay gần đầu bài.

### 4.2. HistoryMaps

[O] Sau khi đóng thông báo đầu phiên, desktop đặt bản đồ cạnh danh sách thẻ; timeline nằm ở phần bản đồ. Mobile xếp bản đồ phía trên nội dung. Có ô tìm sự kiện và trình nhập năm. Trong lượt thử nhập 1288, màn hình hiển thị 1280; vùng danh sách không có thẻ trong ảnh chụp sau đó. Không kết luận đây là lỗi toàn hệ thống. Dẫn chứng: E02, A05–A06.

[N] Hướng dẫn tại trang mô tả chọn ảnh trong danh sách để định vị trên bản đồ, chọn ảnh trên bản đồ để cuộn đến mục tương ứng và mở tiêu đề để đọc câu chuyện. Hai chiều đồng bộ này chưa được thử đầy đủ trong phiên. [O] Trang hiển thị thông báo giới hạn nội dung miễn phí.

[D] Ưu điểm là luôn nhìn thấy thời gian và không gian trong cùng màn hình desktop. Hạn chế là thông báo chặn lối vào ở lần mở đầu; trên mobile, người xem phải cuộn giữa map và danh sách. IE104 nên có một sự kiện được chọn rõ, giữ ngữ cảnh khi đổi chế độ và chọn mốc chính xác. Tham khảo bố cục; tự dựng SVG và JavaScript thuần.

### 4.3. Timeline History

[O] Trang chủ có bản đồ, điều khiển năm và nhóm danh mục. Desktop chứa nhiều nhãn/điểm ở chế độ toàn thế giới; mobile vẫn dày điểm dù bố cục vừa chiều ngang. Trang quiz yêu cầu chọn hai trong bốn sự kiện thuộc một khoảng thời gian; đã chọn hai phương án và gửi câu trả lời. Phản hồi hiện niên đại, trạng thái từng phương án, thông báo kết quả và liên kết đọc nguồn. Dẫn chứng: E03, A07.

[N] Trang giải thích độ khó tăng theo độ hẹp khoảng năm và mức quen thuộc của sự kiện; chưa hoàn thành cả mười mức. [O] Quiz mobile dùng các lựa chọn xếp dọc và nút kiểm tra bên dưới.

[D] Điểm đáng học là câu hỏi ngắn và phản hồi có đường dẫn để học lại. Hạn chế với nhóm là câu hỏi lịch sử thế giới có thể xa nội dung người xem vừa khám phá; bản đồ quá nhiều điểm làm giảm khả năng chọn. IE104 nên dùng ngân hàng câu hỏi có sẵn, gắn với ID nội dung đã đọc, đồng thời giới hạn điểm trên bản đồ theo thời kỳ hoặc tuyến đang chọn.

### 4.4. Bảo tàng Lịch sử Quốc gia

[O] Điều hướng gồm nhiều nhóm phục vụ cả thông tin bảo tàng và nghiên cứu. Trang Lý–Trần nằm trong cây “Trưng bày → Trưng bày thường xuyên → tiến trình lịch sử”; có ảnh và nhóm sưu tập/hiện vật để mở tiếp. Nội dung thể hiện niên đại, chất liệu và địa điểm phát hiện. Có điều khiển tìm kiếm trên website, nhưng chưa thử truy vấn. Dẫn chứng: E04 và [trang Lý–Trần](https://baotanglichsu.vn/vi/Articles/4047/trieu-ly-tran-1009-1400).

[O] Desktop có cây điều hướng cạnh nội dung. Ở mobile 390 px, cây nhiều cấp được xếp trước bài và chiếm phần lớn màn hình đầu. “Theo dòng lịch sử” là tên chuyên mục bài viết; chưa ghi nhận timeline tương tác tại trang đã thử.

[D] Điểm mạnh là hiện vật làm cho nội dung lịch sử cụ thể hơn. Hạn chế với luồng khám phá là cấp điều hướng sâu và vị trí nội dung trên mobile. IE104 nên nối hiện vật với câu hỏi lịch sử cụ thể, dùng breadcrumb ngắn và thu gọn cây mục lục. Dữ kiện vẫn cần đối chiếu; tên cơ quan không thay thế việc kiểm tra từng niên đại.

### 4.5. Bảo vật quốc gia

[O] Danh mục dùng ảnh hiện vật lớn kèm tên và niên đại. Người xem đóng lời giới thiệu bằng “Bắt đầu tham quan”; chọn ảnh Chuông Vân Bản để vào hồ sơ. Hồ sơ có giới thiệu, hình ảnh, video, tương tác, nghiên cứu, tài liệu và sách; phần đầu trình bày chất liệu, kích thước, niên đại, nơi phát hiện và thông tin công nhận. Dẫn chứng: E05, A08 và [hồ sơ Chuông Vân Bản](https://baovatquocgia.baotangso.com/bao-vat/chuong-van-ban).

[O] Thanh điều hướng bên trái giữ chiều rộng 120 px ở viewport 390 px, làm vùng nội dung còn khoảng 270 px. Lời giới thiệu đầu phiên gần chiếm cả màn hình mobile. [N] Có nhãn tương tác 3D, chưa xác nhận đủ chức năng 3D. Chưa thấy quiz hiện trong hồ sơ Chuông Vân Bản đã mở; không suy rộng cho các hiện vật khác.

[D] Nên học cách phân lớp media và metadata. IE104 cần đưa người xem vào nội dung sớm, đổi thanh bên thành điều hướng gọn trên mobile, dùng gallery/điểm chú thích 2D nếu có tư liệu phù hợp.

## 5. Bảng so sánh tổng hợp

### 5.1. Các chức năng được ghi nhận

| Tiêu chí | Dòng Lịch Sử | HistoryMaps | Timeline History | BTLSQG | Bảo vật quốc gia |
|---|---|---|---|---|---|
| C1–C2: lối vào | O: loại nội dung + câu chuyện | O: map + năm + thẻ | O: map + năm + quiz | O: cây chuyên mục | O: danh mục hiện vật |
| C3: timeline | O: dải + thẻ sự kiện | O: kéo/nhập năm | O: điều khiển năm | — tại trang thử | — tại trang thử |
| C4: bản đồ | O: địa danh; ghi chú nền hiện đại | O: map cạnh danh sách | O: map theo năm | N: liên kết tham quan 3D; khác bản đồ lịch sử | — tại trang thử |
| C5: tìm/lọc | O: thời kỳ, từ khóa, không dấu | O: ô tìm; N: hiệu quả tìm đầy đủ | O: năm, danh mục; chưa thấy tìm từ khóa | O: ô tìm; chưa thử truy vấn | — tại trang thử |
| C6: liên kết | O: kết nối, câu chuyện theo chặng | N: map ↔ thẻ; O: link bài | O: link nguồn theo sự kiện | O: thời kỳ → sưu tập/hiện vật | O: hiện vật → các lớp media |
| C7: nguồn/media | O: nguồn + ghi công | O: thẻ ảnh; chưa audit quyền ảnh | O: link nguồn dữ liệu | O: ảnh + thông tin hiện vật | O: metadata + lớp media |
| C8: quiz | — tại trang thử | N: có giới thiệu trò chơi riêng | O: chọn hai + phản hồi | — tại trang thử | — tại hồ sơ thử |
| C9: mobile | O: cột đơn, lọc thu gọn | O: map trên, thẻ dưới | O: cột đơn; map dày điểm | O: cây mục lục trước bài | O: thanh bên chiếm 120/390 px |

### 5.2. Điểm mạnh, hạn chế và cách tham khảo

| Website | Điểm mạnh [D] | Hạn chế trong mẫu thử [O/D] | Giải pháp nên học cho IE104 [D] |
|---|---|---|---|
| Dòng Lịch Sử | Nhiều thực thể, có nguồn, có tuyến | Bài chi tiết dài; quan hệ nằm dưới | Tóm tắt + quan hệ có nhãn + nguồn |
| HistoryMaps | Kết hợp thời gian và vị trí | Overlay đầu phiên; nhập năm thử ra mốc khác | Một trạng thái chọn chung cho timeline/map |
| Timeline History | Quiz có đáp án, niên đại, nguồn | Map dày điểm; quiz không theo phần vừa đọc | Quiz theo nội dung đã xem; map lọc theo tuyến |
| BTLSQG | Hiện vật gắn với thời kỳ | Cây điều hướng sâu chiếm chỗ mobile | Ảnh hiện vật như chứng cứ; breadcrumb gọn |
| Bảo vật quốc gia | Media chia lớp, metadata rõ | Lời giới thiệu dài; thanh bên rộng ở mobile | Gallery/metadata; điều hướng gọn và vào đọc nhanh |

## 6. UX Insights và cơ hội cải thiện

### I1. Giữ ngữ cảnh khi đi từ timeline sang nội dung

[O] Dòng Lịch Sử giữ danh sách phía sau bảng chi tiết; HistoryMaps đặt map cạnh thẻ (E01–E02). [D] IE104 nên giữ năm, bộ lọc và vị trí cuộn khi người xem quay lại. Dùng URL query/hash và JavaScript thuần. Kiểm tra: mở sự kiện → mở nhân vật → quay lại, vẫn thấy sự kiện ban đầu.

### I2. Nêu lý do của từng liên kết

[O] Bạch Đằng có các kết nối đến nhân vật và giai đoạn, nằm dưới phần đọc dài (A01). [D] Đặt 3–5 quan hệ có tên cạnh tóm tắt: “chỉ huy”, “diễn ra tại”, “thuộc cuộc kháng chiến”. Không gọi hai mục cùng thời là quan hệ nhân quả. Dùng ID và trường loại quan hệ trong JSON. Kiểm tra: người xem hiểu lý do đi tiếp mà chưa cần mở bài thứ hai.

### I3. Cho người mới một tuyến có câu hỏi dẫn

[O] Dòng Lịch Sử có câu chuyện theo chặng (A04). [D] IE104 có thể thử tuyến “Vì sao dời đô?” hoặc “Điều gì dẫn đến thắng lợi Bạch Đằng?”. Mỗi chặng có mốc, địa điểm, một đoạn bối cảnh và đường đọc sâu. Một tuyến 4–6 chặng được biên soạn tốt là prototype khả thi; số tuyến bàn giao do nhóm chốt.

### I4. Đưa hiện vật vào đúng ngữ cảnh

[O] Trang Lý–Trần nối thời kỳ với sưu tập, Chuông Vân Bản và cọc Bạch Đằng (E04–E05). [D] Trong bài sự kiện, đặt khối “Dấu tích còn lại”: ảnh, niên đại, xuất xứ, điều ảnh/hiện vật giúp hiểu và link nguồn. Phân biệt ảnh hiện vật, ảnh di tích hiện nay, bản phục dựng và minh họa. Quyền sử dụng ảnh được kiểm tra riêng với quyền đọc bài.

### I5. Mobile cần ưu tiên việc đọc và chọn

[O] Cây chuyên mục BTLSQG nằm trước bài; thanh bên Bảo vật chiếm 120 px trên màn hình 390 px (E04–E05). [D] Dùng cột đơn, mục lục thu gọn và chuyển “Danh sách/Bản đồ” khi cần. Dữ liệu chọn vẫn dùng chung. Các nút có nhãn rõ, vùng bấm ưu tiên khoảng 44 CSS px; vẫn kiểm tra tiêu chí accessibility phù hợp. Không bắt buộc thao tác kéo hoặc hover.

### I6. Bản đồ phải trả lời một câu hỏi cụ thể

[O] Timeline History cho thấy mật độ nhãn cao ở chế độ toàn thế giới (A07). [D] IE104 chỉ hiển thị điểm của thời kỳ, sự kiện hoặc tuyến đang chọn; khoảng 8–12 điểm là mẫu thử ban đầu, không phải giới hạn nội dung cuối cùng. SVG nền hiện đại có nguồn + marker 2D là khả thi. Ghi rõ mục đích định vị; không tự vẽ biên giới lịch sử khi chưa có dữ liệu kiểm chứng.

### I7. Quiz cần giúp học lại

[O] Timeline History hiện năm và link nguồn sau khi trả lời (E03). [D] Nếu nhóm chọn làm quiz, lọc ngân hàng câu hỏi theo visitedIds của nội dung đã xem, đưa giải thích ngắn và nút “Xem lại sự kiện”. Có thể lưu localStorage; không cần backend hoặc sinh câu hỏi AI. Kiểm tra: câu hỏi chỉ dựa trên nội dung đã khám phá, đáp án sai vẫn có đường học lại.

### I8. Sáng tạo bằng cách kể và liên kết

[D] Điểm mới nên là người xem có thể chuyển giữa “Khi nào?”, “Ở đâu?” và “Liên quan đến ai?” trong cùng một ngữ cảnh. Học bố cục editorial từ Dòng Lịch Sử nhưng tạo nhịp riêng bằng ảnh dẫn, tóm tắt, tuyến câu hỏi và chứng cứ hiện vật. Thay đổi sắc độ/hoạ tiết theo thời kỳ bằng CSS variables; giữ vị trí điều khiển và khả năng đọc nhất quán. Không suy diễn phong cách UI là diện mạo lịch sử xác thực của thời kỳ.

## 7. Đề xuất áp dụng cho IE104

### 7.1. Cấu trúc trang và trải nghiệm

[D] Trang chủ dẫn vào hai giai đoạn 968–1054 và 1054–1400, một lối “Khám phá timeline” nổi bật và một tuyến được tuyển chọn. Cách trình bày có thể dùng nền sáng, chữ tiêu đề serif, chữ đọc sans-serif và ảnh có nguồn; cần chốt sau khi xem nội dung mẫu. Tránh lấy số lượng bài làm điểm nhấn chính.

[D] Trang khám phá giữ timeline làm lối vào chính. Desktop có vùng tóm tắt của sự kiện đang chọn; nếu làm map, bố trí cạnh nội dung. Mobile ưu tiên danh sách, có nút chuyển map và giữ mục đang chọn. Trang chi tiết gồm tóm tắt, bối cảnh/diễn biến, quan hệ có nhãn, dấu tích và nguồn. Trang giới thiệu/liên hệ đáp ứng guide và giải thích phạm vi, nhóm, phương pháp nội dung.

[D] Kiểu URL có thể là detail.html?id=bach-dang-1288; các loại nội dung dùng chung ID ổn định và quan hệ. Không cần tạo graph tự bố trí để làm được luồng liên kết. Khi thử F-04, có thể dùng 5–8 điểm được bố trí cố định bằng SVG/HTML và cung cấp danh sách quan hệ tương đương. Đây là đề xuất thử nghiệm, F-04 vẫn giữ trạng thái hiện hành trong Wiki cho tới khi nhóm quyết định.

### 7.2. Thứ tự cân nhắc và giới hạn triển khai

| Thứ tự đề xuất | Giải pháp | Công nghệ thuần và cách xác nhận |
|---|---|---|
| Trước tiên | F-01 Timeline → F-02 chi tiết → F-03 nội dung liên quan | HTML/CSS + JSON/JS; thử sự kiện có và không có quan hệ |
| Cùng luồng chính | Tóm tắt, nguồn, trạng thái lỗi/ID thiếu, responsive | HTML có ngữ nghĩa; CSS Grid/Flex; link quay lại; xử lý dữ liệu trống |
| Cân nhắc tiếp | Tìm/lọc thời kỳ, tìm không dấu, giữ ngữ cảnh | Array.filter; normalize Unicode; URLSearchParams; không thư viện |
| Prototype cần nhóm chốt | Map theo sự kiện/tuyến và Knowledge Graph F-04 | SVG tĩnh, tọa độ/quan hệ biên soạn; thao tác chọn bằng JS; có danh sách thay thế |
| Mở rộng sau khi luồng chính ổn | Tuyến theo câu hỏi; gallery/điểm chú thích 2D; quiz | Mảng ID có thứ tự; nút trên ảnh; ngân hàng câu hỏi và localStorage |

Không cần Mapbox, Leaflet, D3, Three.js, React, Tailwind hay GSAP để thực hiện các đề xuất trên. Không đề xuất nhúng một viewer có thư viện để né yêu cầu tự code. Native SVG, Canvas, Fetch API và CSS animation là khả năng của nền tảng web; chọn công cụ tối giản theo từng chức năng.

### 7.3. Những quyết định nhóm cần review

Chốt một tuyến mẫu và dữ liệu đủ nguồn; vị trí phần quan hệ trên chi tiết; bố cục mobile; phạm vi prototype F-04/map; quiz có nằm trong lượt bàn giao hiện tại hay không. Việc người xem cảm thấy dễ hiểu hơn là giả thuyết cần thử với người dùng có thể tiếp cận. Không đổi trạng thái Core Baseline chỉ từ phân tích website tham khảo.

## 8. Dẫn chứng và ảnh quan sát

Ảnh ghép E01–E05 đặt desktop và mobile cạnh nhau để đối chiếu. Ảnh nguyên bản và manifest.json ghi URL/kích thước nằm trong assets/website-study của repository Wiki; dữ liệu DOM chi tiết giữ ở bản nghiên cứu cục bộ. Nội dung chụp thuộc các website gốc; chỉ dùng làm minh họa nghiên cứu, không coi là tài nguyên đã được phép đưa vào sản phẩm.

### E01. Dòng Lịch Sử: bộ lọc và timeline

[Mở website](https://donglichsu.com/). Thao tác: chọn “Đại Việt độc lập”, nhập “Bạch Đằng”, cuộn đến timeline. Bằng chứng cho C1, C3, C5 và bố cục mobile. Thẻ ngoài tên Bạch Đằng vẫn có thể xuất hiện do từ khóa có trong nội dung; không gọi đây là tìm sai.

![E01 — Timeline và bộ lọc](https://raw.githubusercontent.com/wiki/IE104/project-hub/assets/website-study/E01.png)

### E02. HistoryMaps: thời gian và không gian

[Mở trang](https://history-maps.com/timeline). Chụp sau khi đóng thông báo đầu phiên. Ảnh mobile đang giữ truy vấn “Vietnam”; chỉ dùng để chứng minh bố cục, chưa xác nhận hiệu quả tìm kiếm. Ảnh gốc đầu phiên và lượt nhập 1288 lưu ở A05–A06.

![E02 — Map, timeline và thẻ](https://raw.githubusercontent.com/wiki/IE104/project-hub/assets/website-study/E02.png)

### E03. Timeline History: quiz và phản hồi

[Mở quiz](https://timelinehistory.net/quiz/). Desktop là câu hỏi trước trả lời; mobile là một lượt khác sau khi chọn hai phương án và gửi. Đề sinh khác nhau giữa lượt, không phải cùng câu hỏi chuyển viewport. Có niên đại, phản hồi và link đọc lại.

![E03 — Quiz và phản hồi](https://raw.githubusercontent.com/wiki/IE104/project-hub/assets/website-study/E03.png)

### E04. BTLSQG: đường vào nội dung Lý–Trần

[Mở trang Lý–Trần](https://baotanglichsu.vn/vi/Articles/4047/trieu-ly-tran-1009-1400). Cây mục lục đặt cạnh bài trên desktop và trước bài trên mobile. Bằng chứng cho C2, C7 và C9.

![E04 — Trang Lý–Trần](https://raw.githubusercontent.com/wiki/IE104/project-hub/assets/website-study/E04.png)

### E05. Bảo vật quốc gia: phân lớp hồ sơ

[Mở Chuông Vân Bản](https://baovatquocgia.baotangso.com/bao-vat/chuong-van-ban). Sidebar phân lớp media và metadata; ở mobile thanh bên giữ 120 px. Tên nhãn “Tương tác” không được dùng để khẳng định viewer 3D đã chạy đầy đủ.

![E05 — Hồ sơ hiện vật](https://raw.githubusercontent.com/wiki/IE104/project-hub/assets/website-study/E05.png)

### Ảnh bổ sung và phạm vi bằng chứng

A01: donglichsu-detail-desktop.png và donglichsu-detail-mobile.png — đầu bảng chi tiết Bạch Đằng. JSON cùng tên ghi nhận kết nối và nguồn nằm sau bài.
A02: donglichsu-search-mobile.png — truy vấn “tran hung dao” và kết quả.
A03: donglichsu-map-desktop.png và donglichsu-map-mobile.png — bản đồ địa danh, ghi chú nền hiện đại.
A04: donglichsu-stories.json — danh sách câu chuyện, số chặng và thời lượng công bố; chưa đo thời gian đọc thực tế.
A05: historymaps-desktop.png và historymaps-mobile.png — thông báo đầu phiên.
A06: historymaps-year-1288.png — nhập 1288, màn hình ghi 1280 ở lượt thử; nguyên nhân chưa xác định.
A07: timelinehistory-desktop.png và timelinehistory-mobile.png — mật độ nhãn tại 1969.
A08: baovatquocgia-desktop.png và baovatquocgia-mobile.png — lời giới thiệu đầu phiên.

Một điểm cần đối chiếu dữ liệu: trang Lý–Trần ghi 1337 cho Môn Hạ sảnh ấn, trong khi danh mục Bảo vật ghi 1377. Báo cáo chỉ ghi sự khác nhau giữa hai trang, chưa kết luận lịch sử từ riêng hai dòng này. IE104 cần quy trình đối chiếu niên đại và ghi nguồn cho từng mục.

## 9. Nghiệm thu và review nhóm

- [x] Phân tích 5 website/nền tảng, nêu lý do lựa chọn.
- [x] Dùng C1–C9 nhất quán; có bảng chức năng và bảng đánh giá tổng hợp.
- [x] Có ảnh desktop/mobile, URL nguồn và trạng thái thao tác.
- [x] Phân biệt quan sát [O], mô tả chưa thử đủ [N] và nhận định [D].
- [x] Có 8 UX Insights, nêu bằng chứng và hướng áp dụng.
- [x] Đề xuất xét giới hạn HTML/CSS/JS thuần và trạng thái phạm vi trong Wiki.
- [ ] Nhóm đã review và xác nhận hướng áp dụng. Chưa có bằng chứng review nhóm.
- [ ] Cập nhật các quyết định đã chốt vào Product Specification/Decision Log và phần việc liên quan. Bản nghiên cứu có thể đưa vào Wiki ở trạng thái chờ review.

Checklist review ngắn: mở lại năm link; đối chiếu ít nhất E01, E04, E05; chọn ba insight sẽ thử; chốt một luồng mẫu; ghi người review, ngày và quyết định. Kết quả cần kiểm tra tiếp gồm điện thoại thật, thao tác bàn phím đầy đủ, điều hướng quay lại và phản hồi của người dùng mục tiêu.
