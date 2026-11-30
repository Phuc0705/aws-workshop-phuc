---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives (Nov 16 – Nov 22, 2026)

Kick off the 5-member capstone project **ProShop v2 — E-Commerce Platform on AWS**: assign team roles, finalize the system architecture & ERD diagrams, integrate **AWS SDK for JavaScript v3** (S3 & SES) into the Express backend, and polish the **ProShop Cloud** storefront.

### Completed Tasks

- **Architecture & Team Coordination:** Finalized the 3-tier `ap-southeast-1` architecture, ERD (`users`, `products`, `orders`), and 5-member role breakdown.
- **Amazon S3 Integration (`backend/routes/uploadRoutes.js`):** Installed `@aws-sdk/client-s3`, migrated from `multer.diskStorage` to `multer.memoryStorage()` + `PutObjectCommand` using the EC2 IAM Role credential chain.
- **Amazon SES Integration (`backend/utils/sendOrderEmail.js` & `orderController.js`):** Installed `@aws-sdk/client-ses`, crafted an HTML order confirmation email template, and wrapped delivery in isolated `try/catch` handling.
- **Security & Storefront Polish:** Added `COOKIE_SECURE` in `backend/utils/generateToken.js`, enabled Test Pay Order for sandbox demos, curated 30 tech products, and pushed the clean repository (with `.env` excluded in `.gitignore`) to GitHub `Phuc0705/ProShop-v2`.
