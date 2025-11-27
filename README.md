📊 PHÂN TÍCH DOANH THU & TIÊU THỤ HÀNG HÓA
Chuỗi Cửa Hàng Tiện Lợi Shop K+

Dự án này thực hiện phân tích dữ liệu bán hàng của chuỗi cửa hàng tiện lợi Shop K+ hoạt động tại nhiều tỉnh thành Việt Nam. Bộ dữ liệu được mô phỏng theo dữ liệu thực tế và cung cấp dưới dạng 3 sheet Excel tương ứng với: Cửa hàng – Hàng hóa – Giao dịch.

📁 1. Cấu trúc dữ liệu đầu vào

Link dataset: https://docs.google.com/spreadsheets/d/1y69_Ha_ZqPxnenT1L9Fcc4p90ZSq3ZHL/edit? usp=sharing&ouid=100552851664858667512&rtpof=true&sd=true

1. Sheet: CuaHang — Danh sách 20 cửa hàng
Cột	Ý nghĩa
MaCuaHang	Mã cửa hàng (CH001…)
TenCuaHang	Tên cửa hàng
TinhThanh	Thành phố/tỉnh
QuanHuyen	Quận/Huyện
ViTri	Loại vị trí (Khu dân cư, Văn phòng, Trường học…)
DienTich_m2	Diện tích (m²)
SoNhanVien	Số nhân viên
2. Sheet: HangHoa — Danh sách 300 sản phẩm
Cột	Ý nghĩa
MaHang	Mã sản phẩm
TenHang	Tên hàng hóa
DanhMuc	Danh mục sản phẩm
GiaBan	Giá bán (nghìn đồng)
NhaCungCap	Nhà cung cấp
3. Sheet: GiaoDich — 10.000 giao dịch bán hàng
Cột	Ý nghĩa
MaGD	Mã giao dịch
MaCuaHang	Cửa hàng bán
MaHang	Sản phẩm được bán
SoLuong	Số lượng
Ngay	Ngày giao dịch (1/2024 – 4/2024)
🧹 2. Yêu cầu 1 — Đọc & Làm sạch dữ liệu
✔ 1. Đọc dữ liệu

Sử dụng pandas để đọc 3 sheet:

✔ 2. Chuẩn hóa dữ liệu

Chuẩn hóa tên tỉnh, quận/huyện (viết hoa đầu từ hoặc viết thường).

Loại bỏ khoảng trắng dư thừa.

Xử lý dữ liệu không nhất quán.

✔ 3. Kiểm tra lỗi dữ liệu

Kiểm tra giá trị null

Kiểm tra giá trị trùng lặp

Xử lý thiếu dữ liệu nếu có.

✔ 4. Chuyển kiểu dữ liệu

Ngay ➝ kiểu datetime

GiaBan, SoLuong ➝ kiểu int

🔗 3. Yêu cầu 2 — Gộp dữ liệu

Tạo bảng phân tích tổng hợp df_all:

Gộp GiaoDich với HangHoa theo MaHang

Gộp tiếp với CuaHang theo MaCuaHang

→ df_all chứa đầy đủ thông tin: giao dịch + sản phẩm + cửa hàng.

📈 4. Yêu cầu 3 — Tính toán & Phân tích Thống kê
✔ 1. Tạo thêm cột:

DoanhThu = SoLuong * GiaBan

Thang = Ngay.dt.month

✔ 2. Phân tích tổng quan

Tổng doanh thu toàn hệ thống

Doanh thu theo cửa hàng

Doanh thu theo tỉnh/thành

Doanh thu theo danh mục (Đồ uống, Snack, Thực phẩm…)

✔ 3. Sản phẩm & Cửa hàng

Top 10 sản phẩm bán chạy nhất theo số lượng

Top 10 sản phẩm doanh thu cao nhất

Top 5 cửa hàng doanh thu cao nhất

Top 5 cửa hàng có lượng bán thấp nhất

✔ 4. Phân tích theo vị trí cửa hàng

Doanh thu trung bình theo:

Khu dân cư

Văn phòng

Trường học

Khu công nghiệp

Trung tâm thương mại

Tìm:

Loại vị trí doanh thu TB cao nhất

Loại vị trí có số giao dịch nhiều nhất

📊 5. Yêu cầu 4 — Phân tích nâng cao & Trực quan (Không bắt buộc)
✔ 1. Xu hướng doanh thu theo tháng (Line chart)

Phân tích sự tăng/giảm doanh thu từ tháng 1 → 4/2024.

✔ 2. Top 5 sản phẩm bán chạy theo từng thành phố
✔ 3. Top 3 nhà cung cấp có doanh thu cao nhất
✔ 4. Top 5 sản phẩm bán chậm nhất

(Số lượng bán thấp nhất toàn hệ thống)

✔ 5. Trực quan hóa:

Biểu đồ đường: doanh thu theo tháng

Biểu đồ cột: top 10 doanh thu cao nhất

Biểu đồ cột: doanh thu TB theo loại vị trí

🛠 6. Công nghệ sử dụng

Python

pandas

matplotlib / seaborn

numpy

Jupyter Notebook / Google Colab

📦 7. Kết quả chính

Dự án giúp:

Hiểu rõ tình hình doanh thu của chuỗi Shop K+

Xác định sản phẩm tốt – xấu

Xác định cửa hàng mạnh – yếu

Tối ưu danh mục hàng hóa và nhân sự

Hỗ trợ ra quyết định kinh doanh

👨‍💻 8. Tác giả

Thực hiện bởi: Lê Nguyên Khôi

Môn học: Phân tích dữ liệu / Python for Data Analytics
