---
title: "Nhật ký công việc Tuần 11 (Kế hoạch dự kiến)"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian dự kiến:** 30/11/2026 – 06/12/2026  
**Trạng thái:** *Kế hoạch dự kiến*  
**Mục tiêu:** Hoàn thiện trang Workshop Hugo, quay video demo E2E, theo dõi vận hành thực tế và thử nghiệm các cải tiến bảo mật/hiệu năng.

### Kế hoạch công việc dự kiến

| Ngày | Công việc dự kiến | Mục tiêu đầu ra |
| --- | --- | --- |
| **Thứ 2** | Rà soát lại toàn bộ trang Hugo Workshop (`aws-workshop-phuc`) cả bản Tiếng Việt và Tiếng Anh, bật và kiểm tra GitHub Pages, bổ sung đủ 3 bài blog kỹ thuật (SES, SSM, Cost Optimization). | Trang Workshop online ổn định, không còn link 404 hay ảnh bị lỗi. |
| **Thứ 3** | Quay video demo hệ thống chạy thực tế (4–5 phút) trình bày sơ đồ kiến trúc, AWS Console (EC2/S3/SES/Budgets), luồng Admin upload ảnh lên S3 và khách đặt hàng nhận email từ SES. | Hoàn thiện video demo và tải lên YouTube/Drive để đính kèm nộp cổng FCAJ. |
| **Thứ 4** | Theo dõi tình trạng vận hành thực tế của EC2 `ProShop-v2-Server` qua PM2 logs, Nginx access/error logs và biểu đồ CPU/Network trên CloudWatch; kiểm tra mức tiêu thụ trong AWS Budgets. | Đảm bảo server chạy ổn định 24/7, không rò rỉ bộ nhớ và chi phí giữ ở mức \$0.00. |
| **Thứ 5** | Thử nghiệm thêm ở nhánh phụ (không làm gián đoạn bản demo): tìm hiểu cấu hình **Amazon CloudFront** trước S3, cấu hình **HTTPS (Let's Encrypt / Certbot)** nếu gắn tên miền thử nghiệm và thiết lập SNS nhận thông báo bounce từ SES. | Ghi nhận kết quả thử nghiệm và cập nhật mục hướng phát triển cho báo cáo. |
| **Thứ 6** | Họp nhóm rà soát lại các kịch bản lỗi có thể xảy ra lúc demo trực tiếp (đứt kết nối Atlas, quên bật lại PM2, kiểm tra email nhận trong SES Sandbox) và cập nhật tài liệu Runbook. | Cả 5 thành viên đều nắm chắc quy trình xử lý sự cố khi trình bày. |
