# Tool setup

- Maven (pom.xml, lifecycle)
- IDE setup (IntelliJ)
- JDK version
- Postman

## Maven

- Maven là công cụ quản lý dự án và dependency cho Java, dựa trên file cấu hình trung tâm `pom.xml`
- Thay vì tải thư viện `.jar` thủ công, bạn chỉ cần khai báo dependency trong `pom.xml`, Maven sẽ tự động tải về từ kho trung tâm (Maven Cental)
- Maven cũng định nghĩa các lifecycle - chuỗi các giai đoạn chuẩn khi build project: `validate` -> `compile` -> `test` -> `package` -> `verify` -> `install` -> `deploy`.

### Lệnh thường dùng

```
mvn clean       # xóa các file build cũ (thư mục target/)
mvn compile     # biên dịch code
mvn test        # chạy unit test
mvn package     # đóng gói thành file .jar
mvn clean install  # làm sạch, build, và cài vào local repository
```

## JDK

- JDK (Java Development Kit) là bộ công cụ để biên dịch và chạy chương trình Java, bao gồm trình biên dịch `javac` và JRE.

```
JDK (Java Development Kit)
 └── JRE (Java Runtime Environment)
      └── JVM (Java Virtual Machine)
      └── Core libraries (java.lang, java.util, ...)
 └── javac (compiler)
 └── javadoc, jar, debugger, các dev tools khác
```
