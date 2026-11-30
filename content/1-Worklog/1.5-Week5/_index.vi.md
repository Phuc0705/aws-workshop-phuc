---
title: "Nhật ký công việc Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5 (19/10 – 25/10/2026)

Nắm vững lưu trữ đối tượng trên **Amazon S3** (Static Website Hosting, Bucket Policy, Block Public Access, CORS, Versioning/Lifecycle) và hệ thống tệp chia sẻ mạng **Amazon EFS**.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services & Lưu trữ) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Hosting static website with Amazon S3** | Tạo S3 Bucket, bật tính năng Static Website Hosting, cấu hình **Bucket Policy** chỉ cho phép đọc công khai (`s3:GetObject`), tìm hiểu các lớp lưu trữ (Standard, IA, Glacier) và độ bền 11 số 9 (`99.999999999%`). |
| 2 | **Bảo mật S3 & CORS cho ứng dụng web** | Tách biệt quyền đọc công khai (`s3:GetObject`) với quyền ghi riêng tư (`s3:PutObject` chỉ cấp qua IAM Role); cấu hình CORS cho trình duyệt truy cập tài nguyên ảnh. |
| 3 | **Amazon EFS (Elastic File System)** | Tìm hiểu lưu trữ file hệ thống NFS chia sẻ đồng thời giữa nhiều EC2 instance và so sánh trường hợp dùng EFS với S3/EBS. |

### Bài học rút ra cho dự án ProShop v2

- Áp dụng trực tiếp để xây dựng bucket **`proshop-v2-images`** trên S3: tách toàn bộ ảnh sản phẩm ra khỏi ổ đĩa EC2, cấu hình public-read `s3:GetObject` và ghi ảnh từ Express backend qua `@aws-sdk/client-s3`.
