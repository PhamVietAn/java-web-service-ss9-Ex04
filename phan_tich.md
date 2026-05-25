# Phân tích: Thiết lập Logback đa môi trường

- Môi trường Dev dùng để phát triển và debug nên cần log chi tiết hơn, thường đặt mức DEBUG để lập trình viên dễ theo dõi luồng xử lý, biến đầu vào và các bước kiểm tra trong chương trình.

- Ở Dev, log nên in trực tiếp ra Console để lập trình viên quan sát ngay khi chạy ứng dụng, không cần lưu lâu dài vì dữ liệu log chủ yếu phục vụ kiểm tra tạm thời.

- Môi trường Prod là môi trường chạy thật nên không nên ghi log quá chi tiết như DEBUG vì có thể làm nặng hệ thống, lộ dữ liệu nhạy cảm và khiến file log bị ngập thông tin không cần thiết.

- Ở Prod, log cần được lưu ra file để có thể truy vết lỗi sau khi server restart hoặc ứng dụng bị crash.

- Prod cần cơ chế RollingFileAppender để tự động cắt file log khi vượt quá dung lượng cho phép, đồng thời nén và xóa log cũ sau một khoảng thời gian nhằm tránh làm đầy ổ cứng server.

- Theo yêu cầu nghiệp vụ:
    - Dev: ghi log ra Console, mức DEBUG.
    - Prod: ghi log ra file app.log, mức INFO, cắt file khi vượt 10MB và giữ log tối đa 30 ngày.