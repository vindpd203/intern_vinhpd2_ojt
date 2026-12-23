## Output 1 — Hiểu và triển khai Design Pattern
Mục tiêu: Hiểu bản chất, vấn đề và cách triển khai Design Pattern bằng code thuần.
- Giải thích Design Pattern là gì.
- Vấn đề thực tế mà Pattern giải quyết.
- Ví dụ thực tế bằng hình ảnh minh họa.
- Sơ đồ UML Class Diagram hoặc Sequence Diagram.
- Code Sample trước khi áp dụng Pattern (Before).
- Code Sample sau khi áp dụng Pattern (After).
- Viết Unit Test để kiểm chứng hành vi.
- Giải thích ưu điểm, nhược điểm và khi nào nên sử dụng.

## Output 2 — Áp dụng trong Framework
Mục tiêu: Hiểu cách Design Pattern được sử dụng trong các framework và dự án thực tế.
- Xác định Pattern xuất hiện ở đâu trong framework.
- Giải thích cách framework triển khai Pattern.
- Ví dụ nghiệp vụ thực tế.
- Code Sample sử dụng framework.
- Phân tích luồng hoạt động.
- So sánh với cách triển khai bằng code thuần.
Framework đề xuất: NestJS, Express.js, React.js.

## Output 3 — Bài tập thực hành nâng cao
Mục tiêu: Có khả năng tự nhận diện vấn đề, thiết kế và triển khai Pattern độc lập.
- Đề bài mô phỏng nghiệp vụ thực tế.
- Yêu cầu chức năng và ràng buộc kỹ thuật.
- Thiết kế kiến trúc và UML.
- Triển khai code hoàn chỉnh.
- Viết Unit Test cho Happy Path, Error Case và Edge Case.
- Kiểm tra việc tuân thủ Clean Code và SOLID.
- Đánh giá khả năng mở rộng và bảo trì.

## Áp dụng cho 10 Design Pattern

| Design Pattern | Output 1: Ví dụ thực tế | Output 2: Framework | Output 3: Bài tập nâng cao |
| --- | --- | --- | --- |
| Singleton | Quản lý cấu hình |	NestJS singleton-scoped Provider |	Quản lý Database Connection Pool
| Factory Method | Tạo đối tượng thông báo |	NestJS Factory Provider (liên quan đến Factory) |	Hệ thống gửi thông báo đa kênh
| Builder |	Xây dựng đơn hàng |	TypeORM QueryBuilder |	Xây dựng Dynamic Query Builder
| Adapter | Chuyển đổi cổng thanh toán |	NestJS Custom Adapter |	Tích hợp MoMo, VNPay, Stripe
| Facade | Quy trình đặt hàng |	NestJS Service phối hợp nhiều service |	Hệ thống Checkout
| Decorator | Bổ sung chức năng logging	| Express middleware (có thể triển khai hành vi bao bọc) |	Caching, Logging và Retry
| Proxy | Kiểm soát truy cập tài nguyên |	Vue 3 Reactivity Proxy |	Hệ thống kiểm soát truy cập và caching
| Strategy | Phương thức thanh toán |	NestJS Passport Strategy |	Hệ thống tính giá và khuyến mãi
| Observer | Đăng ký nhận thông báo |	NestJS Event Emitter |	Hệ thống xử lý sự kiện đơn hàng
| Command | Thực thi và hoàn tác thao tác |	NestJS CQRS CommandBus |	Hệ thống Undo/Redo và Command History

