---
title: "Nhật ký công việc Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7 (02/11 – 08/11/2026)

Hoàn thành nhóm bài học tính sẵn sàng cao và giám sát hệ thống trong **Explore AWS Services**: **Amazon EC2 Auto Scaling**, **Highly Available Web Application Workshop (ALB)**, **Amazon CloudWatch** và **Amazon SNS**.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services & Giám sát) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Automate Application Scaling with Amazon EC2 Auto Scaling** | Tạo Launch Template, thiết lập Auto Scaling Group (Min/Desired/Max) và Target Tracking Scaling Policy theo CPU Utilization. |
| 2 | **Highly Available Web Application Workshop** | Triển khai kiến trúc web đa vùng sẵn sàng (Multi-AZ) với **Application Load Balancer (ALB)**, Target Group, Health Check HTTP 200 và tự phục hồi khi một EC2 gặp sự cố. |
| 3 | **Create System Monitor with Amazon CloudWatch** & **Amazon SNS** | Theo dõi chỉ số CPU/Memory/Network trên CloudWatch Dashboard, tạo CloudWatch Alarm kết hợp **Amazon SNS** gửi cảnh báo email khi vượt ngưỡng. |

### Bài học rút ra cho dự án ProShop v2

- Dù phiên bản ProShop v2 Free Tier hiện triển khai trên 1 EC2 `t3.micro`, kiến thức **ALB + Auto Scaling + CloudWatch** giúp nhóm thiết kế sẵn ứng dụng theo hướng **Stateless** (tách ảnh lên S3, dữ liệu lên MongoDB Atlas) để dễ dàng mở rộng Multi-AZ ở giai đoạn tiếp theo.
