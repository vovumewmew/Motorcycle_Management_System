Đồ án: Hệ thống Quản lý Cửa hàng Xe máy (Java OOP)
Đây là đồ án môn học Lập trình Hướng đối tượng, xây dựng một ứng dụng console để quản lý các hoạt động của một cửa hàng kinh doanh xe máy.

1. Mô tả chung
Ứng dụng mô phỏng các nghiệp vụ cơ bản của một cửa hàng, bao gồm quản lý sản phẩm (xe máy), quản lý nhân sự, khách hàng, và các giao dịch mua bán thông qua hóa đơn. Toàn bộ dữ liệu của hệ thống được lưu trữ và truy xuất từ các file văn bản (.txt), đóng vai trò như một cơ sở dữ liệu đơn giản.

2. Các chức năng chính
Hệ thống được tổ chức thành các module quản lý riêng biệt, có thể truy cập từ menu chính:

Quản lý Xe máy:

Thêm, sửa, xóa thông tin một chiếc xe máy.
Tìm kiếm xe máy theo mã hoặc tên.
Hiển thị chi tiết danh sách các loại xe máy đang có trong cửa hàng.
Hỗ trợ hai loại xe khác nhau: Xe Xăng và Xe Điện, mỗi loại có thuộc tính đặc trưng riêng (dung tích, dung lượng pin).
Quản lý Hãng sản xuất:

Quản lý thông tin các nhà sản xuất (Honda, Yamaha, VinFast,...).
Thực hiện các thao tác thêm, sửa, xóa, tìm kiếm và xem danh sách.
Quản lý Nhân sự:

Quản lý danh sách nhân viên và quản lý của cửa hàng.
Thực hiện các thao tác thêm, sửa, xóa, tìm kiếm và xem danh sách.
Quản lý Khách hàng:

Lưu trữ thông tin khách hàng thân thiết của cửa hàng.
Thực hiện các thao tác thêm, sửa, xóa, tìm kiếm và xem danh sách.
Quản lý Hóa đơn:

Tạo hóa đơn bán hàng mới, cho phép chọn xe từ danh sách và khách hàng (khách cũ hoặc thêm khách mới).
Hệ thống tự động kiểm tra và cập nhật số lượng xe tồn kho sau khi bán.
Xem lại danh sách các hóa đơn đã tạo.
Sửa và xóa thông tin hóa đơn.
3. Các kỹ thuật Lập trình Hướng đối tượng (OOP) đã áp dụng
Đồ án được xây dựng dựa trên các nguyên lý cốt lõi của OOP:

Tính đóng gói (Encapsulation): Dữ liệu của các đối tượng (ví dụ: XeMay, KhachHang) được che giấu (private) và chỉ có thể truy cập thông qua các phương thức công khai (getter/setter), đảm bảo tính toàn vẹn dữ liệu.
Tính kế thừa (Inheritance): Xây dựng lớp cha trừu tượng XeMay và các lớp con XeXang, XeDien kế thừa các thuộc tính chung, đồng thời mở rộng các thuộc tính riêng. Tương tự với lớp NhanSu và các lớp con NhanVien, Quanly.
Tính đa hình (Polymorphism): Một đối tượng kiểu XeMay có thể tham chiếu đến một đối tượng XeXang hoặc XeDien. Điều này được thể hiện rõ trong ArrayList<XeMay>, giúp đơn giản hóa việc quản lý và xử lý danh sách.
Tính trừu tượng (Abstraction): Sử dụng các lớp trừu tượng (abstract class) và giao diện (interface như IXuat) để định nghĩa các "hợp đồng" chung mà các lớp con bắt buộc phải tuân theo, giúp cấu trúc mã nguồn trở nên rõ ràng và dễ bảo trì.