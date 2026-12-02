# TutorLink API Collection

Bộ sưu tập request Bruno để gọi và kiểm tra API của TutorLink. Các request được chia theo nhóm chức năng và dùng biến môi trường `baseUrl` để chọn địa chỉ backend.

## Yêu cầu

- [Bruno](https://www.usebruno.com/) đã cài trên máy.
- Backend TutorLink đang chạy và có thể truy cập được.

## Bắt đầu

1. Mở Bruno và chọn **Open Collection**.
2. Chọn thư mục collection này (thư mục chứa `opencollection.yml`).
3. Chọn environment `dev` hoặc `tutorlink` trong Bruno.
4. Kiểm tra biến `baseUrl` trong environment. Giá trị mặc định là `http://localhost:8080`; thay đổi nếu backend chạy ở địa chỉ hoặc cổng khác.
5. Gửi request cần dùng. Với request cần đăng nhập, gọi request đăng nhập theo vai trò để lấy access token, hoặc cập nhật biến token tương ứng trong environment.

Các request API thường dùng đường dẫn `/api/v1/...`. Đọc request cụ thể để xem HTTP method, body và quyền truy cập cần thiết.

## Nhóm request

| Thư mục | Chức năng |
| --- | --- |
| `auth` | Đăng ký, đăng nhập, đăng xuất, làm mới token và đặt lại mật khẩu |
| `user` | Hồ sơ và quản lý người dùng, gia sư |
| `subject` | Danh sách và quản lý môn học |
| `post` | Tạo, lọc và xem bài đăng tìm gia sư |
| `application` | Ứng tuyển và xử lý các đơn ứng tuyển |
| `chat` | Kênh trò chuyện, tin nhắn và trạng thái đã đọc |
| `chatbot` | Hội thoại với chatbot |
| `favorites` | Thêm, xem và xóa gia sư yêu thích |
| `payment` | Ví, nạp tiền, thanh toán, hoàn tiền và cấu hình phí |
| `review` | Đánh giá và khiếu nại |
| `statistics` | Thống kê doanh thu, đơn và gia sư |
| `notification` | Thông báo |
| `common` | Tải media |

## Environment và xác thực

Collection có các environment trong `environments/`. Environment `dev` cấu hình `baseUrl` cùng biến `studentToken`; environment `tutorlink` có thêm các biến dữ liệu mẫu như `subjectId`, `postId` và `applicationId`. Một số request tự lưu access token sau khi đăng nhập thành công.

Token và ID mẫu có thể hết hạn hoặc không còn tồn tại trên backend. Hãy đăng nhập lại để lấy token mới và thay các giá trị mẫu khi cần. Không chia sẻ token thật hoặc đưa thông tin xác thực cá nhân vào commit.

## Cấu trúc

Mỗi nhóm chức năng có file `folder.yml` và các file request `.yml`. `opencollection.yml` là cấu hình collection Bruno; `environments/` chứa cấu hình môi trường.

