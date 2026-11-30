---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Period:** Oct 12 – Oct 18, 2026  
**Topics (Explore AWS Services):** AWS CLI on EC2, Amazon Lightsail, SSM Session Manager

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Completed **Using AWS CLI on Amazon EC2 (Windows/Ubuntu)**: installed AWS CLI v2 and tested `aws sts get-caller-identity` and `aws ec2 describe-instances`. | Confirmed CLI automatically picks up the attached EC2 IAM Role. |
| **Tue** | Practiced `aws s3 cp` and `aws s3 sync` from EC2 to S3. | Much faster than Console uploads for batch operations. |
| **Wed** | Completed **Optimize compute costs with Amazon Lightsail**: compared predictable monthly bundles against EC2's IAM/VPC flexibility. | Decided EC2 is a better fit for our capstone integration needs. |
| **Thu** | Practiced **AWS SSM Session Manager** by attaching `AmazonSSMManagedInstanceCore` and removing inbound SSH port 22. | Initially missed attaching the role; once attached, browser shell access worked without `.pem` keys. |
| **Fri** | Cleaned up all lab EC2 and Lightsail instances. | Verified zero lingering charges. |

### Reflection

Switching from `.pem` SSH keys to **SSM Session Manager** was a huge quality-of-life improvement for team work.
