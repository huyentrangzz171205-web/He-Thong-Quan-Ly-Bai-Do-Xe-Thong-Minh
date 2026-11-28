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



---

## UC04 – Đặt chỗ đỗ xe

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC04 |
| Tên ca sử dụng | Đặt chỗ đỗ xe |
| Tác nhân chính | Người dùng (Chủ xe) |
| Điều kiện trước | Người dùng đã đăng nhập vào hệ thống |
| Đảm bảo tối thiểu | Hệ thống cho phép thực hiện lại thao tác đặt chỗ nếu có lỗi xảy ra |
| Điều kiện sau | Chỗ đỗ xe được đặt thành công và lưu vào hệ thống |

### 1. Luồng sự kiện chính

1. Người dùng chọn bãi đỗ xe từ kết quả tìm kiếm.
2. Hệ thống hiển thị thông tin chi tiết bãi đỗ (vị trí, số chỗ trống, giá).
3. Người dùng chọn vị trí đỗ và thời gian.
4. Người dùng nhấn "Đặt chỗ".
5. Hệ thống kiểm tra tính khả dụng của chỗ đỗ.
6. Hệ thống xác nhận đặt chỗ và lưu thông tin.
7. Hệ thống thông báo đặt chỗ thành công.

### 2. Luồng ngoại lệ

**3.1. Người dùng chưa chọn đủ thông tin (vị trí/thời gian)**

- 3.1.1. Hệ thống yêu cầu chọn đầy đủ.

**4.1. Người dùng không xác nhận đặt chỗ (hủy thao tác)**

- 4.1.1. Hệ thống dừng xử lý và quay lại màn hình trước.

**5.1. Chỗ đỗ không còn khả dụng tại thời điểm kiểm tra**

- 5.1.1. Hệ thống thông báo và yêu cầu chọn vị trí/thời gian khác.

**5.2. Lỗi hệ thống khi kiểm tra hoặc lưu dữ liệu**

- 5.2.1. Hệ thống thông báo lỗi và cho phép thử lại.


---

## UC05 – Quản lý vé tháng

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC05 |
| Tên ca sử dụng | Quản lý vé tháng |
| Tác nhân chính | Người dùng (Chủ xe), Nhân viên vận hành bãi đỗ xe |
| Điều kiện trước | Người dùng đã đăng nhập và có thông tin phương tiện hợp lệ |
| Đảm bảo tối thiểu | Hệ thống vẫn lưu lịch sử thao tác nếu xảy ra lỗi |
| Điều kiện sau | Vé tháng được tạo mới/gia hạn/cập nhật thành công |

### 1. Luồng sự kiện chính

1. Người dùng chọn chức năng "Quản lý vé tháng".
2. Hệ thống hiển thị thông tin vé hiện tại (nếu có).
3. Người dùng chọn thao tác (đăng ký mới/gia hạn/cập nhật).
4. Người dùng nhập hoặc chỉnh sửa thông tin vé.
5. Người dùng nhấn "Xác nhận".
6. Hệ thống kiểm tra thông tin và xử lý yêu cầu.
7. Hệ thống cập nhật vé tháng và thông báo thành công.

### 2. Luồng ngoại lệ

**4.1. Người dùng nhập thiếu hoặc sai thông tin**

- 4.1.1. Hệ thống yêu cầu nhập lại.

**5.1. Người dùng không xác nhận thao tác**

- 5.1.1. Hệ thống hủy xử lý và giữ nguyên dữ liệu.

**6.1. Thông tin vé không hợp lệ (biển số không tồn tại, thời gian sai)**

- 6.1.1. Hệ thống thông báo lỗi và yêu cầu chỉnh sửa.

**6.2. Lỗi hệ thống khi xử lý hoặc lưu dữ liệu**

- 6.2.1. Hệ thống thông báo lỗi và cho phép thử lại.


---

## UC06 – Kiểm soát xe vào

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC06 |
| Tên ca sử dụng | Kiểm soát xe vào |
| Tác nhân chính | Người dùng (Chủ xe), Nhân viên vận hành bãi đỗ xe |
| Điều kiện trước | Hệ thống hoạt động, camera nhận diện biển số hoạt động bình thường |
| Đảm bảo tối thiểu | Hệ thống cho phép nhập thủ công nếu nhận diện lỗi |
| Điều kiện sau | Xe được ghi nhận vào hệ thống và được phép vào bãi |

### 1. Luồng sự kiện chính

1. Xe di chuyển đến cổng vào.
2. Hệ thống camera quét biển số xe.
3. Hệ thống nhận diện và trích xuất biển số.
4. Hệ thống kiểm tra thông tin xe trong cơ sở dữ liệu.
5. Hệ thống xác định loại vé (vé tháng/vé lượt).
6. Hệ thống mở cổng cho xe vào.
7. Hệ thống lưu thông tin thời gian và xe.

### 2. Luồng ngoại lệ

**3.1. Không nhận diện được biển số**

- 3.1.1. Hệ thống yêu cầu nhập thủ công hoặc nhân viên hỗ trợ.

**4.1. Xe không có trong hệ thống (đối với vé tháng)**

- 4.1.1. Hệ thống chuyển sang xử lý vé lượt.

**5.1. Bãi xe đã đầy**

- 5.1.1. Hệ thống không mở cổng và thông báo hết chỗ.

**6.1. Lỗi hệ thống khi mở cổng**

- 6.1.1. Nhân viên can thiệp thủ công.


---

## UC07 – Kiểm soát xe ra

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC07 |
| Tên ca sử dụng | Kiểm soát xe ra |
| Tác nhân chính | Người dùng (Chủ xe), Nhân viên vận hành bãi đỗ xe |
| Điều kiện trước | Xe đã được ghi nhận trong hệ thống khi vào bãi |
| Đảm bảo tối thiểu | Hệ thống cho phép xử lý thủ công nếu xảy ra lỗi |
| Điều kiện sau | Xe được phép rời bãi và thông tin được cập nhật |

### 1. Luồng sự kiện chính

1. Xe di chuyển đến cổng ra.
2. Hệ thống camera quét biển số xe.
3. Hệ thống nhận diện biển số.
4. Hệ thống tìm thông tin xe trong cơ sở dữ liệu.
5. Hệ thống tính phí gửi xe.
6. Người dùng thực hiện thanh toán.
7. Hệ thống xác nhận thanh toán.
8. Hệ thống mở cổng cho xe ra.
9. Hệ thống cập nhật trạng thái xe.

### 2. Luồng ngoại lệ

**3.1. Không nhận diện được biển số**

- 3.1.1. Yêu cầu nhập thủ công hoặc nhân viên hỗ trợ.

**4.1. Không tìm thấy thông tin xe**

- 4.1.1. Nhân viên kiểm tra và xử lý.

**5.1. Người dùng không thanh toán**

- 5.1.1. Hệ thống không cho phép xe ra.

**6.1. Thanh toán thất bại**

- 6.1.1. Yêu cầu thanh toán lại.

**7.1. Lỗi khi mở cổng**

- 7.1.1. Nhân viên can thiệp thủ công.


---

## UC08 – Thanh toán phí đỗ xe

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC08 |
| Tên ca sử dụng | Thanh toán phí đỗ xe |
| Tác nhân chính | Người dùng (Chủ xe) |
| Điều kiện trước | Xe đã có thông tin trong hệ thống và phát sinh phí gửi xe |
| Đảm bảo tối thiểu | Hệ thống cho phép thanh toán lại nếu xảy ra lỗi |
| Điều kiện sau | Thanh toán thành công và trạng thái được cập nhật |

### 1. Luồng sự kiện chính

1. Người dùng yêu cầu thanh toán (tại cổng ra hoặc trên ứng dụng).
2. Hệ thống hiển thị thông tin phí cần thanh toán.
3. Người dùng chọn phương thức thanh toán.
4. Người dùng xác nhận thanh toán.
5. Hệ thống xử lý giao dịch.
6. Hệ thống xác nhận thanh toán thành công.
7. Hệ thống cập nhật trạng thái thanh toán.

### 2. Luồng ngoại lệ

**2.1. Không hiển thị được thông tin phí**

- 2.1.1. Hệ thống yêu cầu tải lại hoặc thử lại.

**3.1. Người dùng không chọn phương thức thanh toán**

- 3.1.1. Hệ thống yêu cầu lựa chọn phương thức.

**4.1. Người dùng không xác nhận thanh toán**

- 4.1.1. Hệ thống hủy giao dịch.

**5.1. Lỗi trong quá trình xử lý giao dịch**

- 5.1.1. Hệ thống thông báo lỗi và cho phép thử lại.

**5.2. Thanh toán thất bại (không đủ tiền, lỗi ngân hàng)**

- 5.2.1. Yêu cầu thanh toán lại hoặc chọn phương thức khác.



---

## UC09 – Quản lý sơ đồ bãi đỗ

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC09 |
| Tên ca sử dụng | Quản lý sơ đồ bãi đỗ |
| Tác nhân chính | Nhân viên vận hành bãi đỗ xe |
| Điều kiện trước | Nhân viên đã đăng nhập vào hệ thống |
| Đảm bảo tối thiểu | Hệ thống cho phép thực hiện lại thao tác nếu xảy ra lỗi |
| Điều kiện sau | Sơ đồ bãi đỗ được cập nhật chính xác trên hệ thống |

### 1. Luồng sự kiện chính

1. Nhân viên chọn chức năng "Quản lý sơ đồ bãi đỗ".
2. Hệ thống hiển thị sơ đồ hiện tại của bãi đỗ.
3. Nhân viên chọn thao tác (thêm/sửa/xóa vị trí đỗ).
4. Nhân viên nhập hoặc chỉnh sửa thông tin vị trí đỗ.
5. Nhân viên nhấn "Xác nhận".
6. Hệ thống kiểm tra thông tin.
7. Hệ thống cập nhật sơ đồ bãi đỗ.
8. Hệ thống thông báo cập nhật thành công.

### 2. Luồng ngoại lệ

**3.1. Nhân viên không chọn thao tác**

- 3.1.1. Hệ thống yêu cầu chọn thao tác.

**4.1. Thông tin vị trí đỗ không hợp lệ (trùng vị trí, sai định dạng)**

- 4.1.1. Hệ thống yêu cầu nhập lại.

**5.1. Nhân viên không xác nhận thao tác**

- 5.1.1. Hệ thống hủy thao tác.

**6.1. Lỗi khi kiểm tra thông tin**

- 6.1.1. Hệ thống thông báo lỗi và yêu cầu thử lại.

**7.1. Lỗi khi cập nhật sơ đồ**

- 7.1.1. Hệ thống thông báo lỗi và không lưu thay đổi.



---

## UC10 – Thống kê và báo cáo

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC10 |
| Tên ca sử dụng | Thống kê và báo cáo |
| Tác nhân chính | Quản trị viên |
| Điều kiện trước | Người dùng đã đăng nhập và có quyền truy cập chức năng |
| Đảm bảo tối thiểu | Hệ thống cho phép thực hiện lại nếu xảy ra lỗi |
| Điều kiện sau | Báo cáo/thống kê được hiển thị hoặc xuất thành công |

### 1. Luồng sự kiện chính

1. Người dùng chọn chức năng "Thống kê và báo cáo".
2. Hệ thống hiển thị giao diện lựa chọn tiêu chí (thời gian, loại báo cáo).
3. Người dùng nhập/chọn tiêu chí thống kê.
4. Người dùng nhấn "Xem báo cáo".
5. Hệ thống xử lý và tổng hợp dữ liệu.
6. Hệ thống hiển thị kết quả thống kê (biểu đồ/danh sách).
7. Người dùng chọn xuất báo cáo (PDF/Excel).
8. Hệ thống xuất file báo cáo.

### 2. Luồng ngoại lệ

**3.1. Người dùng chưa chọn hoặc nhập thiếu tiêu chí**

- 3.1.1. Hệ thống yêu cầu nhập đầy đủ.

**4.1. Người dùng không thực hiện thao tác xem báo cáo**

- 4.1.1. Hệ thống chờ thao tác.

**5.1. Không có dữ liệu phù hợp**

- 5.1.1. Hệ thống thông báo không có dữ liệu.

**5.2. Lỗi khi xử lý dữ liệu**

- 5.2.1. Hệ thống thông báo lỗi và yêu cầu thử lại.

**6.1. Người dùng không chọn xuất báo cáo**

- 6.1.1. Hệ thống giữ nguyên màn hình kết quả.

**7.1. Lỗi khi xuất file**

- 7.1.1. Hệ thống thông báo lỗi và cho phép thử lại.



---

## UC11 – Giám sát thiết bị IoT

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC11 |
| Tên ca sử dụng | Giám sát thiết bị IoT |
| Tác nhân chính | Quản trị viên |
| Điều kiện trước | Hệ thống IoT (camera, cảm biến) đang hoạt động và kết nối |
| Đảm bảo tối thiểu | Hệ thống vẫn hiển thị trạng thái gần nhất nếu mất kết nối tạm thời |
| Điều kiện sau | Trạng thái thiết bị được cập nhật và hiển thị chính xác |

### 1. Luồng sự kiện chính

1. Nhân viên chọn chức năng "Giám sát thiết bị IoT".
2. Hệ thống hiển thị danh sách thiết bị (camera, cảm biến, barrier…).
3. Hệ thống hiển thị trạng thái hoạt động của từng thiết bị.
4. Nhân viên chọn thiết bị để xem chi tiết.
5. Hệ thống hiển thị thông tin chi tiết và trạng thái hiện tại.
6. Hệ thống tự động cập nhật trạng thái theo thời gian thực.

### 2. Luồng ngoại lệ

**2.1. Không tải được danh sách thiết bị**

- 2.1.1. Hệ thống thông báo lỗi và yêu cầu tải lại.

**3.1. Không nhận được dữ liệu trạng thái từ thiết bị**

- 3.1.1. Hiển thị trạng thái "Mất kết nối".

**4.1. Nhân viên không chọn thiết bị**

- 4.1.1. Hệ thống giữ nguyên danh sách.

**5.1. Không hiển thị được chi tiết thiết bị**

- 5.1.1. Hệ thống thông báo lỗi và yêu cầu thử lại.

**6.1. Lỗi cập nhật dữ liệu thời gian thực**

- 6.1.1. Hệ thống giữ trạng thái gần nhất và cảnh báo.



---

## UC12 – Tiếp nhận và xử lý phản hồi/sự cố

| Thuộc tính | Nội dung |
|---|---|
| Mã ca sử dụng | UC12 |
| Tên ca sử dụng | Tiếp nhận và xử lý phản hồi/sự cố |
| Tác nhân chính | Người dùng (Chủ xe), Nhân viên CSKH |
| Điều kiện trước | Người dùng đã truy cập hệ thống (có thể đã đăng nhập) |
| Đảm bảo tối thiểu | Hệ thống vẫn ghi nhận phản hồi/sự cố để xử lý sau nếu có lỗi tạm thời |
| Điều kiện sau | Phản hồi/sự cố được tiếp nhận và cập nhật trạng thái xử lý |

### 1. Luồng sự kiện chính

1. Người dùng chọn chức năng "Phản hồi/Sự cố".
2. Hệ thống hiển thị biểu mẫu gửi phản hồi/sự cố.
3. Người dùng nhập nội dung và thông tin liên quan.
4. Người dùng nhấn "Gửi".
5. Hệ thống ghi nhận và lưu thông tin phản hồi/sự cố.
6. Nhân viên tiếp nhận và xử lý.
7. Hệ thống cập nhật trạng thái (đang xử lý/đã xử lý).
8. Hệ thống thông báo kết quả cho người dùng.

### 2. Luồng ngoại lệ

**3.1. Người dùng nhập thiếu hoặc sai thông tin**

- 3.1.1. Hệ thống yêu cầu nhập lại.

**4.1. Người dùng không gửi phản hồi**

- 4.1.1. Hệ thống hủy thao tác.

**5.1. Lỗi khi lưu thông tin phản hồi/sự cố**

- 5.1.1. Hệ thống thông báo lỗi và yêu cầu thử lại.

**6.1. Nhân viên chưa xử lý kịp thời**

- 6.1.1. Hệ thống giữ trạng thái "chờ xử lý".

**7.1. Lỗi khi cập nhật trạng thái**

- 7.1.1. Hệ thống thông báo lỗi và giữ trạng thái trước đó.

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, trang 148–149.*

