# Phân tích

Dùng Parameterized Logging với `{}` tối ưu hiệu năng hơn dùng toán tử `+` vì chuỗi log không bị nối trước khi gọi logger.

Khi viết:

```java
logger.info("Bắt đầu cập nhật kho cho SP: " + productId + ", SL: " + qty);
```

Java phải thực hiện phép nối chuỗi để tạo ra thông điệp hoàn chỉnh trước, dù mức log `INFO` có thể đang bị tắt. Việc này gây tốn CPU và tạo object `String` không cần thiết.

Khi viết:

```java
log.info("Bắt đầu cập nhật kho cho SP: {}, SL: {}", productId, qty);
```

SLF4J nhận message template và danh sách tham số riêng biệt. Logger chỉ format chuỗi khi mức log đó được bật, nhờ vậy tránh được chi phí nối chuỗi và cấp phát object không cần thiết.
