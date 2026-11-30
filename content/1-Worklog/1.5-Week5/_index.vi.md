---
title: "Nhật ký công việc Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Thời gian:** 19/10/2026 – 25/10/2026  
**Nội dung học (Explore AWS Services):** Amazon S3 Static Website Hosting, Amazon RDS

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Thực hành bài **Hosting static website with Amazon S3**: tạo S3 Bucket tại `ap-southeast-1`, tải trang HTML/CSS mẫu lên và bật chế độ Static Website Hosting. | Ban đầu mở link bị lỗi `403 Forbidden` vì chưa bỏ Block Public Access và chưa thêm Bucket Policy cho phép `s3:GetObject`. |
| **Thứ 3** | Cấu hình Bucket Policy chỉ mở quyền đọc (`s3:GetObject`) và bật CORS; đọc thêm về các Storage Class (Standard, Standard-IA, Glacier) và quy tắc Lifecycle để tiết kiệm chi phí lưu trữ. | Biết cách tách quyền đọc công khai với quyền ghi riêng tư (`s3:PutObject` chỉ cấp cho IAM Role). |
| **Thứ 4** | Thực hành bài **Create a database on Amazon RDS**: tạo DB Subnet Group, khởi tạo RDS MySQL (`db.t3.micro` Free Tier) nằm trong Private Subnet. | Cấu hình Security Group của RDS chỉ nhận kết nối cổng `3306` từ Security Group của EC2, không mở `0.0.0.0/0`. |
| **Thứ 5** | Kết nối thử từ EC2 sang RDS bằng MySQL client, tạo bảng mẫu và kiểm tra thao tác đọc/ghi dữ liệu; tìm hiểu thêm về Multi-AZ và Automated Backups trên RDS. | Thấy dùng Managed DB khỏe hơn tự cài MySQL trên EC2 vì đỡ phải tự lo sao lưu và vá lỗi. |
| **Thứ 6** | Xóa RDS lab và bucket thử nghiệm sau khi xong bài để tránh vượt giờ Free Tier; so sánh nhanh giữa RDS (SQL) và MongoDB/DynamoDB (NoSQL) cho ứng dụng web MERN. | Hoàn thành tốt phần Storage & Database cơ bản. |

### Nhận xét cá nhân

Lỗi `403 Forbidden` lúc mới host web tĩnh trên S3 giúp mình hiểu rõ cơ chế phân quyền nhiều lớp của S3 (Block Public Access + Bucket Policy). Kiến thức này về sau áp dụng thẳng vào việc tạo bucket `proshop-v2-images` cho dự án.
