---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Period:** Sep 28 – Oct 4, 2026  
**Topics (Explore AWS Services):** AWS IAM, IAM Role, AWS Cloud9

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Completed **Access Management with AWS IAM**: created daily IAM Users, Groups, MFA, and account Password Policy. | Stopped using the Root account for routine lab work. |
| **Tue** | Studied IAM JSON Policy syntax (`Effect`, `Action`, `Resource`) and wrote a read-only S3 policy. | Understood Least Privilege in practice. |
| **Wed** | Completed **Grant application permissions through IAM Role**: attached an IAM Instance Profile to EC2 so apps authenticate via temporary STS credentials. | Eliminates storing static `AWS_ACCESS_KEY_ID` inside `.env` or codebases. |
| **Thu** | Completed **Use the Cloud IDE in the browser with AWS Cloud9**: explored browser-based development and cleaned up the environment afterward. | Saw how quickly a managed IDE spins up; deleted test environment to preserve Free Tier hours. |
| **Fri** | Attended the online **Fireside Chat with Dr. Werner Vogels (Oct 2, 2026)** and noted takeaways on resilient architecture. | Great real-world perspective on operating cloud systems. |

### Reflection

Learning **IAM Roles** changed how I plan to authenticate our capstone backend—no static keys on the server at all.
