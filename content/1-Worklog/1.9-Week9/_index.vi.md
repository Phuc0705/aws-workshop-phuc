---
title: "Nhật ký công việc Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9 (16/11 – 22/11/2026)

Khởi động triển khai dự án nhóm 5 thành viên **ProShop v2 — E-Commerce Platform on AWS**: phân công nhiệm vụ, thiết kế sơ đồ kiến trúc & ERD, tích hợp **AWS SDK for JavaScript v3** (S3 & SES) vào backend và hoàn thiện giao diện thương mại điện tử **ProShop Cloud**.

### Các công việc đã hoàn thành

- **Thiết kế & phân công nhóm:** Chốt sơ đồ kiến trúc 3 tầng trên `ap-southeast-1`, sơ đồ cơ sở dữ liệu ERD (`users`, `products`, `orders`) và phân công 5 vai trò trong nhóm.
- **Tích hợp Amazon S3 (`backend/routes/uploadRoutes.js`):** Cài đặt `@aws-sdk/client-s3`, chuyển từ `multer.diskStorage` sang `multer.memoryStorage()` + `PutObjectCommand` đẩy ảnh trực tiếp lên S3 (hỗ trợ tự động nhận credentials từ IAM Role trên EC2).
- **Tích hợp Amazon SES (`backend/utils/sendOrderEmail.js` & `orderController.js`):** Cài đặt `@aws-sdk/client-ses`, thiết kế mẫu email HTML xác nhận đơn hàng **ProShop Cloud** và bọc trong `try/catch` độc lập để lỗi email không làm hỏng giao dịch đặt hàng.
- **Tối ưu bảo mật & giao diện:** Thêm biến `COOKIE_SECURE` trong `backend/utils/generateToken.js` cho môi trường HTTP/HTTPS; bổ sung nút **Thanh toán Thử nghiệm (Test Pay Order)**; chuẩn hóa lưới sản phẩm 30 mặt hàng công nghệ và đẩy mã nguồn sạch (có `.gitignore` chặn `.env`) lên GitHub `Phuc0705/ProShop-v2`.
