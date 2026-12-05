## Java OOP Fundamentals

- [ ] Class, Object, Constructor<br/>
- [ ] Kế thừa (Inheritance)
- [ ] Đa hình (Polymorphism)
- [ ] Interface vs Abstract class
- [ ] Encapsulation, Access modifiers
- [ ] static, final

## 1. Class, Object, Constructor

### Khái niệm

- **Class**: bản thiết kế (blueprint) định nghĩa thuộc tính (field) và hành vi (method) chung cho một nhóm đối tượng.
- **Object**: thực thể cụ thể được tạo ra từ class, có vùng nhớ riêng.
- **Constructor**: phương thức đặc biệt được gọi khi tạo object bằng new, dùng để khởi tạo giá trị ban đầu cho field.
  Tên constructor trùng tên class, không có kiểu trả về.

### Lưu ý

#### Constructor

- Nếu không viết constructor nào, Java tự sinh constructor mặc định (rỗng, không tham số) - nhưng nếu bạn đã viết ít nhất 1 constructor có tham số, Java không tự sinh constructor rỗng nữa (dễ gây lỗi compile nếu code khác đang gọi new ClassName()).
- Có thể viết nhiều constructor (overloading constructor) - khác nhau về số lượng/kiểu tham số.
- Java phân biệt các Constructor (hay method) overload dựa trên signature - tức là số lượng tham số và kiểu dữ liệu + thứ tự của chúng. Tên tham số không tính vào signature.
- Dùng this.field = field để phân biệt field của object với tham số truyền vào cùng tên.
- Có thể gọi constructor này từ constructor khác trong cùng class bằng this(…) (constructor chaining) - tránh lặp code khởi tạo.

#### Lưu trữ heap và stack

- Object được tạo trên heap, biến tham chiếu đến object nằm trên stack - hiểu điều này giúp tránh nhầm lẫn khi debug (2 biến có thể cùng trỏ đến 1 object).
- Khi gán `Product p2 = p1;`, Java không copy Object - chỉ copy địa chỉ tham chiếu. Nghĩa là `p1`, `p2` giờ cùng trỏ tới 1 object duy nhất. Điều này dẫn đến khi sửa dữ liệu qua `p2`, thì khi đọc qua `p1` cũng thấy thay đổi đó - vì thực chất chỉ có 1 object, 2 cái tên khác nhau trỏ vào nó.
- Kiểu dữ liệu nguyên thủy (int, double, boolean,…) thì giá trị được lưu trữ trực tiếp lên stack - khi gán `int b = a;`, Java copy giá trị thật, a và b hoàn toàn độc lập

## 2. Kế thừa (Inheritance)

### Khái niệm

- Kế thừa là cơ chế cho phép 1 class (subclass) tái sử dụng các thuộc tính và phương thức từ 1 class khác (superclass).
- Class con tự động có tất cả thuộc tính/hành vi ở phạm vi truy cập `public`/`protected` của class cha, đồng thời có thể bổ sung thêm các thuộc tính/phương thức riêng, hoặc có thể định nghĩa lại (override) hành vi của class cha.
- Từ khóa `super` dùng để:
  - gọi constructor của class cha: `super(...)`
  - Gọi method gốc của class cha (khi đã override): `super.methodName()`

#### Lưu ý

- Java chỉ hỗ trợ đơn kế thừa. Muốn kế thừa nhiều hành vi khác nhau, phải dùng interface
- Nếu class cha có constructor có tham số (không có constructor rỗng), class con bắt buộc phải gọi `super(...)` tường minh ở dòng đầu tiên của constructor - nếu không sẽ lỗi compile.
- Nếu không viết `super()`, Java tự động chèn `super()` (gọi constructor rỗng của cha) ở đầu constructor con - nhưng khi class cha có sẵn constructor rỗng.
- Field/method `private` class cha không được kế thừa trực tiếp - class con không truy cập thẳng được.
- Mọi class trong Java (nếu không ghi `extends` gì) đều ngầm kế thừa class `Object` - đó là lý do class nào cũng có sẵn `toString()`, `equals()`, `hashCode()`
- Không nên lạm dụng tính kế thừa để tái sử dụng code nếu quan hệ giữa 2 class không thực sự là is-a (là một của). Nếu quan hệ là has-a (có một), nên dùng composition (gán object làm field) thay vì kế thừa.

## Đa hình (Polymorphism)

### Khái niệm

- Đa hình là khả năng một hành động/method có thể biểu hiện khác nhau tùy vào object thực sự đang thực thi nó. Trong Java có 2 loại:
  - Compile-time polymorphism (Method Overloading): tồn tại nhiều method cùng tên, khác signature (số lượng/kiểu/thứ tự tham số) nằm trong cùng 1 class. Java quyết định gọi method nào ngay lúc compile, dựa vào tham số truyền vào.
  - Runtime polymorphism (Method Overriding): class con định nghĩa lại method đã có ở class cha (cùng tên, cùng signature). Khi gọi qua biến tham chiếu kiểu cha nhưng object thực tế là con, Java quyết định chạy method nào ở runtime, dựa vào loại object thực sự, không dựa vào kiểu khai báo của biến.

### Lưu ý

- Overloading xảy ra trong cùng 1 class (hoặc class con tự thêm method mới trùng tên nhưng khác tham số với cha)
- Overriding bắt buộc phải có quan hệ kế thừa, và method con phải giống hệt signature với method ở cha
- Dùng `@Override` annotation khi override - không bắt buộc nhưng nên dùng cho tường minh
- Đa hình runtime chỉ áp dụng cho method, không áp dụng cho field.
- Method `static`, `private`, hoặc `final` không thể override
- Đa hình runtime là nền tảng để viết code tổng quát: 1 đoạn code có thể xử lý nhiều loại object khác nhau miễn chúng cùng kế thừa 1 class cha hoặc cùng implement 1 interface.

### Áp dụng khi nào

- Overloading: dùng khi muốn có 1 hành động trong 1 class được thực hiện với các tham số đầu vào khác nhau.
- Overriding: dùng khi các class con có cùng 1 hành vi về mặt khái niệm nhưng cách thực hiện khác nhau.
- Trong hệ thống bán hàng: thiết kế các loại thanh toán, các loại giảm giá hoặc các loại thông báo (email/SMS) đều có thể dùng chung 1 interface/abstract class, rồi mỗi loại override hành vi riêng - code gọi method chỉ cần biết “đây là PaymentMethod”, không cần biết cụ thể là loại nào.

## Abstract Class vs Interface (tính trừu tượng)

> Tính trừu tượng là nguyên tắc chỉ phơi bày những gì cần thiết (hành vi, chức năng) ra bên ngoài, còn ẩn đi chi tiết cách thực hiện bên trong.
> Trong java nó được thực hiện qua `abstract class` và `interface` - khai báo method mà chưa quan tâm đến triển khai

### Khái niệm:

- Abstract Class là một class không thể khởi tạo trực tiếp, dùng để làm class cha chung. Có thể chứa:
  - Method đã có thân - logic dùng chung cho mọi class con)
  - Method abstract (chưa có thân, chỉ khai báo) - bắt buộc class con phải override
  - Field, constructor (dù không tạo object trực tiếp được, constructor vẫn chạy khi class con gọi `super()`)
- Interface: là một bản thiết kế cho các lớp, khai báo các method mà class implement nó phải cung cấp. Từ Java 8 trở đi, interface có thêm:
  - `default method`: method có thân, class implement có thể dùng luôn hoặc override
  - `static method`: method tiện ích gắn với interface, gọi qua `InterfaceName.method()` (không truy cập qua object được)
  - Trước Java 8: interface chỉ chứa method abstract (không có thân) và hằng số (`public static final`)

### Lưu ý

- Abstract class có thể có field với trạng thái (instance variable thông thường) và constructor; interface thì không có field trạng thái - mọi field trong interface mặc định là public static final (hằng số, không phải thuộc tính thay đổi được của từng object).

## Encapsulation, Access modifiers

### Khái niệm

- Encapsulation là nguyên tắc che giấu dữ liệu nội bộ của object, không cho bên ngoài truy cập trực tiếp vào field, mà phải thông qua các method công khai.
- Mục đích là kiểm soát được cách dữ liệu được đọc/ghi, tránh để bên ngoài gán giá trị tùy tiện gây sai logic nghiệp vụ.

-----

- Access modifiers: từ khóa quy định phạm vi truy cập của field, method, class.
- Có 4 mức:

|Modifier                 |Cùng class|Cùng package|Class con (khác package)|Mọi nơi|
|-------------------------|----------|------------|------------------------|-------|
|`private`                |✅         |❌           |❌                       |❌      |
|(default/package-private)|✅         |✅           |❌                       |❌      |
|`protected`              |✅         |✅           |✅                       |❌      |
|`public`                 |✅         |✅           |✅                       |✅      |

## Static vs final

### Khái niệm

- static: từ khóa đánh dấu field/method thuộc về class, không thuộc về object. Tất cả object của class đó dùng chung 1 bản duy nhất field/method static - không cần tạo object vẫn tạo được qua `TenClass.tenMethod()` hoặc `TenClass.tenfield`
- final: từ khóa mang nghĩa không thể thay đổi/mở rộng thêm, áp dụng cho 3 đối tượng khác nhau với ý nghĩa khác nhau:
  - final field: giá trị chỉ được gán 1 lần, sau đó không đổi nữa
  - final method: không được override ở class con
  - final class: không được kế thừa (không ai extend class này)
