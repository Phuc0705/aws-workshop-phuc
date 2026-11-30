---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives (Nov 2 – Nov 8, 2026)

Complete the High Availability and Observability modules of **Explore AWS Services**: **Amazon EC2 Auto Scaling**, **Highly Available Web Application Workshop (ALB)**, **Amazon CloudWatch**, and **Amazon SNS**.

### Completed Labs & Tasks

| # | Learning Module (Explore AWS Services & Monitoring) | Outcome |
| --- | --- | --- |
| 1 | **Automate Application Scaling with Amazon EC2 Auto Scaling** | Created Launch Templates and Auto Scaling Groups with CPU Target Tracking scaling policies. |
| 2 | **Highly Available Web Application Workshop** | Deployed a Multi-AZ web architecture behind an **Application Load Balancer (ALB)** with Target Groups and HTTP 200 health checks. |
| 3 | **Create System Monitor with Amazon CloudWatch** & **Amazon SNS** | Built CloudWatch metric alarms integrated with **Amazon SNS** email notifications for proactive incident detection. |

### Key Takeaways for ProShop v2

- Designing ProShop v2 as **stateless** (externalizing images to S3 and data to MongoDB Atlas) prepares the application to scale effortlessly behind ALB + Auto Scaling in future iterations.
