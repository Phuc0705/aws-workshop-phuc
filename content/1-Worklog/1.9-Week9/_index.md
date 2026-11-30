---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Period:** Nov 16 – Nov 22, 2026  
**Topics:** ProShop v2 — AWS SDK v3 (S3/SES) Integration, Storefront & Data

### Weekly Tasks

| Day | Activity | Notes / Outcome |
| --- | --- | --- |
| **Mon** | Installed `@aws-sdk/client-s3` and `@aws-sdk/client-ses`; rewrote `backend/routes/uploadRoutes.js` to use `multer.memoryStorage()` and `PutObjectCommand`. | Configured clients to inherit EC2 IAM Role credentials automatically. |
| **Tue** | Built `backend/utils/sendOrderEmail.js` with a Vietnamese HTML invoice template and hooked it into `orderController.js` inside an isolated `try/catch`. | Ensures email failures never abort order creation. |
| **Wed** | Added `COOKIE_SECURE` in `generateToken.js` for HTTP demos, enabled Test Pay Order for PayPal sandbox testing, and added null checks in `authMiddleware.js`. | Resolved session and checkout blockers locally. |
| **Thu** | Seeded 30 tech products, fixed uneven product card heights with CSS `object-fit: cover`, and localized navigation/headers. | Verified clean `npm run build --prefix frontend`. |
| **Fri** | Verified `.env` is ignored in `.gitignore` and pushed the codebase to GitHub `Phuc0705/ProShop-v2`. | Ready for live EC2 deployment in Week 10. |

### Reflection

Fixing UI alignment, JWT cookie flags, and sandbox payment issues locally saved hours of debugging once we moved to EC2.
