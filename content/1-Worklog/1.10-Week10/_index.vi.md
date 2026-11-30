---
title: "Nhật ký công việc Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10 (23/11 – 29/11/2026)

Triển khai trực tuyến (Live Deployment) toàn bộ hệ thống **ProShop v2** lên hạ tầng AWS tại `ap-southeast-1`, kiểm thử đầu-cuối (E2E) mọi luồng nghiệp vụ thật và hoàn thiện tài liệu Workshop + Báo cáo thực tập bàn giao.

### Các công việc đã hoàn thành

- **Khởi tạo hạ tầng AWS thực tế (`ap-southeast-1`):**
  - Tạo IAM Role `ProShop-EC2-Role` (gắn `AmazonSSMManagedInstanceCore`, S3, SES) và gắn trực tiếp vào EC2 `ProShop-v2-Server` (`t3.micro`, Ubuntu LTS, 20 GB `gp3`).
  - Tạo S3 Bucket `proshop-v2-images` (Bucket Policy public-read `s3:GetObject` + CORS) và xác minh sender/recipient identity trên Amazon SES (trạng thái **Verified**).
  - Thiết lập **AWS Zero-Spend Budget** (\$0.00 / \$1.00, trạng thái **OK**).
- **Triển khai ứng dụng qua AWS SSM Session Manager:**
  - Tạo **2 GB Swap** chống OOM khi build React, cài Node.js 20 LTS, PM2 và Nginx Reverse Proxy (`client_max_body_size 10M`).
  - Whitelist Public IPv4 của EC2 trên **MongoDB Atlas** (`ap-southeast-1`), nạp 30 sản phẩm mẫu và chạy script di chuyển toàn bộ **30/30 ảnh sản phẩm lên Amazon S3** (`images/` và `uploads/`).
- **Kiểm thử E2E trực tuyến thành công:**
  - Truy cập công khai qua Public IP EC2 (`http://56.10.69.119`), đăng ký tài khoản lưu vĩnh viễn trên MongoDB Atlas, Admin upload ảnh mới trực tiếp lên S3 `proshop-v2-images/uploads/`, đặt hàng + thanh toán thử nghiệm và nhận email hóa đơn HTML thật từ **Amazon SES** trong hộp thư Gmail.
- **Hoàn thiện bàn giao:** Tập hợp đầy đủ ảnh minh chứng thực tế vào trang Workshop Hugo, hoàn tất báo cáo thực tập và nộp cổng FCAJ.
