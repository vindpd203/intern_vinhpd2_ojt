1. API Documents là gì?
Là tài liệu mô tả cách các thành phần phần mềm giao tiếp với nhau thông qua API.

Tài liệu này giúp lập trình viên biết:
- Gọi API ở đâu?
- Sử dụng phương thức HTTP nào?
- Cần truyền dữ liệu gì?
- Kết quả trả về như thế nào?
- Cần xác thực hay phân quyền không?
- Khi xảy ra lỗi thì xử lý như thế nào?
Có thể hiểu đơn giản: API Document là bản hợp đồng giao tiếp giữa Client và Server.

Ví dụ: Backend Developer xây dựng chức năng đăng nhập. Frontend Developer không cần biết Backend xử lý mật khẩu hay truy vấn database như thế nào. Frontend chỉ cần đọc API Document để biết cách gửi yêu cầu và nhận kết quả.

2. Mục tiêu: Thống nhất cách giao tiếp, giảm sự phụ thuộc trong quá trình phát triển và hạn chế hiểu nhầm giữa các thành viên.

3. Các thành phần của API Document

|Một tài liệu REST API đầy đủ thường có các thành phần sau:
|Thành phần |	Ý nghĩa|
| --- | --- |
|Base URL |	Địa chỉ gốc của API|
|Endpoint |	Đường dẫn đến tài nguyên|
|HTTP Method |	Hành động cần thực hiện|
|Description |	Mô tả chức năng|
|Authentication |	Cách xác thực|
|Authorization |	Quyền truy cập|
|Headers |	Thông tin bổ sung của request|
|Parameters |	Các tham số truyền vào|
|Request Body |	Nội dung dữ liệu gửi đi|
|Response Body |	Nội dung dữ liệu trả về|
|Status Code |	Trạng thái xử lý|
|Error Response |	Cấu trúc thông báo lỗi|
|Examples |	Ví dụ sử dụng API|

3.1. Base URL và Endpoint
Endpoint xác định tài nguyên hoặc chức năng mà Client muốn truy cập.

3.2. HTTP Method
HTTP Method xác định hành động muốn thực hiện với tài nguyên.
Liên hệ với CRUD:

|CRUD|	HTTP Method
| --- | --- |
|Create – Tạo|	POST
|Read – Đọc|	GET
|Update – Cập nhật|	PUT / PATCH
|Delete – Xóa|	DELETE

3.3. Parameters – Tham số
Có 4 vị trí truyền dữ liệu phổ biến cần phân biệt.

A. Path Parameter

Xác định tài nguyên cụ thể.
```TYPESCRIPT
GET /products/123
```
Trong đó 123 là ID sản phẩm.

B. Query Parameter

Thường dùng để tìm kiếm, lọc, sắp xếp và phân trang.
```TYPESCRIPT
GET /products?page=1&limit=10&category=phone
```

|Parameter|	Value |	Ý nghĩa
| --- | --- | --- |
|page	|1	|Trang thứ nhất
|limit	|10	|Số sản phẩm mỗi trang
|category|	phone|	Lọc theo danh mục

C. Header

Truyền thông tin bổ sung như token xác thực hoặc định dạng dữ liệu.
```TYPESCRIPT
Authorization: Bearer <access_token>
Content-Type: application/json
```

D. Request Body

Truyền nội dung dữ liệu cần xử lý, thường sử dụng với POST, PUT, PATCH.
```TYPESCRIPT
{
  "name": "iPhone 17",
  "price": 25000000,
  "stock": 10
}
```
3.4. Authentication và Authorization
Authentication - Xác thực danh tính. ==> Bạn là ai?
Authorization - Kiểm tra quyền hạn. ==> Bạn được phép làm gì?

API Document cần mô tả rõ API nào công khai, API nào yêu cầu token và API nào yêu cầu quyền cụ thể.

3.5. HTTP Status Code
Status Code cho Client biết kết quả xử lý request.

|Nhóm|	Ý nghĩa
| --- | ---
|1xx|	Thông tin
|2xx|	Thành công
|3xx|	Chuyển hướng
|4xx|	Lỗi phía Client
|5xx|	Lỗi phía Server

200: OK ==> Xử lý thành công

201: Created ==> Tạo tài nguyên thành công

204: No Content ==> Thành công, không có response body

400: Bad Request ==> Request không hợp lệ

401: Unauthorized ==> Thiếu hoặc sai thông tin xác thực

403: Forbidden ==> Không có quyền truy cập

404: Not Found ==> Không tìm thấy tài nguyên

409: Conflict ==> Xung đột dữ liệu

422: Unprocessable Content ==> Nội dung không đáp ứng yêu cầu xử lý

429: Too Many Requests ==> Vượt giới hạn Request

500: Internal Server Error ==> lỗi bên trong Server

503: Service Unavailable ==> Dịch vụ tạm thời không khả dụng

4. OpenAPI, Swagger và Postman

5. API First và Code First
Có hai cách tiếp cận phổ biến khi xây dựng API Document.

API First – Thiết kế API trước
Thiết kế API Document --> Thống nhất API Contract --> Phát triển Frontend
                                                  --> Phát triển Backend

Code First – Viết code trước
Viết Backend API --> Sinh API Document --> Frontend tích hợp API


|Tiêu chí|	API First|	Code First
| --- | --- | ---
|Bắt đầu|	Thiết kế hợp đồng|	Viết source code
|Phát triển song song|	Thuận lợi hơn|	Cần phối hợp thêm
|Thay đổi| thiết kế	Dễ ở giai đoạn đầu|	Có thể phải sửa code
|Phù hợp|	Nhiều team, nhiều hệ thống|	Prototype, dự án nhỏ

API First không bắt buộc phải viết YAML thủ công. Điều quan trọng là thống nhất hợp đồng API trước khi triển khai.

6. Phân biệt API Document với các tài liệu thiết kế khác

|Tài liệu|	Câu hỏi cần trả lời
| --- | ---
|Architecture Document|	Hệ thống được tổ chức như thế nào?
|C4 Model|	Hệ thống gồm những thành phần nào?
|Database Design|	Dữ liệu được tổ chức và lưu trữ ra sao?
|ER Diagram|	Các thực thể có quan hệ gì?
|Sequence Diagram|	Các thành phần tương tác theo trình tự nào?
|State Diagram|	Đối tượng thay đổi trạng thái ra sao?
|API Document|	Các thành phần gọi API và trao đổi dữ liệu như thế nào?

