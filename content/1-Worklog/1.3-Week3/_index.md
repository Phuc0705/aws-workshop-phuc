---
title: "Week 3 Worklog"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Period:** Oct 5 – Oct 11, 2026  
**Topics (Explore AWS Services):** Amazon VPC, Amazon EC2

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Started **Deploy network infrastructure with Amazon VPC**: planned a `10.0.0.0/16` CIDR and created Public/Private Subnets across two AZs. | Clarified when workloads belong in public vs. private subnets. |
| **Tue** | Attached Internet Gateway, updated Route Tables (`0.0.0.0/0 -> IGW`), compared Security Groups (stateful) vs. NACLs (stateless). | Cleaned up NAT Gateway right after testing since it bills hourly. |
| **Wed** | Started **Getting Started and Deploying Applications on Amazon EC2**: launched Ubuntu `t3.micro` with 20 GB `gp3` EBS and HTTP port 80 open. | Noted that ephemeral Public IPv4 changes on Stop/Start unless using an Elastic IP. |
| **Thu** | Tested **EC2 User Data** bootstrapping to install Nginx automatically on first boot. | Verified web access via Public IPv4. |
| **Fri** | Terminated lab instances and confirmed Billing remained at \$0.00. | Solid grasp of packet flow from Internet → IGW → Route Table → SG → EC2. |

### Reflection

I spent an hour troubleshooting why my first EC2 could not reach the internet before realizing I forgot to associate the Public Subnet with the custom Route Table—definitely a mistake I won't repeat.
