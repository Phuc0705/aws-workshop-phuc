---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Period:** Oct 19 – Oct 25, 2026  
**Topics (Explore AWS Services):** Amazon S3 Static Website Hosting, Amazon RDS

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Completed **Hosting static website with Amazon S3**: uploaded a sample HTML/CSS site to a bucket in `ap-southeast-1` and enabled Static Website Hosting. | Hit `403 Forbidden` initially until I adjusted Block Public Access and added an `s3:GetObject` Bucket Policy. |
| **Tue** | Configured public-read policy + CORS and studied S3 Storage Classes and Lifecycle rules. | Learned how to keep writes private (IAM Role only) while allowing public image reads. |
| **Wed** | Completed **Create a database on Amazon RDS**: created a DB Subnet Group and launched a Free Tier `db.t3.micro` MySQL instance in private subnets. | Restricted port `3306` inbound strictly to the EC2 Security Group. |
| **Thu** | Connected from EC2 to RDS using the MySQL client, ran test queries, and reviewed Multi-AZ and automated snapshots. | Appreciated how managed databases simplify backups and patching. |
| **Fri** | Deleted lab RDS instance and test bucket; compared RDS vs. MongoDB/NoSQL for MERN apps. | Kept billing at \$0.00. |

### Reflection

Debugging the `403 Forbidden` error on S3 taught me how Block Public Access and Bucket Policies interact—directly useful later for `proshop-v2-images`.
