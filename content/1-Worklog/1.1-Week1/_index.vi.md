---
title: "Nhật ký công việc Tuần 1"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Thời gian:** 21/09/2026 – 27/09/2026  
**Nội dung học (Explore AWS Services):** Create new AWS Account, AWS Budgets, AWS Support

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Đọc tài liệu giới thiệu chương trình FCAJ và làm quen giao diện cổng học tập `cloudjourney.awsfcaj.com`. | Nắm được lộ trình 16 bài cơ bản của phần *Explore AWS Services*. |
| **Thứ 3** | Thực hành bài **Create new AWS Account**: đăng ký tài khoản AWS Free Tier, xác minh thẻ và chọn Region làm việc chính là `ap-southeast-1` (Singapore). | Tài khoản kích hoạt xong; bật ngay MFA (Google Authenticator) cho tài khoản Root để tránh bị lộ. |
| **Thứ 4** | Thực hành bài **Manage usage costs on AWS with AWS Budgets**: vào Billing and Cost Management tạo Zero-Spend Budget và đặt ngưỡng cảnh báo \$1.00 gửi về email. | Xác minh email nhận cảnh báo thành công; hiểu rõ Budgets chỉ báo qua mail chứ không tự tắt dịch vụ khi vượt tiền. |
| **Thứ 5** | Thực hành bài **Request support with AWS Support**: xem các gói hỗ trợ (Basic, Developer, Business, Enterprise) và thử điền mẫu tạo Support Case (không gửi thật). | Biết chỗ mở yêu cầu hỗ trợ tài khoản, tăng hạn mức dịch vụ (Service Quotas) hoặc khiếu nại hóa đơn nếu lỡ quên tắt lab. |
| **Thứ 6** | Tổng hợp lại các lưu ý khi dùng Free Tier (750 giờ EC2 `t3.micro`, 5 GB S3, 30 GB EBS) và viết ghi chú tuần 1. | Hoàn thành 3 bài mở đầu, sẵn sàng sang phần phân quyền IAM ở tuần 2. |

### Nhận xét cá nhân

Tuần đầu chủ yếu là chuẩn bị môi trường và tập thói quen kiểm soát chi phí. Lúc mới tạo tài khoản mình khá lo bấm nhầm dịch vụ tính phí, nên làm xong bài AWS Budgets thấy yên tâm hơn nhiều.
