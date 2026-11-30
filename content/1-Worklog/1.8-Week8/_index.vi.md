---
title: "Nhật ký công việc Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian:** 09/11/2026 – 15/11/2026  
**Nội dung:** Ôn tập tổng hợp, tìm hiểu Amazon SES / MongoDB Atlas & Chốt đề tài dự án nhóm

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Ôn lại toàn bộ 16 bài đã làm trong mục **Explore AWS Services**, rà soát lại các lỗi hay vướng (IAM Role, S3 Bucket Policy, Security Group, Route Table). | Hệ thống lại kiến thức thành checklist để áp dụng thẳng vào đồ án. |
| **Thứ 3** | Tìm hiểu thêm các dịch vụ phục vụ bài toán thực tế: **Amazon SES** (gửi email giao dịch, chế độ Sandbox và Production Access), **AWS Lambda** và **Amazon ECS** ở mức tổng quan. | Biết rõ hạn chế 200 mail/ngày và chỉ gửi tới email đã verify của SES Sandbox để chủ động chuẩn bị trước cho buổi demo. |
| **Thứ 4** | Họp nhóm 5 thành viên chốt đề tài cuối khóa **ProShop v2 — Nền tảng thương mại điện tử trên AWS** (MERN Stack), phân tích 3 vấn đề của bản chạy `localhost` và chốt phạm vi làm trong Free Tier. | Phân công công việc cụ thể cho 5 thành viên: kiến trúc/AWS SDK, Backend/Auth, Frontend, S3/SES và QA/Monitoring. |
| **Thứ 5** | Đọc tài liệu **AWS SDK for JavaScript v3** (`@aws-sdk/client-s3` và `@aws-sdk/client-ses`) và tìm hiểu cách kết nối **MongoDB Atlas M0** đặt tại AWS Singapore (`ap-southeast-1`) qua TLS/SRV. | Chuẩn bị sẵn repo GitHub, tạo nhánh làm việc và thống nhất quy tắc không commit file `.env`. |
| **Thứ 6** | Vẽ sơ đồ kiến trúc hệ thống (1 EC2 `t3.micro` Public Subnet + S3 + SES + IAM Role + MongoDB Atlas) và sơ đồ ERD (`users`, `products`, `orders`). | Hoàn tất bản thiết kế và Proposal sơ bộ để tuần 9 bắt tay vào code tích hợp. |

### Nhận xét cá nhân

Tuần này giúp nhóm chốt rất rõ phần nào làm thật trong Free Tier (EC2, S3, SES, IAM Role, Budgets) và phần nào để ở hướng phát triển (CloudFront, ALB/Auto Scaling) để tránh ôm đồm và không bị phát sinh chi phí.
