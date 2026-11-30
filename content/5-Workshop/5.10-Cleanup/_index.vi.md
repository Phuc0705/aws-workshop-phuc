---
title: "Dọn dẹp tài nguyên"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

## Tránh phát sinh phí tiếp tục

Trước khi xóa, export hoặc sao lưu dữ liệu cần giữ lại. Không xóa database dùng chung hoặc production nếu chưa có sự đồng ý của chủ sở hữu.

1. Dừng ứng dụng và terminate EC2 workshop khi không còn sử dụng.
2. Disassociate rồi release Elastic IP nếu không dùng lại.
3. Làm trống S3 bucket workshop rồi xóa bucket. Xác nhận không còn ảnh sản phẩm cần giữ.
4. Xóa IP access-list entry trong MongoDB Atlas nếu instance đã bị xóa và địa chỉ không còn cần thiết.
5. Sau khi xóa tài nguyên phụ thuộc, xóa Security Group, Route Table, Subnet và Internet Gateway/VPC không còn dùng.
6. Chỉ detach và xóa IAM Role workshop khi không còn EC2/workload sử dụng. Chỉ xóa SES identity nếu nó được tạo riêng cho workshop.
7. Kiểm tra AWS Budgets, Billing và Cost Explorer để tìm tài nguyên hoặc mức sử dụng còn lại.

AWS Budgets chỉ gửi cảnh báo, không tự động dừng tài nguyên. Kiểm tra lại Console sau khi dọn dẹp và chỉ giữ tài nguyên cần tiếp tục vận hành.
