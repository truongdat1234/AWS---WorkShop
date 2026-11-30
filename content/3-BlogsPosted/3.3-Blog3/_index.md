---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

## Closing Port 22 and Still Accessing EC2 Seamlessly with AWS Systems Manager Session Manager

### 1. Real-World Problem in Team Projects

When multiple team members share an Amazon EC2 instance during a group project, the common shortcut is downloading a single .pem private key file and passing it around in group chats so everyone can SSH into the server. This practice risks losing or leaking credentials and typically forces teams to leave inbound port 22 open to all IP addresses on the Security Group, exposing the server to automated brute-force scans from the Internet.

### 2. Reversing the Connection Direction with AWS Systems Manager Session Manager

AWS Systems Manager Session Manager solves this cleanly by reversing how connections are established in Region ap-southeast-1. Instead of listening for incoming SSH traffic from outside, the SSM Agent installed inside the EC2 instance initiates an outbound connection to AWS Systems Manager endpoints over HTTPS (port 443).

With this architecture, an IAM user authenticated with MFA can start an interactive shell session directly from the AWS Management Console or AWS CLI without maintaining a bastion host, without distributing .pem key files, and after completely removing inbound port 22 rules from the EC2 Security Group.

### 3. Configuration Requirements and Practical Lesson Learned

For the SSM Agent to register the EC2 instance with AWS Systems Manager, the instance must have an IAM Instance Profile attached with the AmazonSSMManagedInstanceCore managed policy. Forgetting to attach this Instance Profile is a very common pitfall that causes a newly launched EC2 instance not to appear in the Session Manager console.

### 4. Centralized Access Control and Auditing

With Session Manager, server access is governed centrally through IAM policies. When a teammate leaves the project, an administrator simply revokes that user's IAM permissions without rotating keys or disrupting access for everyone else.

For security auditing, AWS CloudTrail records who initiated each session and when, while enabling Session Logging captures the full transcript of executed commands and terminal outputs directly into Amazon S3 or Amazon CloudWatch Logs for compliance review and troubleshooting.

### 5. Important Technical Considerations

- Session Logging limitations with SSH tunneling: Detailed command and output logging does not apply to SSH sessions tunneled through Session Manager (for example, using ProxyCommand with AWS-StartSSHSession for scp file transfers) or port forwarding sessions. Keep this caveat in mind if port 22 is closed specifically to satisfy strict audit logging requirements.
- Network reachability in Private Subnets: When placing EC2 instances inside a Private Subnet without a Public IP, the instance still requires an outbound network path to AWS Systems Manager endpoints via either a NAT Gateway or VPC Interface Endpoints (ssm, ssmmessages, and ec2messages).

### 6. Architecture Diagram

![Architecture diagram of accessing Amazon EC2 without port 22 using AWS Systems Manager Session Manager](/images/3-blog/blog3-ssm-session-manager.jpg)

### 7. References and Original Post

- [Original post on AWS Study Group VN](https://web.facebook.com/groups/awsstudygroupfcj/posts/2352733262158299/)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Logging Session Data (Session Logging)](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html)
- [Enable SSH Connections Through Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
