---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Period:** Nov 2 – Nov 8, 2026  
**Topics (Explore AWS Services):** Amazon Route 53 Hybrid DNS, Highly Available Web Application Workshop

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Completed **Integrated Hybrid DNS between Local and Amazon VPC with Amazon Route 53**: studied Public/Private Hosted Zones, Alias records, and Resolver Inbound/Outbound Endpoints. | Understood bidirectional DNS resolution between on-premises networks and AWS VPC. |
| **Tue** | Tested internal VPC DNS resolution with `dig`/`nslookup` and reviewed Forwarding Rules. | Clarified enterprise hybrid-cloud DNS patterns. |
| **Wed** | Started the capstone lab **Highly Available Web Application Workshop**: built a 2-AZ VPC with an Application Load Balancer (ALB) and Target Group. | Fixed an initial `Unhealthy` target issue by updating the health check path to return HTTP `200` and allowing ALB SG inbound traffic. |
| **Thu** | Connected ALB → Auto Scaling Group → RDS/S3 and simulated a single-EC2 failure. | Verified zero downtime as traffic shifted to the healthy AZ while ASG replaced the terminated node. |
| **Fri** | Cleaned up all lab resources (ALB, ASG, RDS, Resolver Endpoints), completing **16/16 Explore AWS Services modules**. | Confirmed no lingering hourly charges. |

### Reflection

Tying everything together in the Highly Available Web App workshop was the most rewarding lab of the first 7 weeks.
