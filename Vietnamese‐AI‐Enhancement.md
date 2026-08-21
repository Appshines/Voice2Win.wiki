# Tăng cường AI

Tăng cường trí tuệ nhân tạo (AI) sử dụng một mô hình ngôn ngữ cục bộ để chỉnh sửa văn bản đã được phiên âm. Nó có thể làm mượt cách diễn đạt, loại bỏ những sự lặp lại gây phân tâm, cải thiện khả năng đọc hiểu và tuân theo các hướng dẫn tùy chỉnh. Các mô hình tích hợp chạy trên máy tính của bạn; văn bản sẽ không được gửi lên dịch vụ đám mây.

## Bật và chọn mô hình

Mở tab **Tăng cường AI** và bật tính năng tăng cường AI. Chọn một mô hình phù hợp với bộ nhớ hệ thống và bộ nhớ đồ họa có sẵn, sau đó tải xuống. Voice2Win sẽ hiển thị liệu mô hình có sẵn cục bộ, đang tải, đang hoạt động hay ở trạng thái lỗi.

Các mô hình nhỏ hơn và được lượng tử hóa nặng hơn tải nhanh hơn và sử dụng ít bộ nhớ hơn. Các mô hình lớn hơn và các biến thể độ chính xác cao hơn có thể cho kết quả tốt hơn nhưng cần nhiều bộ nhớ hơn và mất nhiều thời gian hơn. Nếu Voice2Win cảnh báo rằng các mô hình giọng nói và AI được chọn gần đạt hoặc vượt quá dung lượng bộ nhớ đồ họa, hãy chọn một mô hình nhỏ hơn hoặc phân công một khối công việc cho bộ xử lý chính.

## Tăng cường mặc định

**Hướng dẫn Chuẩn (Prompt Mặc định)** chạy tự động sau khi nhận dạng giọng nói bình thường khi được bật. Hành vi mặc định của nó là chỉnh sửa bản phiên âm mà không làm thay đổi ý nghĩa và chỉ xuất văn bản cuối cùng.

Nếu hướng dẫn chuẩn bị tắt, bản ghi âm bình thường sẽ được chèn mà không có sự nâng cao của AI.

## Hướng dẫn AI tùy chỉnh

Tạo các prompt bổ sung cho các quy trình làm việc chuyên biệt. Mỗi prompt có thể có:

- Một tiêu đề. 
- Trạng thái bật hoặc tắt. 
- Phím tắt toàn cục riêng. 
- Văn bản hướng dẫn được gửi cùng với bản ghi âm. 
- Một tùy chọn để sao chép văn bản hiện đang được chọn vào hướng dẫn. 
- Văn bản hướng dẫn riêng biệt trước và sau nội dung được chọn.

Nhấn phím tắt cho lệnh tùy chỉnh sẽ ghi âm giọng nói như ghi chú bình thường, sau đó áp dụng lệnh cụ thể đó thay vì lệnh mặc định. Ví dụ bao gồm tóm tắt, thay đổi giọng điệu, dịch, hoặc định dạng một ghi chú đã ghi âm.

## Xử lý AI và Thay thế

Quy trình làm việc này chỉnh sửa văn bản trực tiếp trong một ứng dụng khác:

1. Chọn văn bản có thể chỉnh sửa trong ứng dụng đích.
2. Nhấn phím tắt **AI Xử lý và Thay thế** đã được cấu hình.
3. Nói một hướng dẫn như “Dịch sang tiếng Anh” hoặc “Sửa lỗi chính tả.”
4. Voice2Win sao chép phần chọn, gửi văn bản đã chọn và hướng dẫn đã nói đến môi trường AI đã được cấu hình, và thay thế phần chọn bằng kết quả.

Ứng dụng đích phải hỗ trợ các thao tác sao chép và dán bình thường. Không di chuyển phần chọn hoặc con trỏ khi thao tác đang chạy. Nếu không có phần chọn nào có thể sao chép, hướng dẫn quá ngắn, hoặc mô hình không trả về kết quả, Voice2Win sẽ giữ nguyên văn bản gốc và hiển thị thông báo chỉ dẫn.

## Tham số cải thiện AI

Các giá trị mặc định phù hợp với hầu hết người dùng:

| Cài đặt | Mặc định | Hiệu ứng |
| --- | ---: | --- |
| Kích thước ngữ cảnh | 4096 | Lượng văn bản mà mô hình có thể xem xét cùng một lúc. Giá trị cao hơn cần nhiều bộ nhớ hơn. |
| Số lượng token tối đa | 512 | Chiều dài đầu ra tối đa. Giá trị cao hơn cho phép kết quả dài hơn. |
| Nhiệt độ | 0.2 | Giá trị thấp hơn sẽ kiểm soát và nhất quán hơn; giá trị cao hơn sẽ sáng tạo hơn. |
| Chiều dài bản ghi âm tối thiểu | 20 ký tự | Bản ghi ngắn hơn bỏ qua việc nâng cao bởi AI. |
| Lệnh hệ thống | Vai trò và quy tắc tích hợp sẵn | Gửi trước các lệnh nâng cao thông thường. Giá trị rỗng sẽ không gửi lệnh hệ thống. |

Lệnh hệ thống không áp dụng cho các mẫu Xử lý AI và Thay thế vì những mẫu đó đã chứa đầy đủ hướng dẫn của chúng.

## Lưu trữ và thời gian chạy

Mô hình AI thường sử dụng khu vực lưu trữ mô hình. Bạn có thể định nghĩa một thư mục mô hình AI thay thế, tốt nhất là trên một ổ đĩa khác, và sao chép các lượt tải xuống hiện có vào đó.

AI Enhancement có thể chạy trên bộ xử lý chính, một card đồ họa tương thích, Ollama, LM Studio, hoặc một phiên bản Voice2Win chia sẻ. Xem [Mô hình AI và Phần cứng](https://github.com/Appshines/Voice2Win/wiki/Vietnamese-AI-Models-and-Hardware).


