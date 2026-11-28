# MA TRẬN TRUY VẾT YÊU CẦU (RTM) (RTM)

## 1. Giới thiệu

Requirement Traceability Matrix (RTM) là ma trận truy vết yêu cầu, được sử dụng để liên kết các yêu cầu chức năng (Functional Requirements) với các ca sử dụng (Use Cases) tương ứng trong hệ thống quản lý bãi đỗ xe thông minh.

Tài liệu giúp theo dõi mức độ bao phủ của yêu cầu, xác định những yêu cầu chưa có ca sử dụng tương ứng và hỗ trợ kiểm soát tính nhất quán giữa các tài liệu phân tích.

## 2. Ma trận truy vết yêu cầu

| Mã yêu cầu | Tên yêu cầu | Use Case liên quan | Mức độ liên kết |
|---|---|---|---|
| FR-01 | Quản lý xe vào bãi | UC06 – Kiểm soát xe vào | Trực tiếp |
| FR-02 | Quản lý xe ra bãi | UC07 – Kiểm soát xe ra | Trực tiếp |
| FR-03 | Quản lý vị trí đỗ xe | UC09 – Quản lý sơ đồ bãi đỗ | Trực tiếp |
| FR-04 | Quản lý vé tháng | UC05 – Quản lý vé tháng | Trực tiếp |
| FR-05 | Tính phí gửi xe | UC07 – Kiểm soát xe ra | Trực tiếp |
| FR-06 | Thanh toán | UC08 – Thanh toán phí đỗ xe | Trực tiếp |
| FR-07 | Thống kê doanh thu | UC10 – Thống kê và báo cáo | Trực tiếp |
| FR-08 | Tra cứu lịch sử | Chưa xác định Use Case tương ứng | Cần bổ sung |
| FR-09 | Quản lý người dùng | UC01 – Đăng ký tài khoản; UC02 – Đăng nhập hệ thống | Một phần |
| FR-10 | Cảnh báo và giám sát | UC11 – Giám sát thiết bị IoT | Trực tiếp |
| FR-11 | Cấu hình biểu phí | Chưa xác định Use Case tương ứng | Cần bổ sung |
| FR-12 | Báo cáo hệ thống | UC10 – Thống kê và báo cáo | Trực tiếp |

## 3. Nhận xét về ma trận truy vết

- Phần lớn yêu cầu chức năng đã có ca sử dụng tương ứng trong tài liệu Use Case.
- FR-08 (Tra cứu lịch sử) chưa có ca sử dụng độc lập thể hiện rõ chức năng này.
- FR-09 (Quản lý người dùng) mới được liên kết một phần với chức năng đăng ký và đăng nhập; chưa thể hiện đầy đủ nghiệp vụ quản trị người dùng.
- FR-11 (Cấu hình biểu phí) chưa có ca sử dụng tương ứng trong danh sách hiện tại.

## 4. Kết luận

Ma trận RTM giúp kiểm tra mối liên hệ giữa yêu cầu chức năng và các ca sử dụng của hệ thống. Qua quá trình đối chiếu, tài liệu xác định được những yêu cầu đã có liên kết và những nội dung cần xem xét bổ sung để tăng mức độ bao phủ yêu cầu.

**Phạm vi tài liệu:** Ma trận được xây dựng dựa trên danh sách 12 yêu cầu chức năng và 12 ca sử dụng trong tài liệu phân tích hệ thống quản lý bãi đỗ xe thông minh.
