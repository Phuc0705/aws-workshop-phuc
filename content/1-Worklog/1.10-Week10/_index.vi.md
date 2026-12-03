---
title: "Nhật ký công việc Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian:** 23/11/2026 – 29/11/2026  
**Nội dung:** Triển khai Live trên EC2 (`ap-southeast-1`), Migrate 30/30 ảnh lên S3 & Kiểm thử E2E

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Tạo hạ tầng AWS tại `ap-southeast-1`: IAM Role `ProShop-EC2-Role` (SSM, S3, SES), S3 Bucket `proshop-v2-images` (Policy đọc công khai `s3:GetObject` + CORS) và xác minh email gửi/nhận trên Amazon SES. | Trạng thái SES Identity chuyển sang **Verified**; bật thêm **My Zero-Spend Budget** (\$0.00 / \$1.00). |
| **Thứ 3** | Khởi tạo EC2 `ProShop-v2-Server` (`t3.micro`, Ubuntu LTS, 20 GB `gp3`, gắn `ProShop-EC2-Role`), lấy Public IPv4 (`13.215.67.95`) thêm vào IP Access List (`/32`) của MongoDB Atlas (`ap-southeast-1`). | Đổi mật khẩu DB user chỉ gồm chữ và số để tránh lỗi ký tự đặc biệt trong chuỗi `mongodb+srv://`. |
| **Thứ 4** | Kết nối EC2 qua **AWS SSM Session Manager**: tạo **2 GB Swap** (tránh tràn RAM 1 GB khi build React), cài Node.js 20 LTS, Nginx (`client_max_body_size 10M`), PM2, clone `Phuc0705/ProShop-v2`, tạo `.env` và build chạy ứng dụng. | Web lên sóng công khai tại `http://13.215.67.95`, nạp dữ liệu 30 sản phẩm lên MongoDB Atlas thành công. |
| **Thứ 5** | Test upload ảnh từ trang Admin lên S3 (`proshop-v2-images/uploads/`), sau đó viết script Node.js chạy trực tiếp trên EC2 đẩy toàn bộ 29 ảnh sản phẩm còn lại lên `images/` và cập nhật link S3 trong MongoDB Atlas. | 30/30 sản phẩm trên web đều tải ảnh trực tiếp từ Amazon S3; kiểm thử đặt hàng + thanh toán thử nghiệm nhận được email hóa đơn HTML thật từ SES trong Gmail. |
| **Thứ 6** | Chụp đầy đủ ảnh minh chứng thực tế (EC2, S3, SES, Gmail, Atlas, Budgets, giao diện live), vẽ lại sơ đồ kiến trúc khớp 100%, đăng 3 bài blog kỹ thuật, quay video demo E2E và hoàn tất xuất bản trang Hugo Workshop + nộp cổng FCAJ (trước 30/11/2026). | Hoàn tất trọn vẹn dự án, trang Workshop và gói nộp trưởng nhóm đúng hạn. |

### Nhận xét cá nhân

Lúc test gửi mail SES cho email chưa verify bị im re (không báo lỗi trên web) giúp mình nhớ đời cơ chế **SES Sandbox** — sau đó viết luôn thành 1 bài blog chia sẻ với nhóm. Toàn bộ hệ thống chạy thật ở mức \$0.00 Free Tier nên cả nhóm rất phấn khởi.
