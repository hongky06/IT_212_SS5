# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

## 1. Ý đồ thiết kế quy trình 3 bước

Quy trình được thiết kế để đi từ **lựa chọn thuật toán** → **phân tích rủi ro phân tán** → **sinh mã nguồn thực tế**.

- **Bước 1**: yêu cầu AI so sánh các thuật toán rate limiting phổ biến và nêu ưu/nhược điểm.
- **Bước 2**: giả định hệ thống chạy trên 3 máy, yêu cầu AI đề xuất giải pháp dùng Redis làm kho lưu trữ tập trung.
- **Bước 3**: yêu cầu AI viết mã Spring Boot với Redis, có xử lý fallback, log và exception handling.

---

## 2. Prompt cho từng bước

### Bước 1 – Prompt tư vấn thuật toán

```text
Hãy đóng vai trò là một Solution Architect Java giàu kinh nghiệm.

Tình huống: Tôi đang thiết kế API Gateway cho hệ thống SafePay. Mỗi API Key được phép gửi tối đa 100 request trong 1 phút. Nếu vượt quá giới hạn, hệ thống phải trả mã HTTP 429.

Yêu cầu:
1. Đề xuất ít nhất 2 thuật toán rate limiting phổ biến để áp dụng trong Java.
2. So sánh ưu điểm, nhược điểm, độ phù hợp với hệ thống API Gateway.
3. Chỉ ra khi nào nên dùng Fixed Window, khi nào nên dùng Token Bucket.
4. Kết luận thuật toán nào phù hợp nhất cho tình huống này.
5. Trả lời bằng bảng so sánh rõ ràng.
```

### Bước 2 – Prompt phân tích giả định phân tán

```text
Giả sử hệ thống SafePay chạy trên cụm 3 máy chủ (distributed system).
Nếu mỗi máy dùng bộ nhớ cục bộ để lưu đếm request, kết quả sẽ bị sai lệch vì mỗi máy sẽ thấy số request khác nhau.

Hãy đề xuất giải pháp thiết kế phân tán để xử lý tình huống này.
Yêu cầu:
1. Giải thích tại sao local memory không đủ.
2. Đề xuất sử dụng Redis làm trung tâm lưu trạng thái rate limiter.
3. Nêu cách triển khai với Redis Key, TTL, atomic operations.
4. Phân tích rủi ro nếu Redis bị chậm hoặc sập.
5. Đề xuất chiến lược fallback bảo vệ hệ thống.
```

### Bước 3 – Prompt sinh mã nguồn CoT

```text
Hãy đóng vai trò là Senior Java Developer chuyên Spring Boot.

Yêu cầu:
1. Hãy suy luận từng bước trước khi viết code (CoT):
   - xác định đầu vào (API Key, request count, thời gian)
   - xác định trạng thái lưu trong Redis
   - xác định logic tăng counter và kiểm tra giới hạn 100 request / 1 phút
   - xác định xử lý khi Redis lỗi
2. Viết mã Java Spring Boot sử dụng Spring Data Redis để triển khai rate limiter phân tán.
3. Trả về mã nguồn hoàn chỉnh gồm:
   - interceptor hoặc filter
   - service rate limiter
   - cấu hình Redis
   - exception handling cho HTTP 429
   - fallback nếu Redis không khả dụng
   - log bằng @Slf4j
4. Chú ý: code phải rõ ràng, dễ bảo trì và phù hợp cho production.
```

---

## 3. Minh chứng thực tế (log chat)

### Log chat – Bước 1

```text
User:
Hãy đóng vai trò là một Solution Architect Java giàu kinh nghiệm.
Tình huống: Tôi đang thiết kế API Gateway cho hệ thống SafePay. Mỗi API Key được phép gửi tối đa 100 request trong 1 phút. Nếu vượt quá giới hạn, hệ thống phải trả mã HTTP 429.
Yêu cầu:
1. Đề xuất ít nhất 2 thuật toán rate limiting phổ biến để áp dụng trong Java.
2. So sánh ưu điểm, nhược điểm, độ phù hợp với hệ thống API Gateway.
3. Chỉ ra khi nào nên dùng Fixed Window, khi nào nên dùng Token Bucket.
4. Kết luận thuật toán nào phù hợp nhất cho tình huống này.
5. Trả lời bằng bảng so sánh rõ ràng.

AI:
Đây là 2 thuật toán phù hợp nhất:

1) Fixed Window
- Mỗi API Key có 1 counter trong 1 phút.
- Nếu count > 100 thì trả 429.
- Ưu điểm: đơn giản, dễ triển khai.
- Nhược điểm: có thể gây spike ở ranh giới cửa sổ thời gian.

2) Token Bucket
- Mỗi API Key có một bucket chứa token.
- Mỗi request tiêu thụ 1 token.
- Ưu điểm: mượt hơn, giảm spike ở cuối cửa sổ.
- Nhược điểm: phức tạp hơn Fixed Window.

Bảng so sánh:

| Thuật toán | Độ đơn giản | Độ chính xác | Khả năng chống spike | Phù hợp cho API Gateway |
|-----------|-------------|-------------|----------------------|-------------------------|
| Fixed Window | Cao | Trung bình | Trung bình | Có thể dùng |
| Token Bucket | Trung bình | Cao | Cao | Rất phù hợp |

Kết luận:
- Nếu ưu tiên dễ triển khai: dùng Fixed Window.
- Nếu ưu tiên chống burst traffic tốt hơn: dùng Token Bucket.
- Với SafePay, Token Bucket là lựa chọn tốt hơn.
```

### Log chat – Bước 2

```text
User:
Giả sử hệ thống SafePay chạy trên cụm 3 máy chủ (distributed system).
Nếu mỗi máy dùng bộ nhớ cục bộ để lưu đếm request, kết quả sẽ bị sai lệch vì mỗi máy sẽ thấy số request khác nhau.

Hãy đề xuất giải pháp thiết kế phân tán để xử lý tình huống này.
Yêu cầu:
1. Giải thích tại sao local memory không đủ.
2. Đề xuất sử dụng Redis làm trung tâm lưu trạng thái rate limiter.
3. Nêu cách triển khai với Redis Key, TTL, atomic operations.
4. Phân tích rủi ro nếu Redis bị chậm hoặc sập.
5. Đề xuất chiến lược fallback bảo vệ hệ thống.

AI:
Local memory không đủ vì mỗi instance có một bộ đếm riêng, nên số request thực tế sẽ bị tính sai khi request đi qua nhiều máy khác nhau.

Giải pháp đề xuất:
- Dùng Redis để lưu counter theo API Key.
- Key ví dụ: rate_limit:{apiKey}
- TTL = 60 giây
- Dùng INCR và EXPIRE để đảm bảo atomic.
- Nếu counter > 100 thì trả 429.

Thiết kế:
- Mỗi request đọc counter từ Redis.
- Nếu counter < 100 thì tăng lên 1.
- Nếu counter >= 100 thì từ chối request.

Rủi ro:
- Redis chậm => request có thể bị chậm.
- Redis sập => hệ thống có thể mất kiểm soát rate limit.

Fallback:
- Nếu Redis lỗi, có thể dùng chế độ fail-open hoặc fail-closed tùy mức độ bảo mật.
- Với API tài chính, nên ưu tiên fail-closed (từ chối request) để bảo vệ hệ thống.
```

### Log chat – Bước 3

````text
User:
Hãy đóng vai trò là Senior Java Developer chuyên Spring Boot.

Yêu cầu:
1. Hãy suy luận từng bước trước khi viết code (CoT):
   - xác định đầu vào (API Key, request count, thời gian)
   - xác định trạng thái lưu trong Redis
   - xác định logic tăng counter và kiểm tra giới hạn 100 request / 1 phút
   - xác định xử lý khi Redis lỗi
2. Viết mã Java Spring Boot sử dụng Spring Data Redis để triển khai rate limiter phân tán.
3. Trả về mã nguồn hoàn chỉnh gồm:
   - interceptor hoặc filter
   - service rate limiter
   - cấu hình Redis
   - exception handling cho HTTP 429
   - fallback nếu Redis không khả dụng
   - log bằng @Slf4j
4. Chú ý: code phải rõ ràng, dễ bảo trì và phù hợp cho production.

AI:
Bước suy luận:
1. Mỗi request có API Key.
2. Redis sẽ lưu key theo API Key trong 60 giây.
3. Dùng INCR để tăng counter, nếu counter > 100 thì reject.
4. Nếu Redis lỗi, dùng fallback fail-closed để từ chối request.

Mã nguồn Java:

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
@Slf4j
public class RateLimiterService {

    private final StringRedisTemplate redisTemplate;
    private static final String PREFIX = "rate_limit:";
    private static final int LIMIT = 100;
    private static final long WINDOW_SECONDS = 60;

    public RateLimiterService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public boolean allowRequest(String apiKey) {
        String key = PREFIX + apiKey;
        try {
            Long count = redisTemplate.opsForValue().increment(key);
            if (count == 1) {
                redisTemplate.expire(key, Duration.ofSeconds(WINDOW_SECONDS));
            }

            log.info("API Key: {}, request count: {}", apiKey, count);

            return count <= LIMIT;
        } catch (Exception ex) {
            log.error("Redis unavailable for API Key {}", apiKey, ex);
            return false;
        }
    }
}
````

```java
import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
@Slf4j
public class RateLimitFilter implements Filter {

    private final RateLimiterService rateLimiterService;

    public RateLimitFilter(RateLimiterService rateLimiterService) {
        this.rateLimiterService = rateLimiterService;
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        HttpServletResponse httpResponse = (HttpServletResponse) response;

        String apiKey = httpRequest.getHeader("X-API-Key");

        if (apiKey == null || apiKey.isBlank()) {
            httpResponse.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Missing API Key");
            return;
        }

        if (!rateLimiterService.allowRequest(apiKey)) {
            log.warn("429 Too Many Requests for API Key: {}", apiKey);
            httpResponse.sendError(HttpServletResponse.SC_TOO_MANY_REQUESTS, "Too Many Requests");
            return;
        }

        chain.doFilter(request, response);
    }
}
```

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;

@Configuration
public class RedisConfig {

    @Bean
    public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory connectionFactory) {
        return new StringRedisTemplate(connectionFactory);
    }
}
```

Kết luận:

- Redis giúp đồng bộ counter giữa nhiều instance.
- Nếu Redis lỗi, hệ thống dùng fail-closed để tránh vượt giới hạn.
- Logic này phù hợp cho API Gateway và có thể mở rộng thêm sliding window hoặc token bucket sau này.

```

---

## 4. Kết luận

Bài thiết kế này thể hiện đúng quy trình 3 bước:

1. Chọn thuật toán phù hợp.
2. Phân tích vấn đề phân tán và Redis.
3. Sinh mã nguồn thực tế có xử lý lỗi và fallback.
```
