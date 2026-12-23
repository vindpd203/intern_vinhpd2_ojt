# Clean code
1. Clean Code là cách viết code sao cho người khác và chính bạn trong tương lai có thể dễ dàng đọc, hiểu, kiểm thử, sửa đổi và bảo trì
Một đoạn code sạch cẩn thể hiện rõ:
- Nó đang làm gì?
- Tại sao nó tồn tại?
- Nó chịu trách nhiệm gì?
- Cỏ thể thay đổi nó dễ dàng không?
- Có thể kiếm tra tính đúng đắn của nó không

<Code được viết một lần nhưng có thể được đọc và chỉnh sửa rất nhiều lần>

## I. Đặt tên có ý nghĩa
1. Tên là comment rẻ nhất
- Đặt tên hàm rõ ràng nó sẽ không bao giờ lỗi thời vì nó chính là code còn viết hàm xong lại đi comment sẽ tệ hơn khi comment đó có thể bị lỗi thời
ví dụ đoạn code

Hai đoạn code dùng cùng kiểu dữ liệu, điều kiện lọc, 
==? 
Tên rõ ý định xoá nhu cầu comment giải thích - code tự kể câu chuyện.
Tên mơ hồ bắt người đọc giải mã mỗi lần đọc; nhân với hàng trăm lần đọc là rất tốn.
Comment giải thích tên dễ lỗi thời; tên tốt thì không.


2. Tên phát âm được và tìm được
Tên rõ ý định xoá nhu cầu comment giải thích - code tự kể câu chuyện.
Tên mơ hồ bắt người đọc giải mã mỗi lần đọc; nhân với hàng trăm lần đọc là rất tốn.
Comment giải thích tên dễ lỗi thời; tên tốt thì không.
3. Quy ước: lớp = danh từ, hàm = động từ
// Lop/type/interface: danh tu, mo ta MOT thu
class UserAccount { }      // tot
class ProcessUserData { }  // xau - nghe nhu ham

// Ham: bat dau bang dong tu, mo ta HANH DONG
function getUser(id: string): User { }     // tot
function deleteExpiredSessions(): void { } // tot
function userData(): User { }              // xau - danh tu cho ham?

// Boolean: bat dau bang is/has/can/should
const isActive: boolean = true;
const hasPermission: boolean = false;
const canRetry: boolean = retries < MAX_RETRIES;

==> Lớp/type = danh từ mô tả một thứ; hàm = động từ mô tả hành động.
- Boolean nên bắt đầu bằng is/has/can/should để đọc như câu hỏi có/không.
- Một khái niệm một từ: chọn fetch hay get hay retrieve rồi dùng nhất quán cả dự án.

## II. Hàm nhỏ, làm một việc 
1. Hàm nên nhỏ - và làm một việc
- Hàm làm một việc: nếu tên cần "và" thì đó là dấu hiệu cần tách.
- Hàm nhỏ tên rõ đọc như mục lục - hiểu luồng mà không cần đọc chi tiết.
- Mỗi hàm nên làm một việc ở một mức trừu tượng nhất định.
2. Một mức trừu tượng mỗi hàm
- Đọc hàm từ trên xuống: mỗi dòng nên ở cùng mức trừu tượng với các dòng còn lại.
- Tách chi tiết cấp thấp ra hàm con - hàm cấp cao trở thành câu chuyện dễ đọc.
- Quy tắc "stepdown": hàm A gọi B, B cùng mức hoặc thấp hơn A - không nhảy cóc.
bốn nguyên tắc sau:
- Xác định mức: Dựa vào mục tiêu của hàm hiện tại.
- Cùng mức: Các câu lệnh cùng trả lời một câu hỏi ở mức độ chi tiết tương đương.
- Tách hàm: Khi cần che giấu chi tiết triển khai để làm rõ ý định.
- Dừng tách: Khi code đã đủ rõ ràng và việc tách thêm không mang lại giá trị.

## III. Ít tham số, tránh cờ boolean
Mục đích
Giúp người gọi hàm hiểu ngay hàm làm gì, cần dữ liệu gì và sử dụng như thế nào mà không cần đọc code bên trong.
1. Ít tham số (Few Arguments)
Càng nhiều tham số, người gọi càng phải ghi nhớ ý nghĩa, kiểu dữ liệu và thứ tự truyền vào, dẫn đến dễ mắc lỗi.
- Ưu tiên hàm có từ 0–2 tham số.
- Từ 3 tham số trở lên, cân nhắc gom các tham số liên quan thành một object có tên thuộc tính rõ ràng.
2. Tránh cờ boolean
Nếu tham số boolean được dùng để lựa chọn giữa hai hành vi khác nhau, nên cân nhắc tách thành hai hàm có tên thể hiện rõ từng hành vi.

## IV. Khi nào cần comment
Mục đích
Comment được sử dụng để bổ sung những thông tin mà bản thân code không thể diễn đạt rõ ràng.
Ưu tiên viết code tự giải thích thông qua tên biến, tên hàm và kiểu dữ liệu thay vì phụ thuộc vào comment.
- Comment nhiều không bằng code rõ - code rõ thì không cần comment.
- Thấy cần comment → hỏi "tên/hàm có thể rõ hơn không?" trước khi gõ comment.
- Comment là chi phí bảo trì: phải cập nhật khi code thay đổi; nếu quên, nó thành bẫy.

## V. Định dạng & cấu trúc
1. Mục đích
Định dạng giúp người đọc nhanh chóng nhận biết cấu trúc, mối liên hệ và luồng xử lý code mà không cần đọc từng dòng và theo sự nhất quán của toàn bộ dự án
2. Định dạng dọc
Tổ chức các thành phần trong file theo chiều từ trên xướng
Nguyên tắc
- Tổng quát ở trên, chi tiết ở dưới
- Các hàm, biến và khái niệm liên quan nên nằm gần nhau
- Hàm gọi nên nằm trên và gần hàm gọi khi phù hợp
- Khai báo biến gần nơi sử dụng
- Dòng dòng trống để phân tách các nhóm logic khác nhau

ví dụ:
```typescript
async function createOrder(cart: Cart) {
  validateCart(cart);

  const total = calculateTotal(cart.items);

  return saveOrder(cart, total);
}

function validateCart(cart: Cart) {
  if (cart.items.length === 0) {
    throw new Error("Cart is empty");
  }
}

function calculateTotal(items: CartItem[]) {
  return items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}

async function saveOrder(cart: Cart, total: number) {
  return orderRepository.create({
    items: cart.items,
    total
  });
}
```

3. Định dạng ngang
Tổ chức các thành phần bên trong code và cách thụt lề thể hiện cấu trúc
Nguyên tắc:
- Sử dụng khoảng trắng quanh toán tử và sau dấu phẩy
- Thụt lề nhất quán để thể hiện cấu trúc lồng nhau
- Hạn chế dòng quá dài, thường khoảng 80-120 ký tự
- Không dùng khoảng trắng để căn chỉnh thủ công không cần thiết

ví dụ
```typescript
// Không tốt
if(product.stock>0&&product.isActive){addToCart(product);}

// Tốt
if (product.stock > 0 && product.isActive) {
  addToCart(product);
}
```

4. Tự động định dạng

| Công cụ | Trách nhiệm |
| --- | --- |
| Prettier | Tự động định dạng code. |
| ESLint | Phát hiện lỗi tiềm ẩn và vi phạm quy tắc code. |
| EditorConfig | Thống nhất cấu hình cơ bản giữa các editor. |
| TypeScript | Kiểm tra kiểu dữ liệu tại thời điểm biên dịch. |
| Husky | Quản lý Git hooks. |
| lint-staged | Chạy các tác vụ kiểm tra trên những file đã stage. |

## VI. Object & Data Structure
1. Mục đích
Hiểu sự khác biệt giữa Object và Data Structure để lựa chọn cách tổ chức code phù hợp, dễ mở rộng và giảm sự phù thuộc giữa các thành phần trong hệ thống
2. Object và Data Structure

| Tiêu chí | Object | Data Structure |
| --- | --- | --- |
| Dữ liệu | Đước đóng gói | Công khai |
| Hành vi | Nằm bên trong object | Nằm ở các hàm bên trong |
| Cách sử dụng | Gọi phương thức | Truy cập dữ liệu |
| Trong tâm | Hành vi nghiệp vụ | Biểu diễn dữ liệu |

ví dụ Object:
```typescript
class Circle {
    constructor(private radius: number) {}

    area(): number {
        return Math.PI * this.radius ** 2;
    }
}

const circle = new Circle(5);
circle.area();
```

ví dụ Data Structure
```typescript
interface Circle {
    redius: number;
}

function area(circle: Circle): number {
    return Math.PI * circle.radius ** 2;
}

const circle: Circle = { radius: 5};
area(circle);
```

==> Object đóng gói dữ liệu và cung cấp hành vi; 
==> Data Structure cung cấp dữ liệu để các hàm bên ngoài xử lý.
3. Tránh Hybrid
Hybrid thiếu ranh giới rõ ràng giữ dữ liệu công khai và hành vi nghiệp vụ, đặc biệt khi caller có thể thay đổi trực tiếp trạng thái mà không thông qua các quy tắc object

Nguyên tắc:
- Data Structure tập trung vào biểu diễn dữ liệu.
- Object nghiệp vụ tập trung vào hành vi và bảo vệ tính hợp lệ của trạng thái.
- Không để caller tùy ý thay đổi trạng thái cần được kiểm soát bởi nghiệp vụ.

```typescript
type OrderStatus = "pending" | "shipped" | "cancelled";

class Order {
  constructor(private status: OrderStatus) {}

  cancel(): void {
    if (this.status !== "pending") {
      throw new Error("Cannot cancel order");
    }

    this.status = "cancelled";
  }

  getStatus(): OrderStatus {
    return this.status;
  }
}
```
4. DTO (data transfer object)
DTO là cấu trúc dữ liệu dùng để truyền thông tin giữa các ranh giới trong hệ thống, chẳng hạn như API, database và các layer.

Trong TypeScript, thường sử dụng interface hoặc type cho DTO.
```typescript
interface CreateOrderDto {
  customerId: string;

  items: {
    productId: string;
    quantity: number;
  }[];

  shippingAddress: string;
}
```
Object nghiệp vụ sử dụng class khi cần đóng gói trạng thái và hành vi:
```typescript
class Order {
  cancel(): void {
    // Quy tắc nghiệp vụ hủy đơn hàng
  }

  confirm(): void {
    // Quy tắc nghiệp vụ xác nhận đơn hàng
  }
}
```
## VII. Xử lý lỗi sạch
Xử lý lỗi TypeScript bằng excception, try/catch và thông điệp có ngữ cảnh. Xử lý null, danh sách rổng và bọc lỗi từ thư viện thứ ba. Giúp chương trình nhận biết, thông báo và xử lý các tình huống thất bại một cách rõ ràng, đồng thời không làm logic xử lý lỗi che khuất logic nghiệp vụ chính

1. Exception thay cho code Error Code
Ưu tiên sử dụng exception cho những tình huống thất bại thường để tách luồng xử lý lỗi khỏi luồng xử lý thành công 

2. Try/Catch và thông điệp lỗi có ngữ cảnh
Khi thực hiện một thao tác có khả năng thất bại, cần xác định trước phạm vi xử lý lỗi

| Thành phần | Trách nhiệm |
| --- | --- |
| Try | Thực hiện logic chính |
| catch | Xử lý, chuyển đổi hoặc ném tiếp lỗi |
| finally | Giải phóng tài nguyên khi cần |
| throw | Thông báo thao tác thất bại|

Thông điệp lỗi nên cung cấp ba thông tin sau:
- Thao tác nào thất bại?
- Dữ liệu hoặc ngữ cảnh nào liên quan?
- Nguyên nhân gốc là gì?

không tốt
```typescript
throw new Error("Something went wrong");
```
tốt
```typescript
async function loadUserProfile(userId: string) {
  try {
    return await userRepository.findById(userId);
  } catch (error: unknown) {
    throw new Error(
      `Failed to load user profile [userId=${userId}]`,
      { cause: error }
    );
  }
}
```
*cause* giúp giữ lại lỗi gốc để phục vụ việc debug.

3. Xử lý giá trị vắng mặt và danh sách rỗng
Phân biệt với các trường hợp sau

| Trường hợp | Cách xử lý |
| --- | --- |
| Không tìm thấy một đối tượng | null hoặc undefined theo hợp đồng API |
| Danh sách không có phần tử | [] |
| Database hoặc API gặp lỗi | Exception hoặc kết quả thất bại rõ ràng |

Ví dụ xử lý null:

```typescript
const user = await userRepository.findById(userId);

if (user === null) {
  throw new Error("User not found");
}

console.log(user.name);
```

Ví dụ danh sách rỗng:
```typescript
async function findProducts(): Promise<Product[]> {
  return productRepository.findAll();
}
```

Khi truy vấn thành công nhưng không có sản phẩm, repository nên trả về []. Khi truy vấn thất bại, cần báo lỗi thay vì trả về danh sách rỗng.

Trong TypeScript, nên bật chế độ kiểm tra nghiêm ngặt:
```typescript
{
  "compilerOptions": {
    "strict": true
  }
}
```

4. Bọc lỗi bên thứ ba ( Wrap Third-party Errors)
Không để lỗi đặc thù của thư viện bên thứ ba lan rộng ra toàn bộ hệ thống
Thay vào đó, chuyển đổi chúng thành các kiểu lỗi riêng của ứng dụng và giữ lại nguyên nhân gốc

```typescript
class PaymentError extends Error {
  constructor(message: string, cause?: unknown) {
    super(message, { cause });
    this.name = "PaymentError";
  }
}

async function processPayment(amount: number) {
  try {
    return await paymentProvider.charge(amount);
  } catch (error: unknown) {
    throw new PaymentError(
      `Payment failed [amount=${amount}]`,
      error
    );
  }
}
```
Lợi ích:
- Giảm sự phụ thuộc vào thư viện bên ngoài.
- Dễ dàng thay thế nhà cung cấp.
- Thống nhất cách xử lý lỗi trong ứng dụng.
- Giữ lại thông tin lỗi gốc để debug.


## VIII. Ranh giới (Boundaries)
1. Mục đích
Ranh giới giúp cách ly code của ứng dụng khỏi những thành phần bên ngoài mà chúng ta không trực tiếp kiểm soát, chẳng hạn như thư viện, framework, API và dịch vụ bên thứ ba
--> Khi thành phần bên ngoài thay đổi, phạm vi ảnh hưởng đến hệ thống được hạn chế

2. Code bên thứ ba là ranh giới rủi do
Khi sử dụng trực tiếp thư viện bên thứ ba trong nhiều thành phần của dự án, code sẽ phụ thuộc chặt chẽ vào thư viện đó
Vấn đề:
- Kiểu dữ liệu của thư viện lan rộng khắp dự án.
- Khó thay thế thư viện
- Khi thư viện cập nhật, nhiều thành phần có thể bị ảnh hưởng
- Khó kiểm thử độc lập

```typescript
import Stripe from "stripe";

async function checkout(
  stripe: Stripe,
  amount: number
) {
  const payment = await stripe.paymentIntents.create({
    amount,
    currency: "vnd"
  });

  return payment;
}
```

hàm checkout() đang phụ thuộc trực tiếp vào Stripe. Nếu thay đổi nhà cung cấp thanh toán, có thể phải sửa cả logic checkout()


3. Bọc thư viện bên thứ ba bằng Adapter

Định nghĩa interface theo nhu cầu của ứng dụng, sau đó sử dụng Adapter để chuyển đổi API, dữ liệu và lỗi của thư viện bên ngoài sang hợp đồng của mình.

Trước khi áp dụng Adapter

```mermaid
flowchart TD
    A[Checkout Service] --> D[Stripe SDK]
    B[Payment Service] --> D
    C[Order Service] --> D
```

**Vấn đề:**

- Các Service phụ thuộc trực tiếp vào Stripe SDK.
- Kiểu dữ liệu và lỗi của Stripe dễ lan rộng khắp dự án.
- Thay đổi nhà cung cấp thanh toán có thể ảnh hưởng đến nhiều Service.

Sau khi áp dụng Adapter

```mermaid
flowchart TD
    A[Checkout Service] --> D["PaymentGateway (Interface của ứng dụng)"]
    B[Payment Service] --> D
    C[Order Service] --> D
    D --> E["StripeAdapter (Ranh giới cách ly thư viện)"]
    E --> F[Stripe SDK]
```

**Lợi ích:**

- Các Service chỉ phụ thuộc vào interface của ứng dụng.
- Adapter cách ly API, dữ liệu và lỗi của thư viện bên ngoài.
- Dễ dàng thay thế nhà cung cấp thanh toán nếu vẫn đáp ứng hợp đồng.
- Dễ kiểm thử độc lập bằng Mock hoặc Stub.

```typescript
// Interface của ứng dụng
interface PaymentResult {
  id: String;
}

interface PaymentGateway {
  initatePayment(amount: number): Promise<PaymentResult>
}
```


```typescript
// Adapter bọc thư viện bên thứ ba
class StripeAdapter implements PaymentGateway {
  constructor(private stripe: Stripe) {}

  async initiatePayment(
    amount: number
  ): Promise<PaymentResult> {
    const payment = await this.stripe.paymentIntents.create({
      amount,
      currency: "vnd"
    });

    return {
      id: payment.id
    };
  }
}
```

Nguyên tắc:
- Định nghĩa interface theo nhu cầu của ứng dụng, không sao chép toàn bộ API bên ngoài.
- Tập trung việc sử dụng thư viện trong Adapter.
- Chuyển đổi kiểu dữ liệu và lỗi bên ngoài sang kiểu dữ liệu và lỗi của ứng dụng.
- Sử dụng Dependency Injection thay vì khởi tạo dependency trực tiếp trong hàm nghiệp vụ.
Khi thay đổi nhà cung cấp mà vẫn đáp ứng được hợp đồng hiện tại, chỉ cần thay đổi Adapter và cấu hình dependency, không cần sửa logic nghiệp vụ.

4. Learning Test
Learning Test là kỹ thuật viết các bài kiểm thử nhỏ để tìm hiểu và xác nhận hành vi của thư viện bên thứ ba.

Mục đích:
- Xác nhận thư viện hoạt động đúng như mình hiểu.
- Khám phá các trường hợp đặc biệt (Edge Case).
- Phát hiện sự thay đổi hành vi khi nâng cấp phiên bản.
- Giảm rủi ro trước khi tích hợp thư viện vào dự án.
Ví dụ với Zod

```typescript
import { z } from "zod";

describe("Zod learning tests", () => {
  const schema = z.object({
    name: z.string(),
    age: z.number().optional()
  });

  it("should accept missing optional fields", () => {
    expect(schema.parse({
      name: "Vinh"
    })).toEqual({
      name: "Vinh"
    });
  });

  it("should reject invalid data types", () => {
    expect(() => {
      schema.parse({
        name: "Vinh",
        age: "22"
      });
    }).toThrow();
  });
});
```

Phân biệt Learning Test và Unit Test

|Tiêu chí |	Learning Test |	Unit Test|
| --- | --- | --- |
| Đối tượng kiểm tra |	Thư viện bên ngoài |	Code của mình|
| Mục đích |	Xác nhận hành vi của thư viện |	Xác nhận logic của ứng dụng|
| Thời điểm sử dụng |	Học và cập nhật thư viện |	Phát triển và bảo trì chức năng|

5. Ranh giới với code chưa tồn tại
Khi một API, module hoặc dịch vụ chưa được phát triển xong, không nhất thiết phải chờ đợi.

Hãy định nghĩa interface trước và sử dụng Stub hoặc Fake để tiếp tục phát triển phần của mình.

```typescript
interface InventoryService {
  checkStock(productId: string): Promise<number>;
}

class FakeInventoryService implements InventoryService {
  async checkStock(productId: string): Promise<number> {
    return 100;
  }
}
```

Logic nghiệp vụ:
```typescript
async function placeOrder(
  inventory: InventoryService,
  productId: string,
  quantity: number
) {
  const stock = await inventory.checkStock(productId);

  if (stock < quantity) {
    throw new Error("Insufficient stock");
  }

  // Tiếp tục xử lý đơn hàng
}
```

Sử dụng implementation tạm thời:
```typescript
await placeOrder(
  new FakeInventoryService(),
  "SP001",
  5
);
```


```mermaid
flowchart TD
    A["<b>InventoryService</b><br/>Hợp đồng được thống nhất trước"]
    A --> B["<b>Team A</b><br/>FakeInventoryService<br/>Tiếp tục phát triển Order Service"]
    A --> C["<b>Team B</b><br/>RealInventoryService<br/>Phát triển dịch vụ tồn kho thật"]
    B --> D["<b>Tích hợp</b><br/>Thay implementation tạm bằng implementation thật"]
    C --> D
```
Nguyên tắc:
- Định nghĩa hợp đồng trước khi triển khai.
- Sử dụng Stub/Fake để phát triển và kiểm thử độc lập.
- Khi implementation thật hoàn thành, thay thế dependency tạm thời và kiểm thử tích hợp.

6. Mối liên hệ với các nguyên tắc khác
Nguyên tắc	Vai trò
Boundaries	Cách ly thành phần bên ngoài
Adapter Pattern	Chuyển đổi giao diện bên ngoài sang giao diện của ứng dụng
Dependency Inversion (DIP)	Nghiệp vụ phụ thuộc vào abstraction thay vì implementation
Dependency Injection (DI)	Truyền dependency từ bên ngoài vào
Error Wrapping	Cách ly lỗi của thư viện bên thứ ba
Learning Test	Xác nhận hành vi của thư viện
Không cần tạo Adapter cho mọi thư viện một cách máy móc. Ưu tiên cách ly những dependency có khả năng thay đổi, chứa chi tiết kỹ thuật phức tạp hoặc ảnh hưởng lớn đến nghiệp vụ.


## IX. Unit Test sạch
1. Mục đích
Giúp kiểm tra tính đứng đắn của từng đơn vị code, phát hiện lỗi sớm và tạo sự an toàn khi sửa đổi hoặc refactor hệ thống
2. Mỗi test kiểm tra một khái niệm
Một test nên tập trung vào một hành vi hoặc một kịch bản cụ thể, giúp dễ dàng xác định nguyên nhân khi tets thất bại

không tốt
```typescript
it("test order stuff", () => {
  const items = [{ price: 100000, qty: 2 }];

  expect(calculateTotal(items)).toBe(200000);
  expect(calculateTotal([])).toBe(0);
  expect(applyDiscount(200000, 10)).toBe(180000);
  expect(() => applyDiscount(200000, -5)).toThrow();
});
```
tốt
```typescript
describe("calculateTotal", () => {
  it("should calculate total based on quantity", () => {
    const items = [{ price: 100000, qty: 2 }];

    expect(calculateTotal(items)).toBe(200000);
  });

  it("should return zero when items are empty", () => {
    expect(calculateTotal([])).toBe(0);
  });
});

describe("applyDiscount", () => {
  it("should apply the correct discount", () => {
    expect(applyDiscount(200000, 10)).toBe(180000);
  });

  it("should reject negative discounts", () => {
    expect(() => applyDiscount(200000, -5)).toThrow();
  });
});
```

Nguyên tắc:
- Mỗi test kiểm tra một hành vi cụ thể
- Nhóm test liên quan bằng describe()
- Đặt tên test thể hiện rõ kịch bản
- Có thể sử dụng nhiều expect() nếu chúng cùng kiểm tra một hành vi
--> không nhất thiết mỗi test chỉ dùng đúng 1 expect()

3. Quy tắc F.I.R.S.T
là năm đặc điểm của một unit test tốt
F : Fast ==> Nhanh - Có thể chạy thường xuyên mà không làm gián đoạn quá trình phát triển
I : Independent ==> Độc lập - Không phụ thuộc vào thứ tự hoặc trạng thái của test khác
R : Repeatable ==> Lặp lại được - Cùng điều kiện và dữ liệu phải cho cùng kết quả
S : Self-validating ==> Tự kiểm tra - Kết quả Pass hoặc Fail rõ ràng, không cần kiểm tra thủ công
T : Timely ==> Kịp thời - Viết test trước hoặc gần thời điểm viết code nghiệp vụ

Flaky Test: là test có thể lúc thành công, lúc thất bại mặc dù code không thay đổi
Nguyên nhaanh thường gặp:
- Phụ thuộc vào trạng thái của test khác
- Phụ thuộc vào thời gian hoặc mạng
- Dữ liệu ngẫu nhiên không được kiểm soát
- Xử lý bất đồng bộ không đúng cách

==> Flaky Test làm giảm niểm vin vào kết quả kiểm thử và CI/CD
4. Mẫu AAA (Arrange – Act – Assert)
AAA giúp tổ chức một test thành ba phần rõ ràng.

```mermaid
flowchart TD
    A["<b>Arrange - Chuẩn bị</b> <br/>Khởi tạo dữ liệu, đối tượng và dependency cần thiết."]

    B["<b>Act - Thực hiện</b><br/>Gọi hàm hoặc thực hiện hành vi cần kiểm tra."]

    C["<b>Assert — Xác nhận</b><br/>So sánh kết quả thực tế với kết quả mong đợi."]


    A --- B
    B --- C

```
5. Đặt tên test
Tên test nên mô tả điều kiện thực hiện và kết quả mong đợi, thay vì mô tả chi tiết triển khai.

| Tên không tốt	| Tên tốt |
| --- | --- |
| test order	| should create order when cart is valid |
| test error	| should throw when cart is empty |
| test discount	| should reject negative discounts |
| test user	| should return null when user is not found |

Công thức đặt tên:
```text
should [expected behavior] when [condition]
```


Ví dụ:
```typescript
it("should throw an error when product is out of stock", () => {
  // Test logic
});
```
==> Khi test fail, chỉ cần đọc tên test cũng có thể hiểu hành vi nào đang gặp vấn đề.

6. TDD (Test-Driven Development)
Là phương pháp phát triển phần mềm trong đó test được viết trước code nghiệp vụ
Ba luật TDD
- 1. Không viết code nghiệp vụ cho đến khi có một test đang thất bại
- 2. Chi tiết lượng test vừa đủ để nó thất bại
- 3. Chỉ viết code nghiệp vụ vừa đủ để test thành công

Vòng lặp Red - Green - Refactor

```mermaid
flowchart TD
    A["<b>RED</b> <br/>Viết test fail"]

    B["<b>Green</b><br/>Viết đủ code để test pass"]

    C["<b>Refactor</b><br/>Cải thiện code giữ test pass"]
    A ---> B
    B ---> C
    C ---> A

```
Ví dụ thực tế: Tính phí vận chuyển
Bước 1 — Red: Viết test trước.
```typescript
it("should return free shipping for orders from 1 million", () => {
  expect(calculateShippingFee(1000000)).toBe(0);
});
```

Test thất bại vì hàm chưa được triển khai.

Bước 2 — Green: Viết code tối thiểu để test thành công.
```typescript
function calculateShippingFee(total: number): number {
  return 0;
}
```

Test đã xanh, nhưng chưa đáp ứng toàn bộ nghiệp vụ.

Tiếp tục viết test cho yêu cầu mới:
```typescript
it("should charge 30000 for orders below 1 million", () => {
  expect(calculateShippingFee(500000)).toBe(30000);
});
```

Test mới thất bại. Cập nhật code:
```typescript
function calculateShippingFee(total: number): number {
  return total >= 1000000 ? 0 : 30000;
}
```

Bước 3 — Refactor: Cải thiện khả năng đọc hiểu mà không thay đổi hành vi.
```typescript
const FREE_SHIPPING_THRESHOLD = 1000000;
const STANDARD_SHIPPING_FEE = 30000;

function calculateShippingFee(total: number): number {
  return total >= FREE_SHIPPING_THRESHOLD
    ? 0
    : STANDARD_SHIPPING_FEE;
}
```

Chạy lại toàn bộ test để đảm bảo các hành vi đã được kiểm tra vẫn hoạt động đúng.

## X. Code smell && refactoring
1. Mục đích
Nhận diện những dấu hiệu thiết kế chưa tốt trong code và cải thiện cấu trúc bên trong để code dễ đọc, dễ bảo trì và dễ mở dộng mà không làm thay đổi hành vi hiện tại
2. Code Smell (Mã mùi)

Code Smell là dấu hiệu cho thấy code có thể tồn tại vấn đề về thiết kế, dù chương trình vẫn hoạt động đúng. Nếu tích tụ lâu dài, các smell có thể làm tăng nợ kỹ thuật (Technical Debt).

| Code Smell | Dấu hiệu nhận biết |
| --- | --- |
| Duplication | Cùng một logic hoặc quy tắc xuất hiện ở nhiều nơi. |
| Long Function | Hàm quá dài hoặc làm nhiều việc. |
| Long Parameter List | Nhiều tham số, khó nhớ ý nghĩa và thứ tự. |
| Magic Number | Giá trị cố định không có tên giải thích ý nghĩa. |
| Dead Code | Code không còn được sử dụng hoặc không thể thực thi. |
| Poor Naming | Tên biến, hàm không thể hiện rõ ý định. |

**Lưu ý:** Code Smell là dấu hiệu cần xem xét, không phải Bug. Không refactor một cách máy móc.

3. Refactoring

Refactoring là thay đổi cấu trúc bên trong của code mà không thay đổi hành vi quan sát được từ bên ngoài.

- Không thêm tính năng hoặc sửa bug làm thay đổi hành vi trong cùng bước refactor.
- Có test bảo vệ hành vi hiện tại.
- Thay đổi từng bước nhỏ và chạy test sau mỗi bước.

**Ví dụ thực tế: Xử lý đơn hàng.**

**Trước khi refactor:**

```typescript
function processOrder(order: Order): void {
  for (const item of order.items) {
    if (item.qty > getStock(item.id)) {
      throw new Error("Out of stock: " + item.id);
    }
  }

  for (const item of order.items) {
    decreaseStock(item.id, item.qty);
  }

  let total = 0;

  for (const item of order.items) {
    total += item.price * item.qty;
  }

  if (order.coupon === "VIP10") {
    total *= 0.9;
  }

  if (order.coupon === "SALE20") {
    total *= 0.8;
  }

  charge(order.customerId, total);
  sendConfirmation(order.customerId, total);
}
```

**Sau khi refactor:**

```typescript
function processOrder(order: Order): void {
  validateStock(order.items);
  deductStock(order.items);

  const subtotal = calculateTotal(order.items);
  const total = applyDiscount(subtotal, order.coupon);

  charge(order.customerId, total);
  sendConfirmation(order.customerId, total);
}

function validateStock(items: OrderItem[]): void {
  for (const item of items) {
    if (item.qty > getStock(item.id)) {
      throw new Error("Out of stock: " + item.id);
    }
  }
}

function deductStock(items: OrderItem[]): void {
  for (const item of items) {
    decreaseStock(item.id, item.qty);
  }
}

function calculateTotal(items: OrderItem[]): number {
  return items.reduce(
    (sum, item) => sum + item.price * item.qty,
    0
  );
}

const COUPON_MULTIPLIERS = new Map([
  ["VIP10", 0.9],
  ["SALE20", 0.8]
]);

function applyDiscount(total: number, coupon?: string): number {
  if (coupon === undefined) {
    return total;
  }

  const multiplier = COUPON_MULTIPLIERS.get(coupon);

  return multiplier === undefined ? total : total * multiplier;
}
```

Hàm `processOrder()` sau refactor chỉ điều phối nghiệp vụ, còn chi tiết được đóng gói trong các hàm con.

4. Các kỹ thuật Refactoring phổ biến

4.1. Extract Function — Tách hàm

Tách nhóm câu lệnh có cùng mục đích thành hàm riêng với tên thể hiện ý định.

```typescript
// Trước
let total = 0;

for (const item of order.items) {
  total += item.price * item.qty;
}

// Sau
function calculateTotal(items: OrderItem[]): number {
  return items.reduce(
    (sum, item) => sum + item.price * item.qty,
    0
  );
}

const total = calculateTotal(order.items);
```

Áp dụng: Long Function, Duplication và lẫn lộn mức trừu tượng.

4.2. Rename — Đổi tên

Đặt lại tên biến, hàm hoặc class để người đọc hiểu ý định mà không cần đọc chi tiết triển khai.

```typescript
// Trước
function check(p: Product): boolean {
  return p.stock > 0 && p.isActive;
}

// Sau
function isProductAvailable(product: Product): boolean {
  return product.stock > 0 && product.isActive;
}
```

Áp dụng: Poor Naming.

4.3. Replace Magic Number with Constant — Thay số bí ẩn bằng hằng số

Đặt tên cho những giá trị có ý nghĩa nghiệp vụ hoặc kỹ thuật.

```typescript
// Trước
function calculateShippingFee(total: number): number {
  return total >= 1000000 ? 0 : 30000;
}
```

```typescript
// Sau
const FREE_SHIPPING_THRESHOLD = 1_000_000;
const STANDARD_SHIPPING_FEE = 30_000;

function calculateShippingFee(total: number): number {
  return total >= FREE_SHIPPING_THRESHOLD
    ? 0
    : STANDARD_SHIPPING_FEE;
}
```

Áp dụng: Magic Number.

4.4. Introduce Parameter Object — Gom nhóm tham số

Gom các tham số có liên quan thành object với kiểu dữ liệu và tên thuộc tính rõ ràng.

```typescript
// Trước
function createProduct(
  name: string,
  price: number,
  stock: number,
  categoryId: string,
  brandId: string
) {
  // Logic tạo sản phẩm
}

createProduct("iPhone", 20_000_000, 100, "cat-01", "brand-01");
```

```typescript
// Sau
interface CreateProductParams {
  name: string;
  price: number;
  stock: number;
  categoryId: string;
  brandId: string;
}

function createProduct(params: CreateProductParams) {
  // Logic tạo sản phẩm
}

createProduct({
  name: "iPhone",
  price: 20_000_000,
  stock: 100,
  categoryId: "cat-01",
  brandId: "brand-01"
});
```

Áp dụng: Long Parameter List. Cập nhật các nơi gọi hàm tương ứng; nếu là API public, cần bảo đảm tương thích hoặc xử lý việc chuyển đổi giao diện.

4.5. Remove Dead Code — Xóa code không sử dụng

Loại bỏ biến, hàm và nhánh xử lý không còn được sử dụng hoặc không thể thực thi.

```typescript
// Trước
function calculateTotal(price: number, qty: number): number {
  return price * qty;

  console.log("Completed");
}

// Sau
function calculateTotal(price: number, qty: number): number {
  return price * qty;
}
```

Áp dụng: Dead Code. Kiểm tra cả những nơi sử dụng gián tiếp qua framework hoặc cấu hình trước khi xóa.

5. Code Smell và kỹ thuật xử lý tương ứng

```mermaid
flowchart LR
    A["Duplication"] --> G["Extract Function"]
    B["Long Function"] --> G
    C["Poor Naming"] --> H["Rename"]
    D["Magic Number"] --> I["Replace Magic Number with Constant"]
    E["Long Parameter List"] --> J["Introduce Parameter Object"]
    F["Dead Code"] --> K["Remove Dead Code"]

    classDef smell fill:#FCE8DB,stroke:#E2B28C,color:#222;
    classDef solution fill:#DDF1E5,stroke:#93C5A7,color:#222;

    class A,B,C,D,E,F smell;
    class G,H,I,J,K solution;
```

Đây là các kỹ thuật gợi ý. Hai đoạn code giống nhau chưa chắc nên gộp nếu chúng thuộc các quy tắc nghiệp vụ độc lập.

6. Quy trình Refactoring an toàn

```mermaid
flowchart TD
    A["Nhận diện Code Smell"] --> B["Chạy test để xác nhận hành vi hiện tại"]
    B --> C{"Test Pass?"}
    C -->|Không| D["Ổn định bộ test và ghi nhận hành vi hiện tại"]
    D --> B
    C -->|Có| E["Thực hiện một bước refactoring nhỏ"]
    E --> F["Chạy lại test"]
    F --> G{"Test Pass?"}
    G -->|Không| H["Kiểm tra, sửa hoặc hoàn tác thay đổi"]
    H --> F
    G -->|Có| I["Commit thay đổi"]
    I --> J{"Còn Code Smell cần xử lý?"}
    J -->|Có| E
    J -->|Không| K["Hoàn thành"]

    classDef action fill:#DCEAF8,stroke:#9AB8E1,color:#222;
    classDef decision fill:#FBEDD7,stroke:#DDBB82,color:#222;
    classDef success fill:#DDF1E5,stroke:#93C5A7,color:#222;
    classDef error fill:#FBE3E3,stroke:#DDA3A3,color:#222;

    class A,B,E,F action;
    class C,G,J decision;
    class I,K success;
    class D,H error;
```

**Nguyên tắc:**

- Nếu chưa có test, bổ sung Characterization Test để ghi nhận hành vi hiện tại.
- Chỉ thực hiện một thay đổi nhỏ tại một thời điểm.
- Chạy lại test sau mỗi bước và commit khi thay đổi ổn định.
- Không sửa bug hoặc thêm tính năng lẫn với refactor.
- Test xanh là bằng chứng cho các hành vi đã được kiểm thử, không bảo đảm toàn bộ hệ thống không có lỗi.



8. Cần ghi nhớ

| Khái niệm | Ý nghĩa |
| --- | --- |
| Code Smell | Nhận diện dấu hiệu code có thể cần cải thiện. |
| Refactoring | Thay đổi cấu trúc, giữ nguyên hành vi. |
| Unit Test | Bảo vệ hành vi trong quá trình thay đổi. |
| Small Steps | Thay đổi từng bước nhỏ để giảm rủi ro. |

**Code Smell giúp nhận diện vấn đề. Refactoring giúp cải thiện cấu trúc. Unit Test giúp kiểm chứng hành vi vẫn được giữ nguyên.**