# BÀI 3: Thực hành Refactor Clean Code – Refinement Process

# 1. Phân tích các điểm vi phạm Clean Code của đoạn mã ban đầu

Đoạn mã `LedgerBalanceCalculator` vẫn chạy được nhưng chưa đáp ứng các tiêu chuẩn Clean Code và Production-ready. Dưới đây là các vấn đề chính:

## 1.1. If-else lồng nhau quá sâu

Đoạn mã sử dụng nhiều cấp `if` lồng nhau:

```java
if (list != null) {
    for (...) {
        if (a != null) {
            if (a.getBranch().equals(branch)) {
                if (activeOnly) {
                    if (a.getStatus().equals("ACTIVE")) {
                        if (a.getBalance() > 0) {
                            total += a.getBalance();
                        }
                    }
                } else {
                    if (a.getBalance() > 0) {
                        total += a.getBalance();
                    }
                }
            }
        }
    }
}
```

Điều này làm:

* Khó đọc.
* Khó bảo trì.
* Khó mở rộng khi có thêm điều kiện.

Giải pháp: sử dụng **Guard Clauses (Return Early)** để giảm mức lồng nhau.

---

## 1.2. Tên biến không rõ nghĩa

Ví dụ:

```java
double total;
Account a;
List<Account> list;
```

Các tên này quá ngắn, không thể hiện rõ ý nghĩa.

Nên đổi thành:

* `accounts`
* `account`
* `totalBalance`

---

## 1.3. So sánh chuỗi dễ gây NullPointerException

```java
a.getStatus().equals("ACTIVE")
```

Nếu `getStatus()` trả về `null` sẽ phát sinh `NullPointerException`.

Nên viết:

```java
"ACTIVE".equals(account.getStatus())
```

---

## 1.4. Không xử lý danh sách rỗng

Hiện chỉ kiểm tra:

```java
list != null
```

Chưa xử lý:

```java
list.isEmpty()
```

---

## 1.5. Không ghi log

Nếu:

* dữ liệu null
* balance âm
* branch sai

thì không có bất kỳ log nào để hỗ trợ kiểm tra.

---

## 1.6. Chưa tận dụng Java 17

Đang dùng vòng lặp truyền thống.

Có thể thay bằng:

* Stream API
* filter()
* mapToDouble()
* sum()

Code ngắn gọn và dễ đọc hơn.

---

## 1.7. Chưa tối ưu cho Spring Boot

Nếu class chỉ đọc dữ liệu thì nên bổ sung:

```java
@Transactional(readOnly = true)
```

để tối ưu hiệu năng.

---

# 2. Chuỗi Prompt cải tiến (Refinement Chain)

## Vòng 1 – Robustness & Clean Code

**Prompt**

> Bạn là Senior Java Developer có hơn 10 năm kinh nghiệm phát triển hệ thống ngân hàng.
>
> Hãy refactor đoạn mã LedgerBalanceCalculator theo nguyên tắc Clean Code.
>
> Yêu cầu:
>
> * Loại bỏ các if-else lồng nhau bằng kỹ thuật Guard Clauses hoặc Return Early.
> * Đổi tên biến ngắn thành tên có ý nghĩa.
> * Giữ nguyên nghiệp vụ.
> * Không thay đổi kết quả tính toán.
> * Viết theo chuẩn Java 17.
> * Giải thích các thay đổi trước khi sinh mã nguồn.

---

## Minh chứng phản hồi AI (Vòng 1)

### Phân tích

* Giảm mức lồng nhau của if.
* Đổi tên biến:

    * list → accounts
    * a → account
    * total → totalBalance
* Dễ đọc hơn.
* Giữ nguyên logic.

### Mã nguồn sau vòng 1

```java
public double calculate(List<Account> accounts,
                        String branch,
                        boolean activeOnly) {

    if (accounts == null || accounts.isEmpty()) {
        return 0;
    }

    double totalBalance = 0;

    for (Account account : accounts) {

        if (account == null) {
            continue;
        }

        if (!branch.equals(account.getBranch())) {
            continue;
        }

        if (activeOnly && !"ACTIVE".equals(account.getStatus())) {
            continue;
        }

        if (account.getBalance() <= 0) {
            continue;
        }

        totalBalance += account.getBalance();
    }

    return totalBalance;
}
```

---

# 3. Prompt vòng 2 – Maintainability & OOP

**Prompt**

> Tiếp tục refactor đoạn mã ở vòng trước.
>
> Yêu cầu:
>
> * Chuyển sang Java 17 Stream API.
> * Mã ngắn gọn.
> * Dễ bảo trì.
> * Nếu chạy trong Spring Boot hãy thêm:
>
> ```java
> @Transactional(readOnly = true)
> ```
>
> Không thay đổi nghiệp vụ.

---

## Minh chứng phản hồi AI (Vòng 2)

### Phân tích

AI chuyển toàn bộ vòng lặp sang Stream API.

Sử dụng:

* filter()
* mapToDouble()
* sum()

Đồng thời bổ sung annotation:

```java
@Transactional(readOnly = true)
```

---

# 4. Prompt vòng 3 – Logging & Context Tuning

**Prompt**

> Tiếp tục cải tiến đoạn code hiện tại.
>
> Yêu cầu:
>
> * Sử dụng Lombok @Slf4j.
> * Ghi log.info:
    >
    >   * số lượng Account được duyệt
>   * tổng số dư tính được
> * Code Production-ready.
> * Có comment tiếng Việt.
> * Xuất toàn bộ class hoàn chỉnh.

---

# 5. Minh chứng phản hồi AI (Lượt cuối)

## LedgerBalanceCalculator.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    /**
     * Tính tổng số dư của chi nhánh.
     */
    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts,
                                        String branch,
                                        boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {

            log.info("Danh sách tài khoản rỗng.");

            return 0;
        }

        long processedAccounts = accounts.stream()
                .filter(account -> account != null)
                .count();

        double totalBalance = accounts.stream()

                .filter(account -> account != null)

                .filter(account ->
                        branch.equals(account.getBranch()))

                .filter(account ->
                        !activeOnly ||
                        "ACTIVE".equals(account.getStatus()))

                .filter(account ->
                        account.getBalance() > 0)

                .mapToDouble(Account::getBalance)

                .sum();

        log.info("Đã duyệt {} tài khoản.", processedAccounts);

        log.info("Tổng số dư = {}", totalBalance);

        return totalBalance;
    }

}
```

---

# 6. Kết quả sau quá trình Refinement

Sau 3 vòng cải tiến, lớp `LedgerBalanceCalculator` đã đạt các tiêu chí sau:

| Tiêu chí                          | Trước          | Sau                                |
| --------------------------------- | -------------- | ---------------------------------- |
| If-else lồng nhau                 | Có             | Không (Guard Clauses + Stream API) |
| Đặt tên biến                      | Ngắn, khó hiểu | Rõ ràng, đúng chuẩn Clean Code     |
| Java 17 Stream API                | Không          | Có                                 |
| `@Transactional(readOnly = true)` | Không          | Có                                 |
| Logging với Lombok `@Slf4j`       | Không          | Có                                 |
| Xử lý danh sách `null`/rỗng       | Chưa đầy đủ    | Có                                 |
| Khả năng bảo trì                  | Thấp           | Cao                                |
| Production-ready                  | Chưa           | Đạt                                |

---

# 7. Kết luận

Quá trình Refinement Chain gồm 3 vòng đã cải thiện đáng kể chất lượng mã nguồn:

* **Vòng 1:** Loại bỏ cấu trúc `if-else` lồng nhau bằng Guard Clauses và đổi tên biến theo chuẩn Clean Code.
* **Vòng 2:** Tối ưu thuật toán bằng Java 17 Stream API và bổ sung `@Transactional(readOnly = true)` để phù hợp với môi trường Spring Boot.
* **Vòng 3:** Tích hợp Lombok `@Slf4j`, ghi log số lượng tài khoản được xử lý và tổng số dư tính được, giúp tăng khả năng giám sát và hỗ trợ vận hành trong môi trường Production.

Kết quả cuối cùng là một lớp `LedgerBalanceCalculator` ngắn gọn, dễ đọc, dễ bảo trì, đáp ứng các tiêu chuẩn phát triển phần mềm doanh nghiệp.
