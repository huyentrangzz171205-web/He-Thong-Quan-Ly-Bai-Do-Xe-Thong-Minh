
# MÔ TẢ CHI TIẾT CÁC LỚP – HỆ THỐNG QUẢN LÝ BÃI ĐỖ XE THÔNG MINH

Tài liệu mô tả thuộc tính, kiểu dữ liệu, phương thức và ý nghĩa của 8 lớp chính trong biểu đồ lớp.

## 1. Lớp NguoiDung

**Bảng 28 – Mô tả chi tiết lớp người dùng**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maNguoiDung | string | Mã người dùng |
| tenDangNhap | string | Họ tên đầy đủ của người dùng |
| matKhau | string | Mật khẩu dùng để đăng nhập của người dùng |
| vaiTro | string | Vai trò của người dùng |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| dangNhap() | boolean | Kiểm tra thông tin đăng nhập của người dùng |
| dangXuat() | void | Thực hiện đăng xuất khỏi hệ thống |

## 2. Lớp ThanhToan

**Bảng 29 – Mô tả chi tiết lớp thanh toán**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maThanhToan | string | Mã thanh toán |
| soTien | double | Số tiền cần thanh toán |
| phuongThuc | string | Phương thức thanh toán |
| thoiGianThanhToan | date | Thời gian thực hiện thanh toán |
| trangThai | string | Trạng thái thanh toán, ví dụ: thành công, thất bại,... |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| xuLyThanhToan() | void | Xử lý giao dịch thanh toán phí gửi xe |

## 3. Lớp BieuPhi

**Bảng 30 – Mô tả chi tiết lớp biểu phí**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maPhi | string | Mã biểu phí |
| loaiXe | string | Loại xe áp dụng mức phí |
| giaTien | double | Mức giá áp dụng cho loại xe hoặc loại vé tương ứng |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| tinhPhi() | double | Tính phí gửi xe dựa trên loại xe, loại vé và thời gian gửi |

## 4. Lớp Camera

**Bảng 31 – Mô tả chi tiết lớp camera**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maCamera | string | Mã camera |
| viTri | string | Vị trí lắp đặt camera |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| chupAnh() | string | Chụp ảnh phương tiện khi xe vào hoặc xe ra |
| nhanDienBienSo() | string | Nhận diện biển số xe từ hình ảnh camera ghi nhận |

## 5. Lớp BaiDoXe

**Bảng 32 – Mô tả chi tiết lớp bãi đỗ xe**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maBai | string | Mã bãi xe |
| sucChua | int | Sức chứa tối đa của bãi xe |
| soLuongXe | int | Số lượng xe hiện có trong bãi |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| capNhat() | void | Cập nhật thông tin bãi xe |
| layChoTrong() | int | Số lượng chỗ trống còn lại trong bãi gửi xe |

## 6. Lớp ViTriDo

**Bảng 33 – Mô tả chi tiết lớp vị trí đỗ**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maViTri | string | Mã vị trí đỗ xe |
| trangThai | string | Trạng thái của vị trí đỗ |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| capNhatTrangThai() | void | Cập nhật trạng thái vị trí đỗ khi xe vào hoặc ra khỏi bãi |

## 7. Lớp Ve

**Bảng 34 – Mô tả chi tiết lớp vé**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| maVe | string | Mã vé xe |
| loaiVe | string | Loại vé (vé lượt/vé tháng) |
| thoiGianVao | date | Thời gian xe vào bãi |
| thoiGianRa | date | Thời gian xe ra bãi |
| trangThai | string | Trạng thái vé |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| taoVe() | void | Tạo mới vé khi xe vào bãi |
| kiemTraVe() | boolean | Kiểm tra tính hợp lệ của vé |

## 8. Lớp Xe

**Bảng 35 – Mô tả chi tiết lớp xe**

### Thuộc tính

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| bienSo | string | Dùng để nhận diện phương tiện |
| loaiXe | string | Loại phương tiện |

### Phương thức

| Tên | Kiểu dữ liệu trả về | Mô tả |
|---|---|---|
| vaoBai() | void | Ghi nhận thông tin xe vào bãi |
| raBai() | void | Ghi nhận thông tin xe ra bãi |

---

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, Bảng 28–35, trang 205–208.*
