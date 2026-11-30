---
title: "Tạo IAM Role cho EC2"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Tạo `ProShop-EC2-Role`

1. Tạo IAM Role với trusted entity là **EC2**.
2. Gắn AWS managed policy `AmazonSSMManagedInstanceCore`.
3. Thêm permissions policy giới hạn vào bucket ảnh sản phẩm và sender identity SES đã xác minh. Thay toàn bộ placeholder trước khi lưu:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadProductImages",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<ten-bucket>/*"
    },
    {
      "Sid": "SendOrderEmail",
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": "arn:aws:ses:ap-southeast-1:<account-id>:identity/<verified-sender>"
    }
  ]
}
```

4. Đặt tên role `ProShop-EC2-Role`. Gắn role khi khởi chạy EC2 hoặc qua **Actions → Security → Modify IAM role**.

Không tạo hoặc lưu AWS access key dài hạn cho ứng dụng. Kiểm tra ARN tài nguyên và chỉ cấp quyền cần thiết cho bucket và sender identity.

> **TODO-ẢNH: Chụp IAM role `ProShop-EC2-Role`, SSM policy đã gắn và quyền S3/SES giới hạn.**
