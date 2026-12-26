HTQLCL – GÓI PWA CÀI ĐẶT TRÊN ĐIỆN THOẠI VÀ MÁY TÍNH
=====================================================

1. GÓI NÀY CÓ GÌ?
- index.html: màn hình khởi chạy HTQLCL.
- manifest.webmanifest: tên, biểu tượng và chế độ ứng dụng.
- service-worker.js: lưu bộ khung giao diện để mở nhanh.
- icons/: biểu tượng PNG 192x192 và 512x512.

2. ĐỊA CHỈ PHẦN MỀM GỐC
https://script.google.com/macros/s/AKfycby2BCxCMAW3PkrWw7_QZwIVf1Gu9_VXv74RAoXPUDW7YVh_SDQ8tF2yJmQouQ7vi54Z3A/exec

3. CÁCH ĐƯA LÊN GITHUB PAGES (MIỄN PHÍ)
- Đăng nhập https://github.com/
- Tạo repository mới, ví dụ: htqlcl-app
- Chọn Public và tạo repository.
- Giải nén ZIP này trên máy tính.
- Trong repository, chọn Add file > Upload files.
- Tải toàn bộ NỘI DUNG bên trong thư mục HTQLCL_PWA lên (không tải nguyên thư mục lồng).
- Nhấn Commit changes.
- Vào Settings > Pages.
- Ở Build and deployment, chọn Deploy from a branch.
- Chọn branch main, folder /(root), rồi Save.
- Chờ GitHub cấp địa chỉ dạng https://TEN-TAI-KHOAN.github.io/htqlcl-app/

4. CÀI ĐẶT
Android/Chrome:
- Mở địa chỉ GitHub Pages vừa được cấp.
- Chọn Cài đặt ứng dụng (nếu hiện), hoặc menu ⋮ > Install app / Add to Home screen.

iPhone/iPad/Safari:
- Mở địa chỉ GitHub Pages bằng Safari.
- Nhấn nút Chia sẻ > Add to Home Screen > Add.

Windows/Chrome hoặc Edge:
- Mở địa chỉ GitHub Pages.
- Chọn biểu tượng Install ở thanh địa chỉ hoặc menu trình duyệt > Install this site as an app.

5. LƯU Ý QUAN TRỌNG
- Đây là lớp khởi chạy PWA, không thay thế hệ thống Google Apps Script.
- Nút MỞ PHẦN MỀM HTQLCL sẽ mở đúng URL Apps Script đã cung cấp.
- Service worker chỉ lưu bộ khung PWA; không lưu tài liệu, không đồng bộ dữ liệu Google Drive và không làm phần mềm gốc hoạt động ngoại tuyến.
- Để hiển thị toàn bộ giao diện Apps Script ngay bên trong cửa sổ PWA, cần kiểm tra khả năng nhúng (iframe) và cấu hình X-Frame-Options trong dự án Apps Script. Gói hiện tại dùng nút mở trực tiếp để tránh lỗi nhúng.
- Không đưa thông tin đăng nhập hoặc dữ liệu nội bộ lên repository công khai. Gói này không chứa dữ liệu của bạn.
