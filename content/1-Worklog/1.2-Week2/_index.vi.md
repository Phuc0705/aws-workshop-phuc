---
title: "Nhật ký công việc Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2 (28/09 – 04/10/2026)

Nắm vững mô hình quản trị định danh và phân quyền theo nguyên tắc đặc quyền tối thiểu (**Least Privilege**) trên **AWS IAM**, cách cấp quyền không cần khóa cứng thông qua **IAM Role**, làm quen **AWS Cloud9** và tham gia sự kiện **Fireside Chat với Dr. Werner Vogels (02/10/2026)**.

### Các bài học & thực hành đã hoàn thành

| STT | Nội dung học tập (Explore AWS Services & Sự kiện) | Kết quả đạt được |
| --- | --- | --- |
| 1 | **Access Management with AWS Identity and Access Management (AWS IAM)** | Tạo IAM Users, Groups, gán IAM Policies theo nguyên tắc Least Privilege và cấu hình Password Policy thay thế hoàn toàn việc sử dụng Root user hằng ngày. |
| 2 | **Grant application permissions to access AWS services through IAM Role (AWS IAM)** | Thực hành tạo IAM Role (Instance Profile) gắn trực tiếp cho EC2 để ứng dụng gọi S3/SES bằng thông tin xác thực tạm thời (STS) thay vì lưu `AWS_ACCESS_KEY_ID` trong mã nguồn. |
| 3 | **Use the Cloud IDE in the browser with AWS Cloud9** | Tìm hiểu môi trường phát triển tích hợp trên trình duyệt (Cloud9), cách đồng bộ Git và tương tác trực tiếp với tài nguyên AWS từ terminal đám mây. |
| 4 | **Fireside Chat với Dr. Werner Vogels (02/10/2026)** | Tham gia buổi trò chuyện trực tuyến với CTO của Amazon về kiến trúc phân tán, khả năng chịu lỗi, văn hóa vận hành và xu hướng Generative AI. |

### Bài học rút ra cho dự án ProShop v2

- Kiến thức **IAM Role** tuần này được áp dụng trực tiếp khi tạo `ProShop-EC2-Role` gắn cho máy chủ EC2 của ProShop v2, loại bỏ hoàn toàn rủi ro lộ AWS Access Key trên GitHub.
