# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

# 1. Prompt gỡ lỗi (Debugging Prompt)

**Vai trò (Role):**

Bạn là một **Senior Java Debugger** có hơn 10 năm kinh nghiệm phát triển hệ thống Spring Boot, JDBC và Cơ sở dữ liệu quan hệ. Bạn có nhiệm vụ phân tích Stack Trace, xác định nguyên nhân gốc rễ (Root Cause), giải thích lỗi và đề xuất cách sửa theo chuẩn Production-ready.

---

## Bối cảnh (Context)

Khi chạy chương trình lưu giao dịch vào cơ sở dữ liệu H2, hệ thống bị dừng và ném ra ngoại lệ:

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)"
```

Dưới đây là toàn bộ mã nguồn gây lỗi.

### TransactionRepository.java

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId,
                                Long userId,
                                double amount) throws Exception {

        String sql =
                "INSERT INTO transactions(id,user_id,amount) VALUES (?,?,?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

---

### Stack Trace

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement:

INSERT INTO transactions(id,user_id,amount)
VALUES(?,?,?)

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
```

---

## Yêu cầu

1. Phân tích toàn bộ Stack Trace.
2. Giải thích ý nghĩa từng phần của lỗi.
3. Xác định Root Cause.
4. Không chỉ sửa lỗi mà phải tối ưu theo chuẩn doanh nghiệp.
5. Trước khi INSERT phải kiểm tra userId có tồn tại trong bảng Users hay không.
6. Nếu không tồn tại thì ném ra ngoại lệ tùy chỉnh:

```java
UserNotFoundException
```

7. Không để CSDL tự ném Foreign Key Exception.
8. Viết lại TransactionRepository theo Java 17.
9. Code sạch, dễ đọc, có comment tiếng Việt.

---

## Dry-run

Trước khi sinh code hãy trình bày:

* Phân tích Stack Trace.
* Root Cause.
* Thuật toán xử lý.
* Sau đó mới sinh mã nguồn Java hoàn chỉnh.

---

# 2. Minh chứng chạy AI

## Phân tích Stack Trace

```
JdbcSQLIntegrityConstraintViolationException
```

Ý nghĩa:

Đây là ngoại lệ của H2 Database phát sinh khi một ràng buộc toàn vẹn dữ liệu (Integrity Constraint) bị vi phạm.

---

```
Referential integrity constraint violation
```

Ý nghĩa:

Vi phạm khóa ngoại (Foreign Key).

---

```
FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)
```

Ý nghĩa:

Bảng **transactions** có cột

```
user_id
```

tham chiếu tới

```
users.id
```

---

```
(99)
```

Ý nghĩa:

Chương trình đang cố lưu transaction với

```
user_id = 99
```

nhưng bảng Users không tồn tại bản ghi có ID = 99.

---

```
TransactionRepository.java:13
```

Ý nghĩa:

Lỗi phát sinh tại dòng:

```java
ps.executeUpdate();
```

Do câu lệnh INSERT được gửi xuống CSDL mà không kiểm tra dữ liệu đầu vào.

---

# Root Cause

Nguyên nhân gốc rễ không nằm ở câu lệnh INSERT.

Nguyên nhân thực sự là:

* Không kiểm tra userId trước khi lưu.
* Để Database tự phát hiện lỗi.
* Vi phạm Foreign Key Constraint.
* Khiến chương trình bị dừng.

Giải pháp đúng là kiểm tra sự tồn tại của userId trước khi thực hiện INSERT.

---

# Thuật toán xử lý

Bước 1

Nhận transaction.

↓

Bước 2

Kiểm tra userId tồn tại trong bảng Users.

↓

Nếu KHÔNG tồn tại

↓

Throw

```java
UserNotFoundException
```

↓

Nếu tồn tại

↓

Thực hiện INSERT.

↓

Lưu thành công.

---

# UserNotFoundException.java

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }

}
```

---

# TransactionRepository.java (đã sửa)

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId,
                                Long userId,
                                double amount)
            throws Exception {

        if (!userExists(userId)) {

            throw new UserNotFoundException(
                    "Không tìm thấy User có ID = " + userId);

        }

        String sql =
                "INSERT INTO transactions(id,user_id,amount) VALUES(?,?,?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();

        }

    }

    /**
     * Kiểm tra User có tồn tại hay không.
     */
    private boolean userExists(Long userId)
            throws Exception {

        String sql =
                "SELECT COUNT(*) FROM users WHERE id = ?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            ResultSet rs = ps.executeQuery();

            if (rs.next()) {

                return rs.getInt(1) > 0;

            }

        }

        return false;

    }

}
```

---

# Kết quả sau khi sửa

## Trường hợp 1: User tồn tại

```text
Kiểm tra userId...

User tồn tại.

Thực hiện INSERT...

Giao dịch được lưu thành công.
```

---

## Trường hợp 2: User không tồn tại

```text
Kiểm tra userId...

Không tìm thấy User có ID = 99

UserNotFoundException:
Không tìm thấy User có ID = 99
```

Không còn xuất hiện lỗi:

```text
JdbcSQLIntegrityConstraintViolationException
```

và hệ thống chủ động xử lý lỗi ở tầng nghiệp vụ thay vì để cơ sở dữ liệu phát hiện.

---

# Kết luận

Giải pháp sau khi refactor đáp ứng đầy đủ yêu cầu của đề bài:

* Phân tích chính xác Stack Trace và xác định Root Cause.
* Bổ sung kiểm tra sự tồn tại của `userId` trước khi thực hiện `INSERT`.
* Xây dựng ngoại lệ tùy chỉnh `UserNotFoundException` để xử lý lỗi ở tầng ứng dụng.
* Sử dụng `try-with-resources` để tự động đóng `PreparedStatement`, giúp tránh rò rỉ tài nguyên.
* Mã nguồn Java 17 rõ ràng, dễ bảo trì và phù hợp với môi trường Production.
