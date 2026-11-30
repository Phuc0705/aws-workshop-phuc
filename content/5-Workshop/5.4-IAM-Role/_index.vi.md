---
title: "Táº¡o IAM Role cho EC2"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Táº¡o `ProShop-EC2-Role`

1. Táº¡o IAM Role vá»›i trusted entity lÃ  **EC2**.
2. Gáº¯n AWS managed policy `AmazonSSMManagedInstanceCore`.
3. ThÃªm permissions policy giá»›i háº¡n vÃ o bucket áº£nh sáº£n pháº©m vÃ  sender identity SES Ä‘Ã£ xÃ¡c minh. Thay toÃ n bá»™ placeholder trÆ°á»›c khi lÆ°u:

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

4. Äáº·t tÃªn role `ProShop-EC2-Role`. Gáº¯n role khi khá»Ÿi cháº¡y EC2 hoáº·c qua **Actions â†’ Security â†’ Modify IAM role**.

KhÃ´ng táº¡o hoáº·c lÆ°u AWS access key dÃ i háº¡n cho á»©ng dá»¥ng. Kiá»ƒm tra ARN tÃ i nguyÃªn vÃ  chá»‰ cáº¥p quyá»n cáº§n thiáº¿t cho bucket vÃ  sender identity.

