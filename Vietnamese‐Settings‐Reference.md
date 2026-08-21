# Tham Khảo Cài Đặt

Mở Cài đặt bằng nút bánh răng. **OK** xác nhận và lưu các thay đổi; **Hủy** bỏ các thay đổi đã thực hiện trong hộp hội thoại. Một số thay đổi sẽ tải lại mô hình hoặc khởi động lại dịch vụ mạng ở nền.

## Chuyển Văn Bản Âm Thanh

### Ngôn ngữ và chèn

- **Ngôn ngữ phiên âm** — ngôn ngữ chính được nói và xuất ra. Một lựa chọn cố định thường đáng tin cậy hơn Chế độ Tự động.  
- **Độ trễ mô phỏng bàn phím** — 0–50 mili giây giữa các sự kiện phím mô phỏng; tăng lên khi ứng dụng mục tiêu bị mất hoặc sắp xếp lại các ký tự.  
- **Mô phỏng bàn phím** — Bảng tạm, Unicode, hoặc Mã quét. Bảng tạm là mặc định trên Windows; Unicode là mặc định trên macOS và Linux.  
- **Thời gian chờ trước khi chèn** — độ trễ ổn định của bảng tạm, 0–2000 mili giây; mặc định 40.  
- **Phím tắt dán** — chọn phím tắt để dán. Các lựa chọn thay thế có thể giúp cho ứng dụng máy tính từ xa hoặc thiết bị đầu cuối.  
- **Thu thập đầu ra AI và chèn trong một bước duy nhất** — ngăn chặn chèn một phần khi văn bản AI vẫn đang đến; mặc định tắt.

- **Khôi phục clipboard trước đó** — khôi phục clipboard sau khi dán; được bật theo mặc định.
- **Thời gian chờ trước khi khôi phục** — mặc định là 120 mili giây.
- **Sử dụng clipboard cho các ứng dụng mục tiêu gặp sự cố** — tự động chọn đường đi clipboard ổn định cho các mục tiêu khó khăn đã biết; được bật theo mặc định.

### Định dạng ra lệnh giọng nói

- Chuyển các dấu câu nói thành ký hiệu.
- Loại bỏ một dấu chấm ở cuối.
- Viết chữ cái đầu tiên thường.
- Nối các lệnh giọng nói liên tiếp trong cùng một ứng dụng.

### Ghi âm

- **Độ nhạy nhận diện giọng nói** — 0–100 phần trăm; giá trị thấp hơn sẽ nhận diện giọng nói nhỏ hơn. Mặc định 35 phần trăm.
- **Làm sạch khi bắt đầu ghi âm** — bỏ qua 0–500 mili giây đầu để loại bỏ tiếng gõ phím và tiếng cầm nắm. Mặc định 250 mili giây.
- **Chuẩn hóa âm thanh ghi âm tự động** — bật mặc định, mức mục tiêu 85 phần trăm.
- **Lưu bản ghi âm dưới định dạng Waveform Audio File Format (WAV)** — bật mặc định; yêu cầu để phát lại và ghi lại.
- **Xóa các tệp WAV hiện có** — xóa bản ghi âm đã lưu nhưng giữ nguyên văn bản phiên âm.
- **Thuật ngữ và tên chuyên môn tùy chỉnh** — hướng dẫn Whisper về cách viết, tên, và thuật ngữ chuyên ngành không phổ biến.

## Tổ hợp phím

- Chọn hành vi ghi âm nhấn đúp Hold, Latch, hoặc Hybrid. 
- Tắt âm toàn cục khi một phím tắt được nhấn; mặc định là bật. 
- Định nghĩa các phím tắt riêng biệt cho Chuyển từ Giọng nói sang Văn bản và Lệnh bằng Giọng nói. 
- Bật tín hiệu bắt đầu và dừng một cách độc lập cho từng phím tắt. 
- Chọn tín hiệu có sẵn hoặc tùy chỉnh và điều chỉnh thời lượng và âm lượng. 
- Các phím tắt toàn cục trùng lặp bị từ chối nên không hai hành động nào có thể cạnh tranh.

## Chung

### Hiển thị

- **Ngôn ngữ** thay đổi ngôn ngữ giao diện người dùng. 
- **Sử dụng Giao diện Tối** chuyển đổi giữa giao diện sáng và tối. 
- **Kiểu Hiển thị Ghi âm** — Mức đơn giản, Sóng, Thanh Sóng, Mức Sóng, hoặc Phổ. 
- **Bảng Màu** — San hô, Đại dương, Tím, Ngọc lục bảo, Hoàng hôn, Bầu trời, Hồng, Bạc hà, Hổ phách, hoặc Xám. 
- **Vị trí & Kích thước** — trên cùng, giữa, hoặc dưới cùng kết hợp với nhỏ, vừa, hoặc lớn.

### Hành vi ứng dụng

- **Khởi động tự động** — tùy theo nền tảng. Windows cung cấp các tùy chọn vô hiệu hóa, khởi động chậm qua Explorer/registry, Task Scheduler hoặc cài đặt đăng nhập ứng dụng đóng gói. Linux sử dụng tiêu chuẩn khởi động tự động XDG của freedesktop.org; macOS sử dụng mục đăng nhập.
- **Luôn khởi động với quyền cao hơn** — tùy chọn Windows Task Scheduler để chèn văn bản vào các ứng dụng cũng chạy với quyền cao hơn.
- **Hiển thị hộp thoại thông báo để cho phép nhập văn bản khi khởi động tự động** — giúp với hành vi bảo mật của Windows.
- **Hiển thị màn hình chào khi tải mô hình** — hiển thị tiến trình khởi động khi tự động khởi động.
- **Phát âm thanh khi mô hình đã được tải** — bật theo mặc định; chọn âm thanh, thời lượng và âm lượng.
- **Thu nhỏ chương trình khi đóng** — bật theo mặc định.
- **Kiểm tra cập nhật tự động** — bật theo mặc định.

Trên Linux, trạng thái **Phím tắt bàn phím toàn cục & chèn văn bản** báo cáo liệu phiên X11 hoặc Wayland hiện tại có hỗ trợ tự động hóa nhập liệu hay không.

### Vị trí lưu trữ

- **Lưu bản phiên âm vào** — văn bản hàng ngày và lịch sử WAV tùy chọn.
- **Xóa các bản phiên âm cũ / Tuổi tối đa theo ngày** — tự động xóa lịch sử cũ hơn tuổi cấu hình; mặc định bị tắt.
- **Lưu mô hình vào** — kho lưu trữ bản phiên âm chính và mô hình luồng.
- **Tạo hoặc di chuyển tất cả dữ liệu ứng dụng vào thư mục người dùng của tôi** — di chuyển cài đặt, nhật ký, mô hình và lịch sử vào thư mục gốc do người dùng chọn sở hữu. Việc di chuyển diễn ra trong quá trình khởi động lại.

## Phiên âm thời gian thực

- Bật hoặc tắt văn bản sơ bộ khi ghi âm.
- Chọn Chuyển ngữ theo Khối hoặc Chuyển ngữ theo Luồng.
- Giới hạn chiều cao hiển thị văn bản từ 10–90 phần trăm chiều cao màn hình; mặc định 50 phần trăm.
- Cấu hình cửa sổ khối, bước nhảy, chồng lặp, độ ổn định, im lặng và các giá trị sửa câu.
- Cấu hình thời gian chạy luồng, mô hình Nhanh hoặc Chính xác, cửa sổ tinh chỉnh câu, và các mô hình luồng đã lưu.

Xem [Chuyển ngữ theo Thời gian Thực](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Real-Time-Transcription) để biết chi tiết các hiệu ứng và giá trị mặc định.

## Mô hình AI

- Chọn Whisper hoặc Parakeet và một mô hình đã tải về.
- Quản lý các bản tải xuống cho từng công cụ phiên âm.
- Gán Phiên âm Âm thanh và Tăng cường AI cho bộ xử lý chính, card đồ họa, máy chủ AI hoặc một máy tính Voice2Win khác.
- Thêm hồ sơ Ollama và LM Studio và khám phá các máy chủ trên mạng IPv4 cục bộ.
- Chia sẻ thời gian chạy cục bộ với các phiên bản Voice2Win khác bằng cổng và mật khẩu tùy chọn.
- Cấu hình kích thước ngữ cảnh AI, số lượng token tối đa, nhiệt độ, độ dài phiên âm tối thiểu, lời nhắc hệ thống và lưu trữ mô hình thay thế.

Xem [Mô hình AI và Phần cứng](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-AI-Models-and-Hardware) và [Tăng cường AI](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-AI-Enhancement).

## Ghi âm Cuộc trò chuyện

- Chọn và quản lý mô hình nhận dạng người nói.
- Đặt độ nhạy phân tách người nói từ Thấp đến Rất cao.
- Đặt độ nhạy phát hiện giọng nói từ 0–100 phần trăm.

## Kết Nối Khách Hàng

Tab này chỉ hiển thị ở chế độ nhà phát triển. Nó điều khiển máy chủ riêng cùng mạng được sử dụng bởi ứng dụng khách đi kèm Windows:

- Cho phép kết nối từ khách hàng.
- Chọn cổng và bộ điều hợp mạng.
- Sao chép địa chỉ kết nối được bảo vệ bằng token.
- Xem lại các khách hàng đã kết nối và xem mỗi khách hàng có cung cấp micro, phím tắt, hay cả hai hay không.

Xem [Ứng dụng Khách Hàng Đi Kèm](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-Companion-Client).


