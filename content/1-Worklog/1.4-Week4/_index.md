---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives (Oct 12 – Oct 18, 2026)

Design cloud networking with **Amazon VPC**, implement Hybrid DNS resolution with **Amazon Route 53**, inspect packet metadata via **VPC Flow Logs**, and study encrypted **Site-to-Site VPN** connectivity.

### Completed Labs & Tasks

| # | Learning Module (Explore AWS Services & Networking Labs) | Outcome |
| --- | --- | --- |
| 1 | **Deploy network infrastructure with Amazon VPC** | Built a `10.0.0.0/16` VPC with Public/Private Subnets, Internet Gateway, Route Tables, NAT Gateway, Security Groups (stateful), and NACLs (stateless). |
| 2 | **Integrated Hybrid DNS between Local and Amazon VPC with Amazon Route 53** | Configured Public/Private Hosted Zones and studied Route 53 Resolver Inbound/Outbound Endpoints for bidirectional DNS resolution. |
| 3 | **VPC Flow Logs & Site-to-Site VPN** | Enabled VPC Flow Logs to audit `ACCEPT`/`REJECT` traffic and reviewed IPSec Site-to-Site VPN architecture. |

### Key Takeaways for ProShop v2

- Directly guided our EC2 Public Subnet, Route Table, and Security Group design (restricting inbound web traffic to ports `80`/`443`) and outbound connectivity to MongoDB Atlas.
