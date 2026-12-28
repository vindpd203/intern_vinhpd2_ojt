| Kiến thức | Mục đích |
| --- | --- |
| Normalization | Giảm dư thừa, đảm bảo tính nhất quán dữ liệu
| Denormalization | Tối ưu tốc độ truy vấn bằng cách chấp nhận dư thừa dữ liệu có kiểm soát |
| Fact & Dimension Tables | Tổ chức dữ liệu phục vụ thống kê, phân tích và báo cáo |


# I. Normalization – Chuẩn hóa cơ sở dữ liệu
Là quá trình tổ chức bảng và quan hệ dữ liệu theo các quy tắc chuẩn nhằm giảm trùng lặp, tránh lỗi bất thường khi thêm/sửa/xóa và giữ một "nguồn sự thật duy nhất"

1. Các cấp độ chuẩn hóa
- UNF: Unnormalized Form --> Dữ liệu chưa được chuẩn hóa

- 1NF: First Normal Form --> Mỗi ô chứa một giá trị đơn, không có nhóm lặp

- 2NF: Second Normal Form --> Loại bỏ phụ thuộc một phần vào khóa

- 3NF: Third Normal Form --> Loại bỏ phụ thuộc bắc cầu

BCNF: Boyce-Codd Normal Form --> Mọi yếu tố quyết định trong phụ thuộc hàm không tầm thường phải là siêu khóa

2. 1NF – First Normal Form
Quy tắc: Mỗi ô chỉ chứa một giá trị đơn theo miền dữ liệu đã xác định, không chứa nhóm giá trị lặp
==> Một ô - một giá trị

3. 2NF - Second Normal Form
Quy tắc:
- Đã đạt 1NF
- Mọi thuộc tính không khóa phải phụ thuộc đầy đủ vào mọi khóa ứng viên, không chỉ một phần của khóa
==> Phụ thuộc vào toàn bộ khóa, không phụ thuộc vào một phần khóa

3. 3NF - Third Normal Form
Quy tắc:
- Đã đạt 2NF
- Loại bỏ phụ thuộc bắc cầu giữa các thuộc tính không khóa
==> Thuộc tính không khóa không nên phụ thuộc bắc cầu vào khóa thông qua thuộc tính không khóa khác.

# II. Denormalization – Phi chuẩn hóa cơ sở dữ liệu
là việc chủ động bổ sung dữ liệu dư thừa hoặc dữ liệu tính toán sẵn nhằm tối ưu hiệu suất đọc.

ví dụ:
- Normalization: orders --> order_items --> SUM(quantity x price) --> 60 triệu (Tính toán khi đọc)
- Denormalization: orders --> total_amount --> 60 triệu (đọc kết quả có sẵn)
Nguyên tắc: Chuẩn hóa trước, đo hiệu suất thực tế, tối ưu index và truy vấn, sau đó mới cân nhắc phi chuẩn hóa.

# III. Fact & Dimension Tables – Bảng sự kiện và bảng chiều
1. Vấn đề cần giải quyết:
Giả sử admin muốn xây dựng Dashboard với những chức năng:
- Thống kê doanh thu theo tháng
- Thống kê sản phẩm bán chạy
- So sánh doanh thu giữa các thương hiệu
- Phân tích doanh thu theo tỉnh thành
- Thống kê hành vi mua hàng của khách hàng
Database phục vụ giao dịch thông thường không phải lúc nào cũng phù hợp với các truy vấn phức tạp.
Vì vậy, trong Data Warehouse, người ta thường sử dụng Fact Table và Dimesion table.
2. Fact Table - Bảng sự kiện
Lưu các sự kiện nghiệp vụ và những đại lượng có thể đo lường 
Cấu trúc: gồm các khóa ngoại (FK) trỏ tới bảng chiều và các cột đo lường dạng số
Đặc điểm: Số lượng dòng rất lớn, độ chi tiết rõ ràng, ưu tiên các phespp tổng hợp như - SUM, COUNT, AVG

3. Dimension Table – Bảng chiều
Dimension Table lưu thông tin mô tả, cung cấp ngữ cảnh cho các sự kiện.
Thường tương ứng với danh từ (khách hàng, sản phẩm, cửa hàng, thời gian), trả lời cho ai, cái gì, khi nào
Cấu trúc: Có khóa chính(PK, thường là surrogate key) và các thuộc tính mô tả dạng chữ/phân loại
Đặc điểm: Ít dòng hơn bảng fact, thay đổi chậm hơn, đóng vai trò vệ tinh bao quanh bảng fact trong lược đồ sao

4. Star Schema – Mô hình ngôi sao
Fact Table nằm ở trung tâm, các Dimension Table bao quanh.
Dimension Table trong Star Schema thường được phi chuẩn hóa để đơn giản hóa truy vấn phân tích.

5. Grain – Mức độ chi tiết của Fact Table
Grain của Fact Table là định nghĩa nghiệp vụ cho biết chính xác một dòng (row) đại diện cho điều gì, quyết định trực tiếp cách mô hình hóa, truy vấn và tránh đếm trùng (double counting) trong Data Warehouse


Vì sao Grain quan trọng?

• Chốt ý nghĩa rõ ràng: Trả lời thẳng "một dòng là một lần quét mã vạch, một dòng đơn hàng, hay tổng doanh thu 1 ngày của 1 cửa hàng?".
• Tránh sai số khi JOIN/AGGREGATE: Nếu trộn nhiều grain trong cùng một bảng hoặc join sai khóa, báo cáo sẽ cộng trùng số liệu.
• Cân bằng hiệu năng và lưu trữ: Grain càng mịn thì càng linh hoạt nhưng bảng càng phình to; grain càng thô thì truy vấn càng nhanh nhưng mất chi tiết sâu.

Các mức Grain phổ biến

• Transaction grain (mức giao dịch): Chi tiết nhất, ví dụ một dòng cho mỗi sản phẩm trong một đơn hàng (hoặc từng tiếng bíp quét tại quầy).
• Periodic snapshot (ảnh chụp định kỳ): Chốt trạng thái theo chu kỳ cố định, ví dụ số dư cuối ngày theo tài khoản.
• Accumulating snapshot (ảnh chụp tích lũy): Theo dõi vòng đời của một thực thể qua các mốc, ví dụ một đơn hàng từ lúc đặt → đóng gói → giao thành công.