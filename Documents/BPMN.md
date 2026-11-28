# MÔ HÌNH HÓA QUY TRÌNH NGHIỆP VỤ (BPMN)

## 1. Quy trình tiếp nhận xe vào bãi

### 1.1. Mục đích

Mô tả quy trình tiếp nhận và ghi nhận thông tin phương tiện khi xe đi vào bãi đỗ. Hệ thống sử dụng camera nhận diện biển số để tự động ghi nhận thông tin, kiểm tra vé và cập nhật dữ liệu xe.

### 1.2. Đối tượng tham gia

| Đối tượng | Vai trò |
|---|---|
| Người gửi xe | Đưa phương tiện đến cổng vào bãi |
| Hệ thống | Nhận diện biển số, kiểm tra vé và lưu thông tin |
| Nhân viên bãi xe | Hỗ trợ nhập biển số thủ công khi hệ thống không nhận diện được |

### 1.3. Các bước trong quy trình

| STT | Đối tượng thực hiện | Hoạt động |
|---:|---|---|
| 1 | Người gửi xe | Di chuyển xe đến cổng vào và dừng tại vị trí camera |
| 2 | Hệ thống | Chụp ảnh và nhận diện biển số xe |
| 3 | Hệ thống | Kiểm tra trạng thái vé trong cơ sở dữ liệu |
| 4 | Hệ thống | Xác định loại vé: vé tháng hoặc vé lượt |
| 5 | Hệ thống | Ghi nhận lượt vào đối với vé tháng hợp lệ hoặc tạo bản ghi mới đối với vé lượt |
| 6 | Hệ thống | Tạo vé điện tử và liên kết biển số, hình ảnh với ID vé |
| 7 | Hệ thống | Ghi nhận thời gian vào và cập nhật trạng thái xe trong bãi |
| 8 | Hệ thống | Mở barrier cho xe vào khi thông tin hợp lệ |

### 1.4. Luồng ngoại lệ

- **Không nhận diện được biển số:** Nhân viên hỗ trợ nhập biển số thủ công.
- **Vé không hợp lệ, hết hạn hoặc bị khóa:** Hệ thống thông báo tình trạng vé để xử lý.
- **Thông tin hợp lệ:** Hệ thống tiếp tục ghi nhận xe và mở barrier.

### 1.5. Sơ đồ BPMN

![Sơ đồ BPMN quy trình tiếp nhận xe vào bãi](BPMN-Quy-trinh-xe-vao.png)

*Sơ đồ BPMN do cá nhân xây dựng bổ sung cho Portfolio, dựa trên quy trình mô tả trong báo cáo nhóm.*

**Tham chiếu:** Báo cáo nhóm, mục 2.4.1.1 – Quản lý xe vào bãi, trang 114–115.
