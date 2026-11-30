---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Connecting AWS Lambda to a VPC for RDS Access: Why It Loses Internet and How to Optimize Costs

### 1. Problem Statement

By default, AWS Lambda functions run inside an AWS-managed VPC with built-in outbound Internet access, allowing them to call external APIs and public AWS service endpoints effortlessly. However, when a function needs private access to an internal database such as Amazon RDS located in a custom VPC Private Subnet, the Lambda function must be attached to that Private Subnet.

Once attached to a custom VPC Private Subnet, AWS Lambda receives only a private ENI without a Public IP address. Consequently, even if the VPC has an Internet Gateway attached, Lambda can no longer reach the public Internet or external AWS service endpoints directly, resulting in network timeouts unless outbound routing is properly designed.

### 2. Three-Flow Cost-Optimized Architecture (Region ap-southeast-1)

To preserve private database security while restoring external connectivity without unnecessary networking charges, the architecture in Region ap-southeast-1 separates traffic into three distinct flows:

- Flow 1 – Internal Database Queries: AWS Lambda running inside the Private Subnet connects directly to Amazon RDS within the same VPC over private AWS networking, keeping database traffic completely isolated from the public Internet.
- Flow 2 – Free Private Access to AWS Services: Instead of routing traffic destined for Amazon S3 or Amazon DynamoDB through a NAT Gateway (which incurs per-GB data processing fees), deploy a VPC Gateway Endpoint (completely free). Lambda communicates directly with S3 and DynamoDB over the internal AWS network.
- Flow 3 – Outbound Internet and Third-Party APIs (Hourly Cost): Only requests that genuinely require public Internet or third-party API access are routed from the Private Subnet through a NAT Gateway (deployed in the Public Subnet) and out via the Internet Gateway.

### 3. Cost Optimization and Security Best Practices

- Always provision VPC Gateway Endpoints for Amazon S3 and Amazon DynamoDB to eliminate NAT Gateway data processing charges for high-volume storage and database traffic.
- Deploy a NAT Gateway only when the workload strictly requires calling external Internet endpoints, and avoid leaving unused NAT Gateways running in lab or staging environments to prevent ongoing hourly costs.
- Enforce least-privilege Security Group rules between AWS Lambda and Amazon RDS by allowing inbound database port access strictly from the Lambda Security Group rather than the entire VPC CIDR range.

### 4. Architecture Diagram

![Architecture diagram of AWS Lambda in a VPC connecting to RDS, S3/DynamoDB, and the Internet](/images/3-blog/blog1-lambda-vpc.jpg)

### 5. Community Post Link

[View original post on AWS Study Group VN](https://web.facebook.com/groups/awsstudygroupfcj/posts/2353591405405818)
