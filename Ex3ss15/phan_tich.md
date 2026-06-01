Vì sao truy cập /products không cần đăng nhập?

Nguyên nhân là project hiện tại chưa tích hợp Spring Security.

Trong ứng dụng hiện tại:

@RestController
public class ProductController {

    @GetMapping("/products")
    public List<String> getAllProducts() {
        return Arrays.asList("Laptop Thinkpad", "Mouse Logitech", "Keyboard Akko");
    }
}

Khi có request:

GET /products

Spring Boot sẽ:

DispatcherServlet nhận request
Mapping tới controller

Gọi trực tiếp method:

getAllProducts()
Trả dữ liệu về client
Vấn đề cốt lõi

Project chưa có dependency:

spring-boot-starter-security

nên:

Không có Security Filter Chain
Không có Authentication
Không có Authorization
Không có Login Form
Không có Password Encoder
Không có Session Security

Nói cách khác:

Mọi request đều được phép truy cập mặc định

