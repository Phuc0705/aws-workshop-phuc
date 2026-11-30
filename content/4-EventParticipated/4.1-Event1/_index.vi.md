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

1. **Tư duy thiết kế hệ thống phân tán (Design for Failure):**
   - Dr. Werner Vogels nhấn mạnh nguyên tắc *"Everything fails, all the time"* — khi xây dựng ứng dụng trên đám mây, lập trình viên không nên giả định hạ tầng luôn hoàn hảo mà phải thiết kế để hệ thống vẫn đứng vững khi một thành phần gặp sự cố.
   - Tư duy này ảnh hưởng trực tiếp đến cách tụi mình thiết kế ProShop v2: bọc riêng lệnh gửi email SES trong `try/catch` để lỗi gửi mail không làm mất đơn hàng, và tách ảnh sản phẩm ra khỏi ổ đĩa EC2 sang Amazon S3.
2. **Tối ưu chi phí song hành với kiến trúc (The Frugal Architect):**
   - Chi phí là một yếu tố phi chức năng quan trọng tương đương hiệu năng và bảo mật. Chọn đúng quy mô tài nguyên, theo dõi chi phí liên tục và tắt bỏ những dịch vụ không cần thiết ngay từ bước thiết kế.
3. **Ứng dụng AI tạo sinh (Generative AI) vào bài toán thực tế:**
   - Thay vì chạy theo xu hướng bề nổi, cần tập trung xem AI giải quyết được vấn đề cụ thể nào cho người dùng và doanh nghiệp, đồng thời vẫn đảm bảo an toàn dữ liệu.
4. **Lời khuyên cho sinh viên và kỹ sư trẻ:**
   - Học đi đôi với làm thực tế (hands-on), chủ động đọc tài liệu gốc, tự tay dựng hệ thống và dám xử lý lỗi thật thay vì chỉ dừng ở lý thuyết.

## Cảm nhận cá nhân

Buổi trò chuyện rất gần gũi và truyền nhiều động lực cho cả nhóm trong những tuần đầu làm quen AWS. Những chia sẻ về việc tối giản kiến trúc (*Simplicity*) và thiết kế tiết kiệm chi phí giúp mình định hình rõ hơn cách xây dựng dự án ProShop v2 gọn gàng trong AWS Free Tier mà vẫn đảm bảo đúng chuẩn thực tế.
