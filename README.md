# MultiChat — tải về

Giữ **nhiều nick Zalo cá nhân trong một cửa sổ**: bấm nick nào thì chat bằng nick đó. Có **Hộp thư chung** gom tin của mọi nick, mỗi hội thoại ghi rõ thuộc nick nào.

## Tải và cài

1. Vào mục [**Releases**](../../releases/latest) → tải **`MultiChat-Setup-x.y.z.exe`** (khoảng 22 MB).
2. Bấm đúp để cài. Nếu Windows báo *"Windows protected your PC"* (vì bộ cài chưa có chữ ký số): bấm **More info** → **Run anyway**.
3. Làm theo trình cài đặt tiếng Việt, xong mở app bằng biểu tượng **MultiChat** ngoài màn hình hoặc trong menu Start.

Yêu cầu: Windows 10/11 64-bit, có sẵn Microsoft Edge. Không cần quyền quản trị, không cần cài thêm gì.

## Dùng

- **Thêm nick:** bấm dấu **+** ở cột trái, mở Zalo trên điện thoại của nick đó và quét mã QR ngay trên màn hình, rồi bấm Đăng nhập. Làm lại cho từng nick.
- **Tin nhắn:** app nhận tin từ lúc nick được thêm vào (kèm một ít tin gần đây Zalo còn giữ). Tin cũ hơn xem trên điện thoại.
- **Tin mẫu:** gõ `/` trong ô chat để chèn nhanh.
- **Tag trong nhóm:** gõ `@` rồi vài chữ của tên, chọn người trong danh sách thành viên. Người được tag nhận thông báo như khi tag trên Zalo.
- **Danh bạ:** bấm biểu tượng hai người ở cột trái để xem bạn bè, nhóm của từng nick và nhắn tin trước cho người chưa từng nhắn.
- **Đăng xuất nick:** nick biến mất khỏi danh sách, lịch sử vẫn giữ. Quét QR lại đúng nick đó thì hiện lại.

## Cập nhật

Đã cài rồi thì app **tự cập nhật** từ trang này, không cần tải lại:

- Phiên bản đang dùng hiện ở góc dưới bên trái. App tự kiểm tra bản mới mỗi 6 giờ; muốn kiểm tra ngay thì bấm vào số phiên bản đó.
- Tải xong, nút xanh **Cập nhật** hiện ra: bấm **Cập nhật ngay** (app đóng lại rồi tự mở bản mới), hoặc để đó, bản mới tự cài khi bạn đóng app.
- Mỗi bản có kèm file `.sha256`; app kiểm tra mã này trước khi cài để chắc file tải về không bị sửa.

## Lưu ý

- **Đóng cửa sổ app là tắt app**: các nick ngừng nhận tin tới khi mở lại. Muốn nhận tin liên tục thì thu nhỏ thay vì đóng.
- Dữ liệu (lịch sử chat, phiên đăng nhập) chỉ nằm trên máy, trong thư mục `du-lieu` bên trong thư mục cài đặt. Thư mục `phien` trong đó chứa cookie đăng nhập: ai có nó là vào được nick, đừng gửi cho ai.
- Zalo cá nhân **không có API chính thức**. App đăng nhập giống Zalo Web nên Zalo có thể hạn chế hoặc khóa nick. Nên thử bằng nick phụ trước, và đừng mở thêm chat.zalo.me của nick đó ở máy khác.
- MultiChat là phần mềm độc lập, không phải sản phẩm của Zalo / VNG.

## Liên hệ

- Trang chủ: [tranlinh.io.vn](https://tranlinh.io.vn)
- Góp ý, báo lỗi, mời cafe: trong app bấm nút **ⓘ** ở cột trái → **Mời cafe**.
