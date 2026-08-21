# Ứng dụng Hỗ trợ (Companion Client)

> **Xem trước dành cho nhà phát triển:** Kết nối client chỉ hiển thị ở chế độ nhà phát triển Voice2Win. Triển khai ứng dụng hỗ trợ hiện tại là một client trên Windows.

Ứng dụng hỗ trợ cho phép một máy tính khác trong cùng mạng cục bộ cung cấp microphone và phím tắt cho máy chủ Voice2Win trên máy tính để bàn. Nó khác với remote trên trình duyệt điện thoại: đây là một ứng dụng máy tính độc lập dành cho máy tính thứ hai.

Không có bộ chuyển tiếp đám mây. Cả hai máy tính phải ở cùng mạng cục bộ.

## Cấu hình máy chủ Voice2Win

1. Bật chế độ nhà phát triển để **Cài đặt → Kết nối Client** hiển thị.
2. Bật **Cho phép kết nối client**.
3. Chọn bộ điều hợp mạng kết nối được với máy tính client.
4. Chọn cổng nghe.
5. Sao chép URL Kết nối được bảo vệ bằng token được tạo ra.

Máy chủ chạy dịch vụ này trên một cổng riêng biệt, tách biệt với máy chủ điều khiển từ xa điện thoại. Các khách hàng kết nối sẽ xuất hiện trong danh sách trạng thái cùng với các khả năng sẵn có của họ.

## Cấu hình máy tính khách

1. Khởi động Voice2Win Client.
2. Dán URL Kết nối `v2wclient://...` từ máy chủ.
3. Bật ít nhất **Chuyển microphone** hoặc **Gửi phím tắt bàn phím tới máy chủ**.
4. Đối với chuyển microphone, chọn microphone cục bộ và xác nhận hoạt động trên thanh đo mức microphone.
5. Chọn **Kết nối**.

Khi đã kết nối, khách hàng có thể chờ máy chủ chọn microphone của mình. Trên máy chủ, chọn mục được đặt tên theo máy tính từ xa và microphone trong danh sách **Thiết bị Ghi âm**.

## Cài đặt cho khách hàng

- **Kết nối tự động** tự động kết nối lại với địa chỉ đã lưu khi khởi động.
- **Khởi động ở chế độ thu gọn** giữ cho client không chiếm dụng màn hình sau khi khởi chạy.
- **Chuyển micro** phát luồng micro đã chọn đến máy chủ.
- **Gửi phím tắt bàn phím đến máy chủ** cho phép chuyển tiếp các phím tắt cục bộ.
- **Làm mới thiết bị** tải lại danh sách micro cục bộ.

Địa chỉ cuối cùng, micro, các tùy chọn khởi động, khả năng, phím tắt, các hành động máy chủ đã quảng bá và vị trí cửa sổ được lưu trữ cục bộ trên client.

## Chuyển tiếp phím tắt bàn phím cục bộ

Máy chủ quảng bá các hành động khả dụng sau khi kết nối. Chúng có thể bao gồm Chuyển lời nói thành văn bản, Lệnh giọng nói và các lời nhắc AI tùy chỉnh được bật.

1. Bật chuyển tiếp phím tắt.
2. Chọn một thao tác trên máy chủ.
3. Chọn **Ghi phím tắt** và nhấn tổ hợp phím cục bộ mong muốn.
4. Lặp lại cho các thao tác khác. Xóa một mục bằng nút xóa của nó.

Phím tắt của khách không cần phải trùng với phím tắt đã cấu hình trên máy chủ. Nhấn phím tắt sẽ kích hoạt thao tác máy chủ đã chọn trong chế độ ghi được cấu hình trên máy chủ.

## Bảo mật và các hạn chế

- Địa chỉ ghép nối chứa một mã truy cập; chỉ chia sẻ nó với máy tính khách dự định.
- Âm thanh và các hành động được gửi qua mạng nội bộ. Sử dụng mạng đáng tin cậy.
- Máy chủ chỉ phát trực tiếp âm thanh từ máy khách hiện đang được chọn làm Thiết bị Ghi âm.
- Nếu địa chỉ máy chủ thay đổi, hãy tạo hoặc sao chép địa chỉ kết nối hiện tại và kết nối lại.
- Hiện tại chỉ triển khai việc ghi âm micro và liệt kê thiết bị dành riêng cho Windows cho máy khách đi kèm.


