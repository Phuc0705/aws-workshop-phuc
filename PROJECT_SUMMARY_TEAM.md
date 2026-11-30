# Tóm tắt dự án nhóm ProShop v2 — E-Commerce Platform on AWS

## Tổng quan

**ProShop v2** là dự án nền tảng thương mại điện tử MERN Stack của nhóm **5 thành viên** trong chương trình **Workforce Bootcamp — First Cloud AI Journey (FCAJ)** (16/11 – 29/11/2026) tại AWS Region **`ap-southeast-1` (Singapore)**.

Toàn bộ hệ thống đã được **tích hợp hoàn chỉnh AWS SDK v3, triển khai trực tuyến (live) trên Amazon EC2 và kiểm thử E2E thành công**:
- Tách toàn bộ **30/30 hình ảnh sản phẩm** lên **Amazon S3 (`proshop-v2-images`)** và hỗ trợ Admin upload ảnh trực tiếp lên S3.
- Tự động gửi **email HTML xác nhận đơn hàng** qua **Amazon SES** ngay khi khách hàng đặt hàng.
- Cấp quyền gọi AWS API an toàn qua **IAM Role (`ProShop-EC2-Role`)** gắn trên EC2, không lưu access key tĩnh trong mã nguồn hay `.env`.
- Kiểm soát chi phí trong **AWS Free Tier** (\$0.00/tháng) với **AWS Zero-Spend Budget**.

## Kiến trúc triển khai thực tế (`ap-southeast-1`)

- **Ứng dụng:** Node.js 20 LTS, Express 4, React 18, Redux Toolkit, AWS SDK for JavaScript v3 (`@aws-sdk/client-s3`, `@aws-sdk/client-ses`).
- **Compute & Web:** 1 × Amazon EC2 `t3.micro` (Ubuntu LTS, 20 GB `gp3`, 2 GB Swap), Nginx Reverse Proxy (`client_max_body_size 10M`), PM2 (`proshop-v2`).
- **Lưu trữ & Dữ liệu:** Amazon S3 (`proshop-v2-images` với `images/` và `uploads/`, public-read `s3:GetObject` + CORS); MongoDB Atlas M0 (`ap-southeast-1`) qua TLS/SRV, allowlist IP EC2 `/32`.
- **Bảo mật & Vận hành:** IAM Instance Role `ProShop-EC2-Role`, AWS Systems Manager Session Manager, JWT HTTP-only Cookie (`COOKIE_SECURE`), AWS Zero-Spend Budget (\$0.00 / \$1.00).

## Phân công 5 thành viên

| Thành viên | Vai trò & Nhiệm vụ chính |
| --- | --- |
| **Vòng Lỷ Nàm Phúc** *(Team Leader)* | Kiến trúc cloud, cấu hình EC2/Nginx/PM2/IAM Role/Budgets, tích hợp AWS SDK S3/SES, triển khai live & điều phối nhóm |
| **Hoàng Anh Tuấn** | Backend & bảo mật, Express API, JWT Cookie, kết nối MongoDB Atlas |
| **Trương Tiến Đạt** | Frontend React/Redux Toolkit, giao diện ProShop Cloud, hiển thị ảnh S3 |
| **Trần Quang Huy** | Amazon S3 Bucket Policy/CORS, chuẩn hóa dữ liệu sản phẩm và mẫu email HTML SES |
| **Nguyễn Bảo Anh** | Giám sát CloudWatch/Budgets, kiểm thử E2E và tài liệu xử lý sự cố (Runbook) |

## Kết quả đạt được & Hướng phát triển

- **Kết quả đạt được:** Ứng dụng hoạt động công khai qua Public IP EC2 (`http://56.10.69.119`), đầy đủ 30/30 ảnh phục vụ trực tiếp từ Amazon S3, dữ liệu người dùng/đơn hàng lưu bền vững trên MongoDB Atlas, email hóa đơn HTML gửi thành công từ Amazon SES tới Gmail, chi phí vận hành thực tế ở mức **\$0.00** trong AWS Free Tier.
- **Hướng phát triển:** Bổ sung **Amazon CloudFront CDN** + **AWS WAF**, chuyển sang **Multi-AZ Application Load Balancer + Auto Scaling Group**, gắn tên miền riêng + **SSL/HTTPS (Let's Encrypt / ACM)**, xin thoát **SES Production Access** và xây dựng pipeline **CI/CD (GitHub Actions)**.
