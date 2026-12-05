# Generics and Java8

- Generics cơ bản (<T>, Box<T>)
- Lambda expression
- Stream API
- Optional

## Generics cơ bản

### Định nghĩa

- Generics cho phép viết 1 class hoặc method dùng được với nhiều kiểu dữ liệu khác nhau mà không cần viết lại code nhiều lần cho từng kiểu.
- Chữ `T` trong `<T>` chỉ là 1 cách đặt tên đại diện cho “kiểu dữ liệu sẽ được quyết định sau”
- Khi nào thực sự dùng class/method đó, bạn mới điền kiểu dữ liệu cụ thể vào, ví dụ `Box<String>` hay `Box<Integer>`

### Lưu ý

- Không có generics thì phải dùng kiểu `Object` cho mọi loại dữ liệu, dẫn tới phải ép kiểu thủ công mỗi lần lấy ra -> dễ bị lỗi nếu ép kiểu sai. Generics giúp Java tự kiểm tra dữ liệu ngay lúc viết code (compile time), bắt lỗi sớm hơn thay vì để lỗi xảy ra lúc chạy.
- `<T>` chỉ là biến đại diện cho kiểu, có thể đặt tên tùy ý. Có thể đặt như sau: `T` (Type), `E` (Element, hay dùng cho collection), `K`, `V` (Key, Value, hay dùng cho Map)
- Generics không dùng được với kiểu nguyên thủy (int, double, boolean) - phải dùng kiểu đóng gói tương ứng (`Integer`, `Double`, `Boolean`)

## Lamda expression

### Khái niệm

- Lambda expression là cách viết ngắn gọn cho một method, dùng để truyền 1 hành động như truyền 1 giá trị bình thường
- Cú pháp cơ bản: `(tham_số) -> { code xử lý }`
- Chỉ dùng được với functional interface - tức là interface chỉ có đúng 1 method abstract (ví dụ `Comparator`, `Runnable`, hoặc các interface tự định nghĩa có `@FunctionalInterface`)

### Lưu ý

- Cú pháp lambda có các cách viết rút gọn dần theo số lượng tham số và độ phức tạp của code bên trong:
  - Nhiều dòng code: `(a, b) -> { statement1; statement2; return ...`
  - 1 dòng code: `(a, b) -> a + b`
  - 1 tham số duy nhất: `a -> a * 2`
  - Không tham số: vẫn phải giữ ngoặc `() -> System.out.println("Hello")`
- Lambda chỉ hoạt động được khi biết rõ khuôn mẫu method cần implement là gì (biết trước số lượng/kiểu tham số, kiểu trả về) - nghĩa là bắt buộc phải gán vào 1 functional interface cụ thể, Java không tự đoán được nếu thiếu ngữ cảnh
- Lambda có thể truy cập được biến ngoài phạm vi của nó, nhưng biến đó phải là effectively final - nghĩa là giá trị của biến không bị thay đổi sau khi gán lần đầu.
- Lambda giúp code ngắn gọn hơn so với cách viết anonymous class cũ, và là nền tảng để hiểu stream API

### Áp dụng khi nào

- Khi cần truyền 1 đoạn logic ngắn gọn làm tham số cho method khác, không cần tạo class riêng - ví dụ: định nghĩa cách sắp xếp cho `Comparator`, định nghĩa hành động chạy cho `Runnable`, định nghĩa logic lọc/biến đổi cho stream.
- Khi logic đó chỉ dùng 1 lần, ngay tại chỗ gọi, không cần tái sử dụng ở nơi khác - nếu logic phức tạp hoặc dùng lại nhiều lần, nên viết thành method riêng thay vì nhồi nào lambda.

## Stream API

### Khái niệm

- Stream là cách xử lý dữ liệu trong `List`/`Map`/`Set` - bạn mô tả việc muốn làm gì với dữ liệu (lọc, biến đổi, sắp xếp, gom nhóm,…) thay vì viết vòng lặp `for` thủ công để tự tay làm từng bước. Stream không lưu trữ dữ liệu - nó chỉ là 1 đường ống xử lý dữ liệu đi qua, lấy nguồn từ collection có sẵn, xử lý qua nhiều bước, rồi cho kết quả cuối.
- Một pipeline Stream thường có 3 phần:
  - Nguồn (source): collection gốc
  - Các phép biến đổi trung gian (intermediate operations): `.filter()`, `.map()`, `.sorted()`,… - có thể nối tiếp nhiều cái liền nhau
  - Phép kết thúc (terminal operation): `.collect()`, `.forEach()`, `.count()`…- chạy xong là Stream đóng lại, không dùng lại được nữa.

### Lưu ý

- Stream chỉ dùng được 1 lần sau khi đã gọi 1 phép kết thúc. Stream đó coi như đã tiêu thụ xong và nếu tiếp tục gọi sẽ bị lỗi `IllegalStateException`. Muốn xử lý lại phải tạo Stream mới từ collection gốc.
- Các phép biến đổi trung gian là lazy, chúng không chạy ngay lúc viết mà chỉ thực sự chạy khi gặp phép kết thúc ở cuối chuỗi. Nghĩa là khi chỉ viết `.filter()` mà không có `.collect()` hay `.forEach()` theo sau sẽ chẳng có gì chạy cả.
- Stream không làm thay đổi Collection gốc
- Các method hay dùng:
  - `.filter(condition)`
  - `.map(biến đổi)`: biến phần tử này thành phần tử khác
  - `.sorted()`
  - `.collect(Collectors.toList())`: gom kết quả về lại thành `List` (Hiện tại có thể dùng `toList()` để thay thế)
  - `.forEach(hành động)`: duyệt qua từng phần tử để làm gì đó
  - `.count()`: đếm số lượng phần tử
  - `.anyMatch()`/`allMatch()`: kiểm tra tồn tại/toàn bộ phần tử thỏa mãn điều kiện hay không
- Logic quá phức tạp và cần nhiều điều kiện rẽ nhánh thì nên dùng vòng lặp `for`

## Optional

### Khái niệm

- `Optional<T>` là một cái hộp bao quanh 1 giá trị có thể có hoặc có thể là `null`, được Java 8 đưa ra để giải quyết vấn đề `NullPointerException`.
- Thay vì method trả về thẳng kiểu `T` (có nguy cơ bị `null`), method trả về `Optional<T>` - buộc người dùng phải chủ động xử lý trường hợp rỗng vì vô tình quên check `null`

### Lưu ý

- `Optional` chủ yếu dùng làm kiểu trả về của method (đặc biệt là method tìm kiếm) - không nên dùng `Optional` làm kiểu field trong class, hoặc làm tham số truyền vào method, vì gây phức tạp không cần thiết.
- Tạo `Optional`:
  - `Optional.of(value)`: value chắc chắn không null, nếu truyền `null` sẽ ném `NPE` ngay lập tức
  - `Optional.ofNullable(value)`: value có thể null hoặc không, Java tự xử lý cả 2 trường hợp an toàn
  - `Optional.empty()`: tạo 1 Optional rỗng có chủ đích
- Các method hay dùng:
  - `.isPresent()` / `.isEmpty()`: kiểm tra có giá trị hay không
  - `.get()`: lấy giá trị ra - nguy hiểm nếu gọi khi rỗng (ném NoSuchElementException), nên hạn chế dùng trực tiếp
  - `.orElse(giá_trị_mặc_định)`: lấy giá trị, nếu rỗng thì dùng giá trị mặc định thay thế
  - `.orElseThrow(() -> new SomeException())`: lấy giá trị, nếu rỗng thì ném exception tùy chỉnh
  - `.ifPresent(hành_động)`: nếu có giá trị thì thực hiện hành động (dùng lambda)
  - `.map(biến_đổi)`: nếu có giá trị thì biến đổi nó, nếu rỗng thì vẫn giữ rỗng (không lỗi)
- Dùng `Optional` không có nghĩa là hết lỗi NPE hoàn toàn - nếu gọi `.get()` bừa bãi mà không check `.isPresent()` trước, vẫn có thể dính lỗi. Chỉ phát huy hiệu quả nếu dùng đúng cách (ưu tiên `.orElse()`, `.orElseThrow()`, `.ifPresent()` thay vì `.get()` trực tiếp)
- Rất hay gặp trong Spring Data JPA: method `findById()` của `JpaRepository` trả về `Optional<T>`
