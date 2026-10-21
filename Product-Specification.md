## **1\. Product Goal**

Giúp giới trẻ khi cần học, kiểm tra thông tin hoặc tìm hiểu một chủ đề lịch sử – văn hóa Việt Nam có thể **nắm ý chính, hiểu bối cảnh, truy lại nguồn và khám phá nội dung liên quan** trong một trải nghiệm có cấu trúc, giảm công sức tự tổng hợp thông tin phân tán.

Mục tiêu được diễn đạt từ D-01, D-16–D-19 và Discovery Report §1–4. Định hướng giá trị là kết hợp nội dung đã biên soạn, trình tự thời gian và quan hệ có giải thích. Giá trị khác biệt so với Search/AI vẫn là giả thuyết cần kiểm chứng; chưa có chỉ tiêu chuyển đổi, retention hoặc thời gian học tập được nhóm chốt.

Kết quả mong đợi để đánh giá bản mẫu: người dùng hiểu nội dung đang xem nói về điều gì, biết bối cảnh thời gian, tìm được nguồn tham khảo và đi tiếp tới nội dung có quan hệ. Cách đo và ngưỡng thành công nằm ở Q-08.

**Căn cứ:** [Discovery Report](https://github.com/vietky-org/hub/wiki/Discovery-Report), [Decision Log](https://github.com/vietky-org/hub/wiki/Decision-Log).

## **2\. Primary User**

* **Nhóm chính đã chốt — D-17:** giới trẻ có nhu cầu tìm hiểu lịch sử – văn hóa theo kiểu vãng lai; chủ yếu truy cập khi cần học, kiểm tra hoặc tò mò về một chủ đề.  
* **Nhu cầu:** có điểm bắt đầu dễ hiểu; nắm tóm tắt và bối cảnh; đối chiếu nguồn; tìm tiếp sự kiện, nhân vật, địa danh hoặc nội dung liên quan.  
* **Bối cảnh sử dụng:** một phiên tìm hiểu có mục đích cụ thể; không giả định người dùng đăng nhập hoặc quay lại hằng ngày. Core Flow phải dùng được trên desktop/mobile.  
* **Giới hạn bằng chứng:** khảo sát có 55 người, 41 thuộc mẫu hành vi; mẫu tự chọn và nghiêng về sinh viên. Tourist và người dùng quốc tế chưa được xác nhận là nhóm chính. Không suy ra tuổi cụ thể, mức kiến thức hoặc hiệu quả giao diện từ mẫu này.

**Căn cứ:** D-17; [Discovery Report §4](https://github.com/vietky-org/hub/wiki/Discovery-Report); [Discovery – Survey Data §1–2, §9](https://github.com/vietky-org/hub/wiki/Discovery-%E2%80%93-Survey-Data).

## **3\. MVP Scope**

### **3.1 Quy tắc đọc phạm vi**

* **Đã có quyết định:** nội dung được Decision Log hiện hành xác nhận; đây là căn cứ ưu tiên sản phẩm.  
* **Chi tiết hóa có căn cứ (B):** hành vi đã được nguồn mô tả, được viết lại thành yêu cầu kiểm tra được. B không đồng nghĩa toàn bộ MVP đã được nghiệm thu hoặc mọi chi tiết đã được nhóm duyệt.  
* **Đề xuất chi tiết hóa (P):** hành vi bổ sung để thiết kế và phát triển có thể thực hiện; cần đối chiếu với MVP/User Flow đã thống nhất. Không dùng P như cam kết phạm vi đã chốt. D303 Draft v0.1 xếp R01–R05 (Summary, Context, Source Transparency, Timeline, Related Content) và E01–E03 (Structured Dataset, Shared Data Layer, Dynamic Detail Page) là 8 Must IN. R06–R07 Should, R14–R15 Could và R08–R13 Won’t đều OUT khỏi MVP dự thảo.

### **3.2 Phần cốt lõi có căn cứ hiện hành**

| Hạng mục | Phạm vi trong bản đặc tả | Trạng thái / căn cứ |
| ----- | ----- | ----- |
| Summary, Context, Source Transparency | Nội dung được biên soạn có tóm tắt, bối cảnh và nguồn truy lại; thể hiện trên trang chi tiết và điểm vào phù hợp | Core Direction đã chốt, D-18; chi tiết trình bày ở F-02 và FR-06–FR-09 |
| F-01 Event Timeline | Xem sự kiện theo thời gian và mở đúng trang chi tiết | Core Feature đã chốt, D-19 |
| F-02 Dynamic Detail Page | Dùng dữ liệu chung để hiển thị nội dung và quan hệ của bản ghi được chọn | Technical Enabler, Discovery Report §5; giữ ID từ Spec cũ |
| F-03 Related Content | Xem và mở nội dung liên quan; quan hệ cần có ngữ cảnh dễ hiểu | Core Feature đã chốt, D-19; nhãn quan hệ được chi tiết hóa từ UX Research |
| Structured Dataset và Shared Data Layer | Dataset JSON dùng chung, ID ổn định, liên kết và nguồn; phục vụ cùng một Core Flow | Technical Enablers; D-02, D-06, D-07; schema và khối lượng còn mở |
| Các trang hỗ trợ | Trang chủ, Timeline, ba loại bài chi tiết dùng chung khuôn; giới thiệu/liên hệ cần đối chiếu guide | D302 nêu trang chủ, Timeline và ba loại chi tiết; S-04 kế thừa Spec cũ/guide, cần xác nhận ở Q-02 |

**Nội dung: giữ 968–1400 làm Planning Baseline theo D-21. D303 Draft v0.1 đề xuất 16 mục dữ liệu (2 thời kỳ, 6 sự kiện, 3 nhân vật, 3 địa danh, 2 mục văn hóa), trong đó 12 bài chi tiết. Đây là chỉ tiêu ước lượng chưa được nhóm duyệt; không cam kết bao phủ toàn giai đoạn hoặc có trang riêng cho cả năm nhóm.**

**Nền tảng:** HTML, CSS, JavaScript thuần và JSON dùng chung theo D-06. Backend tùy chọn; Core Flow không có yêu cầu bắt buộc tích hợp API bên ngoài. Chưa chọn routing, schema file, hosting hoặc cơ chế tải dữ liệu cụ thể.

### **3.3 Hạng mục OUT trong D303 Draft — chỉ xem xét khi đổi phạm vi**

| Hạng mục | Điều kiện để đưa vào phạm vi | Chi tiết cần chốt nếu được chọn |
| ----- | ----- | ----- |
| Search | Có nhu cầu tìm trên dataset thực tế và đủ nguồn lực sau Core | Trường tìm kiếm, bí danh, có/không dấu, kết quả rỗng và mở kết quả |
| Filter | Duyệt Timeline/dataset cần thu hẹp bằng thuộc tính đã chuẩn hóa | Tiêu chí lọc, cách kết hợp, xóa lọc và trạng thái không có kết quả |
| Media theo ngữ cảnh | Có tư liệu phù hợp, nguồn và quyền sử dụng được kiểm tra | Nội dung bắt buộc có media, metadata, fallback và công biên soạn |
| Các trang danh mục / đường duyệt phụ | Được chọn trong Sitemap dựa trên nhu cầu và dataset | Loại danh mục, entry point, quan hệ với trang chi tiết |

D303 Draft v0.1 xếp Search/Filter là Should OUT và media/hướng duyệt bổ sung là Could OUT. Chúng vẫn là hướng xem xét lại sau khi Core ổn định, không có FR triển khai trong bản MVP dự thảo. Chỉ chuyển IN bằng quyết định nhóm và cập nhật Spec, User Flow, dữ liệu cùng backlog.

**Căn cứ: Decision Log D-02–D-08, D-18–D-22; D303 Draft v0.1; D302 văn bản đề xuất; Discovery Report §5; Data Research §4; UX Research §3–6.**

## **4\. Core User Flow và cấu trúc trang**

### **4.1 Bảng ánh xạ để đối chiếu Sitemap**

Mã S và UF là ID truy vết của Spec, không phải ID Figma hay URL kỹ thuật. Đã đối chiếu với văn bản D302: trang chủ, Timeline, chi tiết sự kiện/nhân vật/địa danh và hai đường vào. D302 còn ở mức đề xuất; sơ đồ và xử lý nhánh lỗi chờ nhóm xác nhận tại Q-02.

| Mã | Trang / điểm vào | Vai trò và lối đi | Liên kết yêu cầu |
| ----- | ----- | ----- | ----- |
| S-01 | Trang chủ | Giới thiệu giá trị/phạm vi; dẫn vào nội dung chính và giới thiệu/liên hệ | FR-01, FR-02 |
| S-02 | Nội dung chính / Timeline | Duyệt sự kiện theo thời gian; chọn sự kiện để mở S-03 | F-01; FR-03–FR-05 |
| S-03 | Chi tiết nội dung | Có Summary, Context, nội dung chi tiết, nguồn và Related Content; thứ tự Summary → Context → Detail là đề xuất P | F-02/F-03; FR-06–FR-15 |
| S-04 | Giới thiệu/liên hệ | Thông tin nhóm/đồ án và cách liên hệ được cung cấp; quay lại nội dung chính | FR-01, FR-02; không mặc định có form gửi dữ liệu |

D302 đề xuất năm loại trang: trang chủ, Timeline, chi tiết sự kiện, nhân vật và địa danh; ba loại chi tiết dùng chung khuôn S-03. S-04 giới thiệu/liên hệ kế thừa Spec cũ/guide và chưa xuất hiện trong D302; cần xác nhận ở Q-02. Thời kỳ và văn hóa là nhóm dữ liệu, chưa mặc định có trang chi tiết hoặc danh mục riêng.

### **4.2 UF-01 — Luồng chính kế thừa Spec, bổ sung hướng nội dung sau Discovery**

D302 Luồng 1 và D303 Draft v0.1 cùng mô tả trang chủ → Timeline → chi tiết sự kiện → xem nguồn/nội dung liên quan → bài đích hoặc quay lại. D302 đề xuất giữ mốc đã chọn khi quay lại; bố cục và hành vi giữ trạng thái vẫn cần nhóm duyệt ở Q-02.

**Tiền điều kiện:** có dataset mẫu hợp lệ và một sự kiện có liên kết tới nội dung đã tồn tại.

1. Người dùng mở S-02 và thấy sự kiện trên Timeline.  
2. Người dùng chọn một sự kiện.  
3. S-03 mở đúng bản ghi, trình bày tóm tắt, bối cảnh, nội dung và nguồn.  
4. Người dùng xem quan hệ ở Related Content, chọn một nội dung liên quan.  
5. S-03 hiển thị đúng nội dung đích và tiếp tục cho phép đọc, xem nguồn hoặc khám phá.

**Điểm kết thúc:** mở thành công nội dung liên quan hoặc chủ động dừng sau khi đọc. Không bắt buộc đi qua Knowledge Graph, Map, Search hay đăng nhập.

### **4.3 Nhánh bổ sung cần đối chiếu với User Flow**

* **UF-02 — Vào từ trang chủ (D302/D303 Draft): S-01 → S-02 → UF-01; hoặc S-01 → bài chi tiết được giới thiệu → đọc/xem nguồn/Related. Nhãn và danh sách bài giới thiệu cần chốt Q-02.**  
* **UF-03 — Mở trực tiếp nội dung (D302 Luồng 2; D303 Draft): liên kết hợp lệ → S-03 → đọc, xem nguồn hoặc mở Related Content → bài đích; có đường về S-01/S-02 và quay lại bài trước. Cách giữ bối cảnh và route cần chốt Q-02/Q-05.**  
* **UF-04 — Xem nguồn (B/P):** tại S-03, người dùng truy cập nguồn gắn với nội dung. B: nguồn truy lại được; P: metadata và cách tổ chức cụ thể tại FR-08. Không quy định mở tab mới.  
* **UF-E01 — Chưa có quan hệ (B):** vẫn đọc được nội dung; không xuất hiện link hỏng. Cách hiện lời nhắn thuộc P.  
* **UF-E02 — ID thiếu/không tồn tại (P):** thông báo không tìm thấy; có đường về S-02, không hiển thị một bản ghi khác thay thế.  
* **UF-E03 — Quan hệ thiếu đích (P):** không tạo liên kết điều hướng hỏng; nội dung chính vẫn dùng được; lỗi được phát hiện khi kiểm tra dataset.  
* **UF-E04 — Dataset trống/tải lỗi (P):** phân biệt chưa có dữ liệu với không tải được dữ liệu; đưa hành động phù hợp, không để giao diện trống không giải thích.

**Căn cứ: D302 Luồng 1–2, D303 Draft v0.1 §2/§6, Product Specification cũ và UX Research §2–3. D302 chưa có sơ đồ đính kèm; nhánh lỗi do Spec đề xuất cần review ở Q-02.**

## **5\. Feature Specification**

Giữ F-01–F-04 để không làm gãy tham chiếu đang có. Khi trích dẫn, dùng **PS:F-xx** cho chức năng và **DR:F-xx** cho phát hiện trong Discovery Report; hai nhóm ID này khác nhau. Jira/QA dùng **FR-xx/NFR-xx** cho yêu cầu cụ thể.

### **F-01 — Event Timeline**

* **Mục đích:** giúp người dùng hiểu trình tự và tìm sự kiện để đọc.  
* **Phạm vi:** các sự kiện đã biên soạn trong dataset MVP; không bao hàm Map, Search/Filter hoặc Scrollytelling.  
* **Hành vi chính:** hiển thị sự kiện theo niên đại, có tên và thời gian dễ hiểu; chọn sự kiện mở đúng F-02; các sự kiện cùng năm vẫn truy cập riêng được.  
* **Trạng thái đặc biệt:** dataset rỗng, tải lỗi, niên đại không đầy đủ; không tạo ngày chính xác giả. Quy tắc cùng năm/khoảng năm phải chốt ở Q-04.  
* **Dependency:** Structured Dataset, Shared Data Layer, F-02.  
* **Kiểm tra:** chọn nhiều sự kiện và xác minh ID đích; thử hai sự kiện cùng năm, một niên đại không đầy đủ và tập dữ liệu rỗng. FR-03–FR-05, FR-18; NFR-01–NFR-03.  
* **Căn cứ:** D-19; Spec hiện tại F-01; UX Research §3. Core đã chốt, quy tắc ngày chi tiết còn P.

### **F-02 — Dynamic Detail Page và các hướng nội dung cốt lõi**

* **Mục đích:** giúp đọc một nội dung có tóm tắt, bối cảnh và nguồn; làm nền cho Timeline và Related Content.  
* **Phạm vi MVP dự thảo theo D303/D302: bài chi tiết sự kiện, nhân vật và địa danh dùng chung khuôn dữ liệu. Thời kỳ và văn hóa có thể là mục dữ liệu/bối cảnh; trang chi tiết riêng cho chúng nằm ngoài cam kết hiện tại, trừ khi nhóm chốt khác ở Q-05. Đây là Technical Enabler E03.**  
* **Hành vi chính:** tra cứu đúng ID từ dữ liệu chung; Summary và Context xuất hiện trước phần chi tiết dài; nguồn truy lại được; phản ánh sự thiếu chắc chắn hoặc bất đồng của nguồn; có vùng Related Content.  
* **Trạng thái đặc biệt:** thiếu ID/ID không tồn tại; trường tùy chọn chưa có; bản ghi thiếu nguồn hoặc dữ liệu bắt buộc; media không có không làm mất khả năng đọc.  
* **Dependency:** ID, dữ liệu biên soạn, nguồn và quy tắc công bố nội dung.  
* **Kiểm tra: cùng ID từ Timeline hoặc Related Content cho cùng nội dung; thử bài sự kiện, nhân vật, địa danh, bản ghi không có media, ID sai và nguồn bất đồng. FR-06–FR-12, FR-16–FR-19; NFR-04–NFR-06.**  
* **Căn cứ:** D-07, D-18; Discovery Report Technical Enablers; Spec hiện tại F-02; UX §2–3. Thứ tự trình bày và xử lý ID cụ thể là P.

### **F-03 — Related Content**

* **Mục đích:** giảm việc người dùng tự nối các nội dung rời rạc, hỗ trợ khám phá tiếp có ngữ cảnh.  
* **Phạm vi:** quan hệ do nhóm biên soạn giữa các bản ghi có trong dataset; không yêu cầu đồ thị hoặc gợi ý cá nhân hóa.  
* **Hành vi chính:** hiển thị tên nội dung đích và nhãn giải thích quan hệ; chọn liên kết mở đúng F-02; chỉ điều hướng tới đích hợp lệ.  
* **Trạng thái đặc biệt:** không có quan hệ; quan hệ trỏ tới bản ghi chưa có; dữ liệu quan hệ trùng/sai. Không suy ra quan hệ hai chiều nếu dữ liệu chưa mô tả.  
* **Dependency:** ID đích tồn tại, danh sách/chiều quan hệ được chốt, F-02 hoạt động.  
* **Kiểm tra:** sự kiện có quan hệ mở đúng đích; sự kiện không có quan hệ vẫn đọc được; quan hệ thiếu đích không tạo link hỏng. FR-13–FR-15; NFR-04.  
* **Căn cứ:** D-01, D-19; Spec hiện tại F-03; UX Research §3. Nhãn/chiều quan hệ cụ thể cần Q-05.

### **Các thành phần hỗ trợ trong phạm vi bản cập nhật**

* **Structured Dataset E01 / Shared Data Layer E02: một tập JSON thống nhất cho F-01–F-03, ID ổn định, loại, nội dung, niên đại, quan hệ và nguồn. D303 đề xuất 16 mục (12 bài chi tiết) nhưng chưa duyệt danh sách, công biên soạn và schema. FR-16–FR-19; Q-03/Q-05.**  
* **Điều hướng: trang chủ dẫn vào Timeline hoặc bài được giới thiệu; trang chi tiết có đường về trang chủ/Timeline và quay lại nội dung trước. Trang giới thiệu/liên hệ kế thừa Spec cũ và cần xác nhận với guide. FR-01/FR-02/FR-10/FR-20; Q-02.**  
* **F-04 Knowledge Graph:** giữ ID để truy vết nhưng không thuộc Core hiện hành. D-04 đã Superseded; D-20 là Proposed. Không có FR triển khai Graph trong bản này.

## **6\. Functional Requirements**

Mỗi yêu cầu có một ID duy nhất, giữ nguyên khi nội dung được điều chỉnh. Không tái sử dụng ID đã bỏ; ghi trạng thái và quyết định thay thế. Cột B/P dùng theo §3.1. Tiêu chí kiểm tra dưới đây là cách vận hành hóa yêu cầu trong bản cập nhật, chưa phải bằng chứng đã kiểm thử sản phẩm.

| ID | Yêu cầu và hành vi mong đợi | Kiểm tra / kết quả chấp nhận | Truy vết; mức |
| ----- | ----- | ----- | ----- |
| FR-01 | Có trang chủ, nội dung chính, chi tiết và giới thiệu/liên hệ theo vai trò tại §4 | Mở được từng loại trang đã chọn trong Sitemap; xác minh đúng vai trò | S-01–S-04; Spec Cấu trúc trang; B, đối chiếu Q-02 |
| FR-02 | Trang chủ dẫn tới Timeline hoặc bài viết được giới thiệu; từ trang chi tiết có đường về trang chủ/Timeline. Đường tới giới thiệu/liên hệ kế thừa Spec cũ và cần xác nhận Q-02. | Thử cả hai đường vào từ trang chủ theo D302, quay về từ chi tiết và kiểm tra liên kết chính bằng chuột/bàn phím; không có đích thiếu | UF-02; D302 §3–4, D303 Draft §2; đường vào IN dự thảo, cách trình bày chờ Q-02 |
| FR-03 | Timeline hiển thị các sự kiện hợp lệ theo thứ tự thời gian, có tên và niên đại | So sánh thứ tự với dataset mẫu; mỗi sự kiện mở được riêng | F-01; Spec F-01, D-19; B |
| FR-04 | Chọn một sự kiện mở đúng chi tiết theo ID của sự kiện đó | Chọn ít nhất hai sự kiện khác nhau; tiêu đề, ID và nội dung khớp dữ liệu | F-01 → F-02; UF-01; B |
| FR-05 | Sự kiện cùng năm không bị gộp mất; niên đại ước lượng/khoảng năm không bị hiển thị như ngày chính xác | Fixture cùng năm và ngày không đầy đủ; thứ tự nhất quán theo quy tắc Q-04 | F-01; Spec Điểm cần làm rõ; P |
| FR-06 | Trang chi tiết hiển thị bản ghi đúng ID từ dataset chung, gồm tên và loại nội dung | So sánh bản ghi mở từ Timeline và Related Content; không lệch nội dung | F-02; D-06; B |
| FR-07 | Nội dung được xuất bản có Summary và Context ở phần đầu trước nội dung chi tiết dài | Có tóm tắt, giai đoạn/niên đại và bối cảnh phù hợp loại; không hiển thị field rỗng như dữ kiện | F-02; D-18, UX §2–3; P cho cấu trúc chi tiết |
| FR-08 | Người đọc truy lại nguồn gắn với nội dung; đề xuất metadata gồm tên tài liệu, tác giả/cơ quan khi có, URL khi có và thông tin thư mục/vị trí tham chiếu cần thiết | Từ bản ghi tìm đúng nguồn hỗ trợ; sách/PDF có thông tin đủ để tra trang/đoạn liên quan | F-02; D-07/D-18, DATA §4; B về truy nguồn, P về metadata |
| FR-09 | Nội dung phản ánh niên đại chưa chắc chắn hoặc khác biệt giữa các nguồn khi có | Mẫu có bất đồng không được trình bày thành một kết luận chắc chắn không giải thích; nguồn tương ứng được dẫn | F-02; Spec Quy tắc nội dung; B |
| FR-10 | Mở trực tiếp URL của một bản ghi hợp lệ cho cùng nội dung như khi điều hướng từ Timeline | Mở liên kết trực tiếp và tải lại trang; dữ liệu vẫn đúng | F-02; D302 Luồng 2 và D303 Draft §2; hành vi IN của baseline dự thảo, cú pháp route chờ Q-05 |
| FR-11 | ID thiếu/không tồn tại hiển thị trạng thái không tìm thấy và đường về nội dung chính | Thử ID sai và thiếu ID; không crash hoặc hiện nhầm bản ghi | F-02; UF-E02; P |
| FR-12 | Trường tùy chọn/media thiếu không làm hỏng nội dung; không hiện chuỗi undefined/null cho người đọc | Mở bản ghi không có ảnh và field tùy chọn; Summary, Context, nguồn vẫn dùng được | F-02; Spec Dữ liệu trống; P |
| FR-13 | Related Content hiển thị bản ghi đích kèm nhãn giải thích quan hệ | Từng mục có tên đích và quan hệ có nghĩa, lấy từ dữ liệu được biên soạn | F-03; D-19, UX §3; P về nhãn |
| FR-14 | Chọn nội dung liên quan mở đúng bản ghi đích | So ID đích với dataset; mở đúng nội dung ở S-03 | F-03 → F-02; UF-01; B |
| FR-15 | Bản ghi không có quan hệ vẫn đọc được; tham chiếu thiếu đích không tạo link hỏng. D303 đề xuất mỗi bài sự kiện công bố có ít nhất một quan hệ; kiểm thử trạng thái rỗng vẫn bắt buộc, quy tắc công bố chờ Q-03/Q-05. | Thử không có quan hệ và tham chiếu sai; phần chính không lỗi, không có liên kết tới đích không tồn tại | F-03; UF-E01/E03; B về luồng rỗng, P về cách bỏ đích sai |
| FR-16 | Mỗi bản ghi có ID ổn định, duy nhất; các màn sử dụng cùng dataset JSON | Không trùng ID; thay đổi bản ghi mẫu được phản ánh nhất quán trên Timeline/Detail/Related | D-06; Spec Dữ liệu; B |
| FR-17 | Nguồn được tham chiếu bằng sourceIds; các ID nguồn và quan hệ phải phân giải được trong dataset công bố | Kiểm tra toàn bộ tham chiếu trong dataset bàn giao; mọi bản ghi công bố có nguồn truy lại được | DATA §4; D-07; B về nguồn, P về kiểm tra công bố |
| FR-18 | Giao diện phân biệt trạng thái đang tải, không có dữ liệu và tải dữ liệu thất bại khi các trạng thái đó phát sinh | Mô phỏng dữ liệu rỗng/lỗi; có thông báo phù hợp và lối thoát hoặc thử lại theo thiết kế | F-01/F-02; UF-E04; P |
| FR-19 | Bản ghi thiếu nội dung bắt buộc hoặc nguồn được phát hiện trước công bố; không bịa nội dung để điền chỗ thiếu | Kiểm tra fixture thiếu nguồn/summary; bản ghi được giữ lại để sửa, không trình bày là nội dung hoàn chỉnh | D-07/D-18; Q-05/Q-06; P về điều kiện công bố |
| FR-20 | Luồng khám phá có thể bắt đầu và hoàn tất mà không cần tài khoản | Người dùng chưa đăng nhập thực hiện UF-01 và xem nguồn | Spec Đăng nhập chưa có yêu cầu; D-17; P về quy tắc triển khai |

## **7\. Non-functional Requirements**

Các yêu cầu này áp dụng xuyên suốt Core Flow. Không tự đặt ngưỡng hiệu năng, danh sách browser hoặc tiêu chuẩn chứng nhận khi nguồn chưa chốt.

| ID | Yêu cầu | Cách kiểm tra / điều còn mở | Căn cứ; mức |
| ----- | ----- | ----- | ----- |
| NFR-01 | Core Flow đọc và thao tác được trên desktop/mobile; nội dung và nút không bị che/cắt | Thực hiện UF-01 và các nhánh được xác nhận trong phạm vi ở viewport được nhóm chọn; chiều rộng thử cụ thể cần Q-07 | Spec Yêu cầu chất lượng; UX mobile; B cho responsive, P cho nhánh bổ sung |
| NFR-02 | Tương tác cơ bản dùng được bằng bàn phím; nội dung và trạng thái dễ hiểu | Thử điều hướng, mở chi tiết, Related Content và nguồn; đề xuất focus rõ, thứ tự hợp lý, tên liên kết có nghĩa | Spec Khả dụng; B, chi tiết focus là P |
| NFR-03 | Core Flow hoạt động trên các trình duyệt thuộc phạm vi kiểm thử của đồ án | Q-07 chốt browser/phiên bản; lưu kết quả theo từng môi trường. Team Workflow hiện chưa có ma trận này | Spec Tương thích; B, ma trận còn mở |
| NFR-04 | Dataset giữ tính nhất quán giữa ID, nguồn, niên đại và quan hệ; nội dung biên soạn có thể kiểm tra | Review dataset công bố: không trùng ID, không thiếu nguồn, không có link nội bộ thiếu đích; fixture lỗi vẫn có fallback | D-06/D-07; Spec Dữ liệu; B/P |
| NFR-05 | Nội dung/media có nguồn phù hợp; khi dùng media phải ghi công và có căn cứ quyền sử dụng | Rà soát từng tài sản trước khi công bố; không suy từ khả năng truy cập sang quyền đăng lại | DATA §2; Spec Nội dung; B |
| NFR-06 | Triển khai theo HTML/CSS/JavaScript thuần và ràng buộc học phần; code/dataset dễ review | Review cấu trúc và phần phụ thuộc; kiểm tra điều được phép theo Project Guide trước chọn thư viện/template | D-06; Project Intake; B |
| NFR-07 | Core Flow có phản hồi tải/lỗi và hiệu năng đủ cho dataset bàn giao | Hiện chưa có ngưỡng được chốt. Q-07 xác định thiết bị, mạng, dataset, phép đo và ngưỡng; không tự đặt SLA/LCP cụ thể | Spec Ngưỡng hiệu năng chưa xác định; P |

# **8\. Out of Scope**

| Hạng mục | Phân loại hiện hành và giới hạn |
| ----- | ----- |
| F-04 Knowledge Graph | Ngoài Core hiện hành; D-04 Superseded, D-20 Proposed. Không mặc định phải có prototype hoặc bản đầy đủ để bàn giao Core |
| Historical Map / Interactive SVG Map / Interactive Map | D-05 Active: chưa làm; D-20 giữ hướng mở rộng ở Proposed, không hủy D-05 |
| Quiz, Gamification, Scrollytelling | Deferred theo Discovery; không là dependency của Timeline hoặc Related Content |
| Trình xem 3D/360 tự xây | Deferred theo UX; dẫn nguồn ngoài khi phù hợp không đồng nghĩa tự xây trình xem |
| Tự động sinh Summary hoặc quan hệ bằng AI | Không có yêu cầu hiện hành; Summary và quan hệ ở đây do nhóm biên soạn |
| Tài khoản, hồ sơ cá nhân, bình luận, lưu tiến trình, CMS | Chưa có yêu cầu/ quyết định đưa vào phạm vi; không coi là chức năng MVP được duyệt |
| Dataset đầy đủ toàn giai đoạn hoặc mở rộng ngoài 968–1400 | Chưa cam kết; D-22 chỉ xác nhận đủ nguồn để bắt đầu Sample Dataset, không xác nhận Full Dataset Feasibility |

Search/Filter là Should OUT; media theo ngữ cảnh và đường duyệt bổ sung là Could OUT theo D303 Draft. Chúng không được âm thầm chuyển thành yêu cầu MVP; nếu nhóm bổ sung, cập nhật quyết định, Scope, FR, flow, dữ liệu và kiểm thử.

**Căn cứ:** [Decision Log D-05/D-08/D-20/D-22](https://github.com/vietky-org/hub/wiki/Decision-Log); [Discovery Report §5](https://github.com/vietky-org/hub/wiki/Discovery-Report); [UX Research §6](https://github.com/vietky-org/hub/wiki/Discovery-%E2%80%93-UX-Research).

## **9\. Open Questions / Assumptions**

### **9.1 Câu hỏi cần xử lý**

Chưa gán cá nhân hoặc hạn xử lý khi nguồn chưa có phân công. Cột Vai trò cần xác nhận là đề xuất phối hợp.

| ID | Câu hỏi / dữ liệu cần bổ sung | Tác động và điều kiện đóng | Vai trò cần xác nhận |
| ----- | ----- | ----- | ----- |
| Q-01 | D303 MVP Scope Definition: https\://docs.google.com/document/d/1z2zbhmCEdNmBJawXIsotXh3IBzMe0WJ7ONZsUYGp-tE/edit — Draft v0.1, Proposed/Pending Team Review. Must R01–R05 và E01–E03 IN; Should R06–R07, Could R14–R15, Won’t R08–R13 OUT. Cần cả 3 thành viên xác nhận phiên bản cuối. | D303 đã tìm thấy và ánh xạ vào §3, §5–§8. Chưa đóng: Draft v0.1 đang Pending Team Review; khi cả 3 thành viên chốt phiên bản, đối chiếu lại các dòng thay đổi và ghi link/phiên bản được duyệt. | Product Team |
| Q-02 | D302 Information Architecture & User Flow: https\://docs.google.com/document/d/1YVEn0umR8io6UJ4cfAqK1aosS4F1szDdE\_v\_kyNwrFA/edit — có hai đường vào, năm loại trang đề xuất và luồng quay lại. Tài liệu còn là phương án đề xuất; sơ đồ/Figma và nhánh lỗi chưa chốt. | Đã ánh xạ văn bản D302 vào §4 và FR-02/10. Chưa đóng: nhóm xác nhận sơ đồ Sitemap/User Flow và xử lý khác biệt về trang giới thiệu/liên hệ, giữ vị trí Timeline và nhánh lỗi. | Product \+ Design |
| Q-03 | D303 Draft v0.1 đề xuất 16 mục (2 thời kỳ, 6 sự kiện, 3 nhân vật, 3 địa danh, 2 văn hóa), 12 bài chi tiết; cần chọn danh sách bản ghi, quan hệ, nguồn và đo công biên soạn/review trước khi chốt chỉ tiêu. | Quyết định nội dung bàn giao, độ sâu Related Content, nhu cầu Search/Filter. Đóng bằng manifest/budget được nhóm thống nhất | Product \+ Content |
| Q-04 | Xếp thứ tự cùng năm, khoảng năm, niên đại ước lượng và mốc ranh giới 1054 như thế nào? | Cần trước triển khai quy tắc Timeline. Đóng bằng ví dụ dữ liệu và kết quả mong đợi thống nhất | Content \+ Development |
| Q-05 | Trường bắt buộc từng loại, có chi tiết thời kỳ không, schema/route, loại và chiều quan hệ? | Cần trước chốt data contract và thiết kế chi tiết. Đóng bằng schema mẫu, bảng nhãn quan hệ và URL mẫu | Product \+ Development |
| Q-06 | Source/Content Policy: metadata tối thiểu, mức kiểm tra chéo, xử lý nguồn bất đồng và điều kiện xuất bản? | Cần trước công bố dataset. Đóng bằng checklist nội dung, nguồn/media và người review | Product \+ Content |
| Q-07 | Browser/viewport, thiết bị/mạng thử, ngưỡng hiệu năng và tiêu chí Core ổn định? | Cần trước xác nhận chất lượng/bàn giao và mở rộng theo D-08. Đóng bằng ma trận QA và tiêu chí đo được | Development \+ QA |
| Q-08 | Người dùng nhận giá trị gì hơn cách tìm bằng Search/AI; đo sự hiểu nội dung và khả năng khám phá bằng cách nào? | Cần kiểm chứng giá trị và thiết kế; không chặn ghi nhận D-17–D-19. Đóng bằng mục tiêu test, kết quả và quyết định tiếp theo | Product \+ UX |

### **9.2 Giả định dùng để soạn bản này**

* **A-01:** giữ Planning Baseline 968–1400 cho tới khi có quyết định thay đổi; không coi đây là ưu tiên thời kỳ đã được người dùng xác nhận.  
* **A-02:** Summary, Context và quan hệ do nhóm biên soạn; không thêm chức năng AI hoặc gợi ý tự động.  
* **A-03: dữ liệu thử có cả bài có quan hệ và bài không có quan hệ để kiểm tra fallback. D303 Draft đề xuất mỗi bài sự kiện công bố có ít nhất một quan hệ; quy tắc này chưa được nhóm duyệt và không loại bỏ việc kiểm thử trạng thái rỗng.**  
* **A-04: đường vào trực tiếp có trong D302 và D303 Draft; giữ vị trí Timeline khi quay lại là đề xuất D302. Các nhánh lỗi do Spec bổ sung cần nhóm duyệt, không mặc định là sơ đồ User Flow chính thức.**

# **10\. Đối chiếu tính nhất quán và truy xuất nguồn**

| Chủ đề | Nguồn / tình trạng đã đọc | Cách xử lý trong bản này | Trạng thái |
| ----- | ----- | ----- | ----- |
| Primary User | Spec cũ chưa xác định; D-17 và Discovery đã chốt | §2 dùng D-17; không tiếp tục để người dùng mục tiêu chưa rõ | Đã hòa giải trong bản cập nhật |
| Vấn đề và mục tiêu | DR P-01–P-03, D-16; fragmentation là vấn đề chính | §1 gắn mục tiêu với Summary/Context/nguồn/khám phá | Phù hợp; giá trị đo được còn Q-08 |
| Timeline/Related Content | D-19 là Active; UX ghi Needs Validation và một số diễn đạt trước khi chốt Core | PS:F-01/03 là Core theo quyết định; hiệu quả UX vẫn cần test | Phân biệt quyết định ưu tiên với bằng chứng hiệu quả |
| Knowledge Graph | Spec cũ giữ Core Baseline; D-04 Superseded, D-20 Proposed | Giữ F-04 để truy vết, đưa ngoài Core hiện hành ở §8 | Đã hòa giải trong bản cập nhật; trang wiki cũ còn cần đồng bộ |
| Hướng nội dung | D-18; UX Context trước Detail; DATA nguồn bằng sourceIds | F-02, FR-07–FR-09/17 | Có căn cứ; chi tiết trình bày/metadata còn P |
| Dữ liệu / phạm vi lịch sử | D-02/D-21/D-22; DATA mới xác định nguồn và loại dữ liệu | §3 giữ 5 nhóm và 968–1400 Planning Baseline; 16 mục/12 bài là chỉ tiêu D303 Draft chưa duyệt | Phù hợp; Q-03/Q-05/Q-06 |
| Search/Filter và mở rộng | DR Conditional/Deferred; D-08 | §3.3/§8 không nâng thành yêu cầu bắt buộc | D303 Draft xếp Should/Could OUT; cần xác nhận baseline ở Q-01 |
| Core Flow | Spec cũ mô tả Timeline → Detail → Related | UF-01, FR-03/04/06/14/15 | Bảo toàn luồng đã có |
| Sitemap/User Flow đã thống nhất | Đã tìm D302 Information Architecture & User Flow; có hai luồng bằng văn bản và năm loại trang đề xuất, chưa có sơ đồ đính kèm | §4 ánh xạ hai đường vào D302/D303; S-04 từ Spec cũ/guide và các nhánh lỗi vẫn chờ quyết định | Đã đối chiếu văn bản, còn chờ sơ đồ/nhóm xác nhận Q-02 |
| MVP Scope đã thống nhất | Đã tìm D303 Draft v0.1, Proposed/Pending Team Review; có phân loại 18 hạng mục và chỉ tiêu 16 mục dữ liệu đề xuất | §3, §5–§8 ánh xạ 8 Must IN, 10 mục Should/Could/Won’t OUT theo D303; chưa coi là phạm vi được duyệt | Đã đối chiếu bản dự thảo; chờ cả 3 thành viên duyệt D303 tại Q-01 |
| Ma trận QA | Spec cũ dẫn Team Workflow; bản Workflow hiện không có browser/viewport | NFR-03/NFR-07 ghi rõ thông số còn thiếu | Q-07 |

## **11\. Điều kiện dùng làm Source of Truth và quản lý thay đổi**

### **11.1 Đối chiếu Acceptance Criteria của task**

| Acceptance Criterion | Kết quả của bản cập nhật |
| ----- | ----- |
| Product Goal / Primary User theo quyết định hiện hành | Đã cập nhật §1–2 theo Discovery và D-17–D-19 |
| MVP Scope đúng phạm vi nhóm thống nhất | Đã ánh xạ D303 Draft v0.1: R01–R05 và E01–E03 Must IN; R06–R07 Should OUT; R14–R15 Could OUT; R08–R13 Won’t OUT. Chờ cả 3 thành viên duyệt chỉ tiêu dữ liệu và baseline. |
| Mỗi chức năng MVP có mục đích, phạm vi, hành vi | Đã đặc tả F-01–F-03 và thành phần hỗ trợ; nếu Q-01 bổ sung chức năng cần mở rộng §5/§6 |
| Functional Requirements có tham chiếu nhất quán | Có FR-01–FR-20, ánh xạ feature/flow và cách kiểm tra; giữ feature ID cũ |
| Non-functional Requirements quan trọng được ghi nhận | Có NFR-01–NFR-07; không bịa thông số còn thiếu |
| Phù hợp Sitemap / User Flow hiện tại | Đã đối chiếu hai luồng văn bản D302 và D303; sơ đồ chưa đính kèm, trang giới thiệu/liên hệ và nhánh lỗi cần nhóm xác nhận ở Q-02. |
| Out of Scope rõ | Có §8, phân biệt ngoài Core, Deferred và Conditional |
| Không có mâu thuẫn lớn giữa các tài liệu | Đã phát hiện và ghi rõ xung đột/điểm mở D302–D303–Spec: bản Draft chưa duyệt, loại bài chi tiết, chỉ tiêu quan hệ, trang giới thiệu, sơ đồ và QA. Chưa xác nhận không còn mâu thuẫn cho tới khi Q-01/Q-02 đóng. |
| Có Open Questions / Assumptions | Có Q-01–Q-08 và A-01–A-04, tác động và điều kiện đóng |

### **11.2 Hoàn tất bàn giao tài liệu**

1. D303 và D302 đã có link; cập nhật phiên bản sau khi nhóm duyệt, bổ sung sơ đồ User Flow và giải quyết các dòng P chịu tác động.  
2. Chốt các câu hỏi cần thiết trước triển khai phần liên quan. Câu hỏi còn mở phải ghi rõ phạm vi ảnh hưởng, không được che bằng trạng thái hoàn tất.  
3. Đưa nội dung được nhóm xác nhận vào trang Product Specification chính thức và gắn link từ project/wiki; xác định rõ bản nào là Source of Truth để tránh hai bản khác nhau cùng có hiệu lực.  
4. Một thành viên khác kiểm tra kết quả và bằng chứng theo Team Workflow. Chỉ đánh dấu task hoàn tất khi các tiêu chí thực sự đạt.

### **11.3 Quy tắc truy vết**

* Mỗi Jira issue triển khai ghi FR/NFR liên quan, kết quả mong muốn, AC và link Figma/dataset/phụ thuộc khi có; không chỉ dùng tên feature.  
* PR dẫn issue và bằng chứng kiểm tra; đặc tả giữ hành vi chung, Jira giữ phần việc, GitHub giữ triển khai.  
* Thêm/giảm chức năng cần ghi quyết định, cập nhật Scope → Feature → FR/NFR → Flow/Sitemap → AC/backlog. Không tái dùng ID yêu cầu đã bỏ.  
* Quy trình này kế thừa [Team Workflow](https://github.com/vietky-org/hub/wiki/Team-Workflow) và [Decision Log D-12–D-15](https://github.com/vietky-org/hub/wiki/Decision-Log); không tự tạo issue, gán người hoặc thay đổi trạng thái công việc trong lần cập nhật này.

## **12\. Tài liệu tham chiếu**

Tất cả tài liệu wiki dưới đây được đọc từ bản hiện hành của kho wiki do người dùng cung cấp tại commit nêu ở đầu trang. Không dùng bản web cache cũ để quyết định phạm vi.

| Mã | Tài liệu | Vai trò |
| ----- | ----- | ----- |
| DR | [Discovery Report](https://github.com/vietky-org/hub/wiki/Discovery-Report) | User Problem, Primary User, Core Direction/Feature, Conditional/Deferred |
| DL | [Decision Log](https://github.com/vietky-org/hub/wiki/Decision-Log) | Trạng thái quyết định D-01–D-22; ưu tiên khi tài liệu cũ chưa đồng bộ |
| PS | [Product Specification hiện tại](https://github.com/vietky-org/hub/wiki/Product-Specification) | Feature ID, Core Flow ban đầu, cấu trúc trang, yêu cầu chất lượng |
| PI | [Project Intake](https://github.com/vietky-org/hub/wiki/Project-Intake) | Ràng buộc, giai đoạn và câu hỏi Product Definition |
| DATA | [Discovery – Data Research](https://github.com/vietky-org/hub/wiki/Discovery-%E2%80%93-Data-Research) | Nguồn, vai trò dữ liệu, sourceIds và giới hạn khả thi |
| UX | [Discovery – UX Research](https://github.com/vietky-org/hub/wiki/Discovery-%E2%80%93-UX-Research) | Entry point, Timeline, quan hệ có nhãn, nội dung, media/mobile |
| SD | [Discovery – Survey Data](https://github.com/vietky-org/hub/wiki/Discovery-%E2%80%93-Survey-Data) | Phạm vi và giới hạn bằng chứng người dùng |
| TW | [Team Workflow](https://github.com/vietky-org/hub/wiki/Team-Workflow) | Ready/Done, xác minh kết quả, liên kết issue/PR và quản lý thay đổi |
| MVP | D303 MVP Scope Definition — Draft v0.1, Proposed/Pending Team Review: https\://docs.google.com/document/d/1z2zbhmCEdNmBJawXIsotXh3IBzMe0WJ7ONZsUYGp-tE/edit | Đã đối chiếu bản dự thảo; còn cần link phiên bản được 3 thành viên duyệt ở Q-01 |
| FLOW | D302 Information Architecture & User Flow — văn bản đề xuất: https\://docs.google.com/document/d/1YVEn0umR8io6UJ4cfAqK1aosS4F1szDdE\_v\_kyNwrFA/edit | Đã đối chiếu văn bản; sơ đồ và quyết định nhóm còn cần bổ sung tại Q-02 |