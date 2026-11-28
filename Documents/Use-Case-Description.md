# Use Case Description – Đặc tả ca sử dụng

## UC01 – Đăng ký tài khoản

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC01 |
| Tên ca sử dụng | Đăng ký tài khoản |
| Tác nhân chính | Người dùng (Chủ xe) |
| Điều kiện trước | Người dùng chưa có tài khoản trên hệ thống và đã tải ứng dụng hoặc truy cập website |
| Đảm bảo tối thiểu | Hệ thống cho phép người dùng thực hiện lại thao tác đăng ký nếu có lỗi xảy ra |
| Điều kiện sau | Tài khoản mới được tạo thành công và lưu trữ vào cơ sở dữ liệu |

### 1. Luồng sự kiện chính

1. Người dùng chọn chức năng "Đăng ký" trên giao diện chính của hệ thống.
2. Hệ thống hiển thị biểu mẫu đăng ký gồm Email/SĐT, Mật khẩu và Biển số xe.
3. Người dùng nhập đầy đủ thông tin yêu cầu và nhấn nút "Xác nhận".
4. Hệ thống kiểm tra tính hợp lệ và tính duy nhất của thông tin (Email/SĐT chưa tồn tại).
5. Hệ thống gửi mã xác thực (OTP) qua tin nhắn hoặc email.
6. Người dùng nhập mã OTP để xác thực.
7. Hệ thống thông báo đăng ký thành công và chuyển đến giao diện đăng nhập.

### 2. Luồng ngoại lệ

**4.1. Thông tin nhập vào không hợp lệ**

- 4.1.1. Hệ thống hiển thị thông báo lỗi chi tiết tại các trường dữ liệu sai và yêu cầu nhập lại.

**4.2. Tài khoản (Email/SĐT) đã tồn tại trên hệ thống**

- 4.2.1. Hệ thống thông báo tài khoản đã được đăng ký và gợi ý người dùng sử dụng chức năng "Quên mật khẩu".

**5.1. Người dùng nhập sai mã OTP**

- 5.1.1. Hệ thống báo lỗi và yêu cầu người dùng nhập lại hoặc gửi lại mã mới.

---

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, trang 135–136.*


---

## UC02 – Đăng nhập hệ thống

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC02 |
| Tên ca sử dụng | Đăng nhập hệ thống |
| Tác nhân chính | Người dùng (Chủ xe), Nhân viên vận hành bãi đỗ xe |
| Điều kiện trước | Người dùng đã có tài khoản trên hệ thống |
| Đảm bảo tối thiểu | Hệ thống cho phép người dùng đăng nhập lại nếu có lỗi xảy ra |
| Điều kiện sau | Người dùng đăng nhập thành công và truy cập vào hệ thống |

### 1. Luồng sự kiện chính

1. Người dùng chọn chức năng "Đăng nhập" trên giao diện chính của hệ thống.
2. Hệ thống hiển thị biểu mẫu đăng nhập (Email/SĐT, Mật khẩu).
3. Người dùng nhập thông tin và nhấn nút "Xác nhận".
4. Hệ thống kiểm tra thông tin đăng nhập.
5. Hệ thống xác thực tài khoản.
6. Hệ thống thông báo đăng nhập thành công và chuyển đến giao diện chính.

### 2. Luồng ngoại lệ

**3.1. Người dùng nhập thiếu thông tin**

- 3.1.1. Hệ thống yêu cầu nhập đầy đủ thông tin.

**4.1. Sai tài khoản hoặc mật khẩu**

- 4.1.1. Hệ thống thông báo lỗi và yêu cầu nhập lại.

**4.2. Tài khoản không tồn tại**

- 4.2.1. Hệ thống gợi ý người dùng đăng ký tài khoản.

**5.1. Tài khoản bị khóa**

- 5.1.1. Hệ thống thông báo và yêu cầu liên hệ quản trị.

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, trang 136–137.*


---

## UC03 – Tìm kiếm bãi đỗ xe

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC03 |
| Tên ca sử dụng | Tìm kiếm bãi đỗ xe |
| Tác nhân chính | Người dùng (Chủ xe) |
| Điều kiện trước | Người dùng đã truy cập vào hệ thống (có thể đã đăng nhập hoặc chưa) |
| Đảm bảo tối thiểu | Hệ thống vẫn hiển thị danh sách bãi đỗ xe nếu có lỗi xảy ra |
| Điều kiện sau | Người dùng tìm được bãi đỗ xe phù hợp |

### 1. Luồng sự kiện chính

1. Người dùng chọn chức năng "Tìm kiếm bãi đỗ xe".
2. Hệ thống hiển thị giao diện tìm kiếm.
3. Người dùng nhập thông tin tìm kiếm.
4. Người dùng nhấn "Tìm kiếm".
5. Hệ thống xử lý yêu cầu tìm kiếm.
6. Hệ thống hiển thị danh sách bãi đỗ phù hợp.
7. Người dùng chọn bãi đỗ để xem chi tiết.

### 2. Luồng ngoại lệ

**3.1. Người dùng nhập thiếu hoặc sai thông tin**

- 3.1.1. Hệ thống yêu cầu nhập lại.

**4.1. Người dùng không thực hiện thao tác tìm kiếm**

- 4.1.1. Hệ thống không xử lý và chờ thao tác.

**5.1. Không tìm thấy bãi đỗ phù hợp**

- 5.1.1. Hệ thống thông báo và gợi ý tìm kiếm khác.

**5.2. Lỗi xảy ra khi xử lý tìm kiếm**

- 5.2.1. Hệ thống thông báo lỗi và yêu cầu thử lại.

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, trang 137–138.*
