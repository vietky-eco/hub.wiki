# Project Lifecycle

## Tổng quan

**Cơ sở xây dựng:** Dự án áp dụng **Agile theo mô hình Lightweight Scrum**, kết hợp với các giai đoạn chính của **SDLC**. 

Quy trình được tinh chỉnh để phù hợp với quy mô nhỏ và mức kinh nghiệm hiện tại của nhóm, đồng thời vẫn giữ các đặc trưng cốt lõi của Agile/Scrum.

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "background": "#ffffff",
    "primaryColor": "#ffffff",
    "primaryTextColor": "#111111",
    "primaryBorderColor": "#333333",
    "lineColor": "#ffffff",
    "textColor": "#111111",
    "edgeLabelBackground": "#ffffff"
  }
}}%%

flowchart LR
    A["01. Khởi tạo"]
    B["02. Tìm hiểu<br/>yêu cầu"]
    C["03. Lập kế hoạch<br/>& thiết kế"]
    D["04. Phát triển"]
    E["05. Kiểm thử &<br/>hoàn thiện"]
    F["06. Bàn giao &<br/>tổng kết"]

    A --> B --> C --> D --> E --> F

    D -. "phát hiện vấn đề" .-> B
    E -. "cần điều chỉnh" .-> C

    classDef step fill:#ffffff,stroke:#333333,color:#111111,stroke-width:1px;
    class A,B,C,D,E,F step;

    linkStyle default stroke:#333333,stroke-width:1px;
```
---

## 1. Khởi tạo

Xác định dự án sẽ làm gì, cho ai và giới hạn ban đầu của dự án.

**Công việc chính**
- Xác định vấn đề và đối tượng người dùng.
- Thống nhất mục tiêu và phạm vi ban đầu.
- Xác định các chức năng chính dự kiến.
- Phân công vai trò trong nhóm.
- Ghi lại những giả định hoặc vấn đề chưa rõ.

**Đầu ra:** Mô tả dự án, phạm vi ban đầu và phân công nhóm.

---

## 2. Tìm hiểu và làm rõ yêu cầu

Tìm hiểu xem người dùng thực sự cần gì và dự án nên giải quyết vấn đề như thế nào.

**Công việc chính**
- Tìm hiểu nhu cầu và khó khăn của người dùng.
- Tham khảo các sản phẩm tương tự.
- Kiểm tra tính khả thi của ý tưởng.
- Xác định các yêu cầu quan trọng.
- Loại bỏ hoặc điều chỉnh những chức năng vượt quá khả năng của nhóm.

**Đầu ra:** Danh sách yêu cầu và phạm vi rõ hơn.

---

## 3. Lập kế hoạch và thiết kế

Chuyển yêu cầu thành các công việc cụ thể trước khi bắt đầu code.

**Công việc chính**
- Chia chức năng thành các task nhỏ.
- Xác định mức độ ưu tiên.
- Phân công người phụ trách.
- Thiết kế luồng sử dụng và giao diện.
- Xác định cấu trúc dữ liệu và cách tổ chức hệ thống.

**Đầu ra:** Kế hoạch thực hiện, thiết kế và danh sách công việc.

---

## 4. Phát triển

Triển khai các chức năng của sản phẩm theo kế hoạch.

**Công việc chính**
- Thực hiện từng task theo mức độ ưu tiên.
- Quản lý source code bằng GitHub.
- Tách branch cho các thay đổi cần thiết.
- Kiểm tra thay đổi trước khi merge.
- Cập nhật tài liệu khi có quyết định quan trọng.

**Đầu ra:** Các chức năng đã được triển khai và source code được quản lý rõ ràng.

---

## 5. Kiểm thử và hoàn thiện

Kiểm tra sản phẩm trước khi bàn giao hoặc trình bày.

**Công việc chính**
- Kiểm tra chức năng và các luồng sử dụng chính.
- So sánh kết quả với yêu cầu ban đầu.
- Ghi nhận và sửa lỗi.
- Kiểm tra lại sau khi sửa.
- Hoàn thiện giao diện và nội dung cần thiết.

**Đầu ra:** Phiên bản ổn định của sản phẩm và danh sách lỗi đã xử lý.

---

## 6. Bàn giao và tổng kết

Chuẩn bị sản phẩm cuối cùng và đánh giá quá trình thực hiện.

**Công việc chính**
- Chuẩn bị phiên bản dùng để demo.
- Hoàn thiện tài liệu cài đặt và sử dụng.
- Chuẩn bị báo cáo và slide.
- Tổng hợp phần đóng góp của các thành viên.
- Ghi lại những vấn đề đã gặp và bài học kinh nghiệm.

**Đầu ra:** Sản phẩm hoàn chỉnh, tài liệu và báo cáo dự án.

---

## Theo dõi công việc

Workflow chi tiết của nhóm sẽ được thống nhất và cập nhật sau.

Ở mức cơ bản, mỗi công việc nên có:

| Nội dung | Ý nghĩa |
|---|---|
| Người phụ trách | Ai chịu trách nhiệm chính |
| Mô tả | Cần làm gì |
| Tiêu chí hoàn thành | Khi nào có thể xem là xong |
| Trạng thái | Todo / In Progress / In Review / Done |

Một công việc chỉ nên được xem là hoàn thành khi đã đáp ứng yêu cầu và được kiểm tra.

---

## Nguyên tắc chung

- Ưu tiên hoàn thành đúng phạm vi trước khi thêm chức năng mới.
- Khi có vấn đề chưa rõ, cần trao đổi trước khi triển khai.
- Các thay đổi lớn về yêu cầu hoặc phạm vi cần được nhóm thống nhất.
- Tài liệu phải phản ánh những quyết định thực tế của dự án.