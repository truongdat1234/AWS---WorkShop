---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Deploy and test all AWS services required for the ProShop v2 Workshop (VPC/Public Subnet, IAM Role for EC2, Amazon S3, Amazon SES, Amazon EC2 with SSM, Nginx/PM2, and MongoDB Atlas) in ap-southeast-1 from end to end.
- Package clear AWS architecture diagrams, ERD, and step-by-step console screenshots into complete bilingual documentation for 5-Workshop (5.1-Workshop-overview through 5.10-Cleanup).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Set up prerequisite AWS resources for ProShop v2 in ap-southeast-1: VPC and Public Subnet, ProShop-EC2-Role IAM Role, Amazon S3 bucket for product images, and Amazon SES verified identity <br> - Hands-on: Execute initial provisioning on AWS Console and verify IAM Role permissions | 23/11/2026 | 23/11/2026 | AWS Documentation <br> <https://cloudjourney.awsfcaj.com/> |
| 3 | - Hands-on: Launch the Amazon EC2 instance, connect securely via AWS Systems Manager (SSM), deploy the ProShop v2 MERN Stack application with Node.js, PM2, and Nginx, and configure MongoDB Atlas IP allowlist <br> - Run end-to-end functional tests covering S3 product image delivery, shopping cart, test checkout, and automated SES HTML order confirmation emails | 24/11/2026 | 24/11/2026 | AWS Documentation |
| 4 | - Standardize the ProShop v2 AWS architecture diagram and database ERD <br> - Hands-on: Capture, annotate, and organize all step-by-step console and storefront screenshots under static/images/proshop/ | 25/11/2026 | 25/11/2026 | AWS Architecture Icons |
| 5 | - Author the complete English ProShop v2 Workshop documentation (_index.md files) under content/5-Workshop/ across all 10 sections (5.1-Workshop-overview to 5.10-Cleanup) | 26/11/2026 | 26/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Author and synchronize the Vietnamese ProShop v2 Workshop documentation (_index.vi.md files) under content/5-Workshop/, ensuring consistent technical terminology, image references, and Markdown formatting with the English version | 27/11/2026 | 27/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Review all 10 ProShop v2 Workshop sections for clarity, accuracy, and working image links <br> - Update Week 10 Worklog | 28/11/2026 | 28/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 10 Achievements:

- End-to-End ProShop v2 Workshop Implementation:
  - Deployed and verified the full ProShop v2 three-tier architecture on AWS (EC2, S3, SES, IAM Role, SSM, and MongoDB Atlas) with working storefront, S3 image hosting, and automated SES order emails.
- Bilingual Technical Documentation (5-Workshop):
  - Organized standardized architecture diagrams, ERD, and console evidence screenshots cleanly under static/images/proshop/.
  - Packaged all 10 sections of the ProShop v2 Workshop (5.1-Workshop-overview through 5.10-Cleanup) in both English and Vietnamese.
