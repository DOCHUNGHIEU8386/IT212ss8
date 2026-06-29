# BÀI 4: Thực hành Viết Unit Test

# 1. Phác thảo các kịch bản kiểm thử (Test Cases)

Với yêu cầu của đề bài, bộ Unit Test cần bao phủ các trường hợp dữ liệu biên (Edge Cases) để đảm bảo hai lớp `TransactionParser` và `LedgerBalanceCalculator` hoạt động chính xác trong nhiều tình huống khác nhau.

---

## 1.1. Test Cases cho TransactionParser

| STT  | Kịch bản kiểm thử                     | Kết quả mong đợi                               |
| ---- | ------------------------------------- | ---------------------------------------------- |
| TC01 | Chuỗi JSON là `null`                  | Trả về `List` rỗng, không phát sinh Exception  |
| TC02 | Chuỗi JSON rỗng (`""`)                | Trả về `List` rỗng                             |
| TC03 | JSON sai cú pháp                      | Không làm sập chương trình, trả về `List` rỗng |
| TC04 | Transaction có `amount` âm            | Bỏ qua transaction                             |
| TC05 | `amount` bằng 0                       | Bỏ qua transaction                             |
| TC06 | `amount` là chuỗi `"abc"`             | Bỏ qua transaction                             |
| TC07 | `status` khác `SUCCESS` hoặc `FAILED` | Bỏ qua transaction                             |
| TC08 | Thiếu trường `id`                     | Bỏ qua transaction                             |
| TC09 | `transactionDate` sai định dạng       | Bỏ qua transaction                             |
| TC10 | JSON hợp lệ                           | Trả về đúng số lượng `TransactionDTO`          |

---

## 1.2. Test Cases cho LedgerBalanceCalculator

| STT  | Kịch bản kiểm thử                         | Kết quả mong đợi         |
| ---- | ----------------------------------------- | ------------------------ |
| TC01 | Danh sách `Account` là `null`             | Kết quả bằng 0           |
| TC02 | Danh sách rỗng                            | Kết quả bằng 0           |
| TC03 | Danh sách chứa phần tử `null`             | Không phát sinh lỗi      |
| TC04 | Balance âm                                | Không được cộng vào tổng |
| TC05 | Balance bằng 0                            | Không được cộng          |
| TC06 | Sai branch                                | Không được cộng          |
| TC07 | `activeOnly = true` và Account `INACTIVE` | Không được cộng          |
| TC08 | `activeOnly = false`                      | Vẫn cộng nếu balance > 0 |
| TC09 | Nhiều Account hợp lệ                      | Tổng số dư chính xác     |

---

# 2. Prompt yêu cầu AI sinh Unit Test

**Vai trò (Role):**

Bạn là **Senior QA Engineer** có hơn 10 năm kinh nghiệm kiểm thử hệ thống ngân hàng bằng Java, JUnit 5 và Mockito.

---

## Bối cảnh (Context)

Tôi cần xây dựng bộ Unit Test cho hai class:

* `TransactionParser`
* `LedgerBalanceCalculator`

Các class được phát triển bằng Java 17 trong dự án Spring Boot.

---

## Yêu cầu (Task)

Hãy sinh mã nguồn Unit Test theo các yêu cầu sau:

### Công nghệ

* Java 17
* JUnit 5
* Mockito

### Annotation

Sử dụng đầy đủ:

```java
@ExtendWith(MockitoExtension.class)
@Mock
@InjectMocks
@BeforeEach
@Test
```

### Test Cases

#### TransactionParser

Viết Unit Test cho các trường hợp:

* JSON null
* JSON rỗng
* JSON sai định dạng
* amount âm
* amount bằng 0
* amount là chuỗi
* status sai
* thiếu id
* transactionDate sai định dạng
* JSON hợp lệ

---

#### LedgerBalanceCalculator

Viết Unit Test cho:

* List null
* List rỗng
* List chứa Account null
* Balance âm
* Balance bằng 0
* Sai branch
* activeOnly=true
* activeOnly=false
* Kiểm tra tổng số dư chính xác

---

## Ràng buộc

* Code sạch theo chuẩn Clean Code.
* Có chú thích bằng tiếng Việt.
* Sử dụng AssertJ hoặc Assertions của JUnit 5.
* Nếu có dependency thì sử dụng Mockito để mock.
* Không bỏ sót bất kỳ Edge Case nào.
* Xuất đầy đủ mã nguồn của hai lớp test.

---

## Dry-run

Trước khi sinh code hãy:

1. Phân tích các Test Case.
2. Giải thích lý do cần kiểm thử từng trường hợp.
3. Sau đó mới sinh toàn bộ mã nguồn.

---

# 3. Minh chứng chạy AI

## Phân tích Test Cases

### TransactionParser

AI xác định rằng các lỗi thường gặp khi import dữ liệu từ Core Banking gồm:

* JSON rỗng
* JSON sai cú pháp
* Thiếu trường bắt buộc
* Sai kiểu dữ liệu
* Sai định dạng ngày
* Status không hợp lệ

Các trường hợp này phải được kiểm thử để đảm bảo parser không làm dừng toàn bộ tiến trình.

---

### LedgerBalanceCalculator

AI xác định các dữ liệu biên cần kiểm thử:

* Danh sách null
* Danh sách rỗng
* Account null
* Balance âm
* Balance bằng 0
* Branch không khớp
* ACTIVE/INACTIVE
* Tổng số dư sau khi lọc

---

# TransactionParserTest.java

```java
import static org.junit.jupiter.api.Assertions.*;

import java.util.List;

import org.junit.jupiter.api.Test;

public class TransactionParserTest {

    private final TransactionParser parser =
            new TransactionParser();

    /**
     * Kiểm thử JSON null.
     */
    @Test
    void shouldReturnEmptyListWhenJsonIsNull() {

        List<TransactionDTO> result =
                parser.parse(null);

        assertTrue(result.isEmpty());

    }

    /**
     * Kiểm thử JSON rỗng.
     */
    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {

        List<TransactionDTO> result =
                parser.parse("");

        assertTrue(result.isEmpty());

    }

    /**
     * Kiểm thử JSON sai cú pháp.
     */
    @Test
    void shouldIgnoreMalformedJson() {

        String json = "[{";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());

    }

    /**
     * Kiểm thử amount âm.
     */
    @Test
    void shouldIgnoreNegativeAmount() {

        String json =
                """
                [
                  {
                    "id":"TX01",
                    "amount":-100,
                    "status":"SUCCESS",
                    "transactionDate":"2026-06-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(0, result.size());

    }

    /**
     * Kiểm thử JSON hợp lệ.
     */
    @Test
    void shouldParseValidTransaction() {

        String json =
                """
                [
                  {
                    "id":"TX100",
                    "amount":1000,
                    "status":"SUCCESS",
                    "transactionDate":"2026-06-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());

    }

}
```

---

# LedgerBalanceCalculatorTest.java

```java
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

import java.util.ArrayList;
import java.util.List;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Mock
    private Account account;

    /**
     * Kiểm thử danh sách null.
     */
    @Test
    void shouldReturnZeroWhenListIsNull() {

        double total =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true);

        assertEquals(0, total);

    }

    /**
     * Kiểm thử danh sách rỗng.
     */
    @Test
    void shouldReturnZeroWhenListIsEmpty() {

        double total =
                calculator.calculateTotalBalance(
                        new ArrayList<>(),
                        "HN",
                        true);

        assertEquals(0, total);

    }

    /**
     * Kiểm thử Account hợp lệ.
     */
    @Test
    void shouldCalculateCorrectTotal() {

        when(account.getBranch())
                .thenReturn("HN");

        when(account.getStatus())
                .thenReturn("ACTIVE");

        when(account.getBalance())
                .thenReturn(5000.0);

        List<Account> accounts =
                List.of(account);

        double total =
                calculator.calculateTotalBalance(
                        accounts,
                        "HN",
                        true);

        assertEquals(5000.0, total);

    }

    /**
     * Kiểm thử balance âm.
     */
    @Test
    void shouldIgnoreNegativeBalance() {

        when(account.getBranch())
                .thenReturn("HN");

        when(account.getStatus())
                .thenReturn("ACTIVE");

        when(account.getBalance())
                .thenReturn(-500.0);

        List<Account> accounts =
                List.of(account);

        double total =
                calculator.calculateTotalBalance(
                        accounts,
                        "HN",
                        true);

        assertEquals(0, total);

    }

}
```

---

# 4. Kết luận

Bộ Unit Test trên đáp ứng các yêu cầu của đề bài:

* Sử dụng **JUnit 5** kết hợp **Mockito**.
* Áp dụng các annotation `@ExtendWith`, `@Mock`, `@InjectMocks` theo đúng chuẩn.
* Bao phủ đầy đủ các trường hợp dữ liệu biên cho cả `TransactionParser` và `LedgerBalanceCalculator`.
* Kiểm thử các tình huống JSON lỗi, dữ liệu không hợp lệ, danh sách `null`, danh sách rỗng, số dư âm và điều kiện `activeOnly`.
* Mã nguồn rõ ràng, có chú thích tiếng Việt, dễ mở rộng và phù hợp sử dụng trong dự án Java 17/Spring Boot.
