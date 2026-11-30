---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives (Nov 23 – Nov 29, 2026)

Execute the live deployment of **ProShop v2** on AWS (`ap-southeast-1`), run full End-to-End (E2E) verification across EC2, S3, SES, and MongoDB Atlas, and finalize all internship documentation for FCAJ submission.

### Completed Tasks

- **Live AWS Infrastructure Provisioning (`ap-southeast-1`):**
  - Created IAM Role `ProShop-EC2-Role` (`AmazonSSMManagedInstanceCore`, S3, SES) and attached it to EC2 `ProShop-v2-Server` (`t3.micro`, Ubuntu LTS, 20 GB `gp3`).
  - Provisioned S3 bucket `proshop-v2-images` (public-read `s3:GetObject` policy + CORS), verified the Amazon SES identity (**Verified**), and configured **AWS Zero-Spend Budget** (\$0.00 / \$1.00, **OK**).
- **Application Deployment via AWS SSM Session Manager:**
  - Created a **2 GB Swap** file to prevent OOM during React builds, installed Node.js 20 LTS, PM2, and Nginx Reverse Proxy (`client_max_body_size 10M`).
  - Allowlisted the EC2 Public IPv4 on **MongoDB Atlas** (`ap-southeast-1`), seeded 30 products, and migrated **30/30 product images to Amazon S3** (`images/` and `uploads/`).
- **Live End-to-End (E2E) Verification:**
  - Verified live storefront access at `http://56.10.69.119`, persistent user registration in MongoDB Atlas, live Admin image upload to S3 `proshop-v2-images/uploads/`, checkout/test payment, and real HTML order confirmation email delivery via **Amazon SES**.
- **Final Handover:** Embedded all live AWS evidence into the Hugo Workshop site and prepared final FCAJ deliverables.
