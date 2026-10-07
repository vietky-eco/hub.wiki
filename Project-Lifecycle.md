# Project Lifecycle

## Tổng quan — Overview

**Cơ sở xây dựng — Foundation:** Dự án áp dụng **Agile theo mô hình Lightweight Scrum**, kết hợp với các giai đoạn chính của **SDLC (Software Development Life Cycle)**.

Quy trình được tinh chỉnh để phù hợp với quy mô nhỏ và mức kinh nghiệm hiện tại của nhóm, đồng thời vẫn giữ các đặc trưng cốt lõi của Agile/Scrum.

```mermaid
flowchart LR
    A["01. Khởi tạo<br/>Initiation"]
    B["02. Tìm hiểu yêu cầu<br/>Requirements"]
    C["03. Lập kế hoạch & thiết kế<br/>Planning & Design"]
    D["04. Phát triển<br/>Development"]
    E["05. Kiểm thử & hoàn thiện<br/>Testing & Refinement"]
    F["06. Bàn giao & tổng kết<br/>Delivery & Retrospective"]

    A --> B --> C --> D --> E --> F

    D -. "phát hiện vấn đề" .-> B
    E -. "cần điều chỉnh" .-> C
```

---

## 1. Khởi tạo — Initiation

Xác định dự án sẽ làm gì, cho ai và giới hạn ban đầu của dự án.

### Công việc chính — Key Activities

- Xác định vấn đề và đối tượng người dùng.
- Thống nhất mục tiêu và phạm vi ban đầu.
- Xác định các chức năng chính dự kiến.
- Phân công vai trò trong nhóm.
- Ghi lại những giả định hoặc vấn đề chưa rõ.

**Đầu ra — Outputs:** Mô tả dự án, phạm vi ban đầu và phân công nhóm.

---

## 2. Tìm hiểu và làm rõ yêu cầu — Requirements Discovery

Tìm hiểu xem người dùng thực sự cần gì và dự án nên giải quyết vấn đề như thế nào.

### Công việc chính — Key Activities

- Tìm hiểu nhu cầu và khó khăn của người dùng.
- Tham khảo các sản phẩm tương tự.
- Kiểm tra tính khả thi của ý tưởng.
- Xác định các yêu cầu quan trọng.
- Loại bỏ hoặc điều chỉnh những chức năng vượt quá khả năng của nhóm.

**Đầu ra — Outputs:** Danh sách yêu cầu và phạm vi rõ hơn.

---

## 3. Lập kế hoạch và thiết kế — Planning & Design

Chuyển yêu cầu thành các công việc cụ thể trước khi bắt đầu phát triển.

### Công việc chính — Key Activities

- Chia chức năng thành các task nhỏ.
- Xác định mức độ ưu tiên.
- Phân công người phụ trách.
- Thiết kế luồng sử dụng và giao diện.
- Xác định cấu trúc dữ liệu và cách tổ chức hệ thống.

**Đầu ra — Outputs:** Kế hoạch thực hiện, thiết kế và danh sách công việc.

---

## 4. Phát triển — Development

Triển khai các chức năng của sản phẩm theo kế hoạch.

### Công việc chính — Key Activities

- Thực hiện từng task theo mức độ ưu tiên.
- Quản lý source code bằng GitHub.
- Tách branch cho các thay đổi cần thiết.
- Kiểm tra thay đổi trước khi merge.
- Cập nhật tài liệu khi có quyết định quan trọng.

**Đầu ra — Outputs:** Các chức năng đã được triển khai và source code được quản lý rõ ràng.

---

## 5. Kiểm thử và hoàn thiện — Testing & Refinement

Kiểm tra sản phẩm trước khi bàn giao hoặc trình bày.

### Công việc chính — Key Activities

- Kiểm tra chức năng và các luồng sử dụng chính.
- So sánh kết quả với yêu cầu ban đầu.
- Ghi nhận và sửa lỗi.
- Kiểm tra lại sau khi sửa.
- Hoàn thiện giao diện và nội dung cần thiết.

**Đầu ra — Outputs:** Phiên bản ổn định của sản phẩm và danh sách lỗi đã xử lý.

---

## 6. Bàn giao và tổng kết — Delivery & Retrospective

Chuẩn bị sản phẩm cuối cùng và đánh giá quá trình thực hiện.

### Công việc chính — Key Activities

- Chuẩn bị phiên bản dùng để demo.
- Hoàn thiện tài liệu cài đặt và sử dụng.
- Chuẩn bị báo cáo và slide.
- Tổng hợp phần đóng góp của các thành viên.
- Ghi lại những vấn đề đã gặp và bài học kinh nghiệm.

**Đầu ra — Outputs:** Sản phẩm hoàn chỉnh, tài liệu và báo cáo dự án.

---

## Theo dõi công việc — Work Tracking

Workflow chi tiết của nhóm sẽ được thống nhất và cập nhật sau.

Ở mức cơ bản, mỗi công việc nên có:

| Nội dung — Field | Ý nghĩa — Meaning |
|---|---|
| Người phụ trách — Assignee | Ai chịu trách nhiệm chính |
| Mô tả — Description | Cần làm gì |
| Tiêu chí hoàn thành — Acceptance Criteria | Khi nào có thể xem là xong |
| Trạng thái — Status | Todo / In Progress / In Review / Done |

Một công việc chỉ nên được xem là hoàn thành khi đã đáp ứng yêu cầu và được kiểm tra.

---

## Nguyên tắc chung — General Principles

- Ưu tiên hoàn thành đúng phạm vi trước khi thêm chức năng mới.
- Khi có vấn đề chưa rõ, cần trao đổi trước khi triển khai.
- Các thay đổi lớn về yêu cầu hoặc phạm vi cần được nhóm thống nhất.
- Tài liệu phải phản ánh những quyết định thực tế của dự án.