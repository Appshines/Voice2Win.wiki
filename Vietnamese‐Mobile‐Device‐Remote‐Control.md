# Điều Khiển Từ Xa Thiết Bị Di Động

Tab **Kết Nối Thiết Bị Di Động** tạo ra một bộ điều khiển từ xa dựa trên trình duyệt. Quét mã QR (Quick Response) của nó bằng điện thoại hoặc máy tính bảng. Không yêu cầu ứng dụng di động Voice2Win.

Trang điều khiển từ xa có thể:

- Kích hoạt Chuyển Đổi Giọng Nói Thành Văn Bản ở chế độ giữ hoặc khóa.
- Kích hoạt Lệnh Giọng Nói và hiển thị danh sách lệnh đã cấu hình.
- Sử dụng micro được chọn trên máy tính.
- Tùy chọn: ghi âm từ thiết bị di động và cung cấp dưới dạng nguồn ghi âm Voice2Win đang hoạt động.

## Các loại kết nối

### Mạng cục bộ

Điện thoại và máy tính phải nằm trên cùng một mạng cục bộ. Chế độ này mang lại độ trễ thấp và giữ kết nối bên trong mạng của bạn.

1. Bật **Cho phép kết nối từ xa**.
2. Chọn một bộ điều hợp mạng hoặc để Voice2Win chọn tự động.
3. Nếu được yêu cầu trên Windows, sử dụng **Mở cổng tường lửa** một lần với quyền nâng cao.
4. Quét mã QR hoặc mở địa chỉ hiển thị trên thiết bị di động.

Nếu máy tính có nhiều bộ điều hợp mạng, chọn bộ điều hợp sử dụng cùng mạng cục bộ với điện thoại. **Sử dụng bộ điều hợp mạng này vĩnh viễn** để giữ lựa chọn đó.

### Internet với Tailscale Funnel

Chế độ này công bố một địa chỉ Hypertext Transfer Protocol Secure (HTTPS) được mã hóa thông qua Tailscale Funnel để trang từ xa có thể được truy cập từ một mạng khác.

Yêu cầu:

- Cài đặt Tailscale trên máy tính Voice2Win.
- Đăng nhập vào tài khoản Tailscale miễn phí và kết nối nó.
- Phê duyệt Funnel trên trang quản trị Tailscale khi được yêu cầu.
- Chờ địa chỉ công khai khả dụng; lần xuất bản đầu tiên có thể mất vài phút.

Truy cập được bảo vệ bằng liên kết bảo mật nhúng trong mã QR. Lưu lượng sử dụng hạ tầng Tailscale, vì vậy chế độ này không chỉ hoạt động cục bộ và yêu cầu tin tưởng Tailscale.

## Bảo mật liên kết

- **Tạo lại mã QR và liên kết mỗi khi khởi động** sẽ cung cấp cho mỗi lần chạy một mã truy cập mới. Các liên kết đã lưu sẽ không hoạt động sau khi khởi động lại.
- **Mã QR và liên kết tĩnh** cho phép bạn đánh dấu trang từ xa nhưng bất kỳ ai có được liên kết cũng có thể sử dụng lại cho đến khi cài đặt bảo mật thay đổi.

Hãy coi địa chỉ đầy đủ như một mật khẩu. Không đăng hoặc chia sẻ nó công khai.

## Sử dụng micro trên điện thoại di động trong mạng cục bộ

Trình duyệt web chỉ cho phép thu âm micro trong ngữ cảnh bảo mật. Đối với kết nối cục bộ không qua đám mây, Voice2Win tạo chứng chỉ Tổ chức cấp chứng chỉ (CA) cục bộ riêng và chứng chỉ HTTPS.

1. Bật kết nối cục bộ được mã hóa.
2. Mở hoặc quét địa chỉ cài đặt chứng chỉ riêng biệt.
3. Cài đặt chứng chỉ CA đã tạo trên điện thoại và đánh dấu rõ ràng là đáng tin cậy.
4. Quét lại mã QR kết nối chính.
5. Cho phép truy cập micro khi trình duyệt yêu cầu.
6. Bật **Thu âm thanh qua thiết bị di động** và chọn thiết bị di động trong danh sách Thiết bị ghi âm của Voice2Win.

Chỉ một thiết bị di động có thể cung cấp âm thanh cùng lúc. Trang từ xa sẽ báo khi một thiết bị khác đã sở hữu kết nối âm thanh.

Cài đặt chứng chỉ CA sẽ cấp quyền tin cậy cho cơ quan chứng chỉ đó trên thiết bị. Chỉ cài đặt chứng chỉ được tạo bởi máy Voice2Win của bạn và gỡ bỏ nó khi bạn không còn sử dụng tính năng này nữa.

## Khắc phục sự cố kết nối

1. Đóng trang điều khiển từ xa và quét lại mã QR hiện tại.
2. Sử dụng **Xây dựng lại kết nối** trong bảng trợ giúp.
3. Trong chế độ cục bộ, xác minh rằng cả hai thiết bị sử dụng cùng một Wi-Fi và tạm thời tắt dữ liệu di động để thử nghiệm.
4. Làm mới danh sách bộ điều hợp mạng và thử bộ điều hợp với địa chỉ cục bộ đang hoạt động của máy tính.
5. Trong chế độ Funnel, xác minh truy cập internet trên cả hai thiết bị, đăng nhập Tailscale, phê duyệt Funnel, và trang [trạng thái Tailscale công khai](https://status.tailscale.com/).

Các cách khắc phục chung khác: [Khắc phục sự cố](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Troubleshooting).


