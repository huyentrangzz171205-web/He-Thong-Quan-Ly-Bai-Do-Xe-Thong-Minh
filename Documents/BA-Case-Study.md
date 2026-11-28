# PHÂN TÍCH QUY TRÌNH KIỂM SOÁT XE VÀO BÃI

## 1. Tổng quan dự án

**Tên dự án:** Hệ thống quản lý bãi đỗ xe thông minh

**Loại dự án:** Dự án học tập theo nhóm

**Vai trò:** Thành viên tham gia phân tích yêu cầu và mô hình hóa nghiệp vụ

**Nghiệp vụ được lựa chọn:** Kiểm soát xe vào bãi (Check-in)

## 2. Bối cảnh nghiệp vụ

Trong hoạt động quản lý bãi đỗ xe, việc ghi nhận phương tiện khi vào bãi cần đảm bảo thông tin chính xác, hỗ trợ kiểm soát lượt xe và quản lý vé gửi xe.

Quy trình tiếp nhận xe sử dụng camera nhận diện biển số (ANPR) để ghi nhận thông tin phương tiện. Hệ thống kiểm tra trạng thái vé, lưu thời gian vào và cập nhật dữ liệu xe.

Trong trường hợp camera không nhận diện được biển số, nhân viên có thể hỗ trợ nhập thông tin thủ công.

## 3. Mục tiêu nghiệp vụ

- Tự động ghi nhận thông tin phương tiện khi vào bãi.
- Kiểm tra trạng thái và loại vé của phương tiện.
- Lưu trữ biển số, hình ảnh và thời gian xe vào.
- Hỗ trợ xử lý trường hợp camera không nhận diện được biển số.
- Chỉ cho phép xe vào khi thông tin hợp lệ.

## 4. Các bên liên quan (Stakeholders)

| Đối tượng | Vai trò |
|---|---|
| Người gửi xe | Đưa phương tiện đến cổng vào bãi |
| Hệ thống | Nhận diện biển số, kiểm tra vé và ghi nhận dữ liệu |
| Nhân viên vận hành | Hỗ trợ xử lý khi hệ thống không nhận diện được biển số |

## 5. Phân tích yêu cầu nghiệp vụ

### 5.1. Yêu cầu chức năng

| Mã | Yêu cầu |
|---|---|
| FR-01 | Nhận diện và ghi nhận thông tin xe vào bãi |
| FR-02 | Kiểm tra trạng thái vé trong cơ sở dữ liệu |
| FR-03 | Phân biệt vé tháng và vé lượt |
| FR-04 | Tạo vé điện tử cho phiên gửi xe |
| FR-05 | Lưu biển số, hình ảnh và thời gian vào |
| FR-06 | Cập nhật trạng thái xe trong bãi |
| FR-07 | Hỗ trợ nhập biển số thủ công khi nhận diện thất bại |
| FR-08 | Mở barrier khi thông tin hợp lệ |

*Lưu ý: Các mã FR trong bảng này là mã phân rã riêng cho phạm vi Case Study, không thay thế mã FR trong tài liệu Requirements.md.*

### 5.2. Quy tắc nghiệp vụ

- Xe có vé tháng hợp lệ: Hệ thống xác nhận và ghi nhận lượt vào.
- Xe sử dụng vé lượt: Hệ thống tạo bản ghi mới cho phiên gửi xe.
- Camera không nhận diện được biển số: Nhân viên hỗ trợ nhập thủ công.
- Thông tin không hợp lệ: Hệ thống thông báo và không cho xe vào.
- Thông tin hợp lệ: Hệ thống ghi nhận dữ liệu và mở barrier.

## 6. Mô hình hóa quy trình nghiệp vụ

Quy trình được phân chia thành ba đối tượng tham gia:

- Người gửi xe.
- Hệ thống.
- Nhân viên bãi xe.

Luồng nghiệp vụ chính:

1. Xe di chuyển đến cổng vào.
2. Camera chụp ảnh và nhận diện biển số.
3. Hệ thống kiểm tra trạng thái vé.
4. Phân loại vé tháng hoặc vé lượt.
5. Ghi nhận lượt vào hoặc tạo bản ghi phiên gửi xe.
6. Tạo vé điện tử và liên kết dữ liệu.
7. Cập nhật thời gian vào và trạng thái xe.
8. Mở barrier khi thông tin hợp lệ.

Luồng ngoại lệ: Nếu không nhận diện được biển số, nhân viên hỗ trợ nhập thông tin thủ công.

**Sơ đồ sử dụng:** BPMN – Quy trình tiếp nhận xe vào bãi.

## 7. Kết quả phân tích

Thông qua việc phân tích nghiệp vụ, quy trình kiểm soát xe vào bãi được mô tả thành các hoạt động cụ thể, xác định được các đối tượng tham gia, yêu cầu chức năng và các trường hợp ngoại lệ.

Các tài liệu liên quan được xây dựng hoặc đối chiếu gồm:

- Use Case Description.
- Functional Requirements.
- Glossary.
- BPMN.
- Requirement Traceability Matrix.

## 8. Phạm vi đóng góp cá nhân

Trong dự án nhóm, phần công việc cá nhân tham gia bao gồm:

- Phân tích vấn đề và xác định các chức năng cần có của hệ thống.
- Xác định các đối tượng tham gia và nhu cầu của từng nhóm.
- Xây dựng danh sách và mô tả chi tiết yêu cầu chức năng.
- Xây dựng Glossary.
- Tham gia thiết kế biểu đồ lớp tổng quan và mô tả các lớp.

Ngoài ra, sơ đồ BPMN trong Portfolio được cá nhân xây dựng bổ sung dựa trên phần mô tả quy trình kiểm soát xe vào bãi trong báo cáo nhóm.

## 9. Tài liệu tham chiếu

- Báo cáo nhóm: Hệ thống quản lý bãi đỗ xe thông minh.
- Mục 2.4.1.1 – Quản lý xe vào bãi, trang 114–115.
- Mục 3.1.4.6 – Ca sử dụng kiểm soát xe vào, trang 141.
- Tài liệu Use Case Description, Requirements và BPMN trong thư mục Documents của Portfolio.
