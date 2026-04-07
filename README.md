# 🛒 Phần Mềm Quản Lý Cửa Hàng Tiện Lợi (JavaFX POS)

Đây là đồ án kết thúc học phần môn **Lập trình Java** tại Trường Đại học CMC. Hệ thống giúp tự động hóa quy trình quản lý bán hàng, tồn kho và nhân sự cho mô hình cửa hàng tiện lợi.

## 👥 Nhóm Thực Hiện
1. **Lại Xuân Biển** (Nhóm trưởng) - *Phân tích hệ thống, CSDL & Xử lý logic cốt lõi*
2. **Đặng Tuấn Dũng** - *Thiết kế giao diện UI/UX (JavaFX & CSS)*
3. **Bùi Minh Tú** - *Xử lý Bảo mật & Quản lý Phiên phân quyền*
4. **Tạ Gia Bảo** - *Phát triển Module Quản trị CRUD & Ràng buộc dữ liệu*
5. **Nguyễn Thái Hà** - *Kiểm thử hệ thống (Testing) & Đóng gói triển khai*

## 🚀 Công Nghệ Sử Dụng
* **Ngôn ngữ:** Java (JDK 17)
* **Giao diện:** JavaFX, Scene Builder, CSS
* **Cơ sở dữ liệu:** MySQL Server
* **Quản lý dự án:** Apache Maven

## ⚙️ Hướng Dẫn Cài Đặt và Chạy Dự Án

### 1. Cài đặt Cơ sở dữ liệu (MySQL)
1. Mở MySQL Workbench.
2. Tạo một Schema mới tên là `quanlycuahangtienloi`.
3. Mở file `database.sql` (được đính kèm trong thư mục dự án).
4. Copy toàn bộ nội dung, dán vào MySQL Workbench và ấn nút sấm sét (Execute) để chạy lệnh tạo bảng và nhập dữ liệu mẫu.

### 2. Cấu hình Kết nối (Cực kỳ quan trọng)
Thầy/Cô vui lòng mở file cấu hình kết nối database trong source code tại đường dẫn: 
`src/main/java/com/cuahang/utils/DBConnection.java`
Thay đổi thông tin `USER` và `PASSWORD` cho khớp với tài khoản MySQL trên máy của Thầy/Cô:
```java
private static final String USER = "root"; 
private static final String PASS = "mật_khẩu_mysql_của_thầy_cô";

### 3. Khởi chạy Ứng dụng
Build dự án bằng Maven.
Chạy file Launcher.java hoặc file Main của dự án để khởi động giao diện.
🔐 Tài khoản Test Hệ Thống
Hệ thống đã phân quyền sẵn 2 cấp độ. Thầy/Cô có thể sử dụng các tài khoản sau để test:
Tài khoản Quản lý (Admin): (Có full quyền Cập nhật SP và Quản lý nhân sự)
Tài khoản: admin
Mật khẩu: 12345
Tài khoản Thu Ngân: (Chỉ có quyền Bán hàng và Xem lịch sử)
Tài khoản: thaiha
Mật khẩu: 12345