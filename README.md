# Hơ đúng huyệt

Web app dùng camera điện thoại để giữ đầu điếu ngải đúng huyệt Côn Lôn (BL60) và Thái Khê (KI3).
Toàn bộ nằm trong `public/index.html`, xử lý hình ngay trên máy, không cần máy chủ và không gửi hình đi đâu.

## Chạy thử

    python3 -m http.server -d public 8000

Mở http://localhost:8000. Trên điện thoại, camera chỉ chạy qua HTTPS.

## Đưa lên Render

Render > New > Blueprint > chọn repo này. `render.yaml` đã khai báo sẵn một trang tĩnh.

## Thuật toán

- Bám cổ chân: Lucas-Kanade nhiều tầng so với ảnh mốc, lọc bằng RANSAC (tịnh tiến, xoay, phóng to).
- Tìm lại khi mất dấu: so khớp NCC trên ảnh thu nhỏ.
- Tìm đầu điếu: so khác biệt với ảnh mốc, bỏ bóng đổ, lấy điểm xa phía tay cầm nhất.

Camera không đo được khoảng cách từ điếu đến da. Thấy rát là đưa ra ngay.
