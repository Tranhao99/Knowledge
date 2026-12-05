# Collections and Exceptions

- [ ] List, Map, Set
- [ ] equals(), hashCode(), Comparator
- [ ] try-catch-finally
- [ ] Checked vs Unchecked exception
- [ ] Custom exception

## List, Map, Set

### List

`List` là một interface trong Java Collections Framework đại diện cho một **danh sách có thứ tự (ordered)**, cho phép **trùng lặp phần tử**, và truy cập theo **chỉ số (index)** như mảng nhưng có thể **tự động thay đổi kích thước**. Hai implementation phổ biến:

- **`ArrayList`**: lưu trữ dựa trên mảng động, truy cập theo index rất nhanh (O(1)), nhưng thêm/xóa ở giữa danh sách chậm (phải dịch chuyển phần tử). Hay dùng trong web development
- **`LinkedList`**: lưu trữ dạng danh sách liên kết đôi, thêm/xóa ở đầu/giữa/cuối nhanh (O(1) nếu đã có vị trí), nhưng truy cập theo index chậm (phải duyệt từ đầu). Ít dùng trong web development

### Map

`Map` là interface đại diện cho cấu trúc dữ liệu lưu trữ theo cặp **key-value**, trong đó **key là duy nhất** (không trùng), mỗi key trỏ tới đúng 1 value. Hai implementation phổ biến:

- **`HashMap`**: không đảm bảo thứ tự, truy xuất theo key rất nhanh (trung bình O(1)) nhờ cơ chế hashing - lựa chọn mặc định phổ biến nhất.
- **`TreeMap`**: tự động **sắp xếp key theo thứ tự tự nhiên** (hoặc theo `Comparator` tùy chỉnh), truy xuất chậm hơn `HashMap` (O(log n)) nhưng hữu ích khi cần dữ liệu luôn có thứ tự.

### Set

`Set` là interface đại diện cho một tập hợp phần tử **không có thứ tự cố định** (tùy implementation) và **không cho phép trùng lặp** - mỗi phần tử chỉ xuất hiện đúng 1 lần, dựa trên `equals()`/`hashCode()` để xác định trùng. Implementation phổ biến:

- **`HashSet`**: không đảm bảo thứ tự, kiểm tra tồn tại/thêm/xóa rất nhanh (trung bình O(1)).
- **`TreeSet`**: tự động sắp xếp phần tử theo thứ tự tự nhiên hoặc `Comparator`.

## equal(), hashCode(), Comparator

### equals()

#### Khái niệm

`equals()` là method định nghĩa trong class `Object`, dùng để so sánh nội dung (giá trị) của 2 object có “bằng nhau” hay không - khác với toán tử `==` chỉ so sánh địa chỉ tham chiếu (2 biến có trỏ cùng 1 object trên heap hay không). Mặc định (chưa override), `equals()` của `Object` hoạt động giống hệt `==` - chỉ coi 2 object bằng nhau khi chúng là cùng 1 object. Muốn so theo nội dung (ví dụ: 2 `Product` có cùng `name` và `price` thì coi là bằng nhau), bắt buộc phải override `equals()`.

#### Áp dụng khi nào

- Bắt buộc override khi muốn dùng object làm key trong `HashMap`/`HashSet`, hoặc muốn dùng `List.contains()`, `List.remove(object)`, `Set.add()` theo đúng nghĩa trùng nội dung thay vì trùng địa chỉ.
- Áp dụng cho các class đại diện dữ liệu nghiệp vụ (Entity, DTO) khi cần so sánh 2 object có cùng là 1 bản ghi hay không - ví dụ 2 `Product` có cùng `id` thì coi là cùng sản phẩm dù là 2 object khác nhau trong bộ nhớ
- Luôn override `equal()` cùng với `hashCode()` - không override riêng lẻ 1 trong 2.

### hashCode()

#### Khái niệm

- hashCode() trả về một số nguyên (int) đại diện cho “mã băm” của object, giúp Java xác định nhanh vùng lưu trữ trong các cấu trúc dữ liệu dựa trên hashing như HashMap, HashSet, HashTable.
- Nguyên tắc bắt buộc: 2 object được coi là `equals()` nhau thì bắt buộc phải có cùng `hashCode()` - ngược lại không bắt buộc (2 object có cùng hashCode chưa chắc đã `equals()`)

#### Lưu ý

- IDE đã support sẵn tạo equals() và hashCode() cho class

### Comparator

#### Khái niệm

- Comparator là một functional interface dùng để định nghĩa logic sắp xếp tùy chỉnh cho object, thông qua method `compare(a, b)`
- Khác với `Comparable` (interface implement trực tiếp trong class để định nghĩa 1 thức tự mặc định duy nhất), `Comparator` cho phép định nghĩa nhiều cách sắp xếp khác nhau cho cùng 1 class, mà không phải sửa code của class gốc.

#### Áp dụng khi nào

- Khi cần sắp xếp 1 danh sách theo nhiều tiêu chí
- Khi không có quyền sửa class gốc (vd class từ thư viện bên ngoài) nên không implement `Comparable` trực tiếp vào class đó
- Trong hệ thống bán hàng: có thể có nhiều tiêu chí so sánh khác nhau: ngày tạo, giá cả, đánh giá,…

```Java
List<Product> products = new ArrayList<>(List.of(
    new Product("Áo thun", 150000, 50),
    new Product("Quần jeans", 300000, 10),
    new Product("Giày", 500000, 30)
));

// Cách 1 - viết class Comparator riêng
Comparator<Product> byPriceAsc = new Comparator<Product>() {
    @Override
    public int compare(Product p1, Product p2) {
        return Double.compare(p1.getPrice(), p2.getPrice());
    }
};
products.sort(byPriceAsc);
System.out.println(products);
// Áo thun - 150000đ, Quần jeans - 300000đ, Giày - 500000đ

// Cách 2 - dùng lambda (gọn hơn, thực tế hay dùng cách này)
products.sort((p1, p2) -> Double.compare(p2.getPrice(), p1.getPrice())); // giảm dần
System.out.println(products);
// Giày - 500000đ, Quần jeans - 300000đ, Áo thun - 150000đ

// Cách 3 - dùng Comparator.comparing() - ngắn gọn và dễ đọc nhất
products.sort(Comparator.comparing(Product::getName)); // sắp theo tên A-Z
System.out.println(products);

// Sắp xếp theo nhiều tiêu chí: tồn kho tăng dần, nếu bằng thì theo giá giảm dần
products.sort(
    Comparator.comparing(Product::getStock)
            .thenComparing(Product::getPrice, Comparator.reverseOrder())
);
```

- Hoặc cũng có thể dùng Comparable để sắp xếp

## Checked vs Unchecked exception

### Khái niệm

Java phân loại exception thành 2 nhóm chính, dựa trên compiler có bắt buộc phải xử lý hay không:

- **Checked Exception**: là các exception kế thừa từ `Exception` nhưng không kế thừa từ `RuntimeException`. Compiler bắt buộc bạn phải xử lý - hoặc bằng `try-catch`, hoặc khai báo `throws` trong chỗ khai báo tên method để đẩy trách nhiệm lên cho method gọi nó. Nếu không xử lý code không compile được. Đại diện `IOException`, `SQLException`, `ClassNotFoundException`
- **Unchecked Exception**: là các exception kế thừa từ `RuntimeException`. Compiler không bắt buộc phải xử lý - code vẫn compile bình thường dù không có `try-catch` hay `throws`, nhưng nếu lỗi thực sự xảy ra lúc runtime và không được bắt, chương trình sẽ crash. Đại diện: `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException`, `IllegalArgumentException`, `NumberFormatException`.

Ngoài ra còn có `Error` (ví dụ `StackOverflowError`, `OutOfMemoryError`) - đại diện lỗi nghiêm trọng xảy ra ở JVM, thường không nên và không thể xử lý bằng try-catch thông thường

## Custom Exception

- Có thể custom exception tùy theo mục đích

```Java
public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) {
        super(message); // truyền message lên class cha RuntimeException
    }
}

public Product getProductById(String id) {
    Product product = database.find(id);
    if (product == null) {
        throw new ProductNotFoundException("Không tìm thấy sản phẩm với id: " + id);
    }
    return product;
}
```

```
Throwable
├── Exception                          (checked, trừ nhánh RuntimeException)
│   ├── IOException                    (checked)
│   ├── SQLException                   (checked)
│   └── RuntimeException               (unchecked)
│       ├── NullPointerException
│       ├── ArithmeticException
│       ├── IllegalArgumentException
│       └── ArrayIndexOutOfBoundsException
└── Error                              (không nên tự bắt/xử lý)
    ├── StackOverflowError
    └── OutOfMemoryError
```
