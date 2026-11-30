---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Period:** Oct 26 – Nov 1, 2026  
**Topics (Explore AWS Services):** Amazon EC2 Auto Scaling, Amazon CloudWatch

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Started **Automate Application Scaling with Amazon EC2 Auto Scaling**: baked an AMI and created a Launch Template. | Learned how Launch Templates keep scaled-out instances consistent. |
| **Tue** | Built a 2-AZ Auto Scaling Group (Min 1, Max 2) with a 50% CPU Target Tracking policy and ran a `stress` test. | Watched ASG automatically launch a second instance under load and scale back down afterward. |
| **Wed** | Completed **Create System Monitor with Amazon CloudWatch**: built a metric dashboard for CPU, Network, and Disk I/O. | Noted that memory metrics require installing the CloudWatch Agent. |
| **Thu** | Paired a **CloudWatch Alarm** with **Amazon SNS** to email alerts when CPU exceeded 70% for 5 minutes. | Verified SNS email delivery during load testing. |
| **Fri** | Cleaned up the ASG, Launch Template, and test alarms. | Documented how stateless design enables scaling. |

### Reflection

Watching Auto Scaling spin up a new server under CPU load made it obvious why product images must live in S3 instead of local EC2 disk.
