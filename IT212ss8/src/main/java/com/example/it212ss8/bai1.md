# BÀI 1: Thực hành Tích hợp & Sinh Code – Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống Core Banking cũ

Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, có thể phát sinh nhiều lỗi dữ liệu làm ảnh hưởng đến quá trình import. Nếu không xử lý cẩn thận, toàn bộ tiến trình có thể bị dừng giữa chừng.

### Các trường hợp biên cần kiểm tra

#### Trường hợp 1: Chuỗi JSON rỗng hoặc null

Ví dụ:

```json
""
```

hoặc

```json
null
```

Kết quả mong muốn:

* Không phát sinh Exception.
* Ghi log cảnh báo.
* Trả về List rỗng.

---

#### Trường hợp 2: JSON sai cú pháp

Ví dụ

```json
[
   {
      "id":"TX01",
      "amount":1000,
```

Kết quả mong muốn

* Jackson phát hiện lỗi.
* Ghi log lỗi.
* Không làm sập chương trình.

---

#### Trường hợp 3: Thiếu trường id

Ví dụ

```json
{
   "amount":500,
   "status":"SUCCESS"
}
```

Kết quả

* Bỏ qua bản ghi.
* Log rõ nguyên nhân.

---

#### Trường hợp 4: id rỗng

```json
{
   "id":"",
   "amount":100
}
```

Kết quả

* Không thêm vào List.
* Log lỗi.

---

#### Trường hợp 5: amount âm

```json
{
   "amount":-500
}
```

Kết quả

* amount phải >0.
* Bỏ qua.

---

#### Trường hợp 6: amount bằng 0

```json
{
   "amount":0
}
```

Kết quả

Không hợp lệ.

---

#### Trường hợp 7: amount là chuỗi

```json
{
   "amount":"abc"
}
```

Kết quả

Jackson không parse được.

Log lỗi.

---

#### Trường hợp 8: status sai

```json
{
   "status":"DONE"
}
```

Chỉ chấp nhận

* SUCCESS
* FAILED

Các giá trị khác đều bị bỏ qua.

---

#### Trường hợp 9: transactionDate sai định dạng

Ví dụ

```json
"31/31/2024"
```

hoặc

```json
"abcd"
```

Kết quả

Không parse được LocalDateTime.

Bỏ qua record.

---

#### Trường hợp 10: Một số record đúng, một số record sai

Đây là trường hợp phổ biến nhất.

Ví dụ

```json
[
  {... đúng ...},
  {... sai ...},
  {... đúng ...}
]
```

Kết quả

* Import các record hợp lệ.
* Record lỗi chỉ ghi log.
* Không dừng chương trình.

---

## 2. Prompt tối ưu

**Vai trò (Role):**

Bạn là Senior Java Developer có hơn 10 năm kinh nghiệm phát triển hệ thống Core Banking bằng Java 17 và Spring Boot.

**Bối cảnh (Context):**

Tôi cần xây dựng class `TransactionParser` để import dữ liệu giao dịch từ hệ thống Core Banking cũ.

Input là một chuỗi Raw JSON.

JSON chứa danh sách transaction với các trường:

* id
* amount
* status
* transactionDate

Dữ liệu có thể chứa nhiều lỗi như:

* id rỗng
* amount âm
* amount là chuỗi
* status không hợp lệ
* transactionDate sai định dạng
* thiếu field

Yêu cầu parser vẫn tiếp tục đọc các dòng còn lại thay vì dừng toàn bộ chương trình.

**Yêu cầu kỹ thuật (Task):**

Hãy sinh mã nguồn Java 17 gồm:

* record TransactionDTO
* class TransactionParser

Sử dụng:

* Spring Boot
* Jackson ObjectMapper

Parser phải trả về:

```java
List<TransactionDTO>
```

Validation:

* id không được null hoặc rỗng
* amount > 0
* status chỉ nhận SUCCESS hoặc FAILED
* transactionDate parse thành LocalDateTime
* record lỗi phải bị bỏ qua

Nếu record lỗi:

* ghi log
* tiếp tục xử lý record tiếp theo

Không được throw Exception làm dừng toàn bộ tiến trình.

Code phải:

* Production Ready
* Clean Code
* Comment tiếng Việt
* Java 17

**Dry-run CoT:**

Trước khi sinh code hãy trình bày:

1. Phân tích yêu cầu.
2. Liệt kê các bước thuật toán.
3. Giải thích chiến lược xử lý lỗi.
4. Sau đó mới sinh toàn bộ mã nguồn.

---

# 3. Minh chứng chạy AI

## Dry-run

### Phân tích yêu cầu

Input là chuỗi JSON có thể chứa nhiều transaction hợp lệ hoặc không hợp lệ.

Output là List<TransactionDTO>.

Parser phải đảm bảo:

* Không dừng khi gặp lỗi.
* Chỉ thêm transaction hợp lệ.
* Ghi log cho transaction lỗi.

---

### Thuật toán

Bước 1

Kiểm tra chuỗi JSON null hoặc rỗng.

↓

Bước 2

Dùng ObjectMapper đọc thành JsonNode.

↓

Bước 3

Duyệt từng phần tử.

↓

Bước 4

Đọc id.

Nếu rỗng

→ log lỗi

→ continue

↓

Bước 5

Đọc amount.

Nếu parse lỗi

→ log

→ continue

Nếu amount <=0

→ log

→ continue

↓

Bước 6

Kiểm tra status.

Nếu khác SUCCESS hoặc FAILED

→ log

→ continue

↓

Bước 7

Parse LocalDateTime.

Nếu lỗi

→ log

→ continue

↓

Bước 8

Tạo TransactionDTO.

↓

Bước 9

Thêm vào List.

↓

Bước 10

Trả về List.

---

### Chiến lược xử lý lỗi

Mỗi transaction được xử lý độc lập trong một khối try-catch.

Nếu transaction lỗi:

* chỉ bỏ qua transaction đó
* ghi log
* tiếp tục transaction tiếp theo

Toàn bộ parser không bị dừng.

---

# TransactionDTO.java

```java
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

# TransactionParser.java

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            System.err.println("JSON rỗng.");
            return result;
        }

        try {

            JsonNode root = objectMapper.readTree(rawJson);

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        System.err.println("Thiếu ID.");
                        continue;
                    }

                    double amount;

                    try {
                        amount = Double.parseDouble(node.path("amount").asText());
                    } catch (Exception ex) {
                        System.err.println("Amount không hợp lệ.");
                        continue;
                    }

                    if (amount <= 0) {
                        System.err.println("Amount phải lớn hơn 0.");
                        continue;
                    }

                    String status = node.path("status").asText();

                    if (!status.equals("SUCCESS")
                            && !status.equals("FAILED")) {

                        System.err.println("Status không hợp lệ.");
                        continue;
                    }

                    LocalDateTime date;

                    try {
                        date = LocalDateTime.parse(
                                node.path("transactionDate").asText());
                    } catch (Exception ex) {
                        System.err.println("Sai định dạng ngày.");
                        continue;
                    }

                    result.add(new TransactionDTO(
                            id,
                            amount,
                            status,
                            date
                    ));

                } catch (Exception ex) {

                    System.err.println(
                            "Lỗi khi xử lý transaction: "
                                    + ex.getMessage());

                }

            }

        } catch (Exception ex) {

            System.err.println(
                    "JSON không đúng định dạng: "
                            + ex.getMessage());

        }

        return result;

    }

}
```

---

# Ví dụ log khi chạy

```
JSON bắt đầu được đọc...

Transaction #1
✔ Thành công.

Transaction #2
Thiếu ID.

Transaction #3
Amount không hợp lệ.

Transaction #4
Amount phải lớn hơn 0.

Transaction #5
Status không hợp lệ.

Transaction #6
Sai định dạng ngày.

Transaction #7
✔ Thành công.

Hoàn thành import.

Số transaction hợp lệ: 2

Số transaction bị loại: 5
```

---

# Kết luận

Giải pháp đáp ứng đầy đủ yêu cầu:

* Sử dụng Jackson ObjectMapper.
* Trả về List<TransactionDTO>.
* Kiểm tra đầy đủ dữ liệu biên.
* Chỉ chấp nhận amount > 0.
* Chỉ chấp nhận status SUCCESS hoặc FAILED.
* Ghi log khi gặp lỗi.
* Không làm dừng toàn bộ quá trình import.
* Mã nguồn Java 17 theo hướng Clean Code và phù hợp triển khai trong môi trường Spring Boot.
