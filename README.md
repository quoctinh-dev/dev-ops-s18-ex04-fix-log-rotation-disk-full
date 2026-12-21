# Bài tập 4: Phân tích và khắc phục Log Rotation (Ổ cứng đầy)

## 1. Mục tiêu
Nắm vững kỹ thuật xoay vòng log (**Log Rotation**) trong Logback / Spring Boot để tránh tình trạng file log phình to không kiểm soát làm đầy 100% ổ cứng và gây sập server VPS.

## 2. Mô tả tình huống sự cố
- **Hệ thống bị ảnh hưởng:** Server VPS của StoreX.
- **Hiện tượng:** Server bị sập do dung lượng ổ đĩa chạm mức **100%**.
- **Nguyên nhân trực tiếp:** File `logs/application.log` phình to lên đến **40GB** sau 3 tháng vận hành liên tục.

### Cấu hình lỗi ban đầu (`before/logback-spring.xml`)
```xml
<appender name="FILE" class="ch.qos.logback.core.FileAppender">
    <file>logs/application.log</file>
    <!-- Lỗi: Sử dụng FileAppender thay vì RollingFileAppender -->
    <encoder>
        <pattern>%d %p %c{1.} [%t] %m%n</pattern>
    </encoder>
</appender>
```

## 3. Phân tích nguyên nhân gốc rễ (Root Cause Analysis)
1. **Sai loại Appender:** `ch.qos.logback.core.FileAppender` chỉ ghi nối tiếp (append) vào duy nhất một file `logs/application.log` vô thời hạn.
2. **Không có cơ chế cắt file (Rotation):** Dù chạy nhiều ngày hay file lớn hàng chục GB, Logback không tách file theo thời gian hoặc dung lượng.
3. **Không có chính sách dọn dẹp (Retention):** Không giới hạn số ngày lưu trữ (`maxHistory`) hay trần tổng dung lượng (`totalSizeCap`).
4. **Hệ lụy khi Disk đạt 100%:**
   - Ứng dụng không ghi được log/file tạm, phát sinh lỗi I/O và có thể treo/crash.
   - Cơ sở dữ liệu (MySQL/PostgreSQL), dịch vụ hệ thống và SSH có thể hoạt động bất ổn hoặc từ chối ghi.
   - Việc mở, `grep`, sao lưu hoặc phân tích một file log 40GB tiêu tốn rất nhiều I/O và thời gian.

## 4. Giải pháp khắc phục (`logback-spring.xml`)

### So sánh Trước và Sau
| Hạng mục | Trước (Lỗi) | Sau (Đã khắc phục) |
| --- | --- | --- |
| Appender class | `FileAppender` | `RollingFileAppender` |
| Rolling policy | Không có | `SizeAndTimeBasedRollingPolicy` |
| Tách file theo ngày | Không | Có (`%d{yyyy-MM-dd}`) |
| Giới hạn mỗi file | Không giới hạn (đã lên 40GB) | `10MB` (`<maxFileSize>`) |
| Thời gian lưu trữ | Vĩnh viễn | Tối đa `30` ngày (`<maxHistory>`) |
| Chặn trần tổng dung lượng | Không | `3GB` (`<totalSizeCap>`) |
| Dọn log cũ khi khởi động lại | Không | Có (`<cleanHistoryOnStart>true</cleanHistoryOnStart>`) |
| Định dạng tên file sau rotate | Không có | `logs/application-2026-07-10.0.log` |

### Nội dung cấu hình chính đã sửa
```xml
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_DIR}/${LOG_FILE_NAME}.log</file>

    <encoder>
        <pattern>%d %p %c{1.} [%t] %m%n</pattern>
        <charset>UTF-8</charset>
    </encoder>

    <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
        <fileNamePattern>${LOG_DIR}/${LOG_FILE_NAME}-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
        <maxFileSize>10MB</maxFileSize>
        <maxHistory>30</maxHistory>
        <totalSizeCap>3GB</totalSizeCap>
        <cleanHistoryOnStart>true</cleanHistoryOnStart>
    </rollingPolicy>
</appender>
```

> **Lưu ý:** Giữ nguyên cấu hình đầy đủ (bao gồm `CONSOLE` appender và `<root level="INFO">`) trong file [`logback-spring.xml`](./logback-spring.xml). Sử dụng `SizeAndTimeBasedRollingPolicy` thay vì `SizeAndTimeBasedFNATP` (đã deprecated ở các phiên bản Logback mới).

### Giải thích chi tiết từng tham số
- `RollingFileAppender`: Hỗ trợ tự động xoay vòng file log khi thỏa điều kiện trong `rollingPolicy`.
- `SizeAndTimeBasedRollingPolicy`: Kết hợp xoay vòng theo **thời gian** (ngày) và **kích thước file**.
- `<fileNamePattern>logs/application-%d{yyyy-MM-dd}.%i.log</fileNamePattern>`:
  - `%d{yyyy-MM-dd}`: xoay vòng mỗi ngày mới.
  - `%i`: chỉ số thứ tự file trong cùng một ngày (`0`, `1`, `2`, ...) khi file vượt `10MB`.
  - Tạo đúng định dạng yêu cầu: `application-2026-07-10.0.log`.
- `<maxFileSize>10MB</maxFileSize>`: Khi file đang ghi đạt `10MB`, Logback tự động cắt sang file tiếp theo (tăng `%i`).
- `<maxHistory>30</maxHistory>`: Chỉ giữ lịch sử tối đa **30 ngày**, tự động xóa các file cũ hơn.
- `<totalSizeCap>3GB</totalSizeCap>`: Lớp bảo vệ bổ sung — giới hạn tổng dung lượng toàn bộ các file log đã xoay vòng. Nếu ứng dụng ghi log đột biến bất thường trong vòng 30 ngày, các file cũ nhất sẽ bị xóa trước khi ổ cứng bị đầy. (Cần điều chỉnh phù hợp với dung lượng ổ đĩa VPS thực tế.)
- `<cleanHistoryOnStart>true</cleanHistoryOnStart>`: Đảm bảo xóa bớt log cũ vượt ngưỡng ngay khi ứng dụng khởi động lại.
- `scan="true" scanPeriod="60 seconds"`: Cho phép Logback tự nạp lại cấu hình nếu file XML được cập nhật mà không cần restart ứng dụng.
- `<charset>UTF-8</charset>`: Đảm bảo log tiếng Việt/Unicode không bị lỗi font.

## 5. Kết quả mong muốn (minh họa dự kiến)
> **Ghi chú:** Dưới đây là cấu trúc file **minh họa theo đúng cấu hình**, không phải log chạy thực tế.

```text
logs/
├── application.log                 # File log hiện tại đang được ghi
├── application-2026-07-10.0.log    # File log ngày 10/07/2026, phần 0 (≤ 10MB)
├── application-2026-07-10.1.log    # File log ngày 10/07/2026, phần 1 (≤ 10MB)
├── application-2026-07-11.0.log    # File log ngày 11/07/2026, phần 0 (≤ 10MB)
└── ...                             # Tự động xóa các file cũ hơn 30 ngày
```

## 6. Quy trình xử lý khẩn cấp khi VPS bị đầy Disk 100%
Khi gặp sự cố thực tế trên server Linux trước khi kịp deploy bản sửa `logback-spring.xml`:

1. **Kiểm tra phân vùng bị đầy:**
   ```bash
   df -h
   ```
2. **Xác định file/thư mục chiếm dung lượng lớn:**
   ```bash
   du -sh /path/to/app/logs/*
   ```
3. **Giải phóng dung lượng an toàn (không dùng `rm` trực tiếp khi app còn chạy):**
   - Nếu chạy `rm logs/application.log` trong khi tiến trình Java vẫn giữ file descriptor mở, dung lượng ổ đĩa **sẽ không được giải phóng** cho tới khi restart app.
   - Cách an toàn để giải phóng ngay:
     ```bash
     # (Tùy chọn) Sao lưu phần log cuối để điều tra nguyên nhân sau
     tail -n 100000 logs/application.log > /tmp/application-last-100k.log

     # Làm rỗng file mà vẫn giữ nguyên file descriptor
     truncate -s 0 logs/application.log
     ```
4. **Kiểm tra lại dung lượng đĩa:**
   ```bash
   df -h
   ```
5. **Deploy file `logback-spring.xml` mới** vào `src/main/resources/logback-spring.xml` của dự án Spring Boot và restart dịch vụ để áp dụng Log Rotation.

## 7. Khuyến nghị nâng cao cho Production
- **Nén log sau khi xoay vòng:** Đổi `<fileNamePattern>` thành `logs/application-%d{yyyy-MM-dd}.%i.log.gz` (ở bài tập này giữ nguyên `.log` để khớp chính xác ví dụ `application-2026-07-10.0.log`). File `.gz` thường giảm 80–90% dung lượng.
- **Tập trung log (Centralized Logging):** Đẩy log sang ELK Stack, Grafana Loki hoặc CloudWatch để dễ tìm kiếm, lưu dài hạn và không phụ thuộc vào ổ cứng VPS.
- **Giám sát và cảnh báo:** Thiết lập alert (Prometheus/Grafana/Zabbix) khi dung lượng ổ đĩa vượt **75–80%**.
- **Quản lý log ở tầng OS:** Sử dụng `logrotate` cho Nginx, systemd journald (`SystemMaxUse`), hoặc giới hạn log của Docker (`max-size`, `max-file`).
- **Tối ưu hiệu năng ghi log:** Có thể cân nhắc bọc `FILE` bằng `ch.qos.logback.classic.AsyncAppender` với hệ thống tải cao.

## 8. Cấu trúc repository
```text
.
├── .gitignore
├── README.md                    # Báo cáo phân tích sự cố và giải pháp
├── logback-spring.xml           # File cấu hình Logback đã khắc phục (chính)
└── before/
    └── logback-spring.xml       # File cấu hình lỗi ban đầu để đối chiếu
```

## 9. Hướng dẫn tự kiểm thử nhanh (khi cần)
1. Sao chép `logback-spring.xml` vào `src/main/resources/logback-spring.xml` của ứng dụng Spring Boot.
2. Chạy ứng dụng và sinh log vượt quá `10MB` (có thể tạm hạ `<maxFileSize>` xuống `10KB` để test nhanh).
3. Kiểm tra thư mục `logs/` có tạo các file dạng `application-YYYY-MM-DD.0.log`, `application-YYYY-MM-DD.1.log` và không phình to một file duy nhất.
