# BÀI 1: Phân tích & Lựa chọn

## Đáp án

**Lựa chọn: Phương án C**

## Giải thích

Phương án C là lựa chọn tối ưu vì sử dụng đúng công cụ cho từng loại tác vụ, giúp tận dụng khả năng quản lý ngữ cảnh (Context) và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching).

### 1. Viết tài liệu hướng dẫn API

Sử dụng Web Chat để phác thảo tài liệu API là phù hợp vì các mô hình như ChatGPT hoặc Claude có khả năng xử lý ngôn ngữ tự nhiên và tạo tài liệu Markdown rõ ràng, dễ đọc. Tác vụ này không yêu cầu truy cập toàn bộ mã nguồn dự án.

### 2. Refactor lớp Book

Việc cập nhật lớp Book ảnh hưởng đến nhiều tệp gồm Book.java, BookService.java, BookController.java và BookRepository.java. Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có khả năng phân tích toàn bộ repository, xác định các tệp liên quan và đồng bộ thay đổi giữa các file, từ đó giảm nguy cơ bỏ sót hoặc tạo lỗi không nhất quán.

### 3. Sửa lỗi cú pháp

Đối với các lỗi nhỏ như thiếu dấu chấm phẩy hoặc khai báo sai kiểu dữ liệu, Inline Code Assistant là lựa chọn phù hợp vì có thể sửa trực tiếp trong IDE mà không cần chuyển sang công cụ khác. Điều này giúp tiết kiệm thời gian và giảm Context Switching.

## Vì sao phương án C là tối ưu

- Tận dụng đúng thế mạnh của từng công cụ.
- Giảm việc chuyển đổi ngữ cảnh giữa IDE và Web Chat.
- Khả năng xử lý toàn bộ dự án khi refactor.
- Tăng năng suất và giảm sai sót.

## Nhược điểm của phương án A

- Phải liên tục sao chép mã nguồn giữa IDE và Web Chat.
- Gây mất thời gian và tăng Context Switching.
- Web Chat không tự hiểu toàn bộ repository.
- Dễ bỏ sót các tệp cần cập nhật khi refactor.

## Nhược điểm của phương án B

- Phù hợp với sửa lỗi nhỏ và gợi ý mã.
- Không mạnh trong việc tạo tài liệu Markdown.
- Khó phân tích và cập nhật đồng thời nhiều tệp trong dự án.
- Không tận dụng được khả năng lập luận ngôn ngữ như Web Chat.

## Kết luận

Phương án C là lựa chọn tối ưu nhất vì kết hợp Web Chat, Agentic Assistant và Inline Code Assistant đúng với đặc điểm của từng tác vụ. Cách phân bổ này giúp quản lý ngữ cảnh hiệu quả, giảm Context Switching và nâng cao năng suất lập trình.