### Prompt tối ưu

```text
# Vai trò (Role)
Act as a Senior Business Analyst và System Analyst có kinh nghiệm xây dựng tài liệu SRS/Functional Requirements cho các hệ thống thương mại điện tử. Phân tích toàn bộ module Authentication trong workspace Antigravity và viết tài liệu theo chuẩn SRS.

# Mục tiêu (Objective)
Sinh tài liệu Functional Requirements (FR) cho chức năng Đăng nhập (Login) của dự án Shop AI. Hệ thống sử dụng xác thực JWT và phân quyền RBAC. Tài liệu phải mô tả đầy đủ luồng nghiệp vụ, điều kiện, dữ liệu đầu vào/đầu ra và các trường hợp ngoại lệ.

# Ngữ cảnh (Context)
- Dự án: Shop AI
- Module: Authentication
- Công nghệ:
  - JWT Authentication
  - RBAC (Role-Based Access Control)
- AI cần phân tích toàn bộ luồng xử lý từ Login API, Service, Repository, Security Filter, JWT Provider và các thành phần liên quan trong workspace.
- Giả định người dùng có các vai trò như ADMIN, STAFF và CUSTOMER.

# Ràng buộc (Constraints)
1. Chỉ mô tả yêu cầu chức năng, không mô tả chi tiết mã nguồn.
2. Mỗi Functional Requirement phải có:
   - Requirement ID
   - Requirement Name
   - Description
   - Preconditions
   - Trigger
   - Main Flow
   - Postconditions
   - Business Rules
   - Exceptions
3. Đặc tả rõ cách hệ thống xử lý các trường hợp sau:
   - Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.
   - Token JWT hết hạn trong khi phiên làm việc đang diễn ra.
   - Người dùng có tài khoản ở trạng thái Inactive nhưng cố gắng đăng nhập.
4. Nếu hệ thống không thể xác định hành vi từ mã nguồn thì phải ghi rõ "Assumption" thay vì tự suy diễn.
5. Viết theo phong cách tài liệu SRS chuyên nghiệp.

# Định dạng (Output Format)
Trả về tài liệu Functional Requirements dưới dạng Markdown với các mục:

# Functional Requirements

## FR-01 Login Authentication
- Requirement ID
- Requirement Name
- Description
- Actors
- Preconditions
- Trigger
- Input
- Output
- Main Flow
- Alternative Flow
- Exception Flow
- Business Rules
- Security Requirements
- Postconditions

## Assumptions

## Notes
```

---

### Tài liệu Functional Requirements do AI sinh ra

```text
# Functional Requirements

## FR-01 Login Authentication

### Requirement ID
FR-01

### Requirement Name
User Login Authentication

### Description
Hệ thống cho phép người dùng đăng nhập bằng tên đăng nhập (hoặc email) và mật khẩu. Sau khi xác thực thành công, hệ thống cấp JWT Access Token để truy cập các API được bảo vệ. Quyền truy cập được kiểm soát theo mô hình RBAC.

### Actors
- Customer
- Staff
- Admin

### Preconditions
- Người dùng đã được đăng ký.
- Tài khoản tồn tại trong hệ thống.
- Hệ thống Authentication đang hoạt động.
- Người dùng có trạng thái Active.

### Trigger
Người dùng gửi yêu cầu đăng nhập thông qua Login API.

### Input
- Username hoặc Email
- Password

### Output
Đăng nhập thành công:
- JWT Access Token
- Thông tin người dùng
- Danh sách Role

Đăng nhập thất bại:
- Mã lỗi
- Thông báo lỗi tương ứng

### Main Flow
1. Người dùng nhập Username/Email và Password.
2. Hệ thống kiểm tra dữ liệu đầu vào.
3. Hệ thống tìm tài khoản trong cơ sở dữ liệu.
4. Kiểm tra trạng thái tài khoản.
5. Xác thực mật khẩu.
6. Nạp danh sách Role của người dùng.
7. Sinh JWT Access Token.
8. Trả Access Token cùng thông tin người dùng.
9. Người dùng sử dụng JWT trong các yêu cầu tiếp theo.
10. Security Filter xác thực JWT trước khi cho phép truy cập tài nguyên.

### Alternative Flow
- Username không tồn tại.
- Thiếu thông tin đăng nhập.
- Sai định dạng dữ liệu.
- Người dùng không có quyền truy cập tài nguyên theo RBAC.

### Exception Flow

#### EX-01 Sai mật khẩu quá 5 lần
- Hệ thống tăng bộ đếm số lần đăng nhập thất bại.
- Khi số lần sai vượt quá 5 lần liên tiếp:
  - Khóa tài khoản tạm thời.
  - Từ chối mọi yêu cầu đăng nhập.
  - Ghi log bảo mật.
  - Trả về thông báo tài khoản bị khóa hoặc yêu cầu thử lại sau.

#### EX-02 JWT hết hạn trong phiên làm việc
- Security Filter phát hiện Access Token hết hạn.
- Từ chối yêu cầu truy cập.
- Trả mã lỗi Unauthorized (401).
- Yêu cầu người dùng đăng nhập lại hoặc sử dụng Refresh Token (nếu hệ thống hỗ trợ).

#### EX-03 Tài khoản Inactive
- Hệ thống phát hiện trạng thái tài khoản là Inactive.
- Không thực hiện kiểm tra mật khẩu.
- Không sinh JWT.
- Trả thông báo "Account is inactive."

### Business Rules
- Password phải được lưu dưới dạng mã hóa.
- JWT chỉ được cấp sau khi xác thực thành công.
- Người dùng chỉ được truy cập tài nguyên phù hợp với Role.
- Security Filter phải xác thực JWT trước mọi API được bảo vệ.
- Hệ thống phải ghi log các sự kiện đăng nhập và đăng nhập thất bại.

### Security Requirements
- Sử dụng JWT Authentication.
- Áp dụng RBAC.
- Không trả về thông tin nhạy cảm trong phản hồi lỗi.
- Kiểm tra thời gian hết hạn của JWT.
- Ghi nhận nhật ký các sự kiện bảo mật.

### Postconditions

Nếu thành công:
- JWT được cấp.
- Phiên đăng nhập được thiết lập.
- Người dùng có thể truy cập các API theo quyền.

Nếu thất bại:
- Không cấp JWT.
- Không tạo phiên làm việc.
- Ghi log nếu xảy ra lỗi bảo mật.

# Assumptions
- Hệ thống hỗ trợ RBAC với các vai trò Customer, Staff và Admin.
- JWT được sử dụng cho xác thực các API.
- Refresh Token chỉ được sử dụng nếu được triển khai trong hệ thống.

# Notes
Tài liệu mô tả yêu cầu chức năng ở mức nghiệp vụ, không phụ thuộc vào chi tiết triển khai mã nguồn.
```
