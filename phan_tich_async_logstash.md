# PHÂN TÍCH VÀ SỬA LỖI NGHẼN LOGSTASH TCP APPENDER

## Nguyên nhân làm chậm ứng dụng chính
`LogstashTcpSocketAppender` gửi log trực tiếp qua TCP theo cơ chế đồng bộ (blocking I/O). Khi traffic tăng 10.000 log/s làm Logstash nghẽn (TCP backpressure), buffer mạng đầy khiến các thread xử lý HTTP request của Spring Boot bị treo chờ gửi TCP xong hoặc gặp Timeout -> sập toàn bộ hệ thống chính.

## Giải pháp (`AsyncAppender` + `neverBlock=true`)
- Bọc `LOGSTASH` vào `AsyncAppender` với `queueSize=2048` để tách biệt luồng nghiệp vụ và luồng ghi mạng.
- Thiết lập `<neverBlock>true</neverBlock>` đảm bảo ngay cả khi Logstash chết hẳn và queue đầy, ứng dụng chính vẫn phục vụ khách hàng bình thường mà không bao giờ bị treo.
