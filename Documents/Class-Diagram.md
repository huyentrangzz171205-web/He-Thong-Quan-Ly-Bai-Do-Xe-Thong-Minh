
# CLASS DIAGRAM – HỆ THỐNG QUẢN LÝ BÃI ĐỖ XE THÔNG MINH

## 1. Tổng quan

Biểu đồ lớp mô tả cấu trúc tĩnh của hệ thống quản lý bãi đỗ xe thông minh, thể hiện các lớp đối tượng, thuộc tính, phương thức và mối quan hệ giữa các lớp.

## 2. Biểu đồ lớp tổng quan

![Class Diagram](./Class-Diagram.png)

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, Hình 71, trang 204.*

## 3. Các lớp chính

| STT | Tên lớp | Vai trò |
|---:|---|---|
| 1 | NguoiDung | Quản lý thông tin và xác thực người dùng. |
| 2 | Xe | Lưu thông tin phương tiện và ghi nhận xe vào/ra bãi. |
| 3 | Ve | Quản lý thông tin vé, thời gian vào/ra và trạng thái vé. |
| 4 | ThanhToan | Xử lý thông tin và giao dịch thanh toán phí gửi xe. |
| 5 | BieuPhi | Quản lý mức phí và tính phí gửi xe. |
| 6 | Camera | Chụp ảnh phương tiện và nhận diện biển số. |
| 7 | BaiDoXe | Quản lý thông tin bãi đỗ và số lượng chỗ trống. |
| 8 | ViTriDo | Quản lý vị trí đỗ và trạng thái vị trí. |

## 4. Tài liệu tham khảo

- Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh.
- Hình 71: Biểu đồ lớp tổng quan (trang 204).
- Bảng 28–35: Mô tả chi tiết các lớp (trang 205–208).
