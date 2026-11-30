---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives (Oct 19 – Oct 25, 2026)

Master object storage with **Amazon S3** (Static Website Hosting, Bucket Policies, Block Public Access, CORS, storage classes) and shared network file storage with **Amazon EFS**.

### Completed Labs & Tasks

| # | Learning Module (Explore AWS Services & Storage Labs) | Outcome |
| --- | --- | --- |
| 1 | **Hosting static website with Amazon S3** | Created S3 Buckets, enabled Static Website Hosting, configured public-read `s3:GetObject` Bucket Policies, and studied S3 durability (`99.999999999%`) and lifecycle rules. |
| 2 | **S3 Security & CORS for Web Applications** | Separated public read (`s3:GetObject`) from private write (`s3:PutObject` restricted to IAM Role) and configured CORS headers. |
| 3 | **Amazon EFS (Elastic File System)** | Explored shared POSIX/NFS storage across multiple EC2 instances and compared EBS, EFS, and S3 use cases. |

### Key Takeaways for ProShop v2

- Directly applied to create the **`proshop-v2-images`** S3 bucket, decoupling all product images from local EC2 storage and serving them over HTTPS.
