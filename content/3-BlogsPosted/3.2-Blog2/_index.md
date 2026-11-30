---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

## Uploading Files via Backend vs. Amazon S3 Presigned URL: Keep Your Server from Bottlenecking

### 1. Problem Statement

In a traditional Backend Proxy upload design, clients transmit entire binary files through the application server before the server forwards them to Amazon S3. This forces the backend to shoulder heavy network bandwidth, RAM, and CPU overhead solely for relaying file payloads. When multiple users upload large files concurrently, the server quickly bottlenecks, increasing latency across unrelated business APIs and driving up infrastructure scaling costs.

### 2. Serverless Architecture with Amazon S3 Presigned URL (Region ap-southeast-1)

By offloading binary transfers directly to Amazon S3 using Presigned URLs and orchestrating metadata and post-processing with AWS Serverless services, the end-to-end file lifecycle is structured into six clean steps:

1. Step 1 – Upload Authorization Request: The User / Client (Browser) sends an upload permission request containing File Metadata to Amazon API Gateway, which forwards it to AWS Lambda (Generate URL).
2. Step 2 – Authentication, Logging, and URL Generation: AWS Lambda (Generate URL) authenticates the user, validates file constraints, logs a PENDING record in Amazon DynamoDB, and returns a time-limited S3 Presigned URL to the Client.
3. Step 3 – Direct Upload to Amazon S3: The Client uses the Presigned URL to upload the file directly to Amazon S3 (Secure Upload Bucket) via HTTP PUT/POST without passing binary traffic through the backend.
4. Step 4 – Asynchronous Post-Processing Trigger: Once the upload completes, Amazon S3 automatically triggers an s3:ObjectCreated event to invoke AWS Lambda (Processor) asynchronously for background processing (validation, compression, or thumbnail generation).
5. Step 5 – Status Update: Upon finishing processing, AWS Lambda (Processor) updates the file record status to COMPLETED in Amazon DynamoDB.
6. Step 6 – Secure Global Asset Delivery: When users view or read uploaded files (Read Assets), traffic is served through Amazon CloudFront connected securely to S3 via Origin Access Control (OAC), keeping the S3 Bucket private while accelerating global delivery.

### 3. Key Benefits and Implementation Best Practices

- Maximum backend offloading: Application compute handles only lightweight metadata validation and URL signing, completely eliminating binary transfer overhead.
- Automatic serverless scalability: Every layer (API Gateway, Lambda, S3, DynamoDB, CloudFront) scales seamlessly with demand without manual capacity management.
- Keep Presigned URL expiration short: Configure a brief validity window (typically 1 to 5 minutes) to minimize exposure if a URL is leaked.
- Configure strict S3 CORS policies: Restrict allowed origins to trusted frontend domains and allow only required HTTP methods (PUT/POST).
- Enforce CloudFront OAC with S3 Block Public Access: Prevent direct public access to the S3 Bucket so all reads are securely routed through CloudFront.

### 4. Architecture Diagram

![Serverless file upload architecture diagram using Amazon S3 Presigned URL and CloudFront OAC](/images/3-blog/blog2-s3-presigned-url.jpg)

### 5. Community Post Link

[View original post on AWS Study Group VN](https://web.facebook.com/groups/awsstudygroupfcj/posts/2353577718740520)
