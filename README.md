# Product Management

## 1. Giới thiệu
Product Management là ứng dụng quản lý sản phẩm được xây dựng bằng Spring Boot, sử dụng MySQL để lưu trữ dữ liệu và JWT để xác thực người dùng.

## 2. Công nghệ sử dụng
- Java 21
- Spring Boot
- Spring Data JPA
- MySQL 8
- Maven
- JWT Authentication
- Postman
- Git và GitHub

## 3. Chức năng
- Lấy danh sách sản phẩm.
- Xem chi tiết sản phẩm.
- Thêm sản phẩm mới.
- Cập nhật thông tin sản phẩm.
- Xóa sản phẩm.
- Xác thực JWT thông qua dịch vụ xác thực TH2.
- Chặn truy cập khi không có JWT hợp lệ.

## 4. Cấu trúc dự án
```text
productmanagement/
├── database/
│   └── product_management.sql
├── src/
│   ├── main/
│   │   ├── java/com/example/productmanagement/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── entity/
│   │   │   ├── repository/
│   │   │   └── service/
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

## 5. Cài đặt và chạy chương trình

### Yêu cầu
- JDK 21
- MySQL 8
- Maven

### Bước 1: Tạo database
Tạo database `product_management`, sau đó import file:
`database/product_management.sql`

### Bước 2: Cấu hình MySQL
Cấu hình thông tin kết nối trong `application.properties` hoặc biến môi trường tương ứng.

### Bước 3: Khởi chạy dịch vụ xác thực TH2
Chạy dịch vụ TH2 tại cổng `8080`.

### Bước 4: Chạy Product Management
Chạy ứng dụng Spring Boot tại cổng `8081`.

## 6. API

| Method | Endpoint | Chức năng |
|---|---|---|
| GET | /products | Lấy danh sách sản phẩm |
| GET | /products/{id} | Xem chi tiết sản phẩm |
| POST | /products | Thêm sản phẩm |
| PUT | /products/{id} | Cập nhật sản phẩm |
| DELETE | /products/{id} | Xóa sản phẩm |

Các API `/products` yêu cầu JWT hợp lệ trong header:

`Authorization: Bearer <token>`

## 7. Kiểm thử
Sử dụng Postman để kiểm thử các API CRUD và xác thực JWT.

## 8. GitHub
https://github.com/Tiek3004/ProductManagement