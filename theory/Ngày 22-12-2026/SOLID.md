# 1. Tổng quan

## I. Khi nào cần SOLID
SOLID hữu ích nhất khi chi phí thay đổi bắt đầu lớn hơn chi phí thiết kế. Nói cách khác: nếu phần mềm còn sống lâu, còn đổi yêu cầu, còn nhiều người chạm vào, thì việc giảm coupling và tách trách nhiệm sẽ tiết kiệm công về sau.

| Bối cảnh | Không cần SOLID | Cần SOLID |
| --- | --- | --- |
| Tuổi thọ dự án | Script một lần, prototype ngắn |	Sản phẩm sống nhiều tháng hoặc nhiều năm |
| Mức đổi yêu cầu |	Ít đổi, phạm vi rõ | Nhiều biến thể, khách hàng hay đổi luồng |
| Số người tham gia | Một người, ít bàn giao | Nhiều dev, nhiều review, cần chia module |
| Rủi ro khi sửa sai | Sai dễ xoá, dễ viết lại | Sai ảnh hưởng dữ liệu, tiền, bảo mật, vận hành |


- SOLID là bộ câu hỏi thiết kế, không phải checklist để tích đủ.
- Có module chỉ cần SRP: tách trách nhiệm cho dễ đọc và dễ test.
- Có ranh giới I/O nên ưu tiên DIP: database, email, payment, API ngoài.
- OCP, LSP, ISP đáng đầu tư hơn khi hệ thống có nhiều biến thể và nhiều client.

## II. Ứng dụng linh hoạt theo bối cảnh
Không bắt buộc áp dụng cả 5 nguyên tắc ở mọi nơi.
Nguyên tắc	Khi nào ưu tiên?
SRP	Khi module có quá nhiều trách nhiệm
OCP	Khi cần thường xuyên mở rộng chức năng
LSP	Khi cần thay thế các kiểu đối tượng mà không phá vỡ chương trình
ISP	Khi interface chứa những phương thức không cần thiết
DIP	Khi muốn giảm phụ thuộc vào database, API, email, payment...
Kết hợp với:
- KISS: Giữ thiết kế đơn giản.
- YAGNI: Không xây dựng những thứ chưa cần thiết.
## III. Sự đánh đổi (Trade-off)
Lợi ích	Chi phí
Dễ bảo trì	Tốn thời gian thiết kế
Dễ mở rộng	Có thể tăng số lượng file, class
Dễ kiểm thử	Cần kiến thức thiết kế
Giảm ảnh hưởng khi thay đổi	Có thể gây phức tạp không cần thiết
Cốt lõi: Chấp nhận chi phí thiết kế hiện tại để giảm chi phí thay đổi trong tương lai.
## IV. Trade-off cho team
Áp dụng SOLID tùy theo năng lực và tình trạng của team:
- Team senior: Áp dụng sâu ở những module quan trọng.
- Team hỗn hợp: Áp dụng từng nguyên tắc và thống nhất quy chuẩn.
- Team mới hoặc deadline gấp: Ưu tiên code đơn giản, dễ đọc, dễ sửa.
- Team legacy: Cải thiện từng phần, tránh refactor hàng loạt.

# 2. S- Single Responsibility
Nguyên tắc đơn trách nhiệm: Một lớp chỉ nên có một lý do để thay đổi.
## 1. Vấn đề khi vi phạm SRP
Một lớp đảm nhận quá nhiều trách nhiệm:

```typescript
class OrderProcessor {
  checkout(order: Order) {
    chargeCard(order);
    shipOrder(order);
    sendEmail(order);
  }
}
```
OrderProcessor đang trực tiếp đảm nhận 3 trách nhiệm:
- Xử lý thanh toán.
- Xử lý vận chuyển.
- Gửi email thông báo.
Hậu quả: Khó bảo trì, khó kiểm thử và dễ phát sinh lỗi dây chuyền khi thay đổi.
## 2. Cách áp dụng SRP
Tách các trách nhiệm thành những lớp riêng biệt.
```typescript
class PaymentProcessor {
  pay(order: Order) {
    // Xử lý thanh toán
  }
}

class ShippingProcessor {
  ship(order: Order) {
    // Xử lý vận chuyển
  }
}

class OrderNotifier {
  confirm(order: Order) {
    // Gửi thông báo
  }
}

class OrderProcessor {
  constructor(
    private payment: PaymentProcessor,
    private shipping: ShippingProcessor,
    private notifier: OrderNotifier
  ) {}

  checkout(order: Order) {
    this.payment.pay(order);
    this.shipping.ship(order);
    this.notifier.confirm(order);
  }
}
```
## 3. Lợi ích
- Dễ bảo trì: Đổi cổng thanh toán chỉ cần sửa PaymentProcessor nếu hợp đồng giao tiếp không đổi.
- Dễ kiểm thử: Test thanh toán không cần quan tâm đến email hay vận chuyển.
- Dễ đọc: Mỗi lớp có mục đích rõ ràng.
- Giảm coupling: Hạn chế sự phụ thuộc giữa các trách nhiệm.
## 4. Cách nhận diện vi phạm SRP

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Class quá lớn | Có thể đang ôm đồm trách nhiệm |
| Method quá dài | Có thể đang xử lý nhiều nhiệm vụ |
| Tên class mơ hồ |	Trách nhiệm chưa rõ ràng |
| Nhiều import không liên quan | Có thể đang trộn nhiều nghiệp vụ |
| Khó viết unit test | Có quá nhiều phụ thuộc |

 Câu hỏi quan trọng nhất: Lớp này phải thay đổi vì những lý do nào? 

Nếu có nhiều lý do thay đổi độc lập, hãy cân nhắc tách trách nhiệm.

## 5. Lưu ý khi áp dụng
- Một class có thể có nhiều method mà vẫn tuân thủ SRP.
- Một trách nhiệm có thể bao gồm nhiều bước xử lý.
- Không tách class một cách máy móc gây over-engineering.
- SRP áp dụng được cho cả function, class và module.

# 3. O - Open/Closed
Nguyên tắc đóng/mở: Phần mềm nên mở để mở rộng nhưng đóng với sửa đổi.
- Open: Cho phép bổ sung hành vi mới.
- Closed: Hạn chế sửa đổi code hiện tại đang hoạt động ổn định

## 1. Vấn đề vi phạm OCP
```typescript
function getArea(shape: any): number {
  switch (shape.kind) {
    case "square":
      return shape.side ** 2;
    case "rectangle":
      return shape.width * shape.height;
  }
  throw new Error("Unsupported shape");
}
```
Khi thêm hình tròn, hình tam giác hoặc hình lục giác, phải sửa lại getArea().

Hậu quả:
- Thường xuyên phải sửa code cũ.
- Tăng nguy cơ ảnh hưởng chức năng đang hoạt động.
- Các điều kiện if/else, switch/case ngày càng phức tạp.
## 2. Cách áp dụng OCP
Sử dụng interface chung, mỗi loại hình tự triển khai cách tính diện tích.
```typescript
interface Shape {
  getArea(): number;
}

class Square implements Shape {
  constructor(private side: number) {}

  getArea() {
    return this.side ** 2;
  }
}

class Rectangle implements Shape {
  constructor(
    private width: number,
    private height: number
  ) {}

  getArea() {
    return this.width * this.height;
  }
}

function totalArea(shapes: Shape[]): number {
  return shapes.reduce((sum, s) => sum + s.getArea(), 0);
}
```
Khi cần thêm hình tròn, chỉ cần tạo class mới:

```typescript
class Circle implements Shape {
  constructor(private radius: number) {}

  getArea() {
    return Math.PI * this.radius ** 2;
  }
}
```
--> Không cần sửa Square, Rectangle hay totalArea().

## 3. Lợi ích
- Dễ mở rộng: Thêm hành vi mới mà không cần sửa logic cũ.
- Giảm rủi ro: Hạn chế làm hỏng chức năng đang hoạt động.
- Dễ kiểm thử: Kiểm thử từng biến thể độc lập.
- Dễ bảo trì: Hạn chế các khối điều kiện phức tạp.

## 4. Lưu ý khi áp dụng
- OCP không có nghĩa là tuyệt đối không được sửa code cũ.
- Không phải mọi if/else hay switch/case đều vi phạm OCP.
- Chỉ tạo điểm mở rộng cho những phần có khả năng thay đổi.
- Có thể sử dụng Interface, Abstract Class, Composition hoặc Strategy Pattern.
- Tránh thiết kế abstraction cho những nhu cầu chưa tồn tại.
## 5. Phân biệt SRP và OCP
|  | SRP |	OCP |
| --- | --- | --- |
| Mục tiêu | Tách trách nhiệm |	Dễ dàng mở rộng |
|Câu hỏi | Lớp này thay đổi vì lý do gì? | Thêm chức năng có phải sửa logic cũ không? |
|Giải pháp |	Tách trách nhiệm độc lập | Tạo điểm mở rộng phù hợp | 

