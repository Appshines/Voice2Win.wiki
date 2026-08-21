# Khắc phục sự cố

## Một mô hình không tải xuống được

- Xác minh kết nối internet và dung lượng đĩa còn trống.
- Giữ Voice2Win mở cho đến khi việc tải xuống hoàn tất.
- Chọn một thư mục lưu trữ mô hình khác hoặc thư mục mô hình AI thay thế khi ổ đĩa hiện tại đã đầy.
- Xóa một mô hình chưa hoàn tất trong **Quản lý Mô hình** và thử lại.

## Một mô hình không tải được hoặc máy tính trở nên chậm

- Chọn một mô hình nhỏ hơn hoặc được lượng tử hóa mạnh hơn.
- Kiểm tra yêu cầu bộ nhớ kết hợp của nhận dạng giọng nói và AI Enhancement.
- Gán một khối lượng công việc cho bộ xử lý chính và khối lượng còn lại cho card đồ họa.
- Cập nhật trình điều khiển đồ họa để Vulkan hoặc DirectML có sẵn.
- Nếu chọn máy chủ từ xa, kiểm tra địa chỉ, cổng, tên mô hình và trạng thái kết nối.

## Microphone bị mất hoặc im lặng

- Xác nhận quyền truy cập micro của hệ điều hành cho Voice2Win.
- Chọn lại Thiết bị Ghi âm mong muốn và nói khi quan sát chỉ báo mức.
- Đảm bảo micro không bị tắt tiếng trong hệ điều hành hoặc trên thiết bị.
- Kết nối lại micro USB đã tháo và chờ tự động khởi tạo lại.
- Nếu không có micro cục bộ, sử dụng [Điều khiển từ xa Thiết bị Di động](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Mobile-Device-Remote-Control) hoặc [Ứng dụng Hỗ trợ](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Companion-Client).

## Văn bản không được chèn

- Đặt con trỏ vào một trường có thể chỉnh sửa trước khi bắt đầu ghi âm.
- Trên Windows, nếu ứng dụng mục tiêu chạy với quyền nâng cao, hãy chạy Voice2Win với quyền nâng cao tương tự. Tùy chọn khởi động tự động của Task Scheduler có thể thực hiện điều này tự động.
- Thử chèn bằng Bảng tạm trước, sau đó mới đến Unicode hoặc Mã quét.
- Tăng **độ trễ mô phỏng bàn phím** khi các ký tự bị thiếu hoặc sai thứ tự.
- Đối với các công cụ máy tính để bàn từ xa và terminal, hãy thử sử dụng lối tắt dán khác hoặc chế độ Mã quét.
- Không thay đổi cửa sổ đang hoạt động hoặc vị trí con trỏ trong khi quá trình phiên âm hoặc thay thế AI đang chạy.

## Việc chèn bằng Bảng tạm có thể thay đổi hoặc làm mất nội dung bảng tạm

- Giữ **Khôi phục clipboard trước đó** ở chế độ bật.
- Tăng **Thời gian chờ trước khi chèn** nếu mục tiêu dán nội dung cũ.
- Tăng **Thời gian chờ trước khi khôi phục** nếu mục tiêu không dán được gì hoặc dán văn bản không đầy đủ.
- Các ứng dụng giám sát clipboard khác có thể thấy nội dung tạm thời trong quá trình chèn; sử dụng Unicode hoặc Mã quét nếu điều này không chấp nhận được.

## Nhận dạng báo “Không phát hiện giọng nói”

- Nói gần micro hơn và giảm tiếng ồn xung quanh.
- Hạ **Độ nhạy phát hiện giọng nói** để giọng nói nhỏ hơn cũng được chấp nhận.
- Giảm **Dọn dẹp lúc bắt đầu ghi âm** nếu các bản ghi rất ngắn mất từ đầu tiên.
- Chọn đúng ngôn ngữ phiên âm cố định.
- Thêm những tên quan trọng và thuật ngữ chuyên ngành trong **Thuật ngữ chuyên gia và tên tùy chỉnh**.

## Phím tắt toàn cầu không hoạt động

- Đảm bảo phím tắt đã được định nghĩa và không được gán cho hành động Voice2Win khác.
- Kiểm tra xem Ghi âm Cuộc trò chuyện có đang hoạt động không; nó tạm thời vô hiệu hóa các phím tắt khác.
- Một số tổ hợp phím được hệ thống giữ lại không thể bắt chính xác; hãy chọn một tổ hợp khác.
- Trên Linux, sử dụng phiên X11. Các phiên Wayland thuần tuý có thể chặn trạng thái phím toàn cục và chèn văn bản.
- Trong phiên bản macOS chạy trong sandbox, các hạn chế của hệ điều hành có thể ẩn các tính năng yêu cầu tự động hóa toàn cục.

## Phiên âm thời gian thực không khả dụng

- Chuyển âm khối yêu cầu tải chính của âm thanh sử dụng tăng tốc bằng card đồ họa phù hợp và đủ bộ nhớ đồ họa.
- Chuyển âm luồng yêu cầu một ngôn ngữ được hỗ trợ và tải xuống mô hình riêng của nó.
- Trên Windows, DirectML phải có sẵn cho chuyển âm luồng bằng card đồ họa; chọn bộ xử lý chính khi không có.
- Sử dụng **Khôi phục Mặc định** sau khi tinh chỉnh tham số khối một cách mạnh mẽ.

## Xử lý Trí tuệ nhân tạo (AI) và Thay thế không hoạt động

- Bật Tăng cường AI và tải xuống hoặc chọn một mô hình hoạt động.
- Chọn văn bản có thể chỉnh sửa trước khi nhấn phím tắt thay thế.
- Xác nhận rằng mục tiêu hỗ trợ các phím tắt sao chép và dán bình thường.
- Giữ nguyên lựa chọn và con trỏ cho đến khi việc thay thế hoàn tất.
- Làm cho hướng dẫn nói dài hơn độ dài chuyển âm tối thiểu đã được cấu hình.

## Thiết bị di động không thể kết nối

- Quét lại mã QR hiện tại; liên kết bảo mật xoay vòng sẽ thay đổi sau khi khởi động lại.
- Ở chế độ cục bộ, đặt cả hai thiết bị trên cùng một Wi-Fi và tạm thời tắt dữ liệu di động.
- Chọn bộ điều hợp mạng đúng và mở cổng tường lửa khi được nhắc.
- Để sử dụng micro điện thoại, cài đặt và tin cậy chứng chỉ CA đã tạo, mở lại địa chỉ bảo mật và cho phép trình duyệt truy cập micro.
- Trong chế độ Tailscale Funnel, kiểm tra cài đặt Tailscale, đăng nhập, phê duyệt Funnel và truy cập internet trên cả hai thiết bị.
- Sử dụng **Xây dựng Lại Kết Nối** từ bảng trợ giúp kết nối.

## Ứng dụng đồng hành không thể kết nối

- Xác nhận rằng Kết nối Khách hàng đã được bật trên máy chủ.
- Sao chép địa chỉ kết nối được bảo vệ bằng token mới.
- Xác minh rằng bộ điều hợp máy chủ và khách hàng được chọn cùng nằm trên mạng.
- Cho phép cổng đã cấu hình qua tường lửa của máy chủ.
- Bật ít nhất micro hoặc chuyển một lối tắt trong khách hàng.

## Vẫn gặp khó khăn?

Thu thập trạng thái hoặc văn bản lỗi chính xác, phiên bản Voice2Win, hệ điều hành, mô hình được chọn và phần cứng liên quan, sau đó mở một [vấn đề trên GitHub](https://github.com/Appshines/Voice2Win/issues). Không đính kèm các bản ghi âm riêng tư, token truy cập, mật khẩu hoặc tệp nhật ký đầy đủ nếu chưa xem xét chúng trước.


