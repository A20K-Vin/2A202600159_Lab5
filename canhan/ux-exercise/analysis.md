# UX exercise — Vietnam Airline chatbot NEO

## Sản phẩm: Vietnam Airline chatbot NEO

## 4 paths

### 1. AI đúng
- User hỏi các chuyến bay từ Hà Nôi vào Tp.Hồ Chí Minh
- User nhận đuợc đuờng link tới chỗ để tra cưứ thông tin cần thiết
- UI: hiện tin nhắn kèm đường dẫn
- Vân đề: không hiện nhanh thông tin chuyến bay nếu khách hàng muốn tra cứu nhanh

### 2. AI không chắc
- User hỏi về thông tin chuyến bay
- UI: hiện tin nhắn yêu cầu user thêm thông tin vé bay, giờ bay,...

### 3. AI sai (giả định, lúc test chưa thấy)
- User tra cứu chuyến bay VN248
- User phát hiện thông tin có chỗ chưa chính xác so với vé
- Sửa: vào web tra cứu kĩ lại thông tin vé đặt


### 4. User mất niềm tin (giả định, lúc test chưa thấy)
- Sau nhiều lần cung cấp thông tin sai, user không tin chatbot nữa
- User tự vào website để kiểm tra

## Path yếu nhất: Path 1
- Khi AI đúng, chỉ dẫn link đến chỗ tìm thông tin, không list data để user xem nhanh.

## Gap marketing vs thực tế
- Không có, trên web có đề cập rằng chỉ hỗ trợ các câu hỏi tra cứu đơn giản.
- NEO có thể hỗ trợ tra cứu tự động các thông tin:
  1. Tình trạng chuyến bay: nhập từ khóa "Thông tin chuyến bay";
  2. Thông tin vé máy bay: nhập từ khóa "Kiểm tra thông tin đặt vé";
  3. Thông tin về tiêu chuẩn hành lý: nhập từ khóa "Thông tin hành lý miễn cước".

## Sketch
