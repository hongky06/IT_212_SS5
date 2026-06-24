# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## 1. Đáp án lựa chọn

**Chọn phương án B**

## 2. Vì sao chọn phương án B?

Phương án B là tối ưu nhất vì nó phù hợp với mục tiêu **học hiểu bản chất kỹ thuật**, không chỉ yêu cầu viết code.

Nó có 3 ưu điểm chính:

- **Level-based explanation**: giải thích AOP theo 2 cấp độ, phù hợp cả người mới và người có kinh nghiệm.
- **Comparative analysis**: so sánh AOP với OOP để làm rõ mục đích và phạm vi sử dụng.
- **Practical example**: cung cấp ví dụ Spring Boot cụ thể, có chú thích tiếng Việt.

Đây là kiểu prompt tốt vì nó giúp AI vừa **giảng dạy**, vừa **minh họa**, vừa **ứng dụng thực tế**.

## 3. Vì sao loại A và C?

### Phương án A

- Quá chung chung, chỉ hỏi “giải thích” và “viết ví dụ”.
- Không có phân tầng kiến thức, nên người học chưa hiểu rõ bản chất.
- Không so sánh với OOP, nên khó thấy được ý nghĩa của AOP.

### Phương án C

- Chỉ tập trung vào cấu hình và code, thiếu phần giải thích bản chất.
- Không có phân tích khái niệm, nên người học dễ hiểu sai ý tưởng.
- Không có so sánh giữa các mô hình lập trình, nên thiếu tính hệ thống.

## 4. Phân tích theo nguyên tắc học kỹ thuật nâng cao

### 4.1 Level-based explanation

Phương án B yêu cầu giải thích AOP ở 2 mức:

- mức dễ hiểu cho người mới bắt đầu,
- mức chuyên sâu cho Senior Developer.

Điều này giúp người học tiếp cận AOP theo đúng tiến trình từ trực quan đến chuyên sâu.

### 4.2 Comparative analysis

Phương án B yêu cầu so sánh AOP và OOP, giúp làm rõ:

- OOP giải quyết vấn đề theo đối tượng,
- AOP giải quyết vấn đề theo “khía cạnh” cắt ngang như logging, security, transaction.

### 4.3 Practical example

Phương án B cũng yêu cầu ví dụ Spring Boot thực tế với `@Aspect`, `@Before`, `@After`, giúp người học thấy cách áp dụng vào dự án thật.

## 5. Ví dụ mã nguồn Spring AOP

```java
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

import java.util.Arrays;

@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* com.example.demo.service.*.*(..))")
    public void logBeforeMethod(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        String className = joinPoint.getTarget().getClass().getSimpleName();
        Object[] args = joinPoint.getArgs();

        System.out.println("[LOG] Trước khi gọi method: " + className + "." + methodName);
        System.out.println("[LOG] Tham số: " + Arrays.toString(args));
    }

    @After("execution(* com.example.demo.service.*.*(..))")
    public void logAfterMethod(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        String className = joinPoint.getTarget().getClass().getSimpleName();

        System.out.println("[LOG] Sau khi gọi method: " + className + "." + methodName);
    }
}
```

## 6. Kết luận

Phương án B là lựa chọn tốt nhất vì nó giúp người học hiểu đúng bản chất của Spring AOP, thấy được sự khác biệt với OOP, và có thể áp dụng ngay vào dự án thực tế.
