---
title: "Proposal"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# ProShop v2 — E-Commerce Platform on AWS
## Cloud-Native Deployment of a MERN Stack E-Commerce Platform with Amazon EC2, Amazon S3, and Amazon SES

### 1. Executive Summary

**ProShop v2** is a 5-member capstone project built during the **First Cloud AI Journey (FCAJ)** internship to migrate a full-featured **MERN Stack** e-commerce application (MongoDB, Express.js, React 18 + Redux Toolkit, Node.js 20 LTS) from `localhost` to **Amazon Web Services (AWS)** in **Asia Pacific (Singapore) — `ap-southeast-1`**. The solution combines **Amazon EC2** for web hosting, **Amazon S3** for storing and serving 30/30 product images, **Amazon SES** for automated HTML order confirmation emails, an **AWS IAM Role** for keyless authentication, and **MongoDB Atlas** over TLS/SRV—running completely within the **AWS Free Tier** (\$0.00/month).

### 2. Problem Statement

*Current Problem*  
Running ProShop v2 locally (`localhost:3000` / `localhost:5000`) creates three key blockers:
- No 24/7 public hosting on the internet; sessions and processes depend entirely on a local workstation.
- Product images are stored on local disk (`uploads/` via `multer.diskStorage`), risking data loss and preventing horizontal scaling.
- No automated order confirmation emails are sent when customers place orders (`POST /api/orders`).

*Solution*  
- Deploy the Express REST API and static React production build (`frontend/build`) on **Amazon EC2** (`t3.micro`, Ubuntu LTS) behind **Nginx Reverse Proxy** and **PM2**.
- Replace local disk uploads in `backend/routes/uploadRoutes.js` with **Amazon S3** (`proshop-v2-images`) via `@aws-sdk/client-s3`.
- Integrate **Amazon SES** (`@aws-sdk/client-ses`) via `backend/utils/sendOrderEmail.js` and `orderController.js` to send HTML order invoices automatically.
- Attach **`ProShop-EC2-Role`** directly to EC2 (no static access keys), operate via **AWS SSM Session Manager** (no public SSH port 22), and connect to **MongoDB Atlas (`ap-southeast-1`)** over TLS/SRV.

*Benefits and Return on Investment (ROI)*  
Decoupling compute (EC2) from media storage (S3, `99.999999999%` durability) and transactional messaging (SES) creates a stateless, scalable foundation. During the first 12 months, infrastructure runs at **\$0.00/month** under **AWS Free Tier** (estimated **~\$12.36/month** post-Free Tier) with zero physical server hardware expense.

### 3. Solution Architecture

User requests flow through the **Internet Gateway** into the **Default VPC (`172.31.0.0/16`)** and **Security Group (ports 80/443)** to **Nginx** and **Node.js/Express + PM2** on **Amazon EC2**. The backend assumes **`ProShop-EC2-Role`** to upload product images to **Amazon S3** and send order confirmations through **Amazon SES**, while storing application data in **MongoDB Atlas**.

{{< asset-image src="images/proshop/arch-diagram-live.jpg" alt="ProShop v2 Live AWS Architecture Diagram (ap-southeast-1)" >}}

{{< asset-image src="images/proshop/erd-diagram.png" alt="ProShop v2 Database ERD" >}}

*AWS Services Used*
- *Amazon EC2*: 1 × Ubuntu LTS `t3.micro` (20 GB `gp3`, 2 GB Swap) running Nginx, PM2, Express API, and React build.
- *Amazon S3*: `proshop-v2-images` bucket serving 30/30 product images (`images/`) and live admin uploads (`uploads/`).
- *Amazon SES*: Automated HTML order confirmation emails.
- *AWS IAM*: `ProShop-EC2-Role` Instance Profile for keyless access to S3, SES, and SSM.
- *AWS Systems Manager (Session Manager)*: Secure browser-based shell access without exposing SSH port 22.
- *Amazon VPC & Security Group*: Default VPC (`172.31.0.0/16`) with inbound HTTP/HTTPS (`80`/`443`).
- *AWS Budgets*: `My Zero-Spend Budget` (\$0.00 / \$1.00) for proactive cost alerts.

*Component Design*
- *Reverse Proxy*: **Nginx** on port `80` with `client_max_body_size 10M` proxying to Express on `127.0.0.1:5000`.
- *Application Layer*: **Node.js 20 LTS + Express 4** managed by **PM2**, serving REST APIs and `frontend/build`.
- *Object Storage*: **Amazon S3** with public-read `s3:GetObject` and private `s3:PutObject` restricted to EC2 IAM Role.
- *Transactional Email*: `backend/utils/sendOrderEmail.js` wrapped in isolated `try/catch` handling.
- *Database*: **MongoDB Atlas M0** (`ap-southeast-1`) storing `users`, `products`, and `orders` with `/32` EC2 IP allowlisting.

### 4. Technical Implementation

*Implementation Phases*
1. *AWS Infrastructure Setup*: Provision S3 bucket + policy/CORS, verify SES identity, create `ProShop-EC2-Role`, and enable Zero-Spend Budget.
2. *Backend SDK Integration*: Integrate `@aws-sdk/client-s3` (`uploadRoutes.js`), `@aws-sdk/client-ses` (`sendOrderEmail.js`, `orderController.js`), and `COOKIE_SECURE` (`generateToken.js`).
3. *EC2 & Atlas Deployment*: Launch EC2 `t3.micro` with IAM Role, allowlist IP on Atlas, add 2 GB Swap, install Node.js 20/PM2/Nginx via SSM, build React, and migrate 30/30 images to S3.
4. *E2E Verification & Handover*: Validate login, S3 upload, checkout, and real SES Gmail delivery.

*Technical Requirements*
- Node.js 20 LTS, Express 4, Mongoose 7, React 18, Redux Toolkit, Multer (`memoryStorage`), AWS SDK for JavaScript v3.
- Ubuntu LTS with 2 GB Swap file to prevent OOM during React builds on 1 GB RAM `t3.micro`, PM2, and Nginx.

### 5. Timeline & Milestones

- *Weeks 1 – 7*: Complete all 16 **Explore AWS Services** hands-on modules.
- *Weeks 8 – 9*: Architecture/ERD design, S3 & SES SDK v3 integration, 30-product storefront, GitHub delivery (`Phuc0705/ProShop-v2`).
- *Week 10*: Live AWS deployment (`http://56.10.69.119`), 30/30 S3 image migration, and E2E verification.
- *Weeks 11 – 12 (Planned)*: Demo video, operational monitoring, capstone defense, and post-grading resource cleanup.

### 6. Budget Estimation

Estimated for **`ap-southeast-1` (Singapore)** via [AWS Pricing Calculator](https://calculator.aws/) (24/7, 730 hrs/month):

*Infrastructure Costs*
- **Amazon EC2 (`1 × t3.micro`, 730 hrs/mo):** \$0.00 Free Tier — ~\$9.64/mo post-Free Tier.
- **Amazon EBS (`20 GB gp3`):** \$0.00 Free Tier — ~\$1.92/mo post-Free Tier.
- **Amazon S3 (< 5 GB):** \$0.00 Free Tier — ~\$0.30/mo post-Free Tier.
- **Amazon SES (< 3,000 emails/mo):** \$0.00 Free Tier — ~\$0.50/mo post-Free Tier.
- **IAM / VPC / SSM / AWS Budgets / MongoDB Atlas M0:** \$0.00.

*Total*: **\$0.00/month** (**\$0.00/12 months**) under AWS Free Tier; **~\$12.36/month** (**~\$148.32/year**) post-Free Tier.

### 7. Risk Assessment

*Risk Matrix*
- **SES Sandbox restriction** (verified recipients only): High impact, High probability.
- **JWT `COOKIE_SECURE=true` blocking HTTP login:** High impact, Medium probability.
- **EC2 OOM during React build on 1 GB RAM:** Medium impact, Medium probability.
- **Atlas disconnect if EC2 Public IP changes on restart:** High impact, Medium probability.
- **Credential leakage or public S3 write misconfiguration:** Very High impact, Low probability.

*Mitigation Strategy*
- Pre-verify demo emails in SES Sandbox; document Domain Identity + *Request Production Access* for production.
- Configure `COOKIE_SECURE=false` for HTTP demos (enable `true` with HTTPS).
- Provision **2 GB Swap** before building React; cap uploads at `10M` in Nginx.
- Use **IAM Role** instead of static keys; restrict S3 public access strictly to `s3:GetObject`; monitor via **Zero-Spend Budget**.

*Contingency Plan*
- Isolate SES delivery in `try/catch` so orders persist even if email fails.
- Keep repeatable setup scripts and `.env` template to rebuild EC2 in under 15 minutes.

### 8. Expected Outcomes

*Technical Improvements*: Successfully migrated ProShop v2 from local development to live AWS infrastructure with 30/30 S3-hosted product images, automated SES HTML invoices, and keyless IAM Role security at \$0.00 Free Tier cost.

*Long-Term Value*: Establishes a clean **AWS Well-Architected** baseline ready to scale with **Amazon CloudFront**, **Multi-AZ ALB + Auto Scaling**, **HTTPS/SSL**, **SES Production Access**, and **CI/CD**.

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="ProShop Cloud running live on AWS EC2 with Amazon S3 product images" >}}
