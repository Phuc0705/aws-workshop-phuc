---
title: "Week 3 Worklog"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives (Oct 5 – Oct 11, 2026)

Master virtual compute on **Amazon EC2**, practice command-line operations with **AWS CLI**, evaluate cost-optimized hosting with **Amazon Lightsail**, and manage instances securely via **AWS Systems Manager Session Manager**.

### Completed Labs & Tasks

| # | Learning Module (Explore AWS Services & Labs) | Outcome |
| --- | --- | --- |
| 1 | **Getting Started and Deploying Applications on Amazon EC2** | Launched Ubuntu LTS `t3.micro` instances with `gp3` EBS volumes, tested EC2 User Data bootstrapping, and configured Security Groups for HTTP/HTTPS traffic. |
| 2 | **Using AWS CLI on Amazon EC2 (Windows/Ubuntu)** | Installed and used AWS CLI (`aws sts get-caller-identity`, `aws s3 ls`, `aws ec2 describe-instances`) backed by IAM Role credentials. |
| 3 | **Optimize compute costs with Amazon Lightsail** | Evaluated Amazon Lightsail fixed-price bundles versus EC2 flexibility for web application hosting. |
| 4 | **Secure Shell Access with AWS SSM Session Manager** | Attached `AmazonSSMManagedInstanceCore` to access Linux instances from the AWS Console without exposing SSH port 22 or distributing `.pem` keys. |

### Key Takeaways for ProShop v2

- Selected **Amazon EC2 (`t3.micro`) + SSM Session Manager** over Lightsail to gain full IAM Role integration, VPC Security Group control, and native Nginx/PM2 customization.
