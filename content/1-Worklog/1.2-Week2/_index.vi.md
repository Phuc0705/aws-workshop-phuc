---
title: "Nhật ký công việc Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Thời gian:** 28/09/2026 – 04/10/2026  
**Nội dung học (Explore AWS Services):** AWS IAM, IAM Role, AWS Cloud9

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Thực hành bài **Access Management with AWS IAM**: tạo IAM User dùng hằng ngày, gom vào IAM Group và gán quyền thay vì đăng nhập bằng Root. | Bật MFA cho IAM User, thiết lập Password Policy và tạo Account Alias để đăng nhập tiện hơn. |
| **Thứ 3** | Đọc kỹ cấu trúc JSON của IAM Policy (`Effect`, `Action`, `Resource`, `Condition`) và thử viết policy giới hạn chỉ đọc S3. | Hiểu rõ nguyên tắc **Least Privilege** (cần quyền gì mới cấp quyền đó, tránh gán `AdministratorAccess` bừa bãi). |
| **Thứ 4** | Thực hành bài **Grant application permissions to access AWS services through IAM Role**: tạo IAM Role (Instance Profile) rồi gắn cho máy ảo EC2. | Thấy rất tiện vì code chạy trên EC2 tự lấy token tạm thời (STS) để gọi S3 mà không phải lưu `AWS_ACCESS_KEY_ID` trong file `.env`. |
| **Thứ 5** | Thực hành bài **Use the Cloud IDE in the browser with AWS Cloud9**: tìm hiểu cách mở IDE ngay trên trình duyệt, chạy lệnh AWS CLI và chỉnh sửa code trực tiếp. | Nắm được cách dùng IDE đám mây để test nhanh; sau khi thử xong nhớ tắt/xóa môi trường để tránh tốn giờ EC2 chạy ngầm. |
| **Thứ 6** | Tham gia **Fireside Chat trực tuyến với Dr. Werner Vogels (02/10/2026)** và ghi chép lại các ý chính về tư duy thiết kế hệ thống phân tán chịu lỗi. | Ghi chú lại nhiều góc nhìn thực tế về vận hành hệ thống và tối ưu chi phí trên Cloud. |

### Nhận xét cá nhân

Phần hay nhất trong tuần là bài **IAM Role**. Trước giờ mình cứ nghĩ muốn gọi API AWS từ backend là phải tạo Access Key rồi dán vào `.env`, giờ mới biết trên EC2 chỉ cần gắn Role là vừa gọn vừa đỡ sợ lộ key khi push lên GitHub.
