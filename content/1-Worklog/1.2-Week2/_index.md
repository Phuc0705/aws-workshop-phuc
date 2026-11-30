---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives (Sep 28 – Oct 4, 2026)

Master identity and access management with **Least Privilege** on **AWS IAM**, grant keyless permissions to applications via **IAM Roles**, explore **AWS Cloud9**, and attend the **Fireside Chat with Dr. Werner Vogels (Oct 2, 2026)**.

### Completed Labs & Tasks

| # | Learning Module (Explore AWS Services & Events) | Outcome |
| --- | --- | --- |
| 1 | **Access Management with AWS IAM** | Created IAM Users, Groups, Least-Privilege Policies, and account Password Policies to eliminate daily Root user usage. |
| 2 | **Grant application permissions through IAM Role (AWS IAM)** | Attached an IAM Instance Profile to EC2 so applications call AWS APIs via temporary STS credentials without hardcoding static access keys. |
| 3 | **Use the Cloud IDE in the browser with AWS Cloud9** | Explored browser-based cloud development, Git workflows, and direct AWS CLI interaction from a managed environment. |
| 4 | **Fireside Chat with Dr. Werner Vogels (Oct 2, 2026)** | Attended the session with Amazon's CTO covering resilient distributed systems, operational excellence, and practical Generative AI adoption. |

### Key Takeaways for ProShop v2

- The **IAM Role** pattern was applied directly to `ProShop-EC2-Role` on our production EC2 server, ensuring zero hardcoded AWS credentials in `.env` or GitHub.
