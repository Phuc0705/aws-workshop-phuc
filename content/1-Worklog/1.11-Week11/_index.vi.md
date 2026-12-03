---
title: "Nhật ký công việc Tuần 11 (Kế hoạch dự kiến)"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian dự kiến:** 30/11/2026 – 06/12/2026  
**Trạng thái:** *Kế hoạch dự kiến*  
**Mục tiêu:** Theo dõi vận hành hệ thống live sau khi đã nộp dự án/Workshop, hoàn thiện báo cáo thực tập nộp trường UMT và nghiên cứu các cải tiến bảo mật/hiệu năng cho hướng khóa luận.

### Kế hoạch công việc dự kiến

| Ngày | Công việc dự kiến | Mục tiêu đầu ra |
| --- | --- | --- |
| **Thứ 2** | Theo dõi tình trạng vận hành thực tế của EC2 `ProShop-v2-Server` qua PM2 logs, Nginx access/error logs và biểu đồ CPU/Network trên CloudWatch trong giai đoạn chấm điểm. | Đảm bảo server chạy ổn định 24/7, không rò rỉ bộ nhớ. |
| **Thứ 3** | Kiểm tra mức tiêu thụ tài nguyên trên AWS Billing và `My Zero-Spend Budget` sau khi hệ thống hoạt động liên tục. | Giữ vững chi phí ở mức \$0.00 trong AWS Free Tier. |
| **Thứ 4** | Hoàn thiện bản thảo Báo cáo thực tập doanh nghiệp theo Phụ lục 6 (Quyết định 91/2025/QĐ-UMT) và đối chiếu đồng bộ với Kế hoạch & Sổ nhật ký thực tập. | Sẵn sàng gửi GVHD xem và góp ý chỉnh sửa. |
| **Thứ 5** | Thử nghiệm thêm ở nhánh phụ (không làm gián đoạn bản demo): tìm hiểu cấu hình **Amazon CloudFront + OAC** (khóa S3 private), **HTTPS (Let's Encrypt / Certbot)** và **CI/CD GitHub Actions**. | Ghi nhận kết quả thử nghiệm cho phần hướng phát triển khóa luận tốt nghiệp. |
| **Thứ 6** | Họp nhóm 5 thành viên rà soát kịch bản câu hỏi phản biện và cập nhật tài liệu Runbook vận hành. | Cả 5 thành viên đều nắm chắc quy trình xử lý sự cố và trả lời bảo vệ. |
