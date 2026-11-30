---
title: "Nhật ký công việc Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Thời gian:** 02/11/2026 – 08/11/2026  
**Nội dung học (Explore AWS Services):** Amazon Route 53 (Hybrid DNS), Highly Available Web Application Workshop

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Thực hành bài **Set up an integrated hybrid DNS system between Local and Amazon VPC environments with Amazon Route 53**: tìm hiểu Public/Private Hosted Zones và bản ghi A, CNAME, Alias. | Nắm được cách Route 53 Resolver Inbound/Outbound Endpoints chuyển tiếp truy vấn DNS giữa mạng nội bộ doanh nghiệp và AWS VPC. |
| **Thứ 3** | Đọc kỹ phần cấu hình Forwarding Rule trên Route 53 và thử kiểm tra phân giải tên miền nội bộ trong VPC bằng `dig` / `nslookup`. | Hiểu rõ cách doanh nghiệp giữ nguyên hệ thống DNS cũ ở văn phòng khi chuyển một phần dịch vụ lên AWS. |
| **Thứ 4** | Bắt đầu bài tổng hợp cuối cùng của mục 1: **Highly Available Web Application Workshop** — dựng VPC 2 AZ, Application Load Balancer (ALB), Target Group và Health Check. | Ban đầu Target bị báo `Unhealthy` do đường dẫn health check trả về `404` và Security Group chưa cho ALB gọi vào EC2; sửa lại thành `/health` trả `200 OK` thì chuyển sang `Healthy`. |
| **Thứ 5** | Nối hoàn chỉnh luồng ALB → Auto Scaling Group → RDS/S3, thử tắt cưỡng bức 1 máy EC2 xem trang web có bị gián đoạn không. | Hệ thống vẫn truy cập bình thường nhờ máy còn lại ở AZ kia gánh tải, đồng thời ASG tự tạo máy mới thay thế. |
| **Thứ 6** | Dọn sạch toàn bộ tài nguyên của bài Highly Available Workshop (ALB, ASG, RDS, Route 53 Endpoint) để tránh phát sinh phí và đánh dấu hoàn thành **16/16 bài của Explore AWS Services**. | Kiểm tra lại Billing vẫn ổn định, sẵn sàng chuyển sang chuẩn bị dự án nhóm. |

### Nhận xét cá nhân

Bài **Highly Available Web Application Workshop** ghép gần như tất cả kiến thức từ tuần 1 đến tuần 6 lại với nhau. Sửa xong lỗi `Unhealthy` trên Target Group giúp mình có thêm kinh nghiệm gỡ lỗi thực tế khi làm việc với Load Balancer.
