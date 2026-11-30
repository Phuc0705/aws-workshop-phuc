---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives (Oct 26 – Nov 1, 2026)

Practice managed database services on AWS—**Amazon RDS**, **Amazon DynamoDB**, and **AWS Backup**—and evaluate the optimal data tier for our MERN Stack capstone project.

### Completed Labs & Tasks

| # | Learning Module (Explore AWS Services & Database Labs) | Outcome |
| --- | --- | --- |
| 1 | **Create a database on Amazon RDS** | Provisioned RDS in private subnets with DB Subnet Groups, EC2-only Security Groups, and studied Multi-AZ failover and Read Replicas. |
| 2 | **Amazon DynamoDB & SQL vs. NoSQL Trade-offs** | Explored serverless NoSQL design (Partition/Sort Keys) and compared relational schemas with document databases (MongoDB). |
| 3 | **AWS Backup** | Configured automated Backup Plans and retention policies for EBS and RDS to meet RPO/RTO targets. |

### Key Takeaways for ProShop v2

- Because ProShop v2 relies on **Mongoose/MongoDB** embedded documents (`reviews`, `orderItems`, `shippingAddress`), we selected **MongoDB Atlas M0 on AWS Singapore (`ap-southeast-1`)** with TLS/SRV and `/32` EC2 IP allowlisting at \$0.00/month.
