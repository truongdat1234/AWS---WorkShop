---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During the AWS First Cloud AI Journey (FCAJ) internship, I authored and published technical AWS blog posts on the [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) community. These posts focus on practical cloud architecture challenges involving networking, performance optimization, and cost control on AWS.

### [Blog 1 - Connecting AWS Lambda to a VPC for RDS Access: Why It Loses Internet and How to Optimize Costs](3.1-blog1/)

This post explains why AWS Lambda loses Internet connectivity when attached to a Private Subnet to access Amazon RDS inside a custom VPC. It walks through a cost-optimized three-flow architecture combining private RDS access, free VPC Gateway Endpoints for Amazon S3 and DynamoDB, and selective NAT Gateway routing only for external Internet or third-party API calls.

### [Blog 2 - Uploading Files via Backend vs. Amazon S3 Presigned URL: Keep Your Server from Bottlenecking](3.2-blog2/)

This post contrasts traditional Backend Proxy file uploads with a Serverless direct-to-S3 architecture using Amazon S3 Presigned URLs. It breaks down a complete six-step workflow integrating Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon S3, and Amazon CloudFront with Origin Access Control (OAC) to offload binary traffic while keeping uploads secure.

### [Blog 3 - Closing Port 22 and Still Accessing EC2 Seamlessly with AWS Systems Manager Session Manager](3.3-blog3/)

This post shares how to access Amazon EC2 instances securely using AWS Systems Manager Session Manager without opening port 22, managing a bastion host, or sharing .pem key files over group chat. It covers outbound HTTPS (port 443) connectivity, configuring the AmazonSSMManagedInstanceCore Instance Profile, auditing sessions via CloudTrail, S3, and CloudWatch Logs, and practical considerations for Private Subnets.
