# Bài 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã `ReportGenerator` vi phạm nghiêm trọng các nguyên tắc thiết kế và Clean Code như sau:
1. **Vi phạm SRP (Single Responsibility Principle):** Lớp `ReportGenerator` và phương thức `gen` đang ôm đồm quá nhiều việc: đọc file đầu vào (I/O), chứa logic tính toán nghiệp vụ (lọc đơn hàng COMPLETED, tính tổng tiền > 100) và ghi file đầu ra (I/O).
2. **Đặt tên biến quá ngắn, không rõ nghĩa:** Các biến `f`, `out`, `r`, `l`, `t`, `p`, `w`, `amt` hoàn toàn vô nghĩa đối với người đọc, gây khó khăn cho việc bảo trì. Không tuân thủ chuẩn CamelCase rõ ràng cho các đối tượng nghiệp vụ.
3. **Hardcode:** Các chỉ số mảng như `p[2]`, `p[1]`, `p[0]` và giá trị chuỗi `"COMPLETED"`, số `100` bị hardcode trực tiếp vào logic, làm giảm tính linh hoạt.
4. **Cấu trúc điều kiện lồng nhau sâu (Arrow Anti-Pattern):** Vòng lặp `while` kết hợp với 2 lệnh `if` lồng nhau tạo ra độ sâu không cần thiết, làm code khó đọc.
5. **Thiếu kiểm duyệt dữ liệu biên và xử lý ngoại lệ:** Không kiểm tra `null` hay rỗng đối với dữ liệu từ file. Hàm ném thẳng `Exception` (`throws Exception`) thay vì xử lý cụ thể. Nếu `Double.parseDouble(p[1])` gặp lỗi định dạng, toàn bộ chương trình sẽ sập (Crash).
6. **Thiếu cơ chế Logging chuẩn:** Sử dụng `System.out.println` để ghi log là không phù hợp trong các ứng dụng doanh nghiệp vì không phân mức độ (INFO, ERROR) và không ghi ra file log được.
7. **Quản lý tài nguyên kém:** Dùng `.close()` thủ công thay vì sử dụng cấu trúc `try-with-resources` của Java (từ Java 7), dễ dẫn đến rò rỉ bộ nhớ (Memory Leak) nếu có lỗi xảy ra trước khi đóng file.

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain)

**Vòng 1 (Robustness - Tăng cường tính mạnh mẽ):**
```text
Dưới đây là một lớp Java cũ (ReportGenerator) dùng để xử lý đơn hàng. Hãy tái cấu trúc (refactor) đoạn mã này để tăng cường độ an toàn và mạnh mẽ (Robustness) bằng cách:
1. Sử dụng khối try-with-resources để tự động quản lý đóng/mở file an toàn.
2. Bổ sung kiểm tra dữ liệu dòng đọc được (null, rỗng, số lượng phần tử sau khi split).
3. Bắt và xử lý các ngoại lệ cụ thể: IOException khi làm việc với file, và NumberFormatException khi parse dữ liệu số (bỏ qua dòng dữ liệu bị lỗi, ghi log cảnh báo và tiếp tục chạy thay vì làm sập toàn bộ luồng).
Mã nguồn: [Dán mã nguồn ban đầu vào đây]
```

**Vòng 2 (Clean Code & SRP - Tối ưu thiết kế):**
```text
Tuyệt vời. Dựa trên kết quả của Vòng 1, tiếp tục tối ưu hóa theo các tiêu chuẩn Clean Code và SRP (Single Responsibility Principle):
1. Tách lớp ReportGenerator hiện tại bằng cách chiết xuất (Extract Method) thành 3 phương thức con rõ ràng: đọc dữ liệu đầu vào (readOrders), xử lý logic tính toán và lọc (processOrders), và ghi báo cáo đầu ra (writeReport). 
2. Đổi tên tất cả các biến viết tắt (f, out, r, l, t, p, amt) thành các tên biến mang ngữ nghĩa rõ ràng, tuân thủ quy tắc CamelCase (ví dụ: inputFile, outputFilePath, reader, line, totalAmount, parts, amount).
3. Đảo ngược điều kiện if (Sử dụng Guard Clauses) để loại bỏ các khối if-else lồng nhau sâu.
```

**Vòng 3 (Logging & Context Tuning - Cấu hình và Ghi vết):**
```text
Rất tốt. Bây giờ là bước hoàn thiện cuối cùng (Vòng 3):
1. Tích hợp thư viện Lombok bằng cách thêm annotation @Slf4j trên đầu lớp và thay thế toàn bộ lệnh System.out.println() bằng log.info() hoặc log.error() tương ứng.
2. Trích xuất các tham số bị hardcode (như trạng thái "COMPLETED" và ngưỡng tiền 100) ra thành các hằng số (constants) hoặc tham số truyền vào hàm để tăng tính linh hoạt và dễ bảo trì.
3. Trả về mã nguồn Java hoàn chỉnh cuối cùng.
```

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu (Do AI sinh ra sau 3 vòng)

```java
import lombok.extern.slf4j.Slf4j;
import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private static final String STATUS_COMPLETED = "COMPLETED";
    private static final double MIN_AMOUNT_THRESHOLD = 100.0;

    // Lớp nội bộ để biểu diễn dữ liệu đã xử lý
    private static class ProcessedReport {
        double totalAmount;
        List<String> orderIds;

        ProcessedReport() {
            this.totalAmount = 0.0;
            this.orderIds = new ArrayList<>();
        }
    }

    // Phương thức chính điều phối (Facade)
    public void generateReport(String inputFilePath, String outputFilePath) {
        log.info("Starting report generation for file: {}", inputFilePath);
        
        List<String[]> rawOrders = readOrders(inputFilePath);
        if (rawOrders.isEmpty()) {
            log.warn("No data found or file could not be read: {}", inputFilePath);
            return;
        }

        ProcessedReport report = processOrders(rawOrders);
        writeReport(outputFilePath, report);
        
        log.info("Done processing. Report saved to: {}", outputFilePath);
    }

    // Nhiệm vụ 1: Đọc file an toàn
    private List<String[]> readOrders(String inputFilePath) {
        List<String[]> orders = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                if (line.trim().isEmpty()) {
                    continue;
                }
                String[] parts = line.split(",");
                if (parts.length < 3) {
                    log.warn("Invalid line format (skipping): {}", line);
                    continue;
                }
                orders.add(parts);
            }
        } catch (IOException e) {
            log.error("Error reading input file: {}", inputFilePath, e);
        }
        return orders;
    }

    // Nhiệm vụ 2: Xử lý logic và tính toán
    private ProcessedReport processOrders(List<String[]> rawOrders) {
        ProcessedReport report = new ProcessedReport();

        for (String[] parts : rawOrders) {
            String orderId = parts[0].trim();
            String amountStr = parts[1].trim();
            String status = parts[2].trim();

            // Guard clause: Bỏ qua nếu không phải đơn hoàn thành
            if (!STATUS_COMPLETED.equalsIgnoreCase(status)) {
                continue;
            }

            try {
                double amount = Double.parseDouble(amountStr);
                
                // Guard clause: Bỏ qua nếu không đạt ngưỡng
                if (amount <= MIN_AMOUNT_THRESHOLD) {
                    continue;
                }

                report.totalAmount += amount;
                report.orderIds.add(orderId);
                
            } catch (NumberFormatException e) {
                log.warn("Invalid number format for amount '{}' in order ID: {}. Skipping record.", amountStr, orderId);
            }
        }
        
        return report;
    }

    // Nhiệm vụ 3: Ghi file an toàn
    private void writeReport(String outputFilePath, ProcessedReport report) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
            writer.println("Total: " + report.totalAmount);
            for (String orderId : report.orderIds) {
                writer.println("Order ID: " + orderId);
            }
        } catch (IOException e) {
            log.error("Error writing to output file: {}", outputFilePath, e);
        }
    }
}
```
