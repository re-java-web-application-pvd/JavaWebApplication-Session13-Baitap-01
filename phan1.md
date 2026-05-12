Vì sao spring-boot-starter-web được gọi là “Starter”?

Trong Spring Boot, từ Starter có thể hiểu như một “hộp đồ nghề đóng gói sẵn” .
Thay vì phải tự đi tìm và khai báo hàng loạt thư viện web riêng lẻ, chỉ cần thêm:

implementation 'org.springframework.boot:spring-boot-starter-web'

thì Spring Boot sẽ tự kéo theo các dependency cần thiết cho ứng dụng Web.
Nó giống kiểu:
“Bạn gọi một combo phở đặc biệt thay vì phải gọi riêng bánh phở, nước lèo, thịt bò, hành lá…”

spring-boot-starter-web tự thêm những gì?
Starter này thường tự động thêm các thư viện như:

1. Spring MVC
Dùng để xây dựng Web Application và REST API:
@Controller
@RestController
@RequestMapping

2. Embedded Tomcat
Giúp chạy ứng dụng ngay mà không cần cài Tomcat riêng.
Khi chạy:
./gradlew bootRun
Spring Boot tự khởi động Tomcat bên trong ứng dụng.
Đây chính là điểm giải quyết vấn đề của hệ thống Legacy cũ.

3. Jackson
Thư viện chuyển đổi Java Object ↔ JSON tự động.
Ví dụ:
return new Doctor("Nguyen Van A");
tự động trả về:
{
"name": "Nguyen Van A"
}

4. Validation, Logging và các thư viện hỗ trợ khác
Ví dụ:
Logging mặc định
Servlet API
Spring Core
Spring Context
HTTP xử lý request/response

Spring Boot giải quyết vấn đề Legacy như thế nào?
Trước đây (Legacy)

Phải:

cấu hình XML dài như cuốn sổ hộ khẩu
cài Tomcat thủ công
deploy file .war
cấu hình Servlet bằng tay
Với Spring Boot

Chỉ cần:

./gradlew bootRun

là ứng dụng web chạy ngay.

Spring Boot dùng:

Auto Configuration
Embedded Tomcat

để tự cấu hình phần lớn hệ thống