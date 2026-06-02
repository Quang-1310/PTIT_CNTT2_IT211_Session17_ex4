PHẦN 1: PHÂN TÍCH LOGIC
1. Khả năng mở rộng (Scalability)
Session-based: Mang tính chất Stateful (lưu trạng thái). Server phải lưu dữ liệu phiên đăng nhập vào bộ nhớ (RAM/Database). Khi có hàng triệu người dùng truy cập đồng thời, chi phí phình to bộ nhớ và việc đồng bộ dữ liệu session (Session Replication) giữa các cụm Server trở thành nút thắt cổ chai cô lập hiệu năng.

JWT: Mang tính chất Stateless (không lưu trạng thái). Mọi thông tin xác thực đều nằm trọn trong Token phía Client. Server chỉ cần dùng thuật toán để giải mã mà không cần truy vấn bộ nhớ, giúp hệ thống mở rộng theo chiều ngang (Scale-out) vô hạn một cách dễ dàng.

2. Hoạt động trên môi trường phân tán và Đa thiết bị
Session-based: Phụ thuộc vào cơ chế Cookie. Cookie gặp rào cản lớn khi làm việc với ứng dụng Mobile (iOS/Android) hoặc khi các Microservices nằm trên các domain/sub-domain khác nhau do vấp phải chính sách bảo mật trình duyệt (CORS).

JWT: Bản chất là một chuỗi String độc lập, dễ dàng đính kèm vào Header (Authorization: Bearer <Token>). Do đó, nó hoạt động mượt mà trên mọi nền tảng (Web, Mobile, IoT) và dễ dàng luân chuyển xuyên suốt qua các Microservices mà không cần cấu hình phức tạp.

Đề xuất giải pháp: JSON Web Token (JWT) là lựa chọn tối ưu bắt buộc cho kiến trúc Blockchain Explorer này.

PHẦN 2: THỰC THI (BÁO CÁO KIẾN TRÚC HỆ THỐNG)
Tiêu đề: Đề xuất Giải pháp Xác thực cho Hệ thống Blockchain Explorer toàn cầu
Người thực hiện: Kiến trúc sư Hệ thống

1. Phân tích các giải pháp kỹ thuật
1.1. Phương pháp Session-based Authentication
Ưu điểm 1 (Kiểm soát tuyệt đối): Hệ thống có quyền hủy bỏ (Revoke) phiên đăng nhập của người dùng ngay lập tức từ phía Server (ví dụ: khi tài khoản bị hack hoặc đổi mật khẩu).

Ưu điểm 2 (Bảo mật Client): Dữ liệu session lưu trong Cookie với cờ HttpOnly và Secure giúp chống lại các cuộc tấn công đánh cắp thông tin như XSS rất hiệu quả.

Nhược điểm 1 (Quá tải bộ nhớ): Lưu trữ hàng triệu Session hoạt động cùng lúc gây áp lực cực lớn lên RAM hoặc hạ tầng Redis/Database tập trung.

Nhược điểm 2 (Kém linh hoạt): Khó khăn trong việc chia sẻ trạng thái đăng nhập giữa các Microservices độc lập và không thân thiện với ứng dụng di động (Mobile App).

1.2. Phương pháp JSON Web Token (JWT)
Ưu điểm 1 (Mở rộng vô hạn - Stateless): Server không tốn một byte bộ nhớ nào để lưu trạng thái đăng nhập, giúp hệ thống xử lý hàng triệu request đồng thời của Blockchain Explorer với độ trễ cực thấp.

Ưu điểm 2 (Tối ưu hóa Microservices & Đa nền tảng): Token chứa sẵn các Lời khẳng định (Claims) giúp các service tự xác thực độc lập bằng Key mà không cần gọi nhau chéo. Thân thiện tuyệt đối với cả Web và Mobile thông qua Header.

Nhược điểm 1 (Khó thu hồi Token): Do tính Stateless, một khi JWT đã phát hành và chưa hết hạn, Server rất khó vô hiệu hóa nó ngay lập tức trừ khi áp dụng thêm cơ chế Blacklist (làm tăng độ phức tạp).

Nhược điểm 2 (Kích thước lớn & Rủi ro XSS): JWT chứa nhiều thông tin nên dung lượng lớn hơn Cookie thông thường, làm tăng băng thông request. Nếu lưu ở localStorage phía Client sẽ dễ bị tấn công XSS chiếm đoạt token.

Kết luận: JWT là chìa khóa để Blockchain Explorer đạt được mục tiêu hiệu suất cao và khả năng mở rộng toàn cầu.