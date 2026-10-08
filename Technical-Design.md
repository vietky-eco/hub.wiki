Trang này ghi **kiến trúc và data model đã được nhóm chốt**. Source code và cấu trúc file thực tế nằm ở GitHub repository; hành vi người dùng nằm ở [[Product Specification]].

**Link source repository:** chưa có. **Trạng thái thiết kế kỹ thuật:** chưa chốt sau dataset/prototype.

## Kiến trúc cần quyết định

- Cách tổ chức các trang HTML, CSS và JavaScript thuần.
- Cách tải và dùng JSON trong trình duyệt; hành vi khi không tải được dữ liệu.
- Cách điều hướng tới trang chi tiết và xử lý ID không tồn tại.
- Ranh giới module cho Timeline, trang chi tiết, nội dung liên quan và Knowledge Graph.
- Cách chạy website tại máy và bản demo; cập nhật README trong repository.

**Sơ đồ hoặc mô tả kiến trúc đã chốt:** chưa có.

## Data model cần quyết định

- Loại entity và trường bắt buộc cho thời kỳ, sự kiện, nhân vật, địa danh, văn hóa.
- Quy ước ID duy nhất và cách biểu diễn quan hệ giữa entity.
- Trường lưu nguồn dữ kiện, nguồn ảnh, giấy phép và attribution.
- Quy tắc kiểm tra ID trùng, quan hệ trỏ tới ID không tồn tại và dữ liệu thiếu.
- Ví dụ JSON nhỏ được chạy thử trong luồng đầu; link file ở repository.

**Schema / ví dụ JSON đã chốt:** chưa có.

Quyết định ảnh hưởng nhiều phần được ghi ở [[Decision Log]]; công việc triển khai và thử nghiệm nằm ở Jira.
