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
