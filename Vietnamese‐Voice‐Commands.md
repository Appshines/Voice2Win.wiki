# Lệnh Giọng Nói

Lệnh Giọng Nói ánh xạ một hoặc nhiều cụm từ nói ra với một hành động. Kích hoạt phím tắt Lệnh Giọng Nói toàn cục, nói một cụm từ đã cấu hình, và thả hoặc dừng ghi âm. Nếu cụm từ được nhận diện, Voice2Win sẽ thực hiện hành động được gán.

## Các hành động được hỗ trợ

- Khởi chạy một chương trình bình thường.
- Chạy một chương trình dòng lệnh với các tham số tùy chọn và thư mục làm việc.
- Chạy một lệnh npm cho dự án Node.js.
- Mở một thư mục.
- Mở một tài liệu với ứng dụng mặc định của nó.
- Mở một trang web trong trình duyệt mặc định. Nếu không nhập giao thức, Voice2Win sẽ thêm `https://`.
- Gửi một phím tắt toàn cục.

## Tạo một lệnh

Sử dụng **Thêm Lệnh** trong tab Lệnh Giọng Nói. Trình hướng dẫn có ba bước:

1. **Nói hoặc nhập văn bản lệnh** — thêm cụm từ chính và bất kỳ lựa chọn thay thế nào. Bạn cũng có thể ghi lại các cụm từ với mô hình phiên âm hiện tại.
2. **Chọn loại lệnh** — chọn hành động và quyết định xem nó có chạy âm thầm mà không hiển thị cửa sổ lệnh nhỏ hay không.
3. **Cấu hình mục tiêu** — chọn chương trình, thư mục, tài liệu, trang web hoặc phím tắt. Các hành động chương trình có thể bao gồm tham số khởi chạy và thư mục làm việc.

Một lệnh có thể bao gồm từ ngữ thay thế và các nhận dạng sai đã biết. Thêm các biến thể thực tế giúp cải thiện khả năng khớp mà không buộc bạn phải nhớ một cụm từ chính xác duy nhất.

## Hành động phím tắt

Bạn có thể ghi lại tất cả các phím cùng lúc hoặc nhập chúng theo thứ tự. Ghi theo thứ tự hữu ích khi nhấn tổ hợp phím hoàn chỉnh ngay lập tức kích hoạt ứng dụng khác hoặc chiếm quyền điều khiển.

## Xác nhận bảo mật

Các lệnh khởi chạy chương trình hoặc tự động hoá nhập liệu có thể yêu cầu xác nhận trước khi thực thi. Chọn một trong các chế độ sau:

- Hiển thị một hộp thoại với nút xác nhận.
- Yêu cầu một câu xác nhận bằng giọng nói thứ hai.

Nhiều câu xác nhận bằng giọng nói được cho phép có thể được phân tách bằng dấu phẩy. Một xác nhận đang chờ sẽ hết hạn nếu không được hoàn thành.

## Kết quả nhận diện

- Một lệnh được nhận diện sẽ được hiển thị trước hoặc trong khi hành động được thực thi, trừ khi chế độ thực thi im lặng được bật.
- Nếu câu nói không thể gán cho một lệnh, bạn có thể thêm câu nhận diện này như một lệnh mới hoặc mở rộng danh sách câu của một lệnh hiện có.
- Danh sách các lệnh đã cấu hình có thể được tìm kiếm và từng lệnh có thể được chỉnh sửa hoặc xóa.

## Chế độ ghi âm và âm thanh

Lệnh thoại sử dụng cùng hành vi Nhấn giữ, Khóa, hoặc Nhấn đôi Lai được cấu hình trong **Cài đặt → Tổ hợp phím**. Nó có âm bắt đầu và kết thúc riêng, âm lượng, thời lượng và phím tắt.

Khi Ghi âm Cuộc trò chuyện đang hoạt động, các phím tắt toàn cầu Chuyển giọng nói thành văn bản và Lệnh thoại sẽ bị vô hiệu hóa để tránh các phiên micro cạnh tranh.

> Ghi chú nền tảng: Lệnh thoại và các tính năng truy cập từ xa không khả dụng trong các bản macOS sandboxed nơi hệ điều hành không cho phép khởi chạy quá trình cần thiết hoặc tự động hóa toàn cầu.


