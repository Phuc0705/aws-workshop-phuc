---
title: "Proposal"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## ProShop v2 — E-Commerce Platform on AWS

### 1. Executive Summary

**ProShop v2** is a 5-member capstone project migrating a full-featured **MERN Stack** e-commerce platform (MongoDB, Express.js, React 18 + Redux Toolkit, Node.js) from `localhost` to **Amazon Web Services (AWS)** in **Asia Pacific (Singapore) — `ap-southeast-1`**.

The live deployment combines **Amazon EC2** (`t3.micro`, Ubuntu LTS, Nginx + PM2), **Amazon S3** (`proshop-v2-images`) serving 30/30 product images, **Amazon SES** for automated HTML order confirmation emails, **AWS IAM Role (`ProShop-EC2-Role`)** for keyless authentication, and **MongoDB Atlas (`ap-southeast-1`)** over TLS/SRV. The system is **deployed live and E2E-verified** entirely within the **AWS Free Tier** (\$0.00/month).

### 2. Problem Statement, Solution & Scope

- **In-Scope:** AWS SDK v3 S3 (`backend/routes/uploadRoutes.js`) and SES (`backend/utils/sendOrderEmail.js`, `orderController.js`) integration; S3 public-read `s3:GetObject` policy + CORS; SES Verified Identity; `ProShop-EC2-Role`; Ubuntu EC2 + 2 GB Swap + Nginx + PM2; `COOKIE_SECURE`; MongoDB Atlas IP allowlisting; AWS Zero-Spend Budget; and live E2E verification.
- **Out-of-Scope / Future Roadmap:** Multi-AZ Application Load Balancer + Auto Scaling Group, Amazon CloudFront CDN + WAF, Amazon DocumentDB migration, and CI/CD pipelines.

### 3. System Architecture & Data Model

{{< asset-image src="images/proshop/arch-diagram-live.jpg" alt="ProShop v2 Live AWS Architecture Diagram (ap-southeast-1)" >}}

1. Customers and administrators access the React SPA and Express REST API through **Nginx Reverse Proxy** (port 80) on **Amazon EC2**.
2. The backend assumes **`ProShop-EC2-Role`** via AWS SDK v3 to upload product images to **Amazon S3** and deliver transactional order emails via **Amazon SES**.
3. **MongoDB Atlas** stores `users`, `products`, and `orders` over encrypted TLS/SRV restricted to the EC2 `/32` IP.
4. Administrators operate the instance through **AWS Systems Manager Session Manager**.

{{< asset-image src="images/proshop/erd-diagram.png" alt="ProShop v2 Database ERD" >}}

### 4. Technology Stack & Team Roles

| Layer | Live Implementation |
| --- | --- |
| Application | Node.js 20 LTS, Express 4, React 18, Redux Toolkit |
| Compute & Proxy | Amazon EC2 `t3.micro` (Ubuntu LTS, 2 GB Swap), Nginx, PM2 |
| Storage & Database | Amazon S3 (`proshop-v2-images`), 20 GB `gp3` EBS, MongoDB Atlas M0 |
| Identity & Security | IAM Role `ProShop-EC2-Role`, AWS SSM Session Manager, JWT HTTP-only Cookie |
| Messaging & Cost | Amazon SES (HTML order confirmation), AWS Zero-Spend Budget (\$0.00 / \$1.00) |

**5-Member Team:** Vòng Lỷ Nàm Phúc (Team Leader, AWS Architecture & SDK Integration), Hoàng Anh Tuấn (Backend & Security), Trương Tiến Đạt (Frontend), Trần Quang Huy (Storage & Messaging), Nguyễn Bảo Anh (Monitoring & QA).

### 5. Budget Estimate (`ap-southeast-1`)

| Service | Configuration | AWS Free Tier (First 12 Months) | Post-Free Tier / Month |
| --- | --- | --- | --- |
| **Amazon EC2** | 1 × `t3.micro` (730 hrs/mo) | \$0.00 | ~\$9.64 |
| **Amazon EBS** | 20 GB `gp3` | \$0.00 | ~\$1.92 |
| **Amazon S3** | Product images (< 5 GB) | \$0.00 | ~\$0.30 |
| **Amazon SES** | Order emails (< 3,000/mo) | \$0.00 | ~\$0.50 |
| **MongoDB Atlas** | M0 Shared Cluster (512 MB) | \$0.00 | \$0.00 |
| **Total** | | **\$0.00 / month** | **~\$12.36 / month** |

### 6. Live Deployment Proof

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="ProShop Cloud running live on AWS EC2 with Amazon S3 product images" >}}
