---
title: "Nhật ký công việc Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3 (05/10 – 11/10/2026)

Làm chủ dịch vụ máy chủ ảo **Amazon EC2**, thực hành thao tác qua **AWS CLI**, so sánh phương án tối ưu chi phí với **Amazon Lightsail**, và truy cập máy chủ an toàn không cần mở cổng SSH 22 bằng **AWS Systems Manager Session Manager**.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services & Lab mở rộng) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Getting Started and Deploying Applications on Amazon EC2** | Khởi chạy EC2 Ubuntu LTS (`t3.micro`), cấu hình ổ đĩa EBS `gp3`, viết User Data tự động cài phần mềm và cấu hình Security Group cho lưu lượng web. |
| 2 | **Using AWS CLI on Amazon EC2 (Windows/Ubuntu)** | Cài đặt và thực hành các lệnh AWS CLI (`aws sts get-caller-identity`, `aws s3 ls`, `aws ec2 describe-instances`) kết hợp IAM Role để quản trị tài nguyên qua dòng lệnh. |
| 3 | **Optimize compute costs with Amazon Lightsail** | Tìm hiểu Amazon Lightsail (gói compute + storage + băng thông cố định theo tháng) và so sánh với EC2 khi chọn kiến trúc triển khai phù hợp cho dự án nhóm. |
| 4 | **Truy cập máy chủ với AWS SSM Session Manager** | Gắn policy `AmazonSSMManagedInstanceCore` vào IAM Role để mở shell trực tiếp trên trình duyệt qua Session Manager mà không cần quản lý file `.pem` hay mở cổng SSH 22 ra Internet. |

### Bài học rút ra cho dự án ProShop v2

- Nhóm quyết định chọn **Amazon EC2 (`t3.micro`)** kết hợp **SSM Session Manager** (thay vì Lightsail) để chủ động tích hợp sâu IAM Role, VPC Security Group, Nginx Reverse Proxy và PM2 cho ứng dụng MERN Stack.
