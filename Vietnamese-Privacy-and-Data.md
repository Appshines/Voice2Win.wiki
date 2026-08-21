# Quyền riêng tư và Dữ liệu

Voice2Win được thiết kế xoay quanh xử lý cục bộ. Ghi âm từ micro thông thường, nhận dạng giọng nói, lịch sử phiên âm và nâng cao trí tuệ nhân tạo (AI) tích hợp đều chạy trên máy tính của bạn.

## Những thứ mặc định ở lại cục bộ

- Âm thanh từ micro.
- Nhận dạng giọng nói với các mô hình Whisper, Parakeet và stream đã tải xuống.
- Các mô hình nâng cao AI tích hợp và các lời nhắc.
- Văn bản phiên âm, tùy chọn ghi âm định dạng Waveform Audio File Format (WAV), cài đặt và nhật ký.
- Kết nối điều khiển từ xa qua mạng nội bộ khi chọn chế độ Mạng nội bộ.

Không cần đăng nhập để sử dụng cục bộ thông thường. Việc tải xuống mô hình và cập nhật ứng dụng yêu cầu kết nối internet.

## Các tính năng có thể giao tiếp ra ngoài máy tính

| Tính năng | Đường dẫn dữ liệu |
| --- | --- |
| Tải xuống và kiểm tra cập nhật mô hình | Kết nối với nguồn tải xuống hoặc cập nhật liên quan. |
| Điều khiển từ xa trên thiết bị di động ở chế độ mạng nội bộ | Âm thanh và lệnh được giữ trên mạng nội bộ đã chọn. |
| Điều khiển từ xa trên thiết bị di động với Tailscale Funnel | Lưu lượng sử dụng đường truyền internet được mã hóa do Tailscale cung cấp. |
| Kiểm tra sự thật trong hội thoại | AI cục bộ xử lý văn bản hội thoại; các thuật ngữ tìm kiếm bách khoa ngắn được gửi đến Wikipedia, nhưng không gửi toàn bộ hội thoại. |
| Ollama hoặc LM Studio | Các lời nhắc cải thiện được gửi đến địa chỉ máy chủ mà bạn đã cấu hình. |
| Chạy thời gian Voice2Win dùng chung | Dữ liệu công việc phiên âm và/hoặc cải thiện âm thanh được gửi đến máy Voice2Win đã cấu hình. |
| Ứng dụng đồng hành | Âm thanh từ micro và các hành động phím tắt truyền qua cùng mạng nội bộ đến máy chủ để bàn. |

Nếu một máy chủ AI hoặc môi trường chạy chia sẻ nằm trên một máy tính khác, “AI cục bộ” có nghĩa là cục bộ trong môi trường mạng đã cấu hình đó, không nhất thiết là máy tính nơi bạn nhập lệnh.

## Vị trí dữ liệu mặc định

Trên Windows, thư mục gốc dữ liệu ứng dụng mặc định là:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Thư mục gốc này chứa các thiết lập và các tệp hỗ trợ. Các bản ghi mặc định được lưu trong thư mục `Transcriptions` của nó. Bộ nhớ mô hình cũng mặc định nằm dưới khu vực dữ liệu ứng dụng trừ khi chọn một vị trí khác.

Ứng dụng khách đi kèm lưu các thiết lập riêng của nó trên Windows tại:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Di chuyển hoặc tách dữ liệu

Trong **Cài đặt → Chung → Vị trí lưu trữ**, bạn có thể:

- Chọn một thư mục ghi chép riêng.
- Chọn một thư mục mô hình chính riêng.
- Chọn một thư mục thay thế riêng cho các mô hình Tăng cường AI.
- Di chuyển tất cả dữ liệu ứng dụng vào một thư mục dưới hồ sơ người dùng của bạn, ví dụ `.appshines\Voice2Win`.

Việc di chuyển thư mục gốc dữ liệu ứng dụng yêu cầu khởi động lại. Việc di chuyển được thực hiện sớm trong quá trình khởi động để các tác vụ mô hình và tệp nhật ký không giữ dữ liệu mở. Nếu các mục riêng lẻ không thể di chuyển, Voice2Win sẽ báo cáo chúng và thử lại khi khởi động lần sau.

## Lưu trữ lịch sử

- Lưu các bản ghi WAV cho phép phát lại và chuyển ngữ lại nhưng làm tăng dung lượng lưu trữ.
- **Xóa các tệp WAV hiện có** xóa âm thanh và giữ lại văn bản.
- **Xóa các bản ghi cũ** tự động xóa các mục cũ hơn số ngày đã được cấu hình.
- Các mục lịch sử riêng lẻ và đoạn hội thoại có thể bị xóa từ các chế độ xem tương ứng của chúng.

Việc xóa có thể là vĩnh viễn. Hãy giữ bản sao lưu trước khi xóa âm thanh hoặc di chuyển dữ liệu nếu lịch sử quan trọng.

## Hướng dẫn bảo mật mạng

- Giữ các dịch vụ thiết bị di động và ứng dụng khách đồng hành bị tắt khi không sử dụng. 
- Xem địa chỉ ghép nối và mã QR như là bí mật vì chúng chứa token truy cập. 
- Ưu tiên một mạng cục bộ đáng tin cậy; sử dụng mật khẩu tùy chọn cho quyền truy cập runtime chia sẻ. 
- Chỉ cài đặt chứng chỉ CA di động được tạo bởi máy tính của bạn và gỡ bỏ khi không còn cần thiết. 
- Giữ các phiên bản Voice2Win đồng bộ trên các máy tính runtime chia sẻ.


