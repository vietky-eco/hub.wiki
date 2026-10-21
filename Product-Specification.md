## **1\. Mục tiêu sản phẩm**

Việt Ký giúp người trẻ tìm hiểu lịch sử và văn hóa Việt Nam theo một hành trình có cấu trúc: tìm sự kiện, nắm ý chính, hiểu bối cảnh, kiểm tra nguồn và mở nội dung liên quan. Sản phẩm giảm công sức tự ghép thông tin phân tán giữa nhiều nguồn.

**Người dùng chính:** giới trẻ truy cập khi cần học, kiểm tra một thông tin hoặc tò mò về chủ đề lịch sử – văn hóa. Họ có thể bắt đầu từ trang chủ hoặc mở thẳng một bài được chia sẻ; không cần tài khoản.

**Phạm vi lịch sử của MVP:** các nội dung được tuyển chọn thuộc giai đoạn 968–1400, gồm Đại Cồ Việt và Đại Việt. Việt Ký không cam kết bao phủ toàn bộ giai đoạn.

## **2\. Phạm vi MVP**

**Chức năng dành cho người dùng:** (1) trang chủ và lối vào khám phá; (2) Timeline sự kiện; (3) danh mục bài viết theo loại và thời kỳ; (4) tìm kiếm bài viết; (5) lọc kết quả; (6) trang chi tiết dùng chung; (7) Summary và Context; (8) thông tin nguồn; (9) nội dung liên quan. Cả chín chức năng đều thuộc MVP và phải hoạt động trên dữ liệu đã công bố.

**Nền tảng bắt buộc:** Structured Dataset, Shared Data Layer và Dynamic Detail Page. Dữ liệu JSON dùng chung, ID ổn định; tìm kiếm và lọc chạy phía trình duyệt, không cần dịch vụ máy chủ.

**Dataset bàn giao tối thiểu:** 2 bản ghi thời kỳ, 6 bài sự kiện, 3 bài nhân vật, 3 bài địa danh và 2 mục văn hóa gắn bối cảnh; tổng 16 mục, trong đó 12 bài chi tiết. Chỉ công bố mục đã đủ nội dung và được kiểm nguồn.

**Ranh giới loại nội dung:** danh mục và kết quả tìm kiếm chỉ dẫn tới 12 bài chi tiết thuộc ba loại sự kiện, nhân vật, địa danh. Thời kỳ dùng để phân nhóm và cung cấp bối cảnh; mục văn hóa bổ sung bối cảnh trong bài. Không yêu cầu trang chi tiết riêng cho thời kỳ và văn hóa. Mỗi bài sự kiện công bố có ít nhất một liên kết nội dung liên quan hợp lệ; bài nhân vật/địa danh có thể không có liên kết.

## **3\. Cấu trúc trang và luồng sử dụng**

| Mã | Loại trang | Vai trò |
| ----- | ----- | ----- |
| S-01 | Trang chủ | Giới thiệu sản phẩm và nội dung nổi bật; dẫn vào Timeline và Danh mục. |
| S-02 | Timeline | Hiển thị sự kiện theo thời gian; chọn mục mở chi tiết. |
| S-03 | Trang chi tiết | Một khuôn cho sự kiện, nhân vật, địa danh; có Summary, Context, nội dung chính, nguồn và liên kết liên quan. |
| S-04 | Danh mục khám phá | Liệt kê bài đã công bố; tìm kiếm và lọc theo loại/thời kỳ trên cùng tập dữ liệu. |
| S-05 | Giới thiệu/liên hệ | Giới thiệu website, nhóm thực hiện và cách liên hệ. |

**UF-01 — Khám phá theo thời gian:** S-01 → S-02 → chọn sự kiện → S-03 → đọc Summary/Context và nguồn → chọn Related Content → S-03 của bài đích. Có lối trở lại Timeline hoặc Danh mục.

**UF-02 — Mở trực tiếp một bài:** mở URL được chia sẻ → S-03 hiển thị đúng bài → xem nguồn hoặc nội dung liên quan → trở lại bài trước, S-01, S-02 hoặc S-04. Tải lại URL vẫn hiển thị cùng bài.

**UF-03 — Tìm hoặc duyệt bài:** S-01 → S-04 → duyệt danh sách, nhập từ khóa hoặc chọn bộ lọc → xem kết quả → S-03 bài đã chọn → quay lại S-04 với từ khóa và bộ lọc được giữ trong URL. Kết quả rỗng có hướng dẫn xóa từ khóa/bộ lọc.

**Điều hướng:** thanh điều hướng cho truy cập S-01, S-02, S-04 và S-05. Từ trang chi tiết có đường về Timeline/Danh mục. Tên liên kết nêu rõ nội dung đích; liên kết nguồn bên ngoài ghi rõ tài liệu/đơn vị đích.

## **4\. Đặc tả chức năng**

### **F-01 — Trang chủ và điều hướng**

**Mục đích:** cho người dùng hiểu Việt Ký có gì và chọn cách bắt đầu.

**Phạm vi:** giới thiệu ngắn, ít nhất một bài nổi bật đã công bố, lối vào Timeline và Danh mục; thanh điều hướng thống nhất.

**Hành vi:** mỗi lối vào mở đúng trang/bài; không hiển thị thẻ nội dung chưa công bố.

### **F-02 — Event Timeline**

**Mục đích:** định vị sự kiện theo trình tự lịch sử.

**Phạm vi:** chỉ bài sự kiện đã công bố, mỗi mục có tên, niên đại và tóm tắt ngắn.

**Hành vi:** sắp xếp ổn định, giữ sự kiện cùng năm riêng biệt và mức độ chính xác gốc; chọn mục mở đúng ID. Dữ liệu rỗng hoặc lỗi có thông báo và hành động phù hợp.

### **F-03 — Danh mục khám phá**

**Mục đích:** giúp tiếp cận bài nhân vật, địa danh và sự kiện ngoài đường Timeline.

**Phạm vi:** danh sách 12 bài chi tiết đã công bố, mỗi thẻ có tiêu đề, loại, thời kỳ và Summary ngắn; không tạo các trang danh mục riêng cho từng loại.

**Hành vi:** duyệt danh sách và mở đúng bài; kết quả tìm kiếm/lọc hiển thị trong cùng trang.

### **F-04 — Tìm kiếm**

**Mục đích:** tìm nhanh một bài đã biết tên hoặc chủ đề.

**Phạm vi:** tìm phía trình duyệt trong tiêu đề và Summary của bài đã công bố; không tìm toàn văn, không tìm nguồn ngoài website.

**Hành vi:** không phân biệt chữ hoa/thường và dấu tiếng Việt; hiển thị số kết quả, hỗ trợ xóa từ khóa và trạng thái không tìm thấy; kết quả mở đúng bài.

### **F-05 — Bộ lọc**

**Mục đích:** thu hẹp danh sách bài theo mối quan tâm.

**Phạm vi:** lọc theo loại bài (sự kiện, nhân vật, địa danh) và thời kỳ thuộc dataset; mỗi nhóm chọn một giá trị hoặc Tất cả.

**Hành vi:** áp dụng đồng thời với từ khóa, cập nhật số kết quả và trạng thái rỗng; có thao tác xóa toàn bộ. Từ khóa/bộ lọc nằm trong URL để quay lại hoặc chia sẻ cùng trạng thái.

### **F-06 — Dynamic Detail Page**

**Mục đích:** đọc bài hoàn chỉnh từ mọi lối vào.

**Phạm vi:** một khuôn cho sự kiện, nhân vật, địa danh; có tiêu đề, loại, thời gian/thời kỳ, Summary, Context, nội dung chính, nguồn và Related Content hợp lệ.

**Hành vi:** đọc theo ID ổn định, mở trực tiếp và tải lại được. Sự kiện nêu diễn biến/kết quả, nhân vật nêu vai trò, địa danh nêu vị trí và ý nghĩa. Trường tùy chọn thiếu được ẩn; ID sai có trang không tìm thấy và lối quay về.

### **F-07 — Summary và Context**

**Mục đích:** giúp nắm ý chính trước khi đọc dài và hiểu vị trí của bài trong câu chuyện lịch sử.

**Phạm vi:** mỗi bài công bố có Summary ngắn và Context gồm thời kỳ, mốc liên quan hoặc hoàn cảnh cần biết.

**Hành vi:** hiển thị trước nội dung chính; thông tin chưa chắc chắn được diễn đạt đúng mức độ, không tự tạo niên đại chính xác.

### **F-08 — Minh bạch nguồn**

**Mục đích:** cho phép kiểm tra thông tin và truy lại tài liệu tham khảo.

**Phạm vi:** mỗi bài có ít nhất một nguồn, hiển thị tên, tác giả/cơ quan khi có và URL hoặc chỉ dẫn thư mục/vị trí tra cứu.

**Hành vi:** liên kết ngoài mở tài liệu đích, trích dẫn thiếu thông tin bắt buộc không được công bố; điểm bất đồng nguồn được nêu gần nội dung liên quan.

### **F-09 — Related Content**

**Mục đích:** giúp khám phá mối liên hệ giữa các bài.

**Phạm vi:** quan hệ biên soạn giữa các bài đã công bố, có tên đích và nhãn giải thích như “người chỉ huy”, “địa điểm diễn ra”.

**Hành vi:** mở đúng ID; không hiển thị đích thiếu, không tự suy ra quan hệ hai chiều; bài không có quan hệ vẫn đọc được.

## **5\. Functional Requirements**

Mỗi mã FR là một yêu cầu duy nhất để backlog và kiểm thử tham chiếu. Các yêu cầu dưới đây áp dụng cho MVP.

| ID | Yêu cầu | Tiêu chí kiểm tra |
| ----- | ----- | ----- |
| FR-01 | Có S-01 đến S-05 theo vai trò ở mục 3\. | Mở được từng loại trang; các liên kết điều hướng không trỏ tới trang thiếu. |
| FR-02 | S-01 dẫn tới Timeline, Danh mục và ít nhất một bài được giới thiệu. | Đi được cả ba đường vào bằng chuột, chạm và bàn phím. |
| FR-03 | Timeline chỉ hiện sự kiện đã công bố theo thứ tự thời gian, có tên, niên đại và tóm tắt. | Đối chiếu thứ tự và nội dung từng mục với dataset. |
| FR-04 | Chọn sự kiện mở đúng bài theo ID. | Chọn hai sự kiện khác nhau; tiêu đề/nội dung đích khớp dữ liệu. |
| FR-05 | Sự kiện cùng năm hiển thị riêng; nhãn thời gian giữ mức độ chính xác gốc. | Thử hai sự kiện cùng năm, khoảng năm và niên đại ước lượng. |
| FR-06 | Trang chi tiết lấy đúng bản ghi từ dữ liệu dùng chung và hiển thị loại nội dung. | Mở cùng ID từ Timeline, liên kết trực tiếp và Related Content cho kết quả nhất quán. |
| FR-07 | Bài công bố có Summary và Context trước nội dung dài. | Người đọc thấy ý chính, mốc thời gian và bối cảnh mà không phải đọc hết bài. |
| FR-08 | Mỗi bài cho phép truy lại nguồn tham khảo của nội dung. | Từ bài xác định được tên nguồn, tác giả/cơ quan nếu có, URL hoặc thông tin thư mục/vị trí cần tra. |
| FR-09 | Thông tin chưa chắc chắn hoặc khác nhau giữa nguồn được diễn đạt đúng mức độ chắc chắn. | Trường hợp mẫu không bị trình bày thành kết luận chắc chắn không giải thích. |
| FR-10 | URL bài hợp lệ hoạt động khi mở trực tiếp và tải lại. | Mở URL từ cửa sổ mới, tải lại; cùng ID hiển thị cùng bài. |
| FR-11 | ID thiếu hoặc không tồn tại có trang không tìm thấy và lối quay về. | Không crash, không tự hiện một bài khác. |
| FR-12 | Trường tùy chọn và ảnh thiếu không cản việc đọc. | Không hiện “undefined/null”; phần nội dung bắt buộc vẫn dùng được. |
| FR-13 | Related Content có tên bài đích và nhãn giải thích quan hệ. | Mỗi liên kết hợp lệ có nhãn rõ nghĩa và đúng đích. |
| FR-14 | Chọn nội dung liên quan mở đúng bản ghi đích. | ID, tiêu đề và nội dung bài đích khớp dataset. |
| FR-15 | Không có quan hệ hoặc quan hệ sai không làm hỏng bài. | Thử fixture rỗng và ID đích không tồn tại; không có link hỏng. |
| FR-16 | Mỗi bản ghi có ID duy nhất, ổn định; các màn hình dùng cùng tập JSON. | Không trùng ID; sửa bản ghi mẫu được phản ánh nhất quán. |
| FR-17 | Tham chiếu nguồn và quan hệ trong dữ liệu công bố phân giải được. | Kiểm tra toàn bộ sourceId/targetId; không có tham chiếu mồ côi. |
| FR-18 | Giao diện phân biệt đang tải, dữ liệu rỗng và tải lỗi. | Mô phỏng từng trạng thái, có thông báo và hành động phù hợp. |
| FR-19 | Bản ghi thiếu trường bắt buộc hoặc thiếu nguồn không được công bố. | Kiểm tra dữ liệu trước xuất bản; bản ghi lỗi bị giữ lại để sửa. |
| FR-20 | UF-01, UF-02 và UF-03 dùng được khi chưa đăng nhập. | Người dùng vô danh xem bài, nguồn và nội dung liên quan. |
| FR-21 | Trang chi tiết có đường tới S-01, S-02 và S-04; hỗ trợ quay lại nội dung trước. | Thử từ Timeline và URL trực tiếp; không rơi vào ngõ cụt. |
| FR-22 | Trang chủ giới thiệu ít nhất một bài đã công bố. | Mục giới thiệu mở đúng bài, không lặp dữ liệu thiếu hoặc bản nháp. |
| FR-23 | S-04 liệt kê mọi bài chi tiết đã công bố với tiêu đề, loại, thời kỳ và Summary ngắn. | Đối chiếu đủ 12 bài; không có thẻ dẫn đến thời kỳ/văn hóa chưa có trang chi tiết. |
| FR-24 | Chọn thẻ trong Danh mục mở đúng URL bài theo ID. | Thử ít nhất một bài của mỗi loại sự kiện, nhân vật, địa danh. |
| FR-25 | Tìm kiếm trong tiêu đề và Summary của bài công bố, không phân biệt hoa/thường và dấu tiếng Việt. | Từ khóa có dấu/không dấu trả kết quả tương ứng; bài không khớp không xuất hiện. |
| FR-26 | Danh mục cho lọc theo loại bài và thời kỳ, mỗi nhóm có lựa chọn Tất cả. | Chọn lần lượt từng loại và thời kỳ; kết quả chỉ gồm bài khớp. |
| FR-27 | Từ khóa và hai bộ lọc kết hợp trên cùng tập bài đã công bố. | Thay từng điều kiện cập nhật kết quả và số lượng; không lộ bài nháp. |
| FR-28 | Khi không có kết quả, có thông báo rõ và thao tác xóa từ khóa/bộ lọc. | Nhập từ khóa không khớp hoặc tổ hợp lọc rỗng; xóa điều kiện khôi phục danh sách. |
| FR-29 | URL S-04 lưu trạng thái từ khóa và bộ lọc hợp lệ. | Quay lại từ bài chi tiết, tải lại hoặc mở URL chia sẻ giữ cùng kết quả; giá trị sai trở về Tất cả. |
| FR-30 | Điều hướng toàn site cho vào Trang chủ, Timeline, Danh mục, Giới thiệu/liên hệ. | Đi được từ mọi trang và không có lối dẫn tới trang thiếu. |

## **6\. Dữ liệu và quy tắc nội dung**

**Data contract tối thiểu:** bản ghi nội dung có id, type, title, summary, context, body, periodIds, sourceIds và trạng thái công bố; sự kiện có khóa sắp xếp thời gian và nhãn niên đại hiển thị. Quan hệ có targetId và nhãn giải thích. Nguồn có ID, tên tài liệu, tác giả/cơ quan khi xác định được, thông tin xuất bản và URL hoặc chỉ dẫn thư mục/trang. Mỗi ID là duy nhất; không tái sử dụng ID cho nội dung khác. Danh mục, tìm kiếm và bộ lọc chỉ đọc các bài sự kiện, nhân vật, địa danh đã công bố từ cùng tập dữ liệu; type và periodIds là giá trị lọc, title và summary là văn bản tìm kiếm.

**Kiểm soát xuất bản:** mỗi bài phải có Summary, Context, nội dung chính và ít nhất một nguồn truy lại được. Mốc ước lượng được ghi rõ; bất đồng nguồn được nêu tại chỗ liên quan. Quan hệ chỉ trỏ tới bài đã công bố và được biên soạn có ý nghĩa. Ảnh, nếu có, phải có chú thích, nguồn và quyền sử dụng phù hợp; ảnh hiện nay không được trình bày như ảnh của thời kỳ lịch sử.

**Quy tắc thời gian:** lưu riêng khóa sắp xếp và nhãn hiển thị. Với sự kiện cùng khóa, dùng thứ tự biên soạn ổn định rồi ID để tránh kết quả ngẫu nhiên. Không tự suy từ một mốc năm thành ngày/tháng chính xác.

## **7\. Non-functional Requirements**

| ID | Yêu cầu | Kiểm tra |
| ----- | ----- | ----- |
| NFR-01 | UF-01 đến UF-03 dùng được trên desktop và mobile; không cắt nội dung hay che thao tác chính. | Kiểm tra ở chiều rộng 360 px, 768 px và 1280 px. |
| NFR-02 | Điều hướng, liên kết và trạng thái dùng được bằng bàn phím; tiêu điểm thấy rõ, tên liên kết có nghĩa. | Đi hết ba luồng, nhập từ khóa và đổi bộ lọc chỉ bằng bàn phím. |
| NFR-03 | Luồng chính chạy trên các trình duyệt desktop/mobile được nhóm dùng để kiểm thử. | Ghi môi trường, phiên bản và kết quả của từng lượt kiểm thử. |
| NFR-04 | Dữ liệu công bố nhất quán về ID, niên đại, nguồn và quan hệ. | Chạy kiểm tra dataset và review nội dung trước phát hành. |
| NFR-05 | Media có nguồn, chú thích và quyền sử dụng phù hợp. | Kiểm tra từng tài sản trước khi xuất bản. |
| NFR-06 | Website dùng HTML, CSS, JavaScript thuần và JSON; không yêu cầu backend hoặc đăng nhập. | Review cấu trúc và phần phụ thuộc trước bàn giao. |
| NFR-07 | Lỗi tải hoặc dữ liệu không làm giao diện trắng; hành trình chính không bị lỗi JavaScript nghiêm trọng. | Thử dữ liệu rỗng, sai, mất tệp và kiểm tra console trong UF-01 đến UF-03. |
| NFR-08 | Tìm kiếm và lọc chạy trên dữ liệu tĩnh trong trình duyệt, không gửi từ khóa tới dịch vụ ngoài. | Kiểm tra khi ngắt mạng sau khi tải website; thay từ khóa/bộ lọc vẫn cập nhật kết quả. |

## **8\. Ngoài phạm vi MVP**

Tìm kiếm toàn văn hoặc toàn web, bộ lọc nâng cao, các trang danh mục riêng cho từng nhóm nội dung, hệ thống tư liệu đa phương tiện, Knowledge Graph, Interactive Map, Quiz, Gamification, Scrollytelling, trình xem 3D/360 tự xây, tài khoản, bình luận, lưu tiến trình, CMS và tự động sinh nội dung bằng AI không thuộc MVP. Một ảnh minh họa có nguồn hoặc liên kết tới trang trưng bày bên ngoài có thể xuất hiện trong bài mà không tạo thành hệ thống media riêng.

MVP không yêu cầu dữ liệu đầy đủ cho toàn bộ 968–1400. Muốn thêm hạng mục ngoài phạm vi phải cập nhật phạm vi, luồng, FR/NFR, dữ liệu và kiểm thử trước khi triển khai.

## **9\. Điều kiện nghiệm thu MVP**

1. UF-01 hoàn chỉnh: người dùng vô danh từ trang chủ vào Timeline, đọc bài sự kiện, kiểm tra nguồn và mở một bài liên quan hợp lệ.  
2. UF-02 hoàn chỉnh: mở trực tiếp URL bài, tải lại vẫn đúng nội dung và có lối tiếp tục hoặc quay về.  
3. UF-03 hoàn chỉnh: vào Danh mục, duyệt đủ ba loại bài, tìm bằng từ khóa, kết hợp bộ lọc loại/thời kỳ, mở bài và trở lại kết quả với trạng thái được giữ.  
4. Mọi bài công bố có Summary, Context, nội dung chính và ít nhất một nguồn truy lại được; bài sự kiện có ít nhất một quan hệ hợp lệ.  
5. Dataset tối thiểu đạt phạm vi mục 2, không trùng ID, thiếu nguồn/đích quan hệ hoặc có liên kết nội bộ hỏng; danh mục và tìm kiếm không hiện bài chưa công bố.  
6. Trạng thái ID sai, không có kết quả, quan hệ rỗng, dữ liệu rỗng và tải lỗi được xử lý dễ hiểu.  
7. Ba luồng dùng được trên desktop/mobile và bàn phím; không có lỗi JavaScript nghiêm trọng ngăn thao tác.

## **10\. Quản lý thay đổi**

Product Specification là chuẩn tham chiếu cho phạm vi và hành vi sản phẩm. Jira chia yêu cầu thành công việc triển khai và dẫn mã FR/NFR; thiết kế, dữ liệu và kiểm thử tuân theo các yêu cầu tương ứng. Khi nhóm đổi phạm vi, cập nhật tài liệu này và các đầu ra chịu tác động trong cùng một quyết định; tăng số phiên bản và ghi ngắn gọn nội dung thay đổi.

**Thay đổi v1.1:** bổ sung Danh mục khám phá, tìm kiếm và lọc vào MVP; mở rộng sitemap, UF-03, FR-23 đến FR-30 và NFR-08.