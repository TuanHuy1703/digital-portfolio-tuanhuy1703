DIGITAL PORTFOLIO — NGUYỄN TUẤN HUY

CẤU TRÚC WEBSITE (ĐÃ TÁCH 3 TRANG THEO ĐỀ BÀI)
- index.html: Trang Giới thiệu / hồ sơ cá nhân.
- projects.html: Trang Dự án, sáu bài tập, quy trình, minh chứng và thư viện PDF.
- reflection.html: Trang Tổng kết, thách thức, cách xử lý, bài học và định hướng.
- styles.css: Giao diện Academic Editorial, responsive và print styles.
- script.js: Bộ lọc dự án, modal có hỗ trợ bàn phím, menu mobile.
- assets/: 7 PDF, ảnh infographic trích từ trang 6 báo cáo Bài 5.

CHẠY THỬ
Mở Terminal/PowerShell tại thư mục này và chạy: py -m http.server 8000
Sau đó truy cập http://localhost:8000

ĐƯA WEBSITE LÊN MẠNG
1. Tạo repository GitHub mới.
2. Upload toàn bộ nội dung thư mục portfolio_site, giữ nguyên cấu trúc assets.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Chờ GitHub Pages cấp URL công khai. Có thể dùng Netlify Drop để triển khai tương tự.

NHỮNG ĐIỂM CẦN NGƯỜI DÙNG BỔ SUNG / XÁC MINH THỰC TẾ
- Bài 1: cây thư mục trên trang dự án là cấu trúc đề xuất; cần chụp ảnh cây thư mục thực tế trên máy nếu muốn dùng làm minh chứng cá nhân.
- Bài 2: năm truy vấn toán tử là mẫu để tái thực hiện, không được trình bày như lịch sử truy vấn đã chạy. Hãy chạy truy vấn, chụp ảnh màn hình thật và bổ sung vào thư mục minh chứng.
- Bài 5: ảnh infographic v2 được trích từ trang 6 báo cáo PDF. Các số liệu trên ảnh cần nguồn dẫn cụ thể trước khi công khai.
- Bài 7D: báo cáo còn điểm chưa nhất quán về trạng thái Draft/Publish và kiểm thử. Cần xác minh Zapier thực tế; hiện chỉ giới thiệu như dự án mở rộng/cấu hình thử nghiệm, không khẳng định đang tự động chạy.
- Kiểm tra quyền chia sẻ và che dữ liệu cá nhân không cần thiết trong PDF/ảnh trước khi xuất bản.
- Kiểm thử giao diện thật trên Chrome/Edge desktop và điện thoại; bản build chưa thể tự xác nhận hiển thị trên mọi thiết bị.

XUẤT PDF
Mở từng trang trên Chrome/Edge → Ctrl+P → Save as PDF. Chọn Background graphics để giữ màu nền; lặp lại với ba trang để có bộ PDF lưu trữ.


ẢNH ĐẠI DIỆN: Đặt ảnh chân dung tên avatar.jpg vào thư mục assets/. Không cần sửa code. Xem assets/AVATAR-HUONG-DAN.txt.
