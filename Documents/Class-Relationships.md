
# MỐI QUAN HỆ GIỮA CÁC LỚP

## 1. Tổng quan

Biểu đồ lớp của hệ thống quản lý bãi đỗ xe thông minh thể hiện mối quan hệ giữa 8 lớp chính. Các mối quan hệ được thể hiện thông qua đường liên kết và bội số giữa các lớp.

## 2. Các mối quan hệ chính

| STT | Các lớp | Bội số | Ý nghĩa |
|---:|---|---|---|
| 1 | Xe – Ve | 1 – n | Một xe có thể gắn với nhiều vé; mỗi vé liên kết với một xe. |
| 2 | NguoiDung – Ve | 1 – n | Một người dùng có thể liên kết với nhiều vé; mỗi vé liên kết với một người dùng. |
| 3 | Ve – ThanhToan | 1 – 0..1 | Một vé có thể có tối đa một thông tin thanh toán; mỗi thông tin thanh toán gắn với một vé. |
| 4 | Ve – BieuPhi | n – 1 | Nhiều vé có thể áp dụng cùng một biểu phí. |
| 5 | BaiDoXe – ViTriDo | 1 – n | Một bãi đỗ xe có nhiều vị trí đỗ; mỗi vị trí thuộc một bãi đỗ xe. |

## 3. Giải thích bội số

| Ký hiệu | Ý nghĩa |
|---|---|
| 1 | Một đối tượng |
| n | Nhiều đối tượng |
| 0..1 | Không có hoặc có tối đa một đối tượng |

## 4. Nhận xét

Các mối quan hệ trong biểu đồ thể hiện cách các đối tượng phối hợp với nhau trong quá trình quản lý bãi đỗ xe:

- Lớp Xe và Ve hỗ trợ quản lý thông tin phương tiện và vé gửi xe.
- Lớp NguoiDung liên kết với Ve để quản lý vé của người dùng.
- Lớp Ve liên kết với ThanhToan và BieuPhi để phục vụ nghiệp vụ thanh toán phí gửi xe.
- Lớp BaiDoXe và ViTriDo hỗ trợ quản lý sức chứa và tình trạng các vị trí đỗ.

*Nguồn: Báo cáo nhóm – Hệ thống quản lý bãi đỗ xe thông minh, Hình 71, trang 204.*
