---
title: "Nhật ký công việc Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4 (12/10 – 18/10/2026)

Thiết kế hạ tầng mạng đám mây với **Amazon VPC**, thực hành hệ thống phân giải tên miền lai (Hybrid DNS) bằng **Amazon Route 53**, giám sát lưu lượng bằng **VPC Flow Logs** và kết nối mạng riêng qua **Site-to-Site VPN**.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services & Lab mạng) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Deploy network infrastructure with Amazon VPC** | Thiết kế dải mạng CIDR (`10.0.0.0/16`), phân chia Public/Private Subnet, gắn Internet Gateway (IGW), cấu hình Route Table, NAT Gateway và phân biệt Security Group (stateful) với Network ACL (stateless). |
| 2 | **Set up an integrated hybrid DNS system between Local and Amazon VPC environments with Amazon Route 53** | Tìm hiểu Route 53 Hosted Zones (Public/Private), Route 53 Resolver Inbound/Outbound Endpoints để phân giải tên miền hai chiều giữa môi trường on-premises và AWS VPC. |
| 3 | **VPC Flow Logs & Site-to-Site VPN** | Bật VPC Flow Logs để kiểm tra gói tin `ACCEPT`/`REJECT` khi gỡ lỗi kết nối mạng; tìm hiểu kiến trúc kết nối VPN mã hóa giữa văn phòng và VPC. |

### Bài học rút ra cho dự án ProShop v2

- Giúp cấu hình chính xác **VPC, Public Subnet, Route Table và Security Group** (chỉ mở cổng `80`/`443` cho Nginx) và chẩn đoán nhanh lỗi mạng khi kết nối từ EC2 ra MongoDB Atlas.
