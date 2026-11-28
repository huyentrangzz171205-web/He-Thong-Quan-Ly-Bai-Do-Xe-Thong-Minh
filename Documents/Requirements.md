# YÊU CẦU CHỨC NĂNG – HỆ THỐNG QUẢN LÝ BÃI ĐỖ XE THÔNG MINH

## 1. Tổng quan

Tài liệu này trình bày các yêu cầu chức năng của Hệ thống quản lý bãi đỗ xe thông minh.

Hệ thống hỗ trợ quản lý hoạt động gửi xe, bao gồm ghi nhận xe vào/ra, quản lý vị trí đỗ, quản lý vé, tính phí, thanh toán, giám sát và thống kê hoạt động của bãi đỗ xe.

Nội dung được tổng hợp từ mục 2.4 – Yêu cầu chức năng trong báo cáo dự án.

## 2. Danh sách yêu cầu chức năng

| ID | Chức năng | Đối tượng sử dụng |
|---|---|---|
| FR-01 | Quản lý xe vào bãi | Nhân viên / Hệ thống |
| FR-02 | Quản lý xe ra bãi | Nhân viên / Hệ thống |
| FR-03 | Quản lý vị trí đỗ xe | Hệ thống |
| FR-04 | Quản lý vé tháng | Quản trị viên |
| FR-05 | Tính phí gửi xe | Hệ thống |
| FR-06 | Thanh toán | Nhân viên / Hệ thống |
| FR-07 | Thống kê doanh thu | Quản trị viên |
| FR-08 | Tra cứu lịch sử | Nhân viên / Quản trị viên |
| FR-09 | Quản lý người dùng | Quản trị viên |
| FR-10 | Cảnh báo và giám sát | Hệ thống |
| FR-11 | Cấu hình biểu phí | Quản trị viên |
| FR-12 | Báo cáo hệ thống | Quản trị viên |


## 3. Mô tả chi tiết yêu cầu chức năng

### FR-01. Quản lý xe vào bãi

**Mục đích:** Ghi nhận thông tin phương tiện khi xe đi vào bãi đỗ.

**Đối tượng sử dụng:** Nhân viên / Hệ thống.

**Mô tả yêu cầu:**
- Nhận diện biển số xe tự động thông qua camera hoặc hỗ trợ nhập biển số thủ công.
- Lưu trữ biển số, hình ảnh phương tiện và thời gian xe vào bãi.
- Kiểm tra tính hợp lệ của vé (vé tháng, vé lượt hoặc không tồn tại).
- Tạo bản ghi vé tương ứng trong cơ sở dữ liệu.
- Cập nhật số lượng xe trong bãi theo thời gian thực.
- Mở barrier khi thông tin phương tiện hợp lệ.

**Tham chiếu:** Báo cáo mục 2.4.1.1, trang 114–115.

### FR-02. Quản lý xe ra bãi

**Mục đích:** Kiểm soát phương tiện khi rời khỏi bãi đỗ.

**Đối tượng sử dụng:** Nhân viên / Hệ thống.

**Mô tả yêu cầu:**
- Nhận diện biển số xe tại cổng ra.
- Đối chiếu thông tin xe ra với dữ liệu xe đã vào bãi.
- Kiểm tra loại vé của phương tiện.
- Tính phí gửi xe đối với vé lượt.
- Hỗ trợ thanh toán trước khi mở barrier.
- Cập nhật trạng thái xe đã rời bãi.
- Lưu lịch sử giao dịch và thời gian xe ra.

**Tham chiếu:** Báo cáo mục 2.4.1.2, trang 115–116.


### FR-03. Quản lý vị trí đỗ xe

**Mục đích:** Theo dõi và quản lý trạng thái các vị trí đỗ xe trong bãi.

**Đối tượng sử dụng:** Hệ thống.

**Mô tả yêu cầu:**
- Thu thập dữ liệu từ cảm biến hoặc camera tại từng vị trí đỗ.
- Xác định trạng thái vị trí đỗ (còn trống / đã có xe).
- Cập nhật trạng thái vị trí theo thời gian thực.
- Tự động đề xuất vị trí đỗ phù hợp khi xe vào bãi.
- Cập nhật vị trí thành trạng thái trống khi xe rời bãi.
- Hiển thị sơ đồ bãi xe trực quan trên màn hình quản lý.

**Tham chiếu:** Báo cáo mục 2.4.1.3, trang 116–117.

### FR-04. Quản lý vé tháng

**Mục đích:** Quản lý thông tin và tình trạng vé tháng của khách hàng.

**Đối tượng sử dụng:** Quản trị viên.

**Mô tả yêu cầu theo Bảng 11:**
- Đăng ký vé tháng.
- Gia hạn vé tháng.
- Hủy vé tháng.
- Quản lý thông tin xe đăng ký theo gói dịch vụ.

**Lưu ý đối chiếu tài liệu:** Phần mô tả chi tiết tại mục 2.4.1.4 lại có tên là “Thống kê vé tháng”, tập trung vào theo dõi tình trạng vé, số lượng xe đăng ký và doanh thu vé tháng. Cần rà soát sự khác biệt này với nhóm trước khi chốt tài liệu.

**Tham chiếu:** Báo cáo Bảng 11, trang 113 và mục 2.4.1.4, trang 117–118.



### FR-05. Tính phí gửi xe

**Mục đích:** Tự động xác định chi phí gửi xe dựa trên thời gian gửi, loại xe và biểu phí được cấu hình.

**Đối tượng sử dụng:** Hệ thống.

**Mô tả yêu cầu:**
- Xác định thời gian gửi xe dựa trên thời gian vào và ra bãi.
- Kiểm tra loại vé của phương tiện.
- Áp dụng biểu phí theo loại xe và thời gian gửi (theo giờ, theo ngày, qua đêm).
- Xử lý trường hợp vé tháng được miễn phí hoặc hưởng ưu đãi.
- Tính tổng số tiền cần thanh toán.
- Chuyển kết quả tính phí sang chức năng thanh toán.
- Lưu trữ thông tin phí và lịch sử tính phí.

**Tham chiếu:** Báo cáo mục 2.4.1.5, trang 118–119.

### FR-06. Thanh toán

**Mục đích:** Hỗ trợ người dùng thanh toán phí gửi xe và lưu trữ thông tin giao dịch.

**Đối tượng sử dụng:** Nhân viên / Hệ thống.

**Mô tả yêu cầu:**
- Tiếp nhận kết quả tính phí từ chức năng tính phí gửi xe.
- Hiển thị số tiền cần thanh toán.
- Hỗ trợ các phương thức thanh toán: tiền mặt, mã QR và ví điện tử.
- Xử lý giao dịch thanh toán.
- Kiểm tra trạng thái giao dịch (thành công / thất bại).
- Lưu trữ thông tin giao dịch gồm thời gian, số tiền và phương thức thanh toán.
- Cập nhật trạng thái giao dịch sau khi thanh toán.
- Gửi tín hiệu mở barrier khi thanh toán thành công.

**Tham chiếu:** Báo cáo mục 2.4.1.6, trang 118–119.



### FR-07. Thống kê doanh thu

**Mục đích:** Tổng hợp và phân tích doanh thu từ hoạt động gửi xe, hỗ trợ nhà quản lý theo dõi hiệu quả vận hành.

**Đối tượng sử dụng:** Quản trị viên.

**Mô tả yêu cầu:**
- Thống kê doanh thu theo ngày, tháng và năm.
- Hỗ trợ thống kê theo loại xe và loại vé.
- Tổng hợp dữ liệu từ giao dịch, vé và xe.
- Hiển thị doanh thu dưới dạng bảng và biểu đồ.
- Hỗ trợ so sánh doanh thu giữa các khoảng thời gian.
- Cho phép xuất báo cáo dưới dạng PDF hoặc Excel.
- Đảm bảo dữ liệu thống kê đồng bộ với hệ thống thanh toán.

**Tham chiếu:** Báo cáo mục 2.4.1.7, trang 120–121.

### FR-08. Tra cứu lịch sử

**Mục đích:** Cho phép người dùng tra cứu lịch sử hoạt động của hệ thống để kiểm tra thông tin, xử lý sự cố và giải quyết khiếu nại.

**Đối tượng sử dụng:** Nhân viên / Quản trị viên.

**Mô tả yêu cầu:**
- Tra cứu theo biển số xe.
- Tra cứu theo khoảng thời gian.
- Lọc theo loại giao dịch (vào bãi, ra bãi, thanh toán).
- Hiển thị thông tin xe, thời gian vào/ra, số tiền đã thanh toán và hình ảnh xe (nếu có).
- Cho phép xem chi tiết từng bản ghi.
- Hỗ trợ xuất dữ liệu dưới dạng PDF hoặc Excel.
- Phân quyền truy cập theo vai trò người dùng.

**Tham chiếu:** Báo cáo mục 2.4.1.8, trang 121–122.



### FR-09. Quản lý người dùng

**Mục đích:** Quản lý tài khoản và phân quyền người dùng trong hệ thống.

**Đối tượng sử dụng:** Quản trị viên.

**Mô tả yêu cầu:**
- Cho phép tạo tài khoản người dùng mới.
- Cập nhật thông tin tài khoản.
- Xóa hoặc khóa tài khoản người dùng.
- Phân quyền theo vai trò: Quản trị viên, Quản lý và Nhân viên.
- Kiểm soát quyền truy cập theo vai trò.
- Lưu trữ thông tin người dùng an toàn, bao gồm mã hóa mật khẩu.
- Ghi nhận lịch sử hoạt động của người dùng.
- Hỗ trợ tìm kiếm và lọc danh sách người dùng.

**Tham chiếu:** Báo cáo mục 2.4.1.9, trang 122–123.

### FR-10. Cảnh báo và giám sát

**Mục đích:** Giám sát hoạt động của bãi xe, phát hiện các tình huống bất thường và đưa ra cảnh báo kịp thời.

**Đối tượng sử dụng:** Hệ thống.

**Mô tả yêu cầu:**
- Theo dõi dữ liệu từ camera, cảm biến và cơ sở dữ liệu.
- Phát hiện các tình huống bất thường như biển số xe vào và ra không khớp, xe gửi quá thời gian quy định, xe chưa thanh toán nhưng cố ra bãi hoặc truy cập trái phép.
- Hiển thị cảnh báo trên màn hình quản lý.
- Gửi thông báo đến nhân viên khi phát hiện sự cố.
- Hỗ trợ nhân viên kiểm tra và xử lý sự cố.
- Lưu trữ lịch sử cảnh báo và kết quả xử lý.
- Đồng bộ dữ liệu với các chức năng quản lý xe vào/ra, thanh toán và người dùng.

**Tham chiếu:** Báo cáo mục 2.4.1.10, trang 123–124.



### FR-11. Cấu hình biểu phí

**Mục đích:** Cho phép quản trị viên thiết lập và điều chỉnh mức phí gửi xe theo loại phương tiện và thời gian gửi.

**Đối tượng sử dụng:** Quản trị viên.

**Mô tả yêu cầu:**
- Cho phép thêm mới biểu phí.
- Cập nhật biểu phí hiện có.
- Xóa hoặc vô hiệu hóa biểu phí.
- Thiết lập biểu phí theo loại xe và khung thời gian (giờ, ngày, qua đêm).
- Hỗ trợ các mức giá đặc biệt như giờ cao điểm, ưu đãi và miễn phí.
- Lưu trữ lịch sử thay đổi biểu phí.
- Đảm bảo dữ liệu biểu phí đồng bộ với chức năng tính phí gửi xe.
- Chỉ quản trị viên được phép cấu hình biểu phí.

**Tham chiếu:** Báo cáo mục 2.4.1.11, trang 124–125.

### FR-12. Báo cáo hệ thống

**Mục đích:** Tổng hợp thông tin hoạt động của bãi đỗ xe, hỗ trợ nhà quản lý theo dõi và đánh giá hiệu quả vận hành.

**Đối tượng sử dụng:** Quản trị viên.

**Mô tả yêu cầu:**
- Hỗ trợ các loại báo cáo: doanh thu, lượt xe ra/vào, vé tháng, sự cố và cảnh báo.
- Cho phép lựa chọn khoảng thời gian cần báo cáo.
- Truy xuất và tổng hợp dữ liệu từ các chức năng liên quan.
- Hiển thị báo cáo dưới dạng bảng dữ liệu và biểu đồ.
- Cho phép lọc theo thời gian và các tiêu chí khác nhau.
- Hỗ trợ xuất báo cáo dưới dạng PDF hoặc Excel.
- Đảm bảo dữ liệu báo cáo đồng bộ với toàn hệ thống.
- Phân quyền truy cập báo cáo theo quy định của hệ thống.

**Tham chiếu:** Báo cáo mục 2.4.1.12, trang 125–126.





