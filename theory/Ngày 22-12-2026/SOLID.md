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

# 4. L - Liskov Substitution Principle (LSP)
Lớp con phải có thể thay thế lớp cha mà không phá vỡ hợp đồng hành vi của chương trình.

## 1. Vấn đề khi vi phạm LSP

Hình vuông là hình chữ nhật trong toán học, nhưng chưa chắc đã phù hợp với quan hệ kế thừa trong lập trình.

```typescript
class Rectangle {
  protected width = 0;
  protected height = 0;

  setWidth(w: number) {
    this.width = w;
  }

  setHeight(h: number) {
    this.height = h;
  }

  area() {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  setWidth(w: number) {
    this.width = w;
    this.height = w;
  }

  setHeight(h: number) {
    this.width = h;
    this.height = h;
  }
}

function printArea(r: Rectangle) {
  r.setWidth(5);
  r.setHeight(10);
  console.log(r.area());
}

printArea(new Rectangle()); // 50 - Đúng
printArea(new Square());    // 100 - Sai kỳ vọng
```

**Nguyên nhân:**

- Rectangle cho phép thay đổi chiều rộng và chiều cao độc lập.
- Square bắt buộc chiều rộng và chiều cao bằng nhau.
- Square phá vỡ hành vi mà Rectangle đã cam kết.

**Hậu quả:** Thay thế lớp cha bằng lớp con khiến chương trình trả về kết quả không đúng kỳ vọng.

## 2. Vì sao kế thừa lại sai?

LSP quan tâm đến hợp đồng hành vi (Behavioral Contract), không chỉ quan hệ kế thừa.

Lớp con phải tuân thủ 4 quy tắc:

| Quy tắc | Ý nghĩa |
| --- | --- |
| Precondition | Không đặt điều kiện đầu vào khắt khe hơn lớp cha |
| Postcondition | Không làm yếu đi cam kết về kết quả của lớp cha |
| Invariant | Giữ nguyên các điều kiện bất biến của lớp cha |
| Exception | Không phát sinh ngoại lệ ngoài hợp đồng đã cam kết |

Quan hệ "is-a" trong thực tế không đồng nghĩa với khả năng thay thế trong lập trình.

## 3. Cách áp dụng LSP

Thay vì ép Square kế thừa Rectangle, cho cả hai cùng triển khai một interface có hợp đồng phù hợp.

```typescript
interface Shape {
  area(): number;
}

class Rectangle implements Shape {
  constructor(
    private width: number,
    private height: number
  ) {}

  area(): number {
    return this.width * this.height;
  }
}

class Square implements Shape {
  constructor(private side: number) {}

  area(): number {
    return this.side ** 2;
  }
}

function totalArea(shapes: Shape[]): number {
  return shapes.reduce((sum, s) => sum + s.area(), 0);
}

totalArea([
  new Rectangle(5, 10),
  new Square(4)
]); // 66
```

**Kết quả:**

- Rectangle và Square có cách tính diện tích riêng.
- Cả hai đều tuân thủ hợp đồng Shape.
- Có thể thay thế các implementation của Shape mà không phá vỡ logic totalArea().

## 4. Cách nhận diện vi phạm LSP

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Override method để ném lỗi "không hỗ trợ" | Lớp con không đáp ứng hợp đồng |
| Override method để trống | Có thể làm mất hành vi đã cam kết |
| Phải dùng instanceof để né trường hợp đặc biệt | Khả năng thay thế chưa được đảm bảo |
| Lớp con làm thay đổi kết quả ngoài kỳ vọng | Vi phạm hợp đồng hành vi |
| Lớp con giới hạn đầu vào hơn lớp cha | Vi phạm precondition |


## 5. Lưu ý khi áp dụng

- Không kế thừa chỉ vì hai đối tượng có quan hệ phân loại trong thực tế.
- Lớp con được phép triển khai khác nhưng phải giữ đúng hợp đồng hành vi.
- Chỉ đưa những hành vi thực sự chung vào abstraction.
- Ưu tiên Interface hoặc Composition khi quan hệ kế thừa không phù hợp.
- LSP áp dụng cho cả class kế thừa và implementation của interface.

## 6. Phân biệt SRP, OCP và LSP

| Tiêu chí | SRP | OCP | LSP |
| --- | --- | --- | --- |
| Mục tiêu | Tách trách nhiệm | Dễ dàng mở rộng | Thay thế an toàn |
| Câu hỏi | Lớp này thay đổi vì lý do gì? | Thêm chức năng có phải sửa logic cũ không? | Thay thế đối tượng có phá vỡ hành vi không? |
| Giải pháp | Tách trách nhiệm độc lập | Tạo điểm mở rộng phù hợp | Thiết kế và tuân thủ hợp đồng hành vi |

## Tổng kết

| Câu hỏi | Trả lời |
| --- | --- |
| LSP là gì? | Thay thế lớp cha bằng lớp con mà không phá vỡ hành vi mong đợi |
| Tại sao cần? | Đảm bảo tính nhất quán và an toàn khi sử dụng đa hình |
| Khi nào áp dụng? | Khi sử dụng kế thừa hoặc triển khai interface |
| Áp dụng thế nào? | Thiết kế abstraction phù hợp và tuân thủ hợp đồng hành vi |
| Cần tránh gì? | Kế thừa sai hành vi, phá vỡ cam kết của lớp cha |

**Bản chất của LSP là tương thích về hành vi, không chỉ tương thích về kiểu dữ liệu.**

#  5. I - Interface Segregation Principle (ISP)
Không ép đối tượng hoặc code sử dụng phải phụ thuộc vào những phương thức mà nó không cần.

## 1. Vấn đề khi vi phạm ISP

Một interface chứa quá nhiều hành vi không phù hợp với tất cả đối tượng triển khai.

```typescript
interface Worker {
  work(): void;
  eat(): void;
  sleep(): void;
}

class Person implements Worker {
  work() {}
  eat() {}
  sleep() {}
}

class Robot implements Worker {
  work() {}

  eat() {
    throw new Error("Robot không ăn!");
  }

  sleep() {
    throw new Error("Robot không ngủ!");
  }
}
```

**Nguyên nhân:**

- Interface Worker chứa quá nhiều hành vi.
- Robot chỉ cần work() nhưng bị ép triển khai eat() và sleep().
- Hợp đồng interface không phản ánh đúng khả năng của đối tượng.

**Hậu quả:**

- Xuất hiện các phương thức dư thừa.
- Có nguy cơ phát sinh lỗi khi chạy.
- Tăng sự phụ thuộc không cần thiết giữa các thành phần.

## 2. Cách áp dụng ISP

Tách interface lớn thành các interface nhỏ, chuyên biệt theo hành vi.

```typescript
interface Workable {
  work(): void;
}

interface Eatable {
  eat(): void;
}

interface Sleepable {
  sleep(): void;
}

class Person implements Workable, Eatable, Sleepable {
  work() {}
  eat() {}
  sleep() {}
}

class Robot implements Workable {
  work() {}
}
```

**Kết quả:**

- Person triển khai cả ba hành vi: làm việc, ăn và ngủ.
- Robot chỉ triển khai hành vi làm việc.
- Không còn phương thức dư thừa hoặc không được hỗ trợ.

## 3. Chỉ phụ thuộc vào những gì cần thiết

Code sử dụng chỉ nên phụ thuộc vào interface chứa những hành vi thực sự cần.

```typescript
function runShift(workers: Workable[]): void {
  workers.forEach(worker => worker.work());
}

function takeBreak(worker: Eatable & Sleepable): void {
  worker.eat();
  worker.sleep();
}

runShift([new Person(), new Robot()]); // OK

takeBreak(new Person()); // OK
// takeBreak(new Robot()); // TypeScript báo lỗi
```

- runShift() chỉ cần hành vi làm việc.
- takeBreak() chỉ cần hành vi ăn và ngủ.
- TypeScript hỗ trợ kết hợp nhiều interface bằng Intersection Type (&).

## 4. Lợi ích

- **Giảm coupling:** Không phụ thuộc vào những hành vi không cần thiết.
- **Dễ bảo trì:** Thay đổi interface ít ảnh hưởng đến các thành phần không liên quan.
- **Dễ kiểm thử:** Mock chỉ cần triển khai những phương thức được sử dụng.
- **Linh hoạt:** Có thể kết hợp nhiều interface theo nhu cầu.
- **An toàn:** Hợp đồng phản ánh đúng khả năng của đối tượng.

## 5. Cách nhận diện vi phạm ISP

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Interface chứa nhiều phương thức không liên quan | Interface đang ôm đồm quá nhiều hành vi |
| Class phải triển khai method không sử dụng | Bị ép phụ thuộc vào hành vi thừa |
| Method để trống hoặc ném lỗi "không hỗ trợ" | Interface không phù hợp với đối tượng |
| Thay đổi interface ảnh hưởng đến client không liên quan | Phụ thuộc không cần thiết |
| Mock phải triển khai nhiều method không dùng | Interface quá lớn so với nhu cầu |


## 6. Lưu ý khi áp dụng

- Không bắt buộc mỗi interface chỉ có một method.
- Nhóm những phương thức liên quan và thường được sử dụng cùng nhau.
- Thiết kế interface dựa trên nhu cầu của client.
- Tránh chia nhỏ interface quá mức gây over-engineering.
- ISP hỗ trợ LSP bằng cách tạo ra hợp đồng phù hợp với khả năng thực tế của đối tượng.

## 7. Phân biệt SRP, OCP, LSP và ISP

| Tiêu chí | SRP | OCP | LSP | ISP |
| --- | --- | --- | --- | --- |
| Mục tiêu | Tách trách nhiệm | Dễ dàng mở rộng | Thay thế an toàn | Giảm phụ thuộc dư thừa |
| Câu hỏi | Lớp này thay đổi vì lý do gì? | Thêm chức năng có phải sửa logic cũ không? | Thay thế đối tượng có phá vỡ hành vi không? | Client có phụ thuộc vào method không cần thiết không? |
| Giải pháp | Tách trách nhiệm độc lập | Tạo điểm mở rộng phù hợp | Tuân thủ hợp đồng hành vi | Tách interface theo nhu cầu |

## Tổng kết

| Câu hỏi | Trả lời |
| --- | --- |
| ISP là gì? | Không ép client phụ thuộc vào những phương thức không cần thiết |
| Tại sao cần? | Giảm coupling, dễ bảo trì và kiểm thử |
| Khi nào áp dụng? | Khi interface chứa nhiều hành vi mà không phải client nào cũng cần |
| Áp dụng thế nào? | Tách interface theo hành vi và nhu cầu của client |
| Cần tránh gì? | Interface quá lớn hoặc chia nhỏ interface một cách máy móc |

**Bản chất của ISP là chỉ phụ thuộc vào những gì thực sự cần thiết.**

# 6. D - Dependency Inversion Principle (DIP)

Module cấp cao không nên phụ thuộc trực tiếp vào module cấp thấp. Cả hai nên phụ thuộc vào abstraction.

- **Module cấp cao:** Xử lý nghiệp vụ (Service, Use Case).
- **Module cấp thấp:** Xử lý chi tiết kỹ thuật (Database, Email, API, Payment).
- **Abstraction:** Hợp đồng chung giữa hai module (Interface, Abstract Class).

## 1. Vấn đề khi vi phạm DIP

Module nghiệp vụ phụ thuộc trực tiếp vào implementation cụ thể.

```typescript
class SmsSender {
  send(message: string): void {
    console.log("SMS:", message);
  }
}

class NotificationService {
  private sender = new SmsSender();

  notify(message: string): void {
    this.sender.send(message);
  }
}
```

**Nguyên nhân:**

- NotificationService phụ thuộc trực tiếp vào SmsSender.
- NotificationService tự khởi tạo dependency bên trong.
- Nghiệp vụ bị ràng buộc với chi tiết kỹ thuật.

**Hậu quả:**

- Muốn đổi sang Email hoặc Telegram phải sửa NotificationService.
- Khó mở rộng chức năng.
- Khó kiểm thử độc lập.
- Coupling giữa các module cao.

## 2. Cách áp dụng DIP

Tạo abstraction chung và truyền implementation từ bên ngoài vào.

```typescript
interface Sender {
  send(message: string): void;
}

class SmsSender implements Sender {
  send(message: string): void {
    console.log("SMS:", message);
  }
}

class EmailSender implements Sender {
  send(message: string): void {
    console.log("Email:", message);
  }
}

class TelegramSender implements Sender {
  send(message: string): void {
    console.log("Telegram:", message);
  }
}

class NotificationService {
  constructor(private sender: Sender) {}

  notify(message: string): void {
    this.sender.send(message);
  }
}

// Khởi tạo dependency từ bên ngoài
const service = new NotificationService(new EmailSender());

service.notify("Đơn hàng đã xác nhận");
```

**Kết quả:**

- NotificationService chỉ phụ thuộc vào interface Sender.
- Các implementation đều tuân thủ hợp đồng Sender.
- Có thể thay đổi kênh gửi mà không sửa logic nghiệp vụ.
- Việc lựa chọn implementation được thực hiện tại nơi khởi tạo.

### Hướng phụ thuộc

Vi phạm DIP:

```text
NotificationService ──────> SmsSender
    (Cấp cao)               (Cấp thấp)
```

Tuân thủ DIP:

```text
NotificationService ──────> Sender (Interface)
                               ↑
                    ┌──────────┼──────────┐
                    │          │          │
                SmsSender EmailSender TelegramSender
```

Sự phụ thuộc của code được đảo chiều: các chi tiết kỹ thuật phụ thuộc vào abstraction do tầng nghiệp vụ định nghĩa.

## 3. Khả năng kiểm thử

Thay thế dependency thực tế bằng dependency giả (Fake hoặc Mock).

```typescript
import { describe, it, expect } from "vitest";

class FakeSender implements Sender {
  sent: string[] = [];

  send(message: string): void {
    this.sent.push(message);
  }
}

describe("NotificationService", () => {
  it("Gửi đúng nội dung thông báo", () => {
    const fake = new FakeSender();
    const service = new NotificationService(fake);

    service.notify("Xin chào");

    expect(fake.sent).toEqual(["Xin chào"]);
  });
});
```

**Lợi ích:**

- Không cần gửi SMS hoặc Email thật.
- Không phụ thuộc vào dịch vụ bên ngoài.
- Kiểm thử nghiệp vụ độc lập.
- Test nhanh và dễ kiểm soát.

## 4. Phân biệt DIP và DI

| Tiêu chí | DIP | DI |
| --- | --- | --- |
| Tên đầy đủ | Dependency Inversion Principle | Dependency Injection |
| Bản chất | Nguyên tắc thiết kế | Kỹ thuật truyền dependency |
| Mục tiêu | Giảm phụ thuộc vào implementation cụ thể | Cung cấp dependency từ bên ngoài |
| Cách thực hiện | Sử dụng abstraction phù hợp | Constructor Injection, Setter Injection... |
| Câu hỏi | Module đang phụ thuộc vào cái gì? | Dependency được cung cấp như thế nào? |

**Lưu ý:** Sử dụng DI chưa chắc đã tuân thủ DIP.

```typescript
// Có DI nhưng chưa tuân thủ DIP
class NotificationService {
  constructor(private sender: SmsSender) {}
}

// Có DI và tuân thủ DIP
class NotificationService {
  constructor(private sender: Sender) {}
}
```

DI là một kỹ thuật giúp thực hiện DIP, không phải bản thân nguyên tắc DIP.

## 5. Lợi ích

- **Giảm coupling:** Nghiệp vụ không phụ thuộc trực tiếp vào hạ tầng.
- **Dễ mở rộng:** Thêm implementation mới mà không sửa nghiệp vụ hiện tại.
- **Dễ kiểm thử:** Có thể thay dependency bằng Fake hoặc Mock.
- **Dễ bảo trì:** Thay đổi chi tiết kỹ thuật ít ảnh hưởng đến nghiệp vụ.
- **Linh hoạt:** Có thể thay thế database, email, payment hoặc API bên ngoài.

## 6. Cách nhận diện vi phạm DIP

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Service tự new lớp hạ tầng bên trong | Phụ thuộc chặt vào implementation |
| Nghiệp vụ gọi trực tiếp database hoặc API cụ thể | Nghiệp vụ bị ràng buộc với hạ tầng |
| Đổi nhà cung cấp phải sửa logic nghiệp vụ | Thiếu abstraction phù hợp |
| Unit test cần database hoặc API thực tế | Dependency khó thay thế |
| Module cấp cao import trực tiếp chi tiết cấp thấp | Hướng phụ thuộc chưa phù hợp |

**Câu hỏi quan trọng nhất:**

> Nếu thay đổi chi tiết kỹ thuật, tôi có phải sửa logic nghiệp vụ đang hoạt động hay không?

## 7. Lưu ý khi áp dụng

- Không phải mọi class đều cần một interface riêng.
- Ưu tiên DIP tại các ranh giới giữa nghiệp vụ và hạ tầng.
- Abstraction nên phản ánh nhu cầu của tầng nghiệp vụ, không phải chi tiết kỹ thuật.
- Sử dụng ISP để giữ interface nhỏ và phù hợp.
- Không bắt buộc sử dụng DI Framework; Constructor Injection thường đã đủ.
- Tránh tạo abstraction không cần thiết gây over-engineering.

## 8. Phân biệt 5 nguyên tắc SOLID

| Nguyên tắc | Mục tiêu | Câu hỏi cốt lõi | Giải pháp |
| --- | --- | --- | --- |
| S - SRP | Tách trách nhiệm | Thành phần này thay đổi vì lý do gì? | Tách trách nhiệm độc lập |
| O - OCP | Dễ dàng mở rộng | Thêm chức năng có phải sửa logic cũ không? | Tạo điểm mở rộng phù hợp |
| L - LSP | Thay thế an toàn | Thay thế đối tượng có phá vỡ hành vi không? | Tuân thủ hợp đồng hành vi |
| I - ISP | Giảm phụ thuộc dư thừa | Client có phụ thuộc vào method không cần thiết không? | Tách interface theo nhu cầu |
| D - DIP | Giảm phụ thuộc vào chi tiết | Nghiệp vụ đang phụ thuộc vào abstraction hay implementation? | Đảo chiều phụ thuộc thông qua abstraction |

## Tổng kết

| Câu hỏi | Trả lời |
| --- | --- |
| DIP là gì? | Module cấp cao và cấp thấp cùng phụ thuộc vào abstraction |
| Tại sao cần? | Giảm coupling, dễ mở rộng, bảo trì và kiểm thử |
| Khi nào áp dụng? | Tại các ranh giới giữa nghiệp vụ và chi tiết kỹ thuật |
| Áp dụng thế nào? | Định nghĩa abstraction phù hợp và cung cấp implementation từ bên ngoài |
| Cần tránh gì? | Lạm dụng interface hoặc nhầm lẫn DIP với DI |

**Bản chất của DIP là bảo vệ logic nghiệp vụ trước những thay đổi của chi tiết kỹ thuật.**