# ĐÁP ÁN THAM KHẢO - ĐỀ THI VNPT (Java)

> Đáp án do Claude tự giải dựa trên kiến thức Java, **chỉ mang tính tham khảo**. Một số câu đề bị lỗi chính tả/cắt ảnh nên có ghi chú. Số câu theo đúng file `de_thi_vnpt.md`.

---

## PHẦN 1

| Câu | Đáp án | Giải thích ngắn |
|---|---|---|
| 1 | **C** | `1980_s` bắt đầu bằng số, `public` là từ khóa |
| 2 | **C** | `final` không thể gán lại sau khi khởi tạo |
| 3 | Lỗi biên dịch | `wb.age++` trên biến `final` (đề bị cắt, không thấy đáp án) |
| 4 | **C** | `boolean` không nhận giá trị `12` |
| 5 | **D** | `trimToSize()` |
| 6 | **A (True)** | Biến primitive cục bộ nằm trên stack (lưu ý: field primitive của object nằm trên heap) |
| 7 | **C** | `removeLast()` |
| 8 | **A** | Không có modifier = default (package-private) |
| 9 | **C** | `setPriority()` |
| 10 | **B** | Đề gõ nhầm `count`/`counter`; với `number = counter++` → number: 0, counter: 1 |
| 11 | **D** | Brother : sister = nephew : niece |
| 12 | **A** | 5, 6, 7, và `++i + i++` = 8 + 8 = 16 |
| 13 | **A** | `ArrayList()` |
| 14 | **B (False)** | Không override được method `final` |
| 15 | **C** | BARBIT → RABBIT (Animal) |
| 16 | **C** | Đối tượng không còn tham chiếu sẽ được GC thu hồi |
| 17 | **A (True)** | main có thể overload |
| 18 | ? | Đề bị cắt, không đủ dữ liệu |
| 21 | **C** | `StringBuffer` không override equals/hashCode |
| 22 | **C, F** | Interface cho phép đa kế thừa (kiểu); mọi member đều public |
| 24 | **C** | Tạo bao nhiêu object tùy ý |
| 25 | **A** | `Collections.synchronizedMap(hashMap)` (đề gõ `synchronizeMap`) |
| 26 | ? | Đề bị cắt |
| 31 | **A** | `java.lang` |
| 32 | **A** | `\\d+` |
| 33 | **B** | Composition = tổ chức các thành phần để tạo hành vi chung |
| 35 | **A** | `[^A-Za-z0-9]` |
| 36 | **E** | Đáp án đầy đủ nhất (B cũng đúng một phần) |
| 38 | **D** | Theo đáp án phổ biến của đề này; chặt chẽ nhất thì chỉ có notify/notifyAll (A) |
| 39 | **C** | Method `abstract` không được có thân `{ }` (và thiếu kiểu trả về) |
| 41 | **D** | Các trạng thái ready/running/sleeping; GC chạy ở priority thấp, mọi app Java đều có main thread |
| 42 | ? | Đề bị cắt |
| 44 | **D** | `LinkedList` (add đầu danh sách hiệu quả) |
| 45 | **A** | Set, List, Array, Map |
| 46 | **B** | `private` chỉ truy cập được trong chính class |
| 47 | ? | Đề bị cắt |

---

## PHẦN BỔ SUNG

| Câu | Đáp án | Giải thích ngắn |
|---|---|---|
| 5 | **B** | `class manager implements salary {}` |
| 6 | **D** | `public static void main(String[] args)` (C cũng hợp lệ về cú pháp, nhưng D là đáp án chuẩn) |
| 7 | **3** | `12 >> 2` = 3 (đề bị cắt, không thấy đáp án) |
| 14 | **A** | `39Vnpt` và `Vnpt2019` |
| 15 | **C** | MIN_PRIORITY = 1, MAX_PRIORITY = 10 |
| 17 | **D** | Chỉ (III) và (IV) đúng |
| 19 | **D** | `initCause(e)` gọi trên exception đã có cause → ném `IllegalStateException` |
| 20 | **A** | `ATOMIC_MOVE` đổi tên nguyên tử (test2.txt chưa tồn tại) |
| 25 | **D** | `x--` rồi `while (x < 10)` luôn đúng, lặp tới khi tràn số mới thoát → hơn mười lần |
| 26 | **B** | `aaa` → `abbaa` → `abbaccca` |
| 30 | **A, B** | C sai cú pháp `new int[2]{...}`; D gán `static final` trong method nên lỗi biên dịch |
| 31 | **C** | Trừu tượng (Abstraction) |
| 32 | **B** | Giống câu composition ở trên |
| 33 | **B** | `==` trên tham chiếu thỏa phản xạ/đối xứng/bắc cầu. Lưu ý `hashCode()` dùng `hotness` còn `equals()` thì không → vi phạm hợp đồng, nên C sai |
| 34 | ? | Đề bị cắt |
