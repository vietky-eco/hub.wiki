## **1\. Mục tiêu sản phẩm**

Việt Ký giúp người trẻ tìm hiểu lịch sử và văn hóa Việt Nam theo một hành trình có cấu trúc: tìm sự kiện, nắm ý chính, hiểu bối cảnh, kiểm tra nguồn và mở nội dung liên quan. Sản phẩm giảm công sức tự ghép thông tin phân tán giữa nhiều nguồn.

**Người dùng chính:** giới trẻ truy cập khi cần học, kiểm tra một thông tin hoặc tò mò về chủ đề lịch sử – văn hóa. Họ có thể bắt đầu từ trang chủ hoặc mở thẳng một bài được chia sẻ; không cần tài khoản.

**Phạm vi lịch sử của MVP:** các nội dung được tuyển chọn thuộc giai đoạn 968–1400, gồm Đại Cồ Việt và Đại Việt. Việt Ký không cam kết bao phủ toàn bộ giai đoạn.

## **2\. Phạm vi MVP**

| Nhóm | Hạng mục bắt buộc | Giới hạn |
| ----- | ----- | ----- |
| Nội dung | Summary, Context, Source Transparency | Do nhóm biên soạn; thông tin quan trọng có nguồn truy lại được. |
| Trải nghiệm | Event Timeline, Related Content | Timeline tương tác chọn sự kiện; quan hệ có nhãn giải thích, không cần đồ thị. |
| Nền tảng | Structured Dataset, Shared Data Layer, Dynamic Detail Page | Dữ liệu JSON chung, ID ổn định, một khuôn chi tiết dùng cho sự kiện, nhân vật và địa danh. |

**Dataset bàn giao tối thiểu:** 2 bản ghi thời kỳ, 6 bài sự kiện, 3 bài nhân vật, 3 bài địa danh và 2 mục văn hóa gắn bối cảnh; tổng 16 mục, trong đó 12 bài chi tiết. Chỉ công bố mục đã đủ nội dung và được kiểm nguồn.

**Ranh giới loại nội dung:** thời kỳ và văn hóa là dữ liệu tổ chức, bổ sung bối cảnh; MVP không yêu cầu trang chi tiết hoặc danh mục riêng cho hai loại này. Mỗi bài sự kiện công bố có ít nhất một liên kết nội dung liên quan hợp lệ. Bài nhân vật/địa danh có thể không có liên kết; giao diện phải xử lý trạng thái đó.

## **3\. Cấu trúc trang và luồng sử dụng**

| Mã | Loại trang | Vai trò |
| ----- | ----- | ----- |
| S-01 | Trang chủ | Giới thiệu phạm vi, mở Timeline hoặc một bài được giới thiệu. |
| S-02 | Timeline | Hiển thị sự kiện theo thời gian, cho phép chọn và mở chi tiết. |
| S-03 | Trang chi tiết | Một khuôn dùng chung cho sự kiện, nhân vật, địa danh; hiển thị tóm tắt, bối cảnh, nội dung, nguồn và liên kết liên quan. |
| S-04 | Giới thiệu/liên hệ | Giới thiệu website, nhóm thực hiện và cách liên hệ; có đường trở lại nội dung. |

**UF-01 — Khám phá qua Timeline:** S-01 → S-02 → chọn sự kiện → S-03 chi tiết sự kiện → đọc Summary/Context và xem nguồn → chọn Related Content → S-03 của nội dung đích. Người dùng có thể dừng sau khi đọc, quay về Timeline hoặc tiếp tục khám phá.

**UF-02 — Mở trực tiếp một bài:** mở URL bài được chia sẻ → S-03 hiển thị đúng nội dung và thông tin định hướng → xem nguồn hoặc mở Related Content → quay lại bài trước, S-01 hoặc S-02. Tải lại URL vẫn hiển thị cùng bài.

**Điều hướng:** tên liên kết nêu rõ nội dung đích; liên kết nguồn bên ngoài ghi rõ tài liệu/đơn vị đích. Khi quay lại Timeline từ bài sự kiện, giữ mốc hoặc vị trí vừa xem trong cùng phiên nếu có thể khôi phục; nếu không, trở về Timeline ở trạng thái đầu với mốc sự kiện có thể tìm lại.

## **4\. Đặc tả chức năng**

### **F-01 — Event Timeline**

**Mục đích:** giúp định vị sự kiện trong trình tự lịch sử và chọn một điểm bắt đầu.

**Phạm vi:** chỉ hiển thị các bài sự kiện đã công bố. Mỗi mục có tên, nhãn niên đại và tóm tắt ngắn. Sự kiện cùng năm là các mục riêng; thứ tự ổn định theo khóa sắp xếp của dữ liệu.

**Hành vi:** chọn mục mở đúng bài theo ID; niên đại ước lượng hoặc khoảng năm giữ nguyên cách diễn đạt, không hiển thị như ngày chính xác. Dataset rỗng hoặc tải lỗi có thông báo và đường quay lại hoặc thử lại.

### **F-02 — Dynamic Detail Page**

**Mục đích:** giúp đọc một nội dung hoàn chỉnh và làm điểm đến thống nhất cho Timeline, liên kết được chia sẻ và Related Content.

**Phạm vi:** bài sự kiện, nhân vật và địa danh. Mỗi bài có tiêu đề, loại nội dung, thông tin thời gian/thời kỳ thích hợp, Summary, Context, nội dung chính và nguồn; có vùng Related Content khi dữ liệu hợp lệ.

**Hành vi:** đọc đúng bản ghi theo ID, hỗ trợ mở trực tiếp và tải lại URL. Bài sự kiện trình bày diễn biến/kết quả; bài nhân vật nêu vai trò và sự kiện liên quan; bài địa danh giải thích vị trí và ý nghĩa lịch sử. Trường tùy chọn thiếu được ẩn hợp lý. ID không tồn tại có trạng thái không tìm thấy và đường về S-01/S-02.

### **F-03 — Related Content**

**Mục đích:** giúp người dùng thấy vì sao hai nội dung có liên hệ và đọc tiếp mà không tự tìm lại.

**Phạm vi:** quan hệ được biên soạn giữa các bài đã công bố; mỗi mục có tên bài đích và nhãn quan hệ có nghĩa như “người chỉ huy” hoặc “địa điểm diễn ra”.

**Hành vi:** chọn liên kết mở đúng ID đích. Quan hệ thiếu đích không được hiển thị thành liên kết hỏng. Bài không có quan hệ vẫn đọc được; không tự suy ra quan hệ hai chiều khi dữ liệu chưa khai báo.

## **5\. Functional Requirements**

Mỗi mã FR là một yêu cầu duy nhất để backlog và kiểm thử tham chiếu. Các yêu cầu dưới đây áp dụng cho MVP.

| ID | Yêu cầu | Tiêu chí kiểm tra |
| ----- | ----- | ----- |
| FR-01 | Có S-01 đến S-04 theo vai trò ở mục 3\. | Mở được từng loại trang; các liên kết điều hướng không trỏ tới trang thiếu. |
| FR-02 | S-01 dẫn tới Timeline và ít nhất một bài được giới thiệu. | Đi được cả hai đường vào bằng chuột, chạm và bàn phím. |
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
| FR-20 | UF-01 và UF-02 dùng được khi chưa đăng nhập. | Người dùng vô danh xem bài, nguồn và nội dung liên quan. |
| FR-21 | Trang chi tiết có đường tới S-01 và S-02; hỗ trợ quay lại nội dung trước. | Thử từ Timeline và URL trực tiếp; không rơi vào ngõ cụt. |
| FR-22 | Trang chủ giới thiệu ít nhất một bài đã công bố. | Mục giới thiệu mở đúng bài, không lặp dữ liệu thiếu hoặc bản nháp. |

## **6\. Dữ liệu và quy tắc nội dung**

**Data contract tối thiểu:** bản ghi nội dung có id, type, title, summary, context, body, periodIds, sourceIds; sự kiện có khóa sắp xếp thời gian và nhãn niên đại hiển thị. Quan hệ có targetId và nhãn giải thích. Nguồn có ID, tên tài liệu, tác giả/cơ quan khi xác định được, thông tin xuất bản và URL hoặc chỉ dẫn thư mục/trang. Mỗi ID là duy nhất; không tái sử dụng ID cho nội dung khác.

**Kiểm soát xuất bản:** mỗi bài phải có Summary, Context, nội dung chính và ít nhất một nguồn truy lại được. Mốc ước lượng được ghi rõ; bất đồng nguồn được nêu tại chỗ liên quan. Quan hệ chỉ trỏ tới bài đã công bố và được biên soạn có ý nghĩa. Ảnh, nếu có, phải có chú thích, nguồn và quyền sử dụng phù hợp; ảnh hiện nay không được trình bày như ảnh của thời kỳ lịch sử.

**Quy tắc thời gian:** lưu riêng khóa sắp xếp và nhãn hiển thị. Với sự kiện cùng khóa, dùng thứ tự biên soạn ổn định rồi ID để tránh kết quả ngẫu nhiên. Không tự suy từ một mốc năm thành ngày/tháng chính xác.

## **7\. Non-functional Requirements**

| ID | Yêu cầu | Kiểm tra |
| ----- | ----- | ----- |
| NFR-01 | UF-01 và UF-02 dùng được trên desktop và mobile; không cắt nội dung hay che thao tác chính. | Kiểm tra ở chiều rộng 360 px, 768 px và 1280 px. |
| NFR-02 | Điều hướng, liên kết và trạng thái dùng được bằng bàn phím; tiêu điểm thấy rõ, tên liên kết có nghĩa. | Đi hết hai luồng chỉ bằng bàn phím. |
| NFR-03 | Luồng chính chạy trên các trình duyệt desktop/mobile được nhóm dùng để kiểm thử. | Ghi môi trường, phiên bản và kết quả của từng lượt kiểm thử. |
| NFR-04 | Dữ liệu công bố nhất quán về ID, niên đại, nguồn và quan hệ. | Chạy kiểm tra dataset và review nội dung trước phát hành. |
| NFR-05 | Media có nguồn, chú thích và quyền sử dụng phù hợp. | Kiểm tra từng tài sản trước khi xuất bản. |
| NFR-06 | Website dùng HTML, CSS, JavaScript thuần và JSON; không yêu cầu backend hoặc đăng nhập. | Review cấu trúc và phần phụ thuộc trước bàn giao. |
| NFR-07 | Lỗi tải hoặc dữ liệu không làm giao diện trắng; hành trình chính không bị lỗi JavaScript nghiêm trọng. | Thử dữ liệu rỗng, sai, mất tệp và kiểm tra console trong UF-01/UF-02. |

## **8\. Ngoài phạm vi MVP**

Search, Filter, hệ thống tư liệu đa phương tiện, trang danh mục riêng cho từng nhóm nội dung, Knowledge Graph, Interactive Map, Quiz, Gamification, Scrollytelling, trình xem 3D/360 tự xây, tài khoản, bình luận, lưu tiến trình, CMS và tự động sinh nội dung bằng AI không thuộc MVP. Một ảnh minh họa có nguồn hoặc liên kết tới trang trưng bày bên ngoài có thể xuất hiện trong bài mà không tạo thành hệ thống media riêng.

MVP không yêu cầu dữ liệu đầy đủ cho toàn bộ 968–1400. Muốn thêm hạng mục ngoài phạm vi phải cập nhật phạm vi, luồng, FR/NFR, dữ liệu và kiểm thử trước khi triển khai.

## **9\. Điều kiện nghiệm thu MVP**

1. Người dùng vô danh hoàn thành UF-01: từ trang chủ tới Timeline, bài sự kiện, nguồn và một bài liên quan hợp lệ.  
2. Người dùng hoàn thành UF-02 từ URL được chia sẻ, tải lại vẫn đúng bài, quay lại hoặc chuyển tiếp không bị ngõ cụt.  
3. Tất cả bài công bố có Summary, Context, nội dung chính và nguồn truy lại được; bài sự kiện có ít nhất một quan hệ hợp lệ.  
4. Dataset tối thiểu đạt phạm vi mục 2, không có ID trùng, sourceId/targetId thiếu đích hoặc liên kết nội bộ hỏng.  
5. Các trạng thái ID sai, quan hệ rỗng, dữ liệu rỗng và tải lỗi được xử lý dễ hiểu.  
6. Hai luồng dùng được trên desktop/mobile và bàn phím; không có lỗi JavaScript nghiêm trọng ngăn thao tác.

## **10\. Quản lý thay đổi**

Product Specification là chuẩn tham chiếu cho phạm vi và hành vi sản phẩm. Jira chia yêu cầu thành công việc triển khai và dẫn mã FR/NFR; thiết kế, dữ liệu và kiểm thử tuân theo các yêu cầu tương ứng. Khi nhóm đổi phạm vi, cập nhật tài liệu này và các đầu ra chịu tác động trong cùng một quyết định; tăng số phiên bản và ghi ngắn gọn nội dung thay đổi.