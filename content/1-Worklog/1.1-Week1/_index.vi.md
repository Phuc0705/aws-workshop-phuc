---
title: "Nhật ký công việc Tuần 1"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1 (21/09 – 27/09/2026)

Làm quen với chương trình First Cloud AI Journey (FCAJ) và hoàn thành nhóm bài học khởi đầu của lộ trình **Explore AWS Services**: khởi tạo tài khoản AWS an toàn, kiểm soát chi phí bằng AWS Budgets và tìm hiểu quy trình hỗ trợ của AWS Support.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Create new AWS Account** & kích hoạt Root MFA | Tạo tài khoản AWS Free Tier, bật xác thực đa yếu tố (MFA) cho tài khoản Root và chọn Region chuẩn `ap-southeast-1` (Singapore). |
| 2 | **Manage usage costs on AWS with AWS Budgets** | Thiết lập **Zero-Spend Budget** (ngưỡng cảnh báo \$1.00) và bật thông báo qua email để tránh phát sinh chi phí ngoài dự kiến khi thực hành. |
| 3 | **Request support with AWS Support** | Tìm hiểu các gói AWS Support (Basic, Developer, Business, Enterprise) và quy trình tạo Support Case cho các vấn đề tài khoản, thanh toán hoặc giới hạn dịch vụ (Service Quotas / SES Production Access). |

### Bài học rút ra cho dự án ProShop v2

- Luôn bật **MFA cho Root** và thiết lập **AWS Budgets** trước khi khởi tạo bất kỳ tài nguyên EC2 hay S3 nào.
- Hiểu rõ cách mở Support Case giúp xử lý nhanh các giới hạn tài khoản (như xin mở SES Sandbox sang Production khi đưa hệ thống thương mại điện tử vào vận hành thực tế).
