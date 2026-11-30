---
title: "Tạo VPC và Public Subnet"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Tạo mạng

1. Trong VPC Console, tạo VPC với IPv4 CIDR `10.0.0.0/16`.
2. Tạo Public Subnet trong Availability Zone đã chọn. Chọn CIDR không trùng lặp, nằm trong VPC (ví dụ `10.0.1.0/24`).
3. Tạo Internet Gateway và attach vào VPC.
4. Tạo Route Table, thêm route `0.0.0.0/0` trỏ tới Internet Gateway, associate bảng định tuyến với Public Subnet và bật gán public IPv4 nếu cần.
5. Tạo Security Group cho web server. Chỉ cho phép inbound TCP 80 và 443 từ dải client cần thiết. **Không** thêm inbound TCP 22; quản trị máy chủ bằng SSM.

Public Subnet và Internet Gateway tạo đường mạng cho website công khai và kết nối outbound của instance tới dịch vụ. Ở Bước 6, gắn Elastic IP để địa chỉ ổn định khi khai báo Network Access của MongoDB Atlas.

> **TODO-ẢNH: Chụp VPC, Public Subnet, Internet Gateway, default route và Security Group chỉ mở inbound 80/443.**
