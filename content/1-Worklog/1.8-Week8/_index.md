---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Period:** Nov 9 – Nov 15, 2026  
**Topics:** Review of Explore AWS Services, Amazon SES / MongoDB Atlas Prep & Capstone Kickoff

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Reviewed all 16 completed **Explore AWS Services** labs and compiled a quick troubleshooting checklist (IAM Role, S3 policies, Security Groups). | Consolidated core skills ahead of project implementation. |
| **Tue** | Researched **Amazon SES** (Sandbox vs. Production access, SNS bounce notifications) along with an overview of Lambda and ECS. | Prepared for SES Sandbox rules early so demo testing would not be blocked. |
| **Wed** | Met with the 5-member team to lock down the capstone topic **ProShop v2 on AWS** (MERN Stack) and split responsibilities across 5 roles. | Agreed on a Free Tier-friendly scope (In-Scope vs. Out-of-Scope). |
| **Thu** | Studied **AWS SDK for JavaScript v3** (`@aws-sdk/client-s3`, `@aws-sdk/client-ses`) and MongoDB Atlas M0 (`ap-southeast-1`) TLS/SRV setup. | Initialized GitHub workflow with `.env` ignored in `.gitignore`. |
| **Fri** | Drafted the system architecture diagram (single `t3.micro` EC2 + IAM Role + S3 + SES + MongoDB Atlas) and database ERD. | Ready to start backend/frontend integration in Week 9. |

### Reflection

Clearly separating what we deploy live in Free Tier from future production enhancements kept the team focused and on budget.
