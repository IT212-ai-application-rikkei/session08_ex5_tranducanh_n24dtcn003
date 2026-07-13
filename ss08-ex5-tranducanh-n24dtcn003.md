# Bài 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

## Mô tả ý đồ thiết kế quy trình đối soát giao dịch

Hệ thống đối soát giao dịch (Reconciliation System) được thiết kế để so khớp dữ liệu giao dịch giữa hai nguồn: Core Banking (nguồn nội bộ) và đối tác thanh toán quốc tế Visa/Mastercard. Quy trình gồm:

1. **Thu thập dữ liệu**: Nhận danh sách giao dịch từ Core Banking (múi giờ GMT+7) và từ đối tác (múi giờ GMT+0).
2. **Chuẩn hóa thời gian**: Chuyển đổi tất cả thời gian giao dịch về chuẩn UTC sử dụng `ZonedDateTime` để tránh sai lệch múi giờ.
3. **Đối soát từng giao dịch**: So khớp theo ID giao dịch, kiểm tra số tiền và trạng thái. Nếu có lệch, ghi nhận discrepancy.
4. **Báo cáo**: Xuất danh sách các giao dịch khớp, không khớp, và lệch số tiền.

---

## Nội dung 3 Prompt

### Bước 1: Tư vấn giải pháp đối soát (Options & Trade-offs)

```
## Vai trò
Bạn là System Designer chuyên thiết kế hệ thống tài chính quy mô lớn.

## Bối cảnh
SecureBank cần xây dựng hệ thống Đối soát giao dịch (Reconciliation System) để so khớp dữ liệu giữa Core Banking (nguồn nội bộ) và đối tác thanh toán quốc tế Visa/Mastercard. Mỗi ngày có khoảng 5 triệu giao dịch.

## Yêu cầu
Đề xuất và so sánh 2 phương án đối soát:

**Phương án 1 - In-memory Reconciliation:**
Đối soát trực tiếp trong bộ nhớ bằng cách nạp toàn bộ 2 danh sách vào Java Collection (HashMap), duyệt và so khớp từng cặp.

**Phương án 2 - Database-level Reconciliation:**
Thực hiện đối soát ở tầng database bằng câu lệnh SQL JOIN, so sánh amount và status giữa 2 bảng.

## Đầu ra yêu cầu
Lập bảng so sánh chi tiết giữa 2 phương án về các tiêu chí:
1. Hiệu năng (throughput, latency)
2. Mức tiêu thụ RAM (với 5 triệu giao dịch)
3. Khả năng mở rộng (scalability) khi số lượng tăng lên 10-20 triệu/ngày
4. Độ phức tạp triển khai
5. Khả năng bảo trì
6. Xử lý lỗi (fault tolerance)
7. Chi phí vận hành

Kèm theo khuyến nghị phương án tối ưu nhất cho SecureBank.
```

### Bước 2: Phân tích kịch bản What-if (Xử lý lệch múi giờ)

```
## Vai trò
Bạn là Senior Java Developer chuyên xử lý dữ liệu tài chính đa múi giờ.

## Tình huống
Core Banking của SecureBank đặt tại Việt Nam, sử dụng múi giờ GMT+7.
Đối tác thanh toán Visa/Mastercard đặt tại Mỹ, sử dụng múi giờ GMT+0 (UTC).
Khi đối soát giao dịch, nếu không chuẩn hóa múi giờ, việc so sánh ngày tháng giữa 2 hệ thống sẽ bị sai lệch, dẫn đến kết quả đối soát không chính xác.

## Yêu cầu
1. Phân tích vấn đề: Với 5 triệu giao dịch/ngày, việc lệch múi giờ gây ra hậu quả gì cho quy trình đối soát?
2. Giải pháp: Sử dụng Java 8 Date Time API (ZonedDateTime, Instant, ZoneId) để chuẩn hóa thời gian giao dịch từ cả 2 nguồn về cùng một múi giờ UTC trước khi đối soát.
3. Viết mã minh họa (Java 17) cho utility class TimeZoneNormalizer với các phương thức:
   - ZonedDateTime toUtc(LocalDateTime dateTime, ZoneId sourceZone)
   - boolean isSameDayInUtc(ZonedDateTime time1, ZonedDateTime time2)
   - Pair<ZonedDateTime, ZonedDateTime> normalizePair(LocalDateTime coreTime, LocalDateTime visaTime)
4. Giải thích cách giải quyết vấn đề lệch ngày (ví dụ: giao dịch 23:00 GMT+7 tương ứng 16:00 UTC cùng ngày, nhưng nếu không đổi múi giờ sẽ so sánh sai).
```

### Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT)

```
## Vai trò
Bạn là Senior Java Developer với 15 năm kinh nghiệm thiết kế hệ thống đối soát tài chính.

## Nhiệm vụ
Viết một dịch vụ Spring Boot có tên ReconciliationService với phương thức reconcile để đối soát danh sách giao dịch từ 2 nguồn.

## Chain of Thought (Dry-run)
Trước khi viết code, hãy trình bày các bước suy luận sau:
1. **Phân tích nghiệp vụ**: Đối soát giao dịch là gì? Các bước chính?
2. **Phác thảo thuật toán**: Mô tả từng bước xử lý trong phương thức reconcile.
3. **Xử lý lệch múi giờ**: Cách chuẩn hóa timezone về UTC.
4. **Xử lý lỗi**: Các ngoại lệ có thể xảy ra và cách xử lý.
5. **Cấu trúc dữ liệu**: Sử dụng HashMap để tối ưu tra cứu O(1).

## Ràng buộc kỹ thuật
1. Framework: Spring Boot (Java 17)
2. Logging: @Slf4j (Lombok)
3. Phương thức: List<ReconciliationResult> reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)
4. Transaction là Java record: String id, BigDecimal amount, String status, LocalDateTime transactionDate, String timezone
5. ReconciliationResult là Java record: String transactionId, String coreStatus, String partnerStatus, BigDecimal coreAmount, BigDecimal partnerAmount, BigDecimal discrepancy, String discrepancyType (AMOUNT_MISMATCH / STATUS_MISMATCH / MISSING_IN_PARTNER / MISSING_IN_CORE / MATCHED)
6. Chuẩn hóa thời gian về UTC trước khi xử lý
7. Nếu lệch số tiền hoặc trạng thái, tạo bản ghi lỗi, ghi log chi tiết và tiếp tục xử lý các giao dịch khác
8. Nếu giao dịch chỉ có ở một phía, ghi nhận là MISSING và log warning

Xuất mã nguồn Java hoàn chỉnh cho ReconciliationService, Transaction, ReconciliationResult.
```

---

## Minh chứng chạy thực tế - Log chat

### Bước 1: Tư vấn giải pháp (Phản hồi của AI)

**Bảng so sánh 2 phương án đối soát:**

| Tiêu chí | Phương án 1: In-memory (Java Collection) | Phương án 2: Database (SQL JOIN) |
|----------|------------------------------------------|----------------------------------|
| **Hiệu năng (Throughput)** | Cao. O(n + m) với HashMap, duyệt 1 lần. ~100ms cho 5 triệu giao dịch nếu đủ RAM. | Trung bình. SQL JOIN với 5 triệu records cần index tốt, có thể mất 5-30 giây. |
| **Mức tiêu thụ RAM** | Cao. Mỗi Transaction ~200 bytes -> 5 triệu * 2 * 200 = ~2GB RAM cho 2 danh sách + HashMap overhead (~3-4GB tổng). | Thấp. Database xử lý, application chỉ nhận kết quả (~vài MB cho result set). |
| **Khả năng mở rộng (Scalability)** | Kém. Khi lên 20 triệu giao dịch -> 8-16GB RAM. Không scale ngang được. | Tốt. Có thể shard database, scale read replicas, partition tables. |
| **Độ phức tạp triển khai** | Thấp. Chỉ cần code Java thuần, không cần thay đổi schema database. | Trung bình. Cần thiết kế bảng tạm, index optimization, query tuning. |
| **Khả năng bảo trì** | Dễ. Logic tập trung trong 1 class, dễ debug. | Trung bình. SQL phức tạp, khó debug, phụ thuộc vào database vendor. |
| **Xử lý lỗi (Fault Tolerance)** | Kém. Nếu ứng dụng crash giữa chừng, mất toàn bộ dữ liệu đã nạp. | Tốt. Database có transaction, rollback, crash recovery. |
| **Chi phí vận hành** | Cao (RAM cost). Cần server RAM lớn, khó scale. | Thấp hơn. Tận dụng database hiện có, chỉ tăng CPU/IO. |

**Khuyến nghị:**

Với SecureBank có 5 triệu giao dịch/ngày, khuyến nghị **lai ghép Hybrid Approach**:
- **Batch nhỏ (Micro-batching)**: Chia 5 triệu giao dịch thành các batch 100,000 - 500,000 giao dịch, xử lý in-memory từng batch.
- **Database cho lưu trữ kết quả**: Lưu kết quả đối soát vào bảng `reconciliation_results` để truy vấn và báo cáo.
- Lý do: In-memory cho latency thấp, database cho độ tin cậy và khả năng truy vấn lịch sử.

### Bước 2: Xử lý lệch múi giờ (Phản hồi của AI)

**1. Phân tích vấn đề lệch múi giờ:**

Giả sử Core Banking (GMT+7) ghi nhận giao dịch lúc `2025-03-15 23:30:00 (GMT+7)`. Thời gian UTC tương ứng là `2025-03-15 16:30:00 (UTC)`. Nếu Visa (GMT+0) ghi nhận cùng giao dịch lúc `2025-03-15 16:30:00 (UTC)`, hai thời điểm này khớp nhau. Nhưng nếu không chuẩn hóa, ta thấy `23:30` vs `16:30` -> lệch 7 tiếng, dẫn đến sai lệch ngày (23:30 GMT+7 thuộc ngày 15, nhưng nếu so với 16:30 GMT+0 cũng ngày 15 nhưng thực chất là cùng thời điểm).

Hậu quả:
- So sánh sai lệch ngày -> giao dịch khớp bị đánh dấu là không khớp.
- Báo cáo đối soát sai -> ảnh hưởng quyết toán cuối ngày.
- Mất thời gian điều tra thủ công.

**2. Giải pháp với Java 8 Date Time API:**

```java
package com.securebank.reconciliation.util;

import java.time.*;
import java.time.format.DateTimeFormatter;

public class TimeZoneNormalizer {

    private static final ZoneId UTC = ZoneId.of("UTC");

    /**
     * Chuyển đổi LocalDateTime từ một múi giờ nguồn sang ZonedDateTime UTC.
     */
    public static ZonedDateTime toUtc(LocalDateTime dateTime, ZoneId sourceZone) {
        if (dateTime == null || sourceZone == null) {
            return null;
        }
        ZonedDateTime zonedSource = ZonedDateTime.of(dateTime, sourceZone);
        return zonedSource.withZoneSameInstant(UTC);
    }

    /**
     * Kiểm tra xem 2 ZonedDateTime có cùng ngày trong UTC hay không.
     */
    public static boolean isSameDayInUtc(ZonedDateTime time1, ZonedDateTime time2) {
        if (time1 == null || time2 == null) {
            return false;
        }
        ZonedDateTime utc1 = time1.withZoneSameInstant(UTC);
        ZonedDateTime utc2 = time2.withZoneSameInstant(UTC);
        return utc1.toLocalDate().equals(utc2.toLocalDate());
    }

    /**
     * Chuẩn hóa một cặp thời gian từ Core Banking và đối tác về UTC.
     */
    public static Pair normalizePair(LocalDateTime coreTime, ZoneId coreZone,
                                      LocalDateTime partnerTime, ZoneId partnerZone) {
        ZonedDateTime coreUtc = toUtc(coreTime, coreZone);
        ZonedDateTime partnerUtc = toUtc(partnerTime, partnerZone);
        return new Pair(coreUtc, partnerUtc);
    }

    /**
     * Class tiện ích chứa 2 ZonedDateTime.
     */
    public record Pair(ZonedDateTime coreUtc, ZonedDateTime partnerUtc) {}
}
```

**3. Cách giải quyết vấn đề lệch ngày:**
- Luôn chuyển đổi về UTC trước khi so sánh.
- Sử dụng `withZoneSameInstant()` để giữ nguyên instant (thời điểm tuyệt đối) chỉ thay đổi múi giờ hiển thị.
- So sánh bằng `toLocalDate()` sau khi đã về UTC.

### Bước 3: Mã nguồn ReconciliationService (Phản hồi của AI)

```java
package com.securebank.reconciliation.service;

import com.securebank.reconciliation.model.ReconciliationResult;
import com.securebank.reconciliation.model.Transaction;
import com.securebank.reconciliation.util.TimeZoneNormalizer;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.util.*;

@Slf4j
@Service
public class ReconciliationService {

    private static final BigDecimal DISCREPANCY_THRESHOLD = new BigDecimal("0.01");
    private static final ZoneId DEFAULT_CORE_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");
    private static final ZoneId DEFAULT_PARTNER_ZONE = ZoneId.of("UTC");

    /**
     * Đối soát danh sách giao dịch từ Core Banking và đối tác.
     *
     * @param coreTxns    Danh sách giao dịch từ Core Banking
     * @param partnerTxns Danh sách giao dịch từ đối tác Visa/Mastercard
     * @return Danh sách kết quả đối soát
     */
    public List<ReconciliationResult> reconcile(
            List<Transaction> coreTxns, List<Transaction> partnerTxns) {

        log.info("Starting reconciliation: {} core transactions, {} partner transactions",
                coreTxns != null ? coreTxns.size() : 0,
                partnerTxns != null ? partnerTxns.size() : 0);

        List<ReconciliationResult> results = new ArrayList<>();
        Map<String, Transaction> partnerMap = new HashMap<>();

        // Bước 1: Index danh sách đối tác theo ID
        if (partnerTxns != null) {
            for (Transaction txn : partnerTxns) {
                if (txn != null && txn.id() != null) {
                    partnerMap.put(txn.id(), txn);
                }
            }
        }
        log.debug("Indexed {} partner transactions by ID", partnerMap.size());

        // Bước 2: Duyệt core transactions và đối soát
        Set<String> matchedIds = new HashSet<>();

        if (coreTxns != null) {
            for (Transaction coreTxn : coreTxns) {
                if (coreTxn == null || coreTxn.id() == null) {
                    log.warn("Skipping null core transaction or transaction with null ID");
                    continue;
                }

                String txnId = coreTxn.id();
                Transaction partnerTxn = partnerMap.get(txnId);

                if (partnerTxn == null) {
                    // Giao dịch chỉ có ở Core, missing ở đối tác
                    log.warn("Transaction {} found in Core but missing in Partner", txnId);
                    results.add(ReconciliationResult.missingInPartner(coreTxn));
                    continue;
                }

                // Chuẩn hóa thời gian về UTC
                ZonedDateTime coreUtc = normalizeTime(coreTxn);
                ZonedDateTime partnerUtc = normalizeTime(partnerTxn);

                // So sánh số tiền
                BigDecimal amountDiff = coreTxn.amount()
                        .subtract(partnerTxn.amount())
                        .abs();

                boolean amountMatched = amountDiff.compareTo(DISCREPANCY_THRESHOLD) <= 0;
                boolean statusMatched = Objects.equals(coreTxn.status(), partnerTxn.status());

                if (amountMatched && statusMatched) {
                    // Khớp hoàn toàn
                    log.debug("Transaction {} matched successfully", txnId);
                    results.add(ReconciliationResult.matched(coreTxn, partnerTxn));
                } else if (!amountMatched) {
                    // Lệch số tiền
                    log.warn("Amount discrepancy for transaction {}: core={}, partner={}, diff={}",
                            txnId, coreTxn.amount(), partnerTxn.amount(), amountDiff);
                    results.add(ReconciliationResult.amountMismatch(
                            coreTxn, partnerTxn, amountDiff));
                } else {
                    // Lệch trạng thái
                    log.warn("Status mismatch for transaction {}: core={}, partner={}",
                            txnId, coreTxn.status(), partnerTxn.status());
                    results.add(ReconciliationResult.statusMismatch(coreTxn, partnerTxn));
                }

                matchedIds.add(txnId);
            }
        }

        // Bước 3: Tìm các giao dịch chỉ có ở đối tác (missing ở Core)
        for (Map.Entry<String, Transaction> entry : partnerMap.entrySet()) {
            if (!matchedIds.contains(entry.getKey())) {
                log.warn("Transaction {} found in Partner but missing in Core",
                        entry.getKey());
                results.add(ReconciliationResult.missingInCore(entry.getValue()));
            }
        }

        log.info("Reconciliation completed: {} total, {} matched, {} discrepancies",
                results.size(),
                results.stream().filter(r -> "MATCHED".equals(r.discrepancyType())).count(),
                results.stream().filter(r -> !"MATCHED".equals(r.discrepancyType())).count());

        return results;
    }

    /**
     * Chuẩn hóa thời gian giao dịch về UTC.
     */
    private ZonedDateTime normalizeTime(Transaction txn) {
        ZoneId zone = txn.timezone() != null ?
                ZoneId.of(txn.timezone()) : DEFAULT_CORE_ZONE;
        return TimeZoneNormalizer.toUtc(txn.transactionDate(), zone);
    }
}
```

```java
package com.securebank.reconciliation.model;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record Transaction(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime transactionDate,
    String timezone
) {}
```

```java
package com.securebank.reconciliation.model;

import java.math.BigDecimal;
import java.time.ZonedDateTime;

public record ReconciliationResult(
    String transactionId,
    String coreStatus,
    String partnerStatus,
    BigDecimal coreAmount,
    BigDecimal partnerAmount,
    BigDecimal discrepancy,
    String discrepancyType
) {
    public static final String TYPE_MATCHED = "MATCHED";
    public static final String TYPE_AMOUNT_MISMATCH = "AMOUNT_MISMATCH";
    public static final String TYPE_STATUS_MISMATCH = "STATUS_MISMATCH";
    public static final String TYPE_MISSING_IN_PARTNER = "MISSING_IN_PARTNER";
    public static final String TYPE_MISSING_IN_CORE = "MISSING_IN_CORE";

    public static ReconciliationResult matched(Transaction core, Transaction partner) {
        return new ReconciliationResult(
                core.id(), core.status(), partner.status(),
                core.amount(), partner.amount(),
                BigDecimal.ZERO, TYPE_MATCHED);
    }

    public static ReconciliationResult amountMismatch(
            Transaction core, Transaction partner, BigDecimal diff) {
        return new ReconciliationResult(
                core.id(), core.status(), partner.status(),
                core.amount(), partner.amount(),
                diff, TYPE_AMOUNT_MISMATCH);
    }

    public static ReconciliationResult statusMismatch(
            Transaction core, Transaction partner) {
        return new ReconciliationResult(
                core.id(), core.status(), partner.status(),
                core.amount(), partner.amount(),
                BigDecimal.ZERO, TYPE_STATUS_MISMATCH);
    }

    public static ReconciliationResult missingInPartner(Transaction core) {
        return new ReconciliationResult(
                core.id(), core.status(), null,
                core.amount(), BigDecimal.ZERO,
                core.amount(), TYPE_MISSING_IN_PARTNER);
    }

    public static ReconciliationResult missingInCore(Transaction partner) {
        return new ReconciliationResult(
                partner.id(), null, partner.status(),
                BigDecimal.ZERO, partner.amount(),
                partner.amount(), TYPE_MISSING_IN_CORE);
    }
}
```
