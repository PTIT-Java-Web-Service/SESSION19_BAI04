# BT04: Phân tích rủi ro và chiến lược bảo vệ Refresh Token

## Phần 1 - Phân tích logic

### Kịch bản tấn công

**1. Cross-Site Scripting (XSS)**
Kẻ tấn công chèn script độc hại vào trang web. Script này đọc Refresh Token từ LocalStorage và gửi về server của kẻ tấn công. Do Refresh Token có thời gian sống dài, kẻ tấn công có thể duy trì quyền truy cập trong nhiều ngày.

**2. Man-in-the-Middle (MITM)**
Trên mạng WiFi công cộng không an toàn, kẻ tấn công chặn gói tin HTTP. Nếu ứng dụng không dùng HTTPS hoặc certificate bị giả mạo, Refresh Token bị lộ trong quá trình truyền tải giữa client và server.

**3. LocalStorage không an toàn**
Nhiều ứng dụng lưu Refresh Token trong LocalStorage để tiện truy cập. Tuy nhiên, LocalStorage dễ bị đọc bởi bất kỳ script JavaScript nào trên cùng domain. Nếu có XSS, token bị lộ ngay lập tức. Ngoài ra, trên thiết bị dùng chung, người dùng sau có thể mở DevTools và đọc token.

### Hậu quả khi Refresh Token bị lộ
- Kẻ tấn công liên tục tạo Access Token mới mà không cần mật khẩu.
- Truy cập tài khoản ngân hàng của nạn nhân trong thời gian dài.
- Thực hiện giao dịch trái phép, chuyển tiền, xem thông tin nhạy cảm.
- Rất khó phát hiện vì không có đăng nhập bất thường.

### Đánh giá cơ chế Revoke Token hiện tại

Cơ chế Revoke Token lưu trữ danh sách token bị thu hồi. Khi token đến, server kiểm tra xem token có trong danh sách này không.

**Hạn chế:**
1. Thời gian phản ứng chậm: Token vẫn có hiệu lực cho đến khi nó xuất hiện trong request tiếp theo.
2. Replay attack: Nếu kẻ tấn công dùng Refresh Token để lấy Access Token mới trước khi token bị thu hồi, Access Token mới vẫn có hiệu lực.
3. Race condition: Trong môi trường phân tán, việc đồng bộ danh sách thu hồi có độ trễ, kẻ tấn công có thể khai thác khoảng trống này.

### Đề xuất chiến lược bảo vệ nâng cao

**1. HTTP-only SameSite Cookies**
Lưu Refresh Token trong cookie HTTP-only (không thể đọc bởi JavaScript), SameSite=Strict (chống CSRF), Secure (chỉ gửi qua HTTPS). Điều này triệt tiêu hoàn toàn nguy cơ XSS đánh cắp token từ LocalStorage.

**2. Rotating Refresh Token (Luân chuyển)**
Mỗi lần Refresh Token được sử dụng để lấy Access Token mới, server cũng cấp một Refresh Token mới và vô hiệu hóa token cũ. Nếu kẻ tấn công đánh cắp Refresh Token và dùng nó, token của người dùng thật sẽ bị vô hiệu hóa. Khi người dùng thật cố dùng token cũ, hệ thống phát hiện bất thường và thu hồi toàn bộ phiên.

**3. Phát hiện hành vi bất thường**
- IP whitelisting/blacklisting: Từ chối token từ IP đáng ngờ.
- Device fingerprinting: So sánh thông tin thiết bị khi token được tạo và khi sử dụng.
- Rate limiting: Giới hạn số lần refresh token trong khoảng thời gian.
- Geolocation: Cảnh báo nếu token được sử dụng từ vị trí địa lý khác thường.
