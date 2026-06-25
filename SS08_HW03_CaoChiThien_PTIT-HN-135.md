# 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

Đoạn code gốc tuy chạy được nhưng vi phạm khá nhiều nguyên tắc Clean Code và Production Code.

### 1. Tên hàm và biến không có ý nghĩa

```java
public double calc(List<Account> list, String branch, boolean activeOnly)
```

Các tên:

* `calc`
* `list`
* `a`

quá ngắn và không thể hiện rõ ý nghĩa nghiệp vụ.

Nên đổi thành:

```java
calculateTotalBalance(...)
accounts
account
```

---

### 2. Deep Nested If (If lồng nhau quá sâu)

Đoạn mã có tới 5 tầng if:

```java
if (list != null)
    if (a != null)
        if (a.getBranch().equals(branch))
            if (activeOnly)
                if (a.getStatus().equals("ACTIVE"))
```

Đây là dấu hiệu kinh điển của:

* Arrow Code
* Cyclomatic Complexity cao
* Khó bảo trì

---

### 3. Null Safety kém

```java
a.getBranch().equals(branch)
```

Nếu:

```java
a.getBranch() == null
```

sẽ phát sinh:

```java
NullPointerException
```

---

### 4. Hard-coded String

```java
"ACTIVE"
```

Magic String xuất hiện trực tiếp trong code.

Nên thay bằng:

```java
private static final String ACTIVE_STATUS = "ACTIVE";
```

hoặc Enum.

---

### 5. Không Logging

Không có:

```java
log.info(...)
log.warn(...)
log.error(...)
```

=> Khó truy vết khi tính toán sai.

---

### 6. Không tận dụng Java 17

Đang sử dụng:

```java
for(...)
```

thay vì:

```java
Stream API
```

giúp code ngắn gọn và biểu đạt ý định tốt hơn.

---

### 7. Không thể hiện ngữ cảnh Spring Boot

Nếu đây là Service đọc dữ liệu:

```java
@Transactional(readOnly = true)
```

nên được bổ sung.

---

# 2. Refinement Chain gồm 3 vòng

## Vòng 1 – Robustness & Clean Code

Bạn là Senior Java Developer và Clean Code Reviewer.

Hãy refactor đoạn code dưới đây theo các nguyên tắc Clean Code.

Yêu cầu:

1. Đổi tên class, method và biến theo tên nghiệp vụ rõ ràng.
2. Loại bỏ cấu trúc if-else lồng nhau bằng Guard Clauses hoặc Return Early.
3. Giảm Cyclomatic Complexity.
4. Tăng khả năng đọc hiểu của code.
5. Không thay đổi hành vi nghiệp vụ hiện tại.
6. Giải thích các thay đổi trước khi xuất code.

[ĐÍNH KÈM MÃ NGUỒN GỐC]

---

## Vòng 2 – Maintainability & OOP

Tiếp tục cải tiến phiên bản đã refactor ở vòng trước.

Yêu cầu:

1. Chuyển toàn bộ logic xử lý sang Java 17 Stream API.
2. Tận dụng filter(), mapToDouble(), sum().
3. Loại bỏ các vòng lặp for truyền thống nếu có thể.
4. Nếu class hoạt động trong Spring Boot Service Layer:

   * thêm @Service
   * thêm @Transactional(readOnly = true)
5. Hạn chế Magic String.
6. Giải thích lợi ích về Maintainability trước khi sinh code.

---

## Vòng 3 – Logging & Context Tuning

Tiếp tục cải tiến phiên bản ở vòng 2 để đạt chuẩn Production-ready.

Yêu cầu:

1. Sử dụng Lombok @Slf4j.
2. Log số lượng account được duyệt.
3. Log tổng số dư cuối cùng bằng log.info.
4. Log cảnh báo khi danh sách account null hoặc rỗng.
5. Bổ sung xử lý Null Safety.
6. Sử dụng Java 17.
7. Áp dụng Clean Code và Best Practices của Spring Boot.
8. Xuất ra phiên bản cuối cùng hoàn chỉnh kèm giải thích các cải tiến.

---

# 3. Minh chứng chạy thực tế (Phản hồi AI ở vòng cuối)

### Phân tích cải tiến

```text
1. Loại bỏ hoàn toàn Deep Nested If.
2. Chuyển sang Stream API.
3. Bổ sung @Transactional(readOnly = true).
4. Sử dụng Lombok @Slf4j.
5. Tăng Null Safety.
6. Bổ sung Logging phục vụ vận hành Production.
7. Thay Magic String bằng constant.
```

### Mã nguồn hoàn chỉnh

```java
package com.securebank.ledger;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    public double calculateTotalBalance(
            List<Account> accounts,
            String branchCode,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {

            log.warn(
                    "Account list is null or empty for branch {}",
                    branchCode
            );

            return 0.0;
        }

        long processedAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .count();

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account ->
                        branchCode != null
                                && branchCode.equals(account.getBranch()))
                .filter(account -> account.getBalance() > 0)
                .filter(account ->
                        !activeOnly
                                || ACTIVE_STATUS.equals(account.getStatus()))
                .mapToDouble(Account::getBalance)
                .sum();

        log.info(
                "Processed accounts: {}",
                processedAccounts
        );

        log.info(
                "Calculated total balance for branch {} = {}",
                branchCode,
                totalBalance
        );

        return totalBalance;
    }
}
```

### Ví dụ Log Runtime

```text
INFO  LedgerBalanceCalculator
Processed accounts: 150

INFO  LedgerBalanceCalculator
Calculated total balance for branch HN01 = 1250000.50
```

### Kết quả cuối cùng

Phiên bản sau vòng 3 đã đáp ứng đầy đủ:

* ✅ Clean Code
* ✅ Guard Clauses
* ✅ Java 17 Stream API
* ✅ Spring Boot Ready
* ✅ `@Transactional(readOnly = true)`
* ✅ Lombok `@Slf4j`
* ✅ Logging vận hành Production
* ✅ Null Safety
* ✅ Dễ mở rộng và bảo trì lâu dài trong môi trường doanh nghiệp.
