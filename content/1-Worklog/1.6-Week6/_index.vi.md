---
title: "Nhật ký công việc Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Thời gian:** 26/10/2026 – 01/11/2026  
**Nội dung học (Explore AWS Services):** Amazon EC2 Auto Scaling, Amazon CloudWatch

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Bắt đầu bài **Automate Application Scaling with Amazon EC2 Auto Scaling**: tạo AMI từ máy chủ web mẫu và cấu hình Launch Template. | Hiểu vai trò của Launch Template để mọi EC2 mới sinh ra đều có cấu hình và code giống hệt nhau. |
| **Thứ 3** | Tạo Auto Scaling Group (Min=1, Desired=1, Max=2) trải trên 2 AZ và gắn Target Tracking Scaling Policy theo mức CPU > 50%. | Chạy lệnh `stress` giả lập CPU lên cao trên EC2, thấy ASG tự tạo thêm 1 instance mới và tự thu gọn khi tải giảm. |
| **Thứ 4** | Thực hành bài **Create System Monitor with Amazon CloudWatch**: xem biểu đồ CPUUtilization, NetworkIn/Out, DiskReadOps và tạo Dashboard theo dõi chung. | Nắm được cách cài CloudWatch Agent nếu muốn xem thêm RAM (vì mặc định CloudWatch chỉ đo CPU/Network/Disk từ lớp hypervisor). |
| **Thứ 5** | Tạo **CloudWatch Alarm** kết hợp **Amazon SNS** để tự gửi email cảnh báo khi CPU vượt ngưỡng 70% liên tục trong 5 phút. | Xác nhận email nhận được thông báo từ SNS khi test tải CPU. |
| **Thứ 6** | Xóa Auto Scaling Group, Launch Template và các Alarm thử nghiệm để giữ sạch tài khoản Free Tier. | Ghi chú lại cách áp dụng CloudWatch và SNS cho phần giám sát và báo lỗi gửi mail về sau. |

### Nhận xét cá nhân

Tận mắt thấy EC2 tự nhân bản thêm máy khi mình giả lập CPU tăng cao khá thú vị. Cũng nhờ bài này mà mình hiểu tại sao ứng dụng web cần phải tách ảnh lên S3 và DB ra ngoài (Stateless) — vì nếu lưu ảnh trên ổ đĩa EC2 thì máy mới mở ra sẽ không có ảnh cũ.
