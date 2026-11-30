---
title: "Fireside Chat với Dr. Werner Vogels"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Thông tin sự kiện

- **Tên sự kiện:** Fireside Chat với Dr. Werner Vogels (VP & CTO của Amazon.com)
- **Thời gian:** 02/10/2026
- **Hình thức:** Xem trực tiếp buổi phát sóng trong khuôn khổ chương trình AWS First Cloud AI Journey (FCAJ)
- **Vai trò:** Người tham dự
- **Link xem lại sự kiện (YouTube Live):** [Fireside Chat with Dr. Werner Vogels — YouTube](https://www.youtube.com/live/jWjOIfMA9qc?si=UwZsaCGjqzJgwXi9)

## Ảnh minh chứng tham gia sự kiện

{{< asset-image src="images/events/event-werner-vogels.jpg" alt="Tham gia buổi Fireside Chat với Dr. Werner Vogels cùng các bạn trong chương trình FCAJ" >}}

## Nội dung chính đã ghi nhận

### 1. Tư duy kỹ sư hình chữ T (T-shaped Engineer) trong kỷ nguyên AI
Đây là ý khiến mình ấn tượng nhất trong cả buổi chia sẻ. Dr. Werner Vogels nói rằng trong thời đại AI phát triển rất nhanh, sinh viên và kỹ sư phần mềm cần rèn **tư duy hình chữ T**:
- **Trục dọc (Chiều sâu):** Phải có ít nhất một mảng nền tảng thật chắc và đâm sâu — chẳng hạn như kiến thức cốt lõi về hệ thống, mạng, bảo mật, kiến trúc cloud hoặc phát triển phần mềm. AI có thể viết code mẫu rất nhanh, nhưng chỉ người hiểu sâu bản chất mới biết thiết kế đúng, kiểm chứng kết quả và gỡ lỗi khi hệ thống chạy thật gặp sự cố.
- **Trục ngang (Chiều rộng):** Từ nền tảng sâu đó, mở rộng hiểu biết sang nhiều lĩnh vực liên quan xung quanh như vận hành (DevOps), dữ liệu, trải nghiệm sản phẩm, bài toán nghiệp vụ và cách ứng dụng công cụ AI. Nhờ trục ngang này, mình có thể giao tiếp hiệu quả với các bộ phận khác và nhìn thấy bức tranh tổng thể thay vì chỉ lo mỗi phần code của riêng mình.

### 2. Thiết kế hệ thống biết chấp nhận lỗi (Design for Failure)
- Nguyên tắc quen thuộc *"Everything fails, all the time"*: không bao giờ giả định hạ tầng luôn hoàn hảo mà phải thiết kế để hệ thống vẫn hoạt động khi một thành phần gặp sự cố.
- Áp dụng thực tế vào dự án **ProShop v2**: tụi mình tách ảnh sản phẩm khỏi ổ đĩa EC2 sang Amazon S3 và bọc riêng lệnh gửi email Amazon SES trong `try/catch` để nếu gửi mail gặp lỗi thì đơn hàng của khách vẫn được lưu an toàn trên MongoDB Atlas.

### 3. Tối giản kiến trúc và tối ưu chi phí (Simplicity & The Frugal Architect)
- Chi phí cần được coi là một tiêu chí thiết kế quan trọng ngay từ đầu, ngang hàng với hiệu năng và bảo mật. Không nên dựng kiến trúc quá cồng kềnh khi quy mô thực tế chưa cần tới.
- Nhờ tư duy này, nhóm chọn triển khai bản demo ProShop v2 gọn gàng với 1 EC2 `t3.micro` + S3 + SES + IAM Role trong AWS Free Tier (\$0.00/tháng) thay vì bật sớm các dịch vụ tốn phí như NAT Gateway hay ALB.

### 4. Ứng dụng AI vào bài toán thực tế & học qua thực hành
- AI chỉ thực sự có giá trị khi giải quyết đúng nỗi đau của người dùng và doanh nghiệp, đi kèm kiểm soát bảo mật dữ liệu rõ ràng.
- Sinh viên nên học bằng cách tự tay làm (hands-on), đọc tài liệu gốc và trực tiếp sửa lỗi thực tế để xây dựng trục dọc vững chắc cho mình.

## Cảm nhận cá nhân

Buổi Fireside Chat giúp mình nhìn rõ hơn con đường phát triển bản thân trong vài năm tới: thay vì lo lắng AI thay thế lập trình viên, mình cần tập trung xây thật chắc phần **trục dọc** (lập trình web + kiến trúc đám mây AWS), rồi mở rộng dần **trục ngang** sang vận hành, bảo mật và ứng dụng AI để giải quyết bài toán thực tế tốt hơn.
