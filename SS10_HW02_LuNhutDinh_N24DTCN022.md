# BÀI 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Nội dung Prompt tối ưu (Cấu trúc 5 thành phần & Cài cắm Edge Cases)

```text
Đóng vai trò là một Chuyên viên Phân tích Hệ thống (System Analyst) giàu kinh nghiệm. 
[Mục tiêu]: Hãy viết tài liệu Yêu cầu Chức năng (Functional Requirements) chuẩn doanh nghiệp cho module Đăng nhập của dự án Shop AI.
[Ngữ cảnh]: Hệ thống Backend đang sử dụng chuẩn bảo mật JWT (JSON Web Token) kết hợp cơ chế phân quyền RBAC (Role-Based Access Control).
[Ràng buộc]: Ngoài các luồng đăng nhập thành công (Happy Path), tài liệu BẮT BUỘC phải đặc tả chi tiết cách hệ thống xử lý 3 trường hợp ngoại lệ (Edge Cases) bảo mật sau:
1. Người dùng nhập sai mật khẩu quá 5 lần.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra.
3. Tài khoản người dùng ở trạng thái khóa (Inactive) nhưng cố tình thực hiện thao tác đăng nhập.
[Định dạng]: Trình bày dưới dạng tài liệu SRS chuyên nghiệp gồm: Tên Use Case, Pre-conditions (Điều kiện tiên quyết), Main Flow (Luồng chính), và Exception Handling (Xử lý ngoại lệ).
```

## 2. Tài liệu Functional Requirements (Phản hồi từ AI)

```markdown
# ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FR): MODULE ĐĂNG NHẬP (AUTHENTICATION)

## 1. Tên Use Case
**UC-AUTH-01:** Xác thực và Phân quyền Người dùng (JWT & RBAC Login).

## 2. Điều kiện tiên quyết (Pre-conditions)
- Khách hàng đã có tài khoản tồn tại trong hệ thống Database của Shop AI.
- Hệ thống Redis đang hoạt động để phục vụ bộ đếm (Rate-limiting) và lưu trữ Token (nếu có Blacklist).

## 3. Luồng chính (Main Flow - Happy Path)
1. Người dùng gửi yêu cầu HTTP POST tới endpoint `/api/v1/auth/login` chứa `username` và `password`.
2. Hệ thống mã hóa (Hash) password đầu vào và so khớp với dữ liệu trong Database.
3. Nếu hợp lệ, hệ thống trích xuất thông tin Role của user (Admin, Customer, v.v.).
4. Hệ thống khởi tạo một JWT (Access Token) có chứa `userId` và danh sách quyền (RBAC Authorities) ở phần Payload.
5. Hệ thống trả về HTTP Status 200 OK cùng chuỗi JWT cho Client.

## 4. Xử lý ngoại lệ (Exception Handling - Edge Cases)

### Ngoại lệ 1: Nhập sai mật khẩu quá 5 lần
- **Kích hoạt:** Người dùng (hoặc Bot) gửi sai thông tin đăng nhập liên tiếp.
- **Logic xử lý:** 
  - Hệ thống sử dụng Redis Cache để đếm số lần đăng nhập thất bại theo IP hoặc Username.
  - Vượt quá 5 lần: Hệ thống lập tức khóa tạm thời chức năng đăng nhập của tài khoản đó trong 15 phút.
  - **Phản hồi:** Trả về HTTP Status `429 Too Many Requests` với thông báo: *"Tài khoản đã bị khóa tạm thời do nhập sai quá 5 lần. Vui lòng thử lại sau 15 phút."*

### Ngoại lệ 2: Token JWT hết hạn khi đang trong phiên làm việc
- **Kích hoạt:** JWT Access Token có tuổi thọ (TTL) 30 phút. Người dùng đang lướt Shop AI nhưng Token đã hết hạn.
- **Logic xử lý:**
  - Security Filter của Backend sẽ chặn mọi Request chứa Token đã Expired.
  - **Phản hồi:** Trả về HTTP Status `401 Unauthorized` kèm mã lỗi `TOKEN_EXPIRED`.
  - **Front-end Action:** Client sẽ tự động bắt mã lỗi này và âm thầm dùng `Refresh Token` gửi tới endpoint `/api/v1/auth/refresh` để xin cấp lại Access Token mới mà không bắt người dùng phải nhập lại mật khẩu.

### Ngoại lệ 3: Tài khoản bị khóa (Inactive) nhưng cố tình đăng nhập
- **Kích hoạt:** User nhập đúng mật khẩu, nhưng cột `status` trong DB đang là `INACTIVE` hoặc `BANNED`.
- **Logic xử lý:**
  - Hệ thống kiểm tra User Status ngay sau bước kiểm tra Password.
  - Dù Password đúng, hệ thống vẫn từ chối cấp phát JWT.
  - **Phản hồi:** Trả về HTTP Status `403 Forbidden` với thông báo: *"Tài khoản của bạn đã bị khóa. Vui lòng liên hệ bộ phận CSKH để được hỗ trợ."*
```
