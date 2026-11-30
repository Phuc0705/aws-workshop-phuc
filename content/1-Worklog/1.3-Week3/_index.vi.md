---
title: "Nhật ký công việc Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Thời gian:** 05/10/2026 – 11/10/2026  
**Nội dung học (Explore AWS Services):** Amazon VPC, Amazon EC2

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Bắt đầu bài **Deploy network infrastructure with Amazon VPC**: tìm hiểu cách chia dải IP CIDR (`10.0.0.0/16`), tạo Public Subnet và Private Subnet ở 2 AZ. | Phân biệt được lúc nào cần đặt máy chủ ở Public Subnet và lúc nào nên giấu trong Private Subnet. |
| **Thứ 3** | Tiếp tục bài VPC: tạo Internet Gateway (IGW), chỉnh Route Table trỏ `0.0.0.0/0` ra IGW cho Public Subnet, tìm hiểu NAT Gateway và phân biệt Security Group với NACL. | Hiểu rõ Security Group là stateful (mở chiều vào tự cho chiều ra) còn NACL là stateless; xóa NAT Gateway ngay sau lab vì dịch vụ này tính phí theo giờ. |
| **Thứ 4** | Bắt đầu bài **Getting Started and Deploying Applications on Amazon EC2**: khởi tạo EC2 Ubuntu `t3.micro`, chọn ổ đĩa EBS `gp3` 20 GB và cấu hình Security Group mở cổng 80. | Hiểu vòng đời instance (Running, Stopped, Terminated) và việc Public IP thay đổi khi Stop/Start nếu chưa gắn Elastic IP. |
| **Thứ 5** | Thử viết script **EC2 User Data** để máy tự động cài Nginx và hiển thị trang web thử nghiệm ngay khi vừa khởi động. | Truy cập thử qua Public IPv4 của EC2 thấy hiện trang web, kiểm tra thêm VPC Flow Logs cơ bản. |
| **Thứ 6** | Dọn dẹp các EC2 và VPC lab trong tuần, kiểm tra lại AWS Billing đảm bảo vẫn ở mức \$0.00. | Nắm chắc luồng đi của gói tin từ Internet → IGW → Route Table → Security Group → EC2. |

### Nhận xét cá nhân

Lúc đầu làm bài VPC mình bị nhầm giữa Route Table chính và Route Table phụ nên tạo xong EC2 vẫn không ping hay truy cập web được. Mất khoảng 1 tiếng dò lại mới phát hiện quên gắn Public Subnet vào Route Table có IGW — sau lỗi đó thì nhớ rất kỹ cách đi dây mạng trên AWS.
