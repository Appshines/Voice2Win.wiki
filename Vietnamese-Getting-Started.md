# Bắt đầu

## Cài đặt

### Windows

Cài đặt Voice2Win từ [Microsoft Store](https://apps.microsoft.com/). Phiên bản trên Store nhận các bản cập nhật thông qua cơ chế cập nhật bình thường của Microsoft Store.

### macOS

Tải về hình ảnh đĩa Apple Silicon mới nhất từ [GitHub Releases](https://github.com/Appshines/Voice2Win/releases). Tên tệp theo mẫu `Voice2Win_macOS_x.y.z_arm64.dmg`.

### Linux

Tải gói phù hợp với bản phân phối của bạn từ [GitHub Releases](https://github.com/Appshines/Voice2Win/releases):

| Gói | Sử dụng cho |
| --- | --- |
| AppImage | Hầu hết các bản phân phối; không cần cài đặt |
| `.deb` | Debian, Ubuntu, và Linux Mint |
| `.rpm` | Fedora và openSUSE |
| `.tar.gz` | Lưu trữ chung cho các bản phân phối khác |

Đối với AppImage, hãy làm cho tệp có thể thực thi trước khi khởi chạy nó:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux hoạt động tốt nhất trong phiên máy tính để bàn X11. Trong phiên Wayland thuần túy, các phím tắt toàn cục và chèn văn bản tự động có thể không khả dụng. Cần có PulseAudio hoặc PipeWire với `pipewire-pulse` để nhập âm thanh từ micro.

## Trình hướng dẫn thiết lập lần đầu

Trình hướng dẫn thiết lập chuẩn bị ứng dụng trong vài bước hướng dẫn:

1. **Chọn Micro** — nói bình thường và quan sát các đồng hồ mức. Voice2Win đề xuất microphone có tín hiệu mạnh nhất được phát hiện, nhưng bạn có thể chọn thiết bị khác.
2. **Chọn Ngôn ngữ Phiên âm** — chọn ngôn ngữ bạn chủ yếu sử dụng và muốn làm kết quả đầu ra. Các từ ngoại ngữ phổ biến thường được xử lý tự động. Phát hiện ngôn ngữ tự động có sẵn, nhưng cố định một ngôn ngữ thường mang lại kết quả dự đoán được hơn.
3. **Chọn thời điểm văn bản xuất hiện** — chọn phiên âm theo thời gian thực để có văn bản sơ bộ sớm, hoặc phiên âm sau khi ghi âm để có quy trình làm việc đơn giản và chính xác nhất.
4. **Chọn phản hồi âm thanh** — quyết định xem các âm thanh khác có nên bị tắt khi giữ phím tắt và liệu các tín hiệu bắt đầu và dừng có nên phát hay không.

5. **Xem lại phần cứng** — trình hướng dẫn hiển thị bộ xử lý chính, bộ nhớ, card đồ họa và bộ nhớ đồ họa mà nó phát hiện được.
6. **Chọn mô hình tự động** — Voice2Win chọn các mô hình phù hợp với phần cứng và các tùy chọn đã chọn, tải về và kích hoạt chúng.

Các mô hình có thể lớn. Giữ ứng dụng mở cho đến khi mọi bước chuẩn bị báo cáo đã hoàn tất. Việc tải mô hình yêu cầu kết nối Internet; sau đó, nhận dạng giọng nói và xử lý AI cục bộ không cần Internet.

## Buổi đọc chép đầu tiên của bạn

1. Mở ứng dụng đích và đặt con trỏ văn bản tại vị trí bạn muốn văn bản được đọc chép.
2. Giữ phím tắt Speech to Text đã cấu hình.
3. Nói rõ ràng với âm lượng bình thường.
4. Thả phím tắt. Voice2Win sẽ chuyển bản ghi âm thành văn bản và chèn kết quả vào vị trí con trỏ đã lưu.

Nếu bạn chọn chế độ khóa, nhấn và nhả phím tắt một lần để bắt đầu ghi, sau đó nhấn lại để dừng. Xem [Speech to Text](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Speech-to-Text) để biết tất cả các chế độ ghi âm.

## Cửa sổ chính nhìn tổng quan

- **Thiết bị ghi âm** chọn micro cục bộ, thiết bị di động được kết nối hoặc khách hàng đồng hành được kết nối.
- **Mô hình hiện tại** chọn mô hình đã tải xuống cho công cụ chuyển âm thanh thành văn bản đang hoạt động.
- **Ngôn ngữ phiên âm** kiểm soát ngôn ngữ nói chính và ngôn ngữ đầu ra.
- Các tab mở Speech to Text, Ghi âm hội thoại, Lệnh giọng nói, Nâng cao AI và Kết nối thiết bị di động.
- Nút cây đũa thần bắt đầu lại trình hướng dẫn thiết lập.
- Nút bánh răng mở Cài đặt.

## Lựa chọn ban đầu được khuyến nghị

- Giữ nguyên chế độ chọn mô hình tự động mặc định trừ khi bạn đã biết các sự đánh đổi về bộ nhớ và tốc độ.  
- Chọn một ngôn ngữ ghi âm cố định.  
- Bắt đầu với chế độ phím tắt nhấn để ghi mặc định.  
- Giữ nguyên việc chuẩn hóa âm thanh và dọn sạch tạp âm khi bắt đầu.  
- Giữ việc chèn vào clipboard trên Windows trừ khi một ứng dụng đích gặp vấn đề cụ thể với nó.

Tiếp theo: [Chuyển giọng nói thành văn bản](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Speech-to-Text).


