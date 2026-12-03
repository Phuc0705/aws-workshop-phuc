---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Period:** Nov 23 – Nov 29, 2026  
**Topics:** Live EC2 Deployment (`ap-southeast-1`), 30/30 S3 Image Migration & E2E Testing

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Provisioned `ProShop-EC2-Role`, S3 bucket `proshop-v2-images` (public-read `s3:GetObject` + CORS), verified Amazon SES identity, and set up **My Zero-Spend Budget** (\$0.00 / \$1.00). | All core AWS prerequisites ready in `ap-southeast-1`. |
| **Tue** | Launched `ProShop-v2-Server` (`t3.micro`, Ubuntu LTS, 20 GB `gp3`, attached IAM Role) and allowlisted its Public IPv4 (`56.10.69.119/32`) in MongoDB Atlas. | Verified database user credentials and SRV string. |
| **Wed** | Connected via **AWS SSM Session Manager**: added **2 GB Swap** for React builds, installed Node.js 20, PM2, and Nginx (`client_max_body_size 10M`), built the app, and seeded 30 products. | Storefront went live at `http://56.10.69.119`. |
| **Thu** | Verified live Admin upload to S3 `uploads/`, then ran a migration script on EC2 to push all remaining product images to S3 `images/` and update MongoDB URLs. | 30/30 products served directly from S3; verified real HTML order confirmation email from SES in Gmail. |
| **Fri** | Captured live AWS screenshots, updated the architecture diagram, published 3 technical blogs, recorded the E2E demo video, and completed the Hugo Workshop GitHub Pages & FCAJ portal submission (before Nov 30, 2026). | Completed live deployment, Workshop, demo video, and FCAJ submission on schedule. |

### Reflection

Seeing the live storefront on EC2 serving 30/30 images from S3 and sending real HTML invoices via SES—all at \$0.00 under Free Tier—was the highlight of the internship.
