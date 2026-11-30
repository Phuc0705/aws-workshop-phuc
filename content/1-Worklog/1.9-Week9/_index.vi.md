---
title: "Nhật ký công việc Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Thời gian:** 16/11/2026 – 22/11/2026  
**Nội dung:** Dự án ProShop v2 — Tích hợp AWS SDK v3 (S3/SES), hoàn thiện giao diện & dữ liệu

### Công việc thực hiện trong tuần

| Ngày | Công việc đã làm | Ghi chú / Kết quả |
| --- | --- | --- |
| **Thứ 2** | Cài đặt `@aws-sdk/client-s3` và `@aws-sdk/client-ses` vào mã nguồn ProShop v2; viết lại `backend/routes/uploadRoutes.js` từ `multer.diskStorage` sang `multer.memoryStorage()` + `PutObjectCommand`. | Thiết kế client tự nhận credentials từ IAM Role khi chạy trên EC2, không bắt buộc khai báo Access Key trong `.env`. |
| **Thứ 3** | Viết module `backend/utils/sendOrderEmail.js` tạo mẫu email hóa đơn HTML tiếng Việt (**ProShop Cloud**) và gắn vào `backend/controllers/orderController.js` ngay sau khi lưu đơn hàng. | Bọc riêng trong `try/catch` để nếu SES lỗi hoặc chưa verify email người nhận thì đơn hàng vẫn lưu bình thường trên DB. |
| **Thứ 4** | Chỉnh `backend/utils/generateToken.js` thêm biến `COOKIE_SECURE` để không bị mất phiên đăng nhập khi chạy thử qua HTTP Public IP; bật nút **Thanh toán Thử nghiệm (Test Pay Order)** thay cho PayPal sandbox bị vướng OTP. | Sửa luôn lỗi `Cannot read properties of null` trong `authMiddleware.js` khi chạy lại seeder xóa user cũ. |
| **Thứ 5** | Bổ sung đủ 30 sản phẩm công nghệ kèm ảnh sản phẩm, căn chỉnh lại lưới card sản phẩm cho đều chiều cao (`object-fit: cover`), Việt hóa thanh điều hướng và thêm phần mô tả kiến trúc AWS ở trang chủ. | Test chạy cục bộ ở `localhost:3000` mượt, `npm run build --prefix frontend` biên dịch thành công không lỗi. |
| **Thứ 6** | Kiểm tra kỹ `.gitignore` đã chặn `.env`, dọn sạch file rác và đẩy toàn bộ mã nguồn lên GitHub `Phuc0705/ProShop-v2`. | Sẵn sàng kéo code về máy chủ EC2 ở tuần 10. |

### Nhận xét cá nhân

Tuần này đụng khá nhiều lỗi thực tế ở code như giao diện card sản phẩm bị lệch kích thước ảnh, cookie JWT bị chặn khi chạy HTTP và PayPal Sandbox không gửi mã OTP về số điện thoại Việt Nam. Xử lý gọn hết ở local giúp lúc deploy lên EC2 nhẹ đầu hơn nhiều.
