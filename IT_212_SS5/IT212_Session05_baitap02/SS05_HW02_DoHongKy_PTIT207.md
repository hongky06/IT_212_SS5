# BÀI 2: Tối ưu Prompt (Multiple Options, Trade-offs và Phân tích Giả định)

## 1. Prompt tối ưu sau khi cải thiện

```text
Hãy đóng vai trò là một Solution Architect và Senior Java Developer chuyên về Spring Boot, hệ thống phân tán và xử lý bất đồng bộ.

Tình huống: Tôi cần xây dựng hệ thống gửi thông báo (email + SMS) cho khoảng 1 triệu người dùng khi có sự kiện khuyến mãi. Nếu gửi đồng bộ trực tiếp trong request xử lý, API có thể bị nghẽn và timeout. Vì vậy, cần thiết kế giải pháp bất đồng bộ phù hợp với khả năng chịu tải thực tế.

Yêu cầu:
1. Đừng viết code ngay từ đầu.
2. Trước tiên, đề xuất ít nhất 3 phương án kiến trúc để xử lý việc gửi thông báo bất đồng bộ.
3. Với mỗi phương án, hãy phân tích:
   - ưu điểm
   - nhược điểm
   - độ phù hợp với hệ thống có 1 triệu người dùng
   - mức độ dễ triển khai
   - khả năng chịu tải và rủi ro khi traffic tăng cao
4. Tạo bảng so sánh trade-offs giữa các phương án.
5. Thực hiện phân tích giả định (what-if scenario) với các tình huống sau:
   - nếu số lượng request tăng 5x trong giờ cao điểm
   - nếu hệ thống gửi email bị chậm hoặc lỗi
   - nếu một số message gửi thất bại và cần retry
   - nếu có nhiều worker xử lý cùng lúc
6. Sau khi phân tích, hãy chọn phương án phù hợp nhất và giải thích lý do.
7. Cuối cùng, hãy viết mã Java cho phương án được chọn bằng Spring Boot, bao gồm:
   - cách gửi task bất đồng bộ
   - xử lý retry / dead-letter queue (nếu cần)
   - cấu hình thread pool hoặc queue phù hợp
   - ví dụ DTO / service / controller
8. Chú ý:
   - ưu tiên tính đúng, khả năng mở rộng và độ tin cậy
   - tránh chọn giải pháp quá phức tạp nếu không cần thiết
   - nếu cần, có thể đề xuất sử dụng RabbitMQ / Kafka / Redis / Spring TaskExecutor / Async
```

## 2. Bảng so sánh các phương án kiến trúc

```text
| Phương án | Mô tả | Ưu điểm | Nhược điểm | Phù hợp với 1 triệu người dùng? | Rủi ro khi tải cao |
|----------|------|----------|------------|--------------------------------|-------------------|
| 1. @Async đơn giản | Dùng Spring @Async với thread pool nội bộ | Dễ triển khai, nhanh setup | Không đủ mạnh cho hệ thống lớn, dễ mất message nếu server restart, khó quản lý retry | Trung bình | Cao nếu traffic tăng đột ngột |
| 2. Queue + Worker | Đẩy task vào RabbitMQ/Kafka, worker xử lý riêng | Tách biệt request và xử lý, dễ mở rộng, hỗ trợ retry và buffering | Cần cấu hình hệ thống phụ trợ, phức tạp hơn | Rất phù hợp | Thấp hơn so với @Async thuần |
| 3. Event-driven + Consumer | Dùng message broker + nhiều consumer, có thể phân lớp theo loại notification | Mở rộng tốt, xử lý song song, phù hợp với hệ thống lớn | Cần thiết kế schema, monitoring, DLQ | Rất phù hợp | Thấp nếu có quản trị tốt |
| 4. Batch processing | Gom nhiều thông báo thành batch gửi 1 lần | Giảm chi phí mạng và tăng hiệu quả | Chậm phản hồi, không phù hợp cho thông báo tức thời | Chỉ phù hợp khi không cần real-time | Trung bình |
```

## 3. Phương án được khuyến nghị

```text
Phương án phù hợp nhất là:
- Queue + Worker (RabbitMQ hoặc Kafka)
- Vì:
  - tách biệt request API khỏi xử lý gửi email/SMS
  - giảm nguy cơ API timeout
  - hỗ trợ retry, buffering, và mở rộng worker khi traffic tăng
  - phù hợp với lượng người dùng lớn
```

## 4. Mã Java mẫu (Spring Boot)

```java
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Service;

@Service
public class NotificationService {

    private final RabbitTemplate rabbitTemplate;

    public NotificationService(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void sendNotificationAsync(String email, String phone, String message) {
        NotificationEvent event = new NotificationEvent(email, phone, message);
        rabbitTemplate.convertAndSend("notification.exchange", "notification.routingKey", event);
    }
}
```

```java
public class NotificationEvent {
    private String email;
    private String phone;
    private String message;

    public NotificationEvent() {
    }

    public NotificationEvent(String email, String phone, String message) {
        this.email = email;
        this.phone = phone;
        this.message = message;
    }

    public String getEmail() {
        return email;
    }

    public String getPhone() {
        return phone;
    }

    public String getMessage() {
        return message;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public void setPhone(String phone) {
        this.phone = phone;
    }

    public void setMessage(String message) {
        this.message = message;
    }
}
```

```java
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;

@Service
public class NotificationConsumer {

    @RabbitListener(queues = "notification.queue")
    public void handleNotification(NotificationEvent event) {
        System.out.println("Sending email/SMS to: " + event.getEmail());
        // Gửi email / SMS ở đây
    }
}
```

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.amqp.core.*;

@Configuration
public class RabbitConfig {

    @Bean
    public Queue notificationQueue() {
        return new Queue("notification.queue", true);
    }

    @Bean
    public TopicExchange notificationExchange() {
        return new TopicExchange("notification.exchange");
    }

    @Bean
    public Binding binding(Queue notificationQueue, TopicExchange notificationExchange) {
        return BindingBuilder.bind(notificationQueue)
                .to(notificationExchange)
                .with("notification.routingKey");
    }
}
```

## 5. Kết luận

Prompt tối ưu nhất là prompt yêu cầu:

- đề xuất nhiều phương án,
- so sánh trade-offs,
- phân tích what-if scenario,
- và chỉ sau đó mới cho AI viết code.

Điều này giúp AI không chỉ “viết code”, mà còn đưa ra giải pháp đúng cho hệ thống thực tế.
