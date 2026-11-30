---
title: "Week 11 Worklog (Planned Schedule)"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Planned Period:** Nov 30 – Dec 6, 2026  
**Status:** *Planned Schedule*  
**Goal:** Finalize the Hugo Workshop site, record the live E2E demo video, monitor live EC2 operations, and explore security/performance enhancements.

### Planned Tasks

| Day | Planned Activity | Expected Deliverable |
| --- | --- | --- |
| **Mon** | Audit the bilingual Hugo Workshop site (`aws-workshop-phuc`), verify GitHub Pages deployment, and confirm all 3 technical blogs (SES, SSM, Cost Optimization). | Live GitHub Pages site with zero broken links or images. |
| **Tue** | Record a 4–5 minute live E2E demo video covering the architecture, AWS Console (EC2/S3/SES/Budgets), live S3 upload, and SES order email delivery. | Demo video uploaded and ready for FCAJ portal submission. |
| **Wed** | Monitor live `ProShop-v2-Server` health via PM2/Nginx logs, CloudWatch CPU/Network metrics, and AWS Budgets. | Confirm stable 24/7 uptime at \$0.00 Free Tier cost. |
| **Thu** | Research and prototype enhancements on a separate branch: CloudFront in front of S3, HTTPS via Certbot/Let's Encrypt, and SES-to-SNS bounce notifications. | Document findings for the future roadmap section. |
| **Fri** | Team dry-run reviewing potential demo failure modes (Atlas IP changes, PM2 restarts, SES Sandbox recipients) and refining the Runbook. | All 5 team members aligned on troubleshooting steps. |
