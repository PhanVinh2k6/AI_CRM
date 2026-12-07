# Trợ lý ảo CSKH – Bưu điện tỉnh Thái Nguyên

> **Mô hình thử nghiệm phục vụ nghiên cứu khoa học (NCKH), không có mục đích thương mại.** Đây là prototype giao diện và quy trình; không đại diện cho hệ thống chính thức của Vietnam Post.

## Giới thiệu

Sản phẩm thử nghiệm thuộc đề tài NCKH sinh viên năm 2026: **“Ứng dụng Trí tuệ nhân tạo (AI) vào hoạt động quản trị quan hệ khách hàng (CRM) tại Bưu điện tỉnh Thái Nguyên – Vietnam Post”**. Prototype minh họa cách chatbot có thể hỗ trợ hỏi đáp, tiếp nhận phản ánh và bàn giao yêu cầu trong một quy trình CRM.

## Chức năng trong prototype

- Hỏi đáp theo 15 câu FAQ viết sẵn, thuộc 5 nhóm nghiệp vụ.
- Tra cứu mã bưu gửi bằng hành trình minh họa; mã ví dụ `EB123456789VN`.
- Phân nhóm phản ánh, gán mức ưu tiên và bộ phận xử lý theo luật từ khóa đơn giản.
- Mô phỏng luồng bàn giao nhân viên và tạo mã phiếu trong phiên.
- Hiển thị chỉ số của phiên hiện tại và tải nhật ký hội thoại dạng `.txt`.
- Giao diện responsive cho máy tính và thiết bị di động.

## Giới hạn và lưu ý quan trọng

Phiên bản này **chưa tích hợp API, backend, cơ sở dữ liệu, mô hình AI trực tuyến hoặc hệ thống nghiệp vụ của Vietnam Post**. Câu trả lời được đối chiếu với bộ từ khóa/FAQ trong mã nguồn; tra cứu vận đơn, mã phiếu, thống kê và bàn giao đều là mô phỏng chạy trong trình duyệt. Nhật ký chỉ được tạo thành tệp tải xuống trên thiết bị người dùng, không được gửi/lưu trên máy chủ.

Không nhập dữ liệu cá nhân, mã vận đơn thật, mật khẩu hoặc OTP. Nội dung nghiệp vụ chỉ mang tính tham khảo và cần được đơn vị có thẩm quyền kiểm chứng trước mọi triển khai thực tế. Mục tiêu KPI hiển thị là mục tiêu nghiên cứu, không phải kết quả vận hành.

## Công nghệ và cách chạy

Ứng dụng sử dụng HTML5, CSS3 và JavaScript thuần trong một trang HTML, không yêu cầu cài thư viện hay máy chủ API.

1. Tải hoặc clone repository.
2. Giữ nguyên thư mục `assets/` cạnh tệp HTML để logo hiển thị.
3. Mở `Quỳnh Anh-Chatbot-CRM-BuuDien-ThaiNguyen.html` bằng trình duyệt hiện đại. Có thể chạy qua static hosting như Vercel/GitHub Pages; không cần cấu hình biến môi trường.

## Cấu trúc chính

```text
.
├── Quỳnh Anh-Chatbot-CRM-BuuDien-ThaiNguyen.html
├── README.md
└── assets/
    └── vietnam-post-logo.png
```

## Nhóm thực hiện

- **Chủ nhiệm đề tài:** Nguyễn Thị Quỳnh Anh
- **Thành viên:** Trần Thị Minh Ánh
- **Thành viên:** Nguyễn Ngọc Linh
- **Thành viên:** Phan Hà Thái Vinh
- **Đơn vị nghiên cứu/ứng dụng hướng tới:** Bưu điện tỉnh Thái Nguyên

Logo Vietnam Post trong prototype được lấy từ trang chính thức [vnpost.vn](https://vnpost.vn/vi/gioi-thieu). Việc sử dụng logo chỉ nhằm nhận diện đơn vị trong bối cảnh nghiên cứu; không hàm ý bảo trợ hoặc xác nhận sản phẩm.
