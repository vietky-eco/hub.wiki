Trang này là **danh sách tình huống cần kiểm tra**. Cách kiểm tra mặc định, quy tắc review và Definition of Done nằm ở [[Team Workflow]]. Kết quả từng thay đổi được ghi trong PR hoặc Jira; bug được theo dõi ở Jira.

| ID | Tình huống | Liên quan | Tình trạng đặc tả |
|---|---|---|---|
| T-01 | Timeline hiển thị sự kiện theo thứ tự đã thống nhất | F-01 | Cần chốt cách xử lý sự kiện cùng năm |
| T-02 | Chọn sự kiện mở đúng trang chi tiết | F-01, F-02 | Có thể kiểm tra với dữ liệu mẫu |
| T-03 | Mở nội dung liên quan dẫn tới đúng bản ghi | F-03 | Có thể kiểm tra với dữ liệu mẫu |
| T-04 | Sự kiện không có quan hệ không hiển thị link hỏng | F-03 | Có thể kiểm tra với dữ liệu mẫu |
| T-05 | ID hoặc quan hệ không hợp lệ được xử lý rõ ràng | F-02, F-03 | Cách hiển thị chưa chốt |
| T-06 | Luồng chính dùng được trên desktop và mobile | F-01–F-03 | Kiểm tra theo [[Team Workflow]] |
| T-07 | Trang chủ, nội dung chính, giới thiệu/liên hệ mở được | Yêu cầu đồ án | Kiểm tra trước demo |

## Khi nhóm có bản chạy được

- Thêm trường hợp kiểm tra cho chức năng mới hoặc lỗi đã từng xảy ra.
- Gắn link PR/Jira chứa kết quả kiểm tra; không chép lại báo cáo chạy test vào Wiki.
- Trước demo, chạy lại các tình huống liên quan trên bản sẽ trình bày và ghi bug trong Jira.
