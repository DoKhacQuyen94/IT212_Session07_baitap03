# SS07_HW03 - Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc mã nguồn cũ - Clean Code)

## Bài 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

### 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Mã nguồn gốc có nhiều vi phạm nghiêm trọng về Clean Code và thiết kế:

1. Tên biến không rõ nghĩa

- `f`, `out`, `r`, `l`, `p`, `t`, `list`, `temp` là các tên viết tắt khó hiểu.
- Vi phạm quy ước CamelCase và làm giảm khả năng đọc.

2. Vòng lặp và điều kiện lồng nhau sâu

- `while` lồng với nhiều `if` làm logic khó theo dõi.
- Khó kiểm tra, bảo trì và mở rộng.

3. Vi phạm SRP (Single Responsibility Principle)

- Lớp `ReportGenerator` vừa đọc file, vừa parse dữ liệu, vừa tính toán, vừa ghi file.
- Đây là một lớp làm quá nhiều việc và khó kiểm thử.

4. Hardcode dữ liệu

- Đường dẫn file và cấu trúc dữ liệu được hardcode trực tiếp trong logic.
- Khó thay đổi khi môi trường hoặc format dữ liệu khác nhau.

5. Thiếu xử lý ngoại lệ an toàn

- Không xử lý `IOException` và `NumberFormatException` một cách rõ ràng.
- Một dòng lỗi có thể làm toàn bộ luồng sập.

6. Thiếu logging

- Dùng `System.out.println()` thay vì logging có cấu hình và ngữ cảnh.
- Không đủ thông tin để debug hoặc theo dõi hệ thống.

7. Thiếu tính robust

- Không kiểm tra chuỗi rỗng, null, dòng dữ liệu sai format.
- Dễ phá vỡ khi dữ liệu đầu vào không đúng chuẩn.

---

### 2. Chuỗi Prompt cải tiến đầu ra nâng cao (Refinement Chain) gồm 3 vòng

#### Vòng 1 - Robustness

Prompt:

> Hãy refactor đoạn mã Java sau theo hướng tăng tính robustness. Mục tiêu là giữ nguyên chức năng nhưng làm cho code an toàn hơn khi xử lý dữ liệu đầu vào không hợp lệ. Yêu cầu:
>
> - Kiểm tra null và chuỗi rỗng trước khi đọc file.
> - Xử lý `IOException` và `NumberFormatException` một cách an toàn, bỏ qua dòng lỗi không hợp lệ mà không làm sập toàn bộ quá trình.
> - Không dùng các tên biến viết tắt; đổi tên biến theo quy ước CamelCase.
> - Giữ nguyên logic nghiệp vụ cơ bản: đọc file CSV, lọc các order có trạng thái COMPLETED, tính tổng tiền cho các order có amount > 100, và xuất danh sách order ID.
> - Trả về mã Java hoàn chỉnh, dễ đọc và có thể chạy được.

#### Vòng 2 - Clean Code & SRP

Prompt:

> Hãy tiếp tục refactor mã Java ở vòng 1 theo hướng Clean Code và SRP. Yêu cầu:
>
> - Tách lớp `ReportGenerator` thành các phương thức hoặc lớp riêng biệt, mỗi thành phần chỉ đảm nhận một trách nhiệm duy nhất.
> - Phân chia thành các phần: đọc file, xử lý dữ liệu, ghi file.
> - Đổi tên biến và phương thức cho rõ nghĩa, dễ hiểu.
> - Tránh các vòng lặp và điều kiện lồng nhau sâu; ưu tiên code rõ ràng, dễ bảo trì.
> - Giữ nguyên chức năng kinh doanh ban đầu nhưng triển khai theo thiết kế sạch hơn.
> - Trả về mã Java hoàn chỉnh với cấu trúc lớp hợp lý.

#### Vòng 3 - Logging & Context Tuning

Prompt:

> Hãy tiếp tục cải tiến mã Java từ vòng 2 theo hướng doanh nghiệp. Yêu cầu:
>
> - Tích hợp Lombok và `@Slf4j` để thay thế toàn bộ `System.out.println()` bằng logging có ngữ cảnh.
> - Trích xuất các giá trị hardcode như đường dẫn file, tên file đầu ra, trạng thái order và ngưỡng amount ra ngoài cấu hình hoặc truyền qua tham số.
> - Giữ nguyên nguyên tắc Clean Code, SRP và tính robust.
> - Thêm logging khi bắt đầu xử lý, khi bỏ qua dòng lỗi, khi ghi file hoàn tất và khi có lỗi nghiêm trọng.
> - Trả về mã Java hoàn chỉnh, có thể dùng trong dự án thực tế.

---

### 3. Mã nguồn Java hoàn chỉnh sau tối ưu do AI sinh ra

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

import lombok.extern.slf4j.Slf4j;

@Slf4j
public class ReportGenerator {

    private final String completedStatus;
    private final double minimumAmount;

    public ReportGenerator(String completedStatus, double minimumAmount) {
        this.completedStatus = completedStatus;
        this.minimumAmount = minimumAmount;
    }

    public void generateReport(String inputFilePath, String outputFilePath) {
        if (inputFilePath == null || inputFilePath.isBlank()) {
            throw new IllegalArgumentException("Input file path must not be null or empty");
        }

        if (outputFilePath == null || outputFilePath.isBlank()) {
            throw new IllegalArgumentException("Output file path must not be null or empty");
        }

        List<String> completedOrderIds = new ArrayList<>();
        double totalAmount = 0.0;

        log.info("Starting report generation from {}", inputFilePath);

        try (BufferedReader reader = Files.newBufferedReader(Path.of(inputFilePath))) {
            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;

                if (line.isBlank()) {
                    continue;
                }

                try {
                    OrderRecord orderRecord = parseOrderRecord(line);
                    if (isEligibleOrder(orderRecord)) {
                        totalAmount += orderRecord.amount();
                        completedOrderIds.add(orderRecord.orderId());
                    }
                } catch (NumberFormatException exception) {
                    log.warn("Skipping invalid number at line {}: {}", lineNumber, line, exception);
                }
            }
        } catch (IOException exception) {
            log.error("Failed to read input file {}", inputFilePath, exception);
            throw new IllegalStateException("Unable to read report input file", exception);
        }

        writeReport(outputFilePath, totalAmount, completedOrderIds);
        log.info("Report generation completed successfully for {}", inputFilePath);
    }

    private OrderRecord parseOrderRecord(String line) {
        String[] parts = line.split(",");
        if (parts.length < 3) {
            throw new IllegalArgumentException("Invalid row format: " + line);
        }

        String orderId = parts[0].trim();
        double amount = Double.parseDouble(parts[1].trim());
        String status = parts[2].trim();

        return new OrderRecord(orderId, amount, status);
    }

    private boolean isEligibleOrder(OrderRecord orderRecord) {
        return completedStatus.equals(orderRecord.status()) && orderRecord.amount() > minimumAmount;
    }

    private void writeReport(String outputFilePath, double totalAmount, List<String> completedOrderIds) {
        try (BufferedWriter writer = Files.newBufferedWriter(Path.of(outputFilePath))) {
            writer.write("Total: " + totalAmount);
            writer.newLine();

            for (String orderId : completedOrderIds) {
                writer.write("Order ID: " + orderId);
                writer.newLine();
            }
        } catch (IOException exception) {
            log.error("Failed to write output file {}", outputFilePath, exception);
            throw new IllegalStateException("Unable to write report output file", exception);
        }
    }

    private record OrderRecord(String orderId, double amount, String status) {
    }
}
```

### Ví dụ sử dụng

```java
public class Main {
    public static void main(String[] args) {
        ReportGenerator reportGenerator = new ReportGenerator("COMPLETED", 100.0);
        reportGenerator.generateReport("orders.csv", "report.txt");
    }
}
```

---

### 4. Kết luận

Chuỗi prompt 3 vòng giúp AI hiểu rõ mục tiêu cải tiến từ mức độ robustness, tiếp đến Clean Code/SRP, rồi đến logging và cấu hình hóa. Nhờ đó, đoạn mã cũ được refactor thành phiên bản dễ đọc, dễ bảo trì, dễ kiểm thử và gần với chuẩn doanh nghiệp hơn.
