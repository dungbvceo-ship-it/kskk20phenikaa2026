TRANG TRA CỨU KẾT QUẢ KSK SINH VIÊN K20 – ĐẠI HỌC PHENIKAA 2026
==================================================================
Nội dung thư mục
- index.html : giao diện tra cứu (đăng nhập bằng CCCD + ngày sinh)
- data/      : 256 tệp dữ liệu đã mã hóa (AES-256-GCM, khóa sinh từ CCCD + ngày sinh qua PBKDF2 60.000 vòng)
               + meta.json. Không có tệp nào chứa họ tên, CCCD hay kết quả ở dạng đọc được.

Triển khai trên Netlify (giống trang KSK Dương Nội) – khoảng 2 phút
1. Giải nén tệp zip, được thư mục "tra-cuu-ksk-k20".
2. Mở https://app.netlify.com/drop (đăng nhập tài khoản Netlify đang dùng cho kskduongnoi2026).
3. Kéo – thả cả thư mục "tra-cuu-ksk-k20" vào trang.
4. Vào Site configuration > Change site name, đặt tên ví dụ: kskk20phenikaa2026
   → địa chỉ: https://kskk20phenikaa2026.netlify.app
5. Kiểm tra bằng 1 hồ sơ thật trước khi gửi link cho sinh viên.

Cập nhật dữ liệu (khi HIS bổ sung kết quả): gửi lại file KQ khám/KQ XN mới cho Claude để xuất lại thư mục data,
sau đó vào Netlify > Deploys > kéo – thả thư mục mới.

Lưu ý bảo mật
- Trang có thẻ noindex (không lên Google). Người khác chỉ xem được kết quả nếu biết CẢ số CCCD và ngày sinh.
- Sai 5 lần liên tiếp sẽ bị tạm khóa 30 giây trên trình duyệt.
- Mẫu thông báo gửi SV: "Sinh viên tra cứu kết quả KSK tại [link], đăng nhập bằng số CCCD và ngày sinh (dd/mm/yyyy).
  Hỗ trợ: 024 2222 6699."
