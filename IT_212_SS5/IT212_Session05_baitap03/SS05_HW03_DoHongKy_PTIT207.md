# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích lỗi của đoạn code ban đầu

Đoạn code có nhiều vấn đề nghiêm trọng:

- **Không kiểm tra dữ liệu đầu vào**: `fromAccountId`, `toAccountId`, `amount` chưa được validate.
- **Không kiểm tra tài khoản tồn tại**: nếu tài khoản không tìm thấy thì sẽ gây lỗi runtime.
- **Không kiểm tra số dư**: có thể trừ tiền khi tài khoản nguồn không đủ tiền.
- **Không có transaction**: nếu một thao tác save thất bại thì dữ liệu có thể bị inconsistency.
- **Không có exception handling rõ ràng**: khó xác định nguyên nhân lỗi.
- **Không có logging**: khó theo dõi và debug.
- **Dùng `double`**: dễ gây sai số khi tính tiền.

## 2. 3 vòng prompt cải tiến

### Vòng 1: Robustness

```text
Hãy cải tiến đoạn code để kiểm tra null, amount > 0, tài khoản tồn tại, số dư đủ và ném các custom exception phù hợp.
```

### Vòng 2: Maintainability / Clean Code

```text
Hãy thêm @Transactional, dùng Lombok và @Slf4j để log, đồng thời viết code rõ ràng, dễ bảo trì.
```

### Vòng 3: Context-specific Tuning

```text
Hãy trả về TransactionResult chuẩn và viết JUnit test cho trường hợp chuyển tiền thất bại do không đủ số dư.
```

## 3. Mã nguồn tối ưu

```java
import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.UUID;

@Service
@Slf4j
@AllArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        if (fromAccountId == null || toAccountId == null) {
            throw new InvalidTransferRequestException("Account IDs must not be null");
        }

        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidTransferRequestException("Amount must be greater than zero");
        }

        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> new AccountNotFoundException("Source account not found"));

        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() -> new AccountNotFoundException("Destination account not found"));

        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientBalanceException("Insufficient balance");
        }

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        accountRepository.save(from);
        accountRepository.save(to);

        String transactionId = UUID.randomUUID().toString();
        log.info("Transfer successful, transactionId={}", transactionId);

        return new TransactionResult(true, "Transfer successful", transactionId, amount);
    }
}
```

```java
public class TransactionResult {
    private boolean success;
    private String message;
    private String transactionId;
    private BigDecimal amount;

    public TransactionResult(boolean success, String message, String transactionId, BigDecimal amount) {
        this.success = success;
        this.message = message;
        this.transactionId = transactionId;
        this.amount = amount;
    }
}
```

## 4. Test JUnit

```java
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.junit.jupiter.api.extension.ExtendWith;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void transfer_shouldFail_whenBalanceIsNotEnough() {
        Account from = new Account();
        from.setId(1L);
        from.setBalance(new BigDecimal("100"));

        Account to = new Account();
        to.setId(2L);
        to.setBalance(new BigDecimal("50"));

        when(accountRepository.findById(1L)).thenReturn(Optional.of(from));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(to));

        InsufficientBalanceException exception = assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(1L, 2L, new BigDecimal("200"))
        );

        assertEquals("Insufficient balance", exception.getMessage());
        verify(accountRepository, never()).save(any(Account.class));
    }
}
```

## 5. Kết luận

Sau khi cải tiến, đoạn code trở nên an toàn hơn, dễ kiểm thử, dễ bảo trì và phù hợp hơn với môi trường production.
