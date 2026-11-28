# Documents

Tài liệu phân tích và thiết kế hệ thống quản lý bãi đỗ xe thông minh.


## Biểu đồ Use Case tổng quan

Biểu đồ mô tả các tác nhân và chức năng chính của hệ thống quản lý bãi đỗ xe thông minh.

![Biểu đồ Use Case tổng quan](./Use-Case-Tong-Quan.png)


## 1. Các tác nhân (Actors)

Hệ thống có 4 nhóm tác nhân chính:

| Tác nhân | Vai trò |
|---|---|
| Người sử dụng bãi đỗ xe | Tìm kiếm bãi đỗ, đặt chỗ, quản lý vé tháng, thanh toán và gửi phản hồi |
| Nhân viên vận hành bãi đỗ xe | Quản lý xe ra/vào, kiểm soát hoạt động bãi đỗ và xử lý sự cố |
| Quản lý hệ thống (Admin) | Quản lý hồ sơ bãi đỗ, phân quyền người dùng, cấu hình hệ thống và xem thống kê, báo cáo |
| Nhân viên chăm sóc khách hàng | Tiếp nhận và xử lý phản hồi từ người sử dụng |

## 2. Các chức năng chính (Use Cases)

Hệ thống gồm 12 ca sử dụng chính:

| Mã | Chức năng | Mô tả |
|---|---|---|
| UC01 | Đăng ký tài khoản | Đăng ký tài khoản bằng email hoặc số điện thoại |
| UC02 | Đăng nhập hệ thống | Đăng nhập để truy cập các chức năng tương ứng |
| UC03 | Tìm kiếm bãi đỗ xe | Tìm kiếm theo vị trí, giá tiền và tình trạng chỗ trống |
| UC04 | Đặt chỗ đỗ xe | Chọn vị trí và thời gian dự kiến để giữ chỗ |
| UC05 | Quản lý vé tháng | Đăng ký hoặc gia hạn vé gửi xe |
| UC06 | Kiểm soát xe vào | Nhận diện biển số hoặc quét QR để ghi nhận xe vào |
| UC07 | Kiểm soát xe ra | Đối soát biển số, tính thời gian đỗ và phí gửi xe |
| UC08 | Thanh toán phí đỗ xe | Thanh toán qua ví điện tử, thẻ ngân hàng hoặc tài khoản trả trước |
| UC09 | Quản lý sơ đồ bãi đỗ | Cập nhật trạng thái vị trí đỗ và khu vực bảo trì |
| UC10 | Thống kê và báo cáo | Theo dõi doanh thu, lưu lượng xe và hiệu suất khai thác |
| UC11 | Giám sát thiết bị IoT | Theo dõi camera AI, cảm biến và barie tự động |
| UC12 | Xử lý phản hồi/sự cố | Tiếp nhận và xử lý khiếu nại hoặc sự cố kỹ thuật |

