---
title: "Nhật ký công việc Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6 (26/10 – 01/11/2026)

Tìm hiểu và thực hành các dịch vụ cơ sở dữ liệu được quản lý (Managed Databases) trên AWS gồm **Amazon RDS**, **Amazon DynamoDB** và **AWS Backup**, làm cơ sở lựa chọn tầng dữ liệu phù hợp cho dự án MERN Stack.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services & Database Labs) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Create a database on Amazon Relational Database Service (Amazon RDS)** | Khởi tạo RDS MySQL/PostgreSQL trong Private Subnet, cấu hình DB Subnet Group, Security Group chỉ cho phép kết nối từ EC2, tìm hiểu Multi-AZ và Read Replicas. |
| 2 | **Amazon DynamoDB & So sánh SQL / NoSQL** | Tìm hiểu cơ sở dữ liệu NoSQL serverless DynamoDB (Partition Key, Sort Key, On-Demand vs Provisioned) và so sánh mô hình Document (MongoDB) với Relational (RDS). |
| 3 | **AWS Backup** | Thực hành lập kế hoạch sao lưu tự động (Backup Plan, Retention Policy) cho EBS và RDS nhằm đáp ứng mục tiêu RPO/RTO. |

### Bài học rút ra cho dự án ProShop v2

- Do mã nguồn ProShop v2 xây dựng trên **MERN Stack (Mongoose + MongoDB)** với cấu trúc document nhúng (`reviews`, `orderItems`, `shippingAddress`), nhóm lựa chọn **MongoDB Atlas M0 (AWS Singapore `ap-southeast-1`)** kết nối mã hóa TLS/SRV và khóa truy cập theo IP EC2 (`/32`) để tối ưu chi phí Free Tier (\$0.00/tháng).
