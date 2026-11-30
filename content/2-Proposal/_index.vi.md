---
title: "Đề xuất dự án"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## ProShop v2 — Nền tảng thương mại điện tử trên AWS

### 1. Tóm tắt điều hành

**ProShop v2** là dự án nhóm gồm **5 thành viên**, chuyển dịch ứng dụng thương mại điện tử **MERN Stack** (MongoDB, Express.js, React 18 + Redux Toolkit, Node.js) từ môi trường phát triển cục bộ (`localhost`) lên hạ tầng đám mây **Amazon Web Services (AWS)** tại khu vực **Asia Pacific (Singapore) — `ap-southeast-1`**.

Kiến trúc triển khai thực tế sử dụng **Amazon EC2** (`t3.micro`, Ubuntu LTS, Nginx + PM2) vận hành ứng dụng, **Amazon S3** (`proshop-v2-images`) lưu trữ và phân phối toàn bộ 30/30 hình ảnh sản phẩm, **Amazon SES** gửi email HTML xác nhận đơn hàng tự động, **AWS IAM Role (`ProShop-EC2-Role`)** cấp quyền không dùng khóa cứng và **MongoDB Atlas (`ap-southeast-1`)** lưu trữ cơ sở dữ liệu qua TLS/SRV. Toàn bộ hệ thống đã được **triển khai live và kiểm thử E2E thành công** trong phạm vi **AWS Free Tier** (\$0.00/tháng).

### 2. Vấn đề, giải pháp & phạm vi

Bản chạy cục bộ gặp 3 hạn chế: không thể truy cập công khai 24/7, ảnh sản phẩm lưu cục bộ dễ mất khi thay máy chủ, và thiếu email xác nhận giao dịch tự động.

- **Trong phạm vi (In-Scope):** Tích hợp `@aws-sdk/client-s3` (`backend/routes/uploadRoutes.js`) và `@aws-sdk/client-ses` (`backend/utils/sendOrderEmail.js`, `orderController.js`); cấu hình S3 Bucket + Policy/CORS, SES Verified Identity, IAM Role `ProShop-EC2-Role`, EC2 Ubuntu + 2 GB Swap + Nginx + PM2, `COOKIE_SECURE`, MongoDB Atlas Network Access, AWS Zero-Spend Budget và kiểm thử E2E trực tuyến.
- **Ngoài phạm vi / Hướng phát triển (Out-of-Scope):** Multi-AZ Application Load Balancer + Auto Scaling Group, Amazon CloudFront CDN + WAF, chuyển sang Amazon DocumentDB và pipeline CI/CD tự động.

### 3. Kiến trúc hệ thống & Cơ sở dữ liệu

{{< asset-image src="images/proshop/arch-diagram-live.jpg" alt="Sơ đồ kiến trúc AWS triển khai thực tế của ProShop v2 tại ap-southeast-1" >}}

1. Người dùng và quản trị viên truy cập giao diện React + Express API qua **Nginx Reverse Proxy** (cổng 80) trên **Amazon EC2**.
2. Backend sử dụng **IAM Role (`ProShop-EC2-Role`)** và **AWS SDK v3** để upload ảnh trực tiếp lên **Amazon S3** và gửi email xác nhận đơn hàng qua **Amazon SES**.
3. **MongoDB Atlas** lưu 3 collection chính (`users`, `products`, `orders`), kết nối mã hóa TLS/SRV và khóa truy cập theo IP của EC2 (`/32`).
4. Quản trị viên thao tác máy chủ an toàn qua **AWS Systems Manager Session Manager**.

{{< asset-image src="images/proshop/erd-diagram.png" alt="ERD cơ sở dữ liệu ProShop v2" >}}

### 4. Công nghệ & Đối chiếu AWS Well-Architected

| Nhóm | Thành phần triển khai thực tế |
| --- | --- |
| Ứng dụng | Node.js 20 LTS, Express 4, React 18, Redux Toolkit, Bootstrap |
| Compute & Web | Amazon EC2 `t3.micro` (Ubuntu LTS, 2 GB Swap), Nginx Reverse Proxy, PM2 |
| Lưu trữ & Dữ liệu | Amazon S3 (`proshop-v2-images`), EBS 20 GB `gp3`, MongoDB Atlas M0 (`ap-southeast-1`) |
| Bảo mật & Định danh | IAM Role `ProShop-EC2-Role`, AWS SSM Session Manager, JWT HTTP-only Cookie (`COOKIE_SECURE`) |
| Thông báo & Chi phí | Amazon SES (HTML email xác nhận đơn hàng), AWS Zero-Spend Budget (\$0.00 / \$1.00) |

- **Security:** Không lưu `AWS_ACCESS_KEY_ID` trên EC2; tách quyền Public Read (`s3:GetObject`) và Private Write (`s3:PutObject`).
- **Reliability:** Ảnh lưu bền vững 11 số 9 trên S3; PM2 tự khởi động lại backend; lỗi email SES được cô lập trong `try/catch`.
- **Performance & Cost:** Đặt toàn bộ EC2, S3, SES, MongoDB Atlas tại `ap-southeast-1` (Singapore), tối ưu 100% trong Free Tier.

### 5. Phân công nhóm 5 thành viên

| STT | Thành viên | Vai trò & Nhiệm vụ chính |
| --- | --- | --- |
| 1 | **Vòng Lỷ Nàm Phúc** *(Team Leader)* | Thiết kế kiến trúc AWS, cấu hình IAM/EC2/S3/SES/Budgets, tích hợp AWS SDK v3, triển khai live & điều phối nhóm. |
| 2 | **Hoàng Anh Tuấn** | Phát triển Backend Express/Mongoose, xác thực JWT Cookie và bảo mật API. |
| 3 | **Trương Tiến Đạt** | Xây dựng và tối ưu giao diện React/Redux Toolkit, giỏ hàng, thanh toán và trang quản trị. |
| 4 | **Trần Quang Huy** | Cấu hình S3 Bucket Policy/CORS, chuẩn hóa dữ liệu sản phẩm và mẫu email thông báo SES. |
| 5 | **Nguyễn Bảo Anh** | Kiểm thử E2E, rà soát log PM2/Nginx, theo dõi giám sát và tài liệu xử lý sự cố. |

### 6. Ước tính ngân sách (`ap-southeast-1`)

| Dịch vụ | Cấu hình dự kiến | AWS Free Tier (12 tháng đầu) | Sau Free Tier / tháng |
| --- | --- | --- | --- |
| **Amazon EC2** | 1 × `t3.micro` (730 giờ/tháng) | \$0.00 *(750 giờ miễn phí)* | ~\$9.64 |
| **Amazon EBS** | 20 GB `gp3` | \$0.00 *(30 GB miễn phí)* | ~\$1.92 |
| **Amazon S3** | Lưu trữ ảnh sản phẩm (< 5 GB) | \$0.00 | ~\$0.30 |
| **Amazon SES** | Email xác nhận đơn hàng (< 3.000/tháng) | \$0.00 | ~\$0.50 |
| **MongoDB Atlas** | M0 Shared Cluster (512 MB) | \$0.00 | \$0.00 |
| **Tổng cộng** | | **\$0.00 / tháng** | **~\$12.36 / tháng** |

### 7. Minh chứng triển khai trực tuyến

Hệ thống ProShop Cloud đã chạy công khai trên AWS EC2 với 30/30 ảnh sản phẩm tải trực tiếp từ Amazon S3 và tự động gửi email xác nhận đơn hàng qua Amazon SES:

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="Giao diện ProShop Cloud chạy trực tuyến trên AWS EC2 với ảnh từ Amazon S3" >}}
