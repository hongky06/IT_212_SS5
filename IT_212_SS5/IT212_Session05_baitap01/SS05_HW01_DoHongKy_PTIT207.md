# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án lựa chọn

**Chọn phương án B**

## 2. Vì sao chọn phương án B?

Phương án B là tối ưu nhất vì nó có đầy đủ các yếu tố của một prompt tốt để hướng dẫn AI thực hiện đúng logic tính thuế TNCN:

- **Có vai trò rõ ràng**: yêu cầu AI đóng vai trò là Java Developer chuyên nghiệp và chuyên gia tài chính.
- **Có nhiệm vụ cụ thể**: AI biết phải viết class Java tính thuế TNCN lũy tiến.
- **Có ràng buộc rõ ràng**: dùng Java 17, BigDecimal để tránh sai số, và nêu rõ các bậc thuế.
- **Có quy trình suy luận theo CoT**: prompt yêu cầu AI phân tích từng bước trước khi code, tránh lỗi logic.
- **Có ví dụ dry-run**: giúp AI kiểm tra bằng tay trước khi sinh code.
- **Có định dạng đầu ra rõ ràng**: AI phải sinh mã hoàn chỉnh sau khi đã phân tích.

## 3. Vì sao không chọn A và C?

### Phương án A

- Quá chung chung, không nêu rõ cách tính thuế từng bậc.
- Không yêu cầu dùng BigDecimal nên dễ sai số khi làm tròn.
- Không có ví dụ kiểm tra nên AI có thể viết code sai ở các ranh giới thuế.
- Không yêu cầu suy luận từng bước, nên không đảm bảo đúng logic.

### Phương án C

- Tập trung vào tối ưu hiệu năng bằng Stream API song song, nhưng đây không phải điểm chính của bài toán.
- Stream API song song làm code phức tạp hơn mà không giúp tăng độ chính xác.
- Với bài toán thuế, độ chính xác logic quan trọng hơn hiệu năng.
- Có thể khiến AI mắc lỗi trong việc xử lý các bậc thuế.

## 4. Phân tích theo Chain-of-thought (CoT)

Prompt B tốt vì nó yêu cầu AI làm đúng 4 bước quan trọng:

1. **Phân tích cách xác định thu nhập chịu thuế**
   - Thu nhập chịu thuế = tổng thu nhập - giảm trừ bản thân - giảm trừ người phụ thuộc - bảo hiểm bắt buộc.

2. **Liệt kê công thức cho từng bậc thuế**
   - Đây giúp AI tránh nhầm lẫn giữa các mức thuế.

3. **Dry-run với ví dụ cụ thể**
   - Ví dụ 30 triệu, 1 người phụ thuộc, không bảo hiểm để kiểm tra kết quả bằng tay.

4. **Sinh ra mã Java hoàn chỉnh**
   - Sau khi đã phân tích logic thì mới viết code.

## 5. Ví dụ dry-run

Giả sử:

- Tổng thu nhập = 30 triệu
- Số người phụ thuộc = 1
- Không có bảo hiểm

Thu nhập chịu thuế = 30 - 11 - 4.4 = 14.6 triệu

Tính thuế:

- 5 triệu đầu: 5% → 0.25 triệu
- 5 triệu tiếp theo: 10% → 0.5 triệu
- Phần còn lại từ 10 đến 14.6 triệu: 15% → 0.69 triệu

=> Tổng thuế = 1.44 triệu

## 6. Mã Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal ZERO = BigDecimal.ZERO;
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    private static final BigDecimal LIMIT_1 = new BigDecimal("5000000");
    private static final BigDecimal LIMIT_2 = new BigDecimal("10000000");
    private static final BigDecimal LIMIT_3 = new BigDecimal("18000000");
    private static final BigDecimal LIMIT_4 = new BigDecimal("32000000");
    private static final BigDecimal LIMIT_5 = new BigDecimal("52000000");
    private static final BigDecimal LIMIT_6 = new BigDecimal("80000000");

    private static final BigDecimal RATE_1 = new BigDecimal("0.05");
    private static final BigDecimal RATE_2 = new BigDecimal("0.10");
    private static final BigDecimal RATE_3 = new BigDecimal("0.15");
    private static final BigDecimal RATE_4 = new BigDecimal("0.20");
    private static final BigDecimal RATE_5 = new BigDecimal("0.25");
    private static final BigDecimal RATE_6 = new BigDecimal("0.30");
    private static final BigDecimal RATE_7 = new BigDecimal("0.35");

    public static void main(String[] args) {
        PersonalIncomeTaxCalculator calculator = new PersonalIncomeTaxCalculator();

        BigDecimal grossIncome = new BigDecimal("30000000");
        int numberOfDependents = 1;

        BigDecimal taxableIncome = calculator.calculateTaxableIncome(grossIncome, numberOfDependents);
        BigDecimal tax = calculator.calculateTax(grossIncome, numberOfDependents);

        System.out.println("Thu nhap chiu thue: " + taxableIncome + " VND");
        System.out.println("Thue TNCN: " + tax + " VND");
    }

    public BigDecimal calculateTaxableIncome(BigDecimal grossIncome, int numberOfDependents) {
        if (grossIncome == null || grossIncome.compareTo(ZERO) < 0) {
            throw new IllegalArgumentException("Thu nhap tong khong hop le");
        }

        if (numberOfDependents < 0) {
            throw new IllegalArgumentException("So nguoi phu thuoc khong hop le");
        }

        BigDecimal insurance = grossIncome.multiply(INSURANCE_RATE);
        BigDecimal dependentDeduction = DEPENDENT_DEDUCTION.multiply(BigDecimal.valueOf(numberOfDependents));
        BigDecimal totalDeduction = PERSONAL_DEDUCTION.add(dependentDeduction).add(insurance);

        BigDecimal taxableIncome = grossIncome.subtract(totalDeduction);
        return taxableIncome.compareTo(ZERO) < 0 ? ZERO : taxableIncome;
    }

    public BigDecimal calculateTax(BigDecimal grossIncome, int numberOfDependents) {
        BigDecimal taxableIncome = calculateTaxableIncome(grossIncome, numberOfDependents);

        if (taxableIncome.compareTo(ZERO) <= 0) {
            return ZERO;
        }

        BigDecimal tax = ZERO;

        if (taxableIncome.compareTo(LIMIT_1) <= 0) {
            tax = taxableIncome.multiply(RATE_1);
        } else if (taxableIncome.compareTo(LIMIT_2) <= 0) {
            tax = tax.add(LIMIT_1.multiply(RATE_1));
            tax = tax.add(taxableIncome.subtract(LIMIT_1).multiply(RATE_2));
        } else if (taxableIncome.compareTo(LIMIT_3) <= 0) {
            tax = tax.add(LIMIT_1.multiply(RATE_1));
            tax = tax.add(LIMIT_1.multiply(RATE_2));
            tax = tax.add(taxableIncome.subtract(LIMIT_2).multiply(RATE_3));
        } else if (taxableIncome.compareTo(LIMIT_4) <= 0) {
            tax = tax.add(LIMIT_1.multiply(RATE_1));
            tax = tax.add(LIMIT_1.multiply(RATE_2));
            tax = tax.add(LIMIT_1.multiply(RATE_3));
            tax = tax.add(taxableIncome.subtract(LIMIT_3).multiply(RATE_4));
        } else if (taxableIncome.compareTo(LIMIT_5) <= 0) {
            tax = tax.add(LIMIT_1.multiply(RATE_1));
            tax = tax.add(LIMIT_1.multiply(RATE_2));
            tax = tax.add(LIMIT_1.multiply(RATE_3));
            tax = tax.add(LIMIT_1.multiply(RATE_4));
            tax = tax.add(taxableIncome.subtract(LIMIT_4).multiply(RATE_5));
        } else if (taxableIncome.compareTo(LIMIT_6) <= 0) {
            tax = tax.add(LIMIT_1.multiply(RATE_1));
            tax = tax.add(LIMIT_1.multiply(RATE_2));
            tax = tax.add(LIMIT_1.multiply(RATE_3));
            tax = tax.add(LIMIT_1.multiply(RATE_4));
            tax = tax.add(LIMIT_5.multiply(RATE_5));
            tax = tax.add(taxableIncome.subtract(LIMIT_5).multiply(RATE_6));
        } else {
            tax = tax.add(LIMIT_1.multiply(RATE_1));
            tax = tax.add(LIMIT_1.multiply(RATE_2));
            tax = tax.add(LIMIT_1.multiply(RATE_3));
            tax = tax.add(LIMIT_1.multiply(RATE_4));
            tax = tax.add(LIMIT_1.multiply(RATE_5));
            tax = tax.add(LIMIT_1.multiply(RATE_6));
            tax = tax.add(taxableIncome.subtract(LIMIT_6).multiply(RATE_7));
        }

        return tax.setScale(0, RoundingMode.HALF_UP);
    }
}
```

## 7. Kết luận

Phương án B là phương án phù hợp nhất vì nó giúp AI hiểu đúng yêu cầu, suy luận đúng logic và viết code chính xác hơn hai phương án còn lại.
