---
title: "Nhật ký công việc Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Thời gian:** 12/10/2026 – 18/10/2026  
**Nội dung học (Explore AWS Services):** AWS CLI trên EC2, Amazon Lightsail, SSM Session Manager

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Thực hành bài **Using AWS CLI on Amazon EC2 (Windows/Ubuntu)**: cài AWS CLI v2 trên Ubuntu EC2 và Windows cá nhân. | Chạy thử `aws sts get-caller-identity`, `aws ec2 describe-instances`, `aws s3 ls` để kiểm tra quyền của IAM Role gắn trên EC2. |
| **Thứ 3** | Thực hành thao tác đẩy/tải file bằng `aws s3 cp` và `aws s3 sync` từ EC2 sang S3 qua dòng lệnh. | Thấy dùng CLI nhanh hơn bấm tay trên Console rất nhiều khi cần đồng bộ nhiều file cùng lúc. |
| **Thứ 4** | Thực hành bài **Optimize compute costs with Amazon Lightsail**: tìm hiểu cách tạo máy ảo Lightsail trọn gói (compute + disk + băng thông cố định theo tháng). | So sánh giữa Lightsail (đơn giản, giá cố định) và EC2 (tùy biến sâu VPC, IAM Role, Security Group). |
| **Thứ 5** | Tìm hiểu và thực hành **AWS Systems Manager Session Manager**: gắn policy `AmazonSSMManagedInstanceCore` vào Role để mở terminal trên trình duyệt, đóng luôn cổng SSH 22. | Lần đầu mở không thấy EC2 hiện ra vì quên gắn Role, gắn xong đợi 1–2 phút thì kết nối ngon lành không cần file `.pem`. |
| **Thứ 6** | Tổng kết phần Compute & CLI, dọn sạch các máy ảo lab (cả EC2 và Lightsail). | Chốt phương án sau này làm dự án nhóm sẽ dùng EC2 + SSM Session Manager thay vì chia sẻ file `.pem` qua nhóm chat. |

### Nhận xét cá nhân

Cả bài **AWS CLI** lẫn **SSM Session Manager** đều rất thực tế. Trước đây mỗi lần đổi máy là hay làm mất file `.pem`, giờ biết dùng Session Manager thì chỉ cần có tài khoản IAM là vào thẳng terminal EC2 trên trình duyệt.
