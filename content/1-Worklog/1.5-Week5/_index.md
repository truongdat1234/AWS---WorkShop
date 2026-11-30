---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Design and build a complete custom Amazon VPC network architecture from scratch in Module 02 – Lab 03 (Part 3).
- Configure Multi-AZ Public and Private Subnets, attach an Internet Gateway, set up Route Tables for outbound Internet access, and create least-privilege Security Groups per application tier.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review custom VPC CIDR design and DNS settings (DNS hostnames & DNS resolution) <br> - Hands-on (Lab03-03.1): Create a custom Amazon VPC (Create VPC) with a dedicated IPv4 CIDR block and enable DNS hostnames | 19/10/2026 | 19/10/2026 | <https://000003.awsstudygroup.com/> |
| 3 | - Plan Multi-AZ subnet segmentation for high availability and workload isolation <br> - Hands-on (Lab03-03.2): Create Public Subnets and Private Subnets across multiple Availability Zones (Create Subnet), and enable auto-assign public IPv4 on Public Subnets | 20/10/2026 | 20/10/2026 | <https://000003.awsstudygroup.com/> |
| 4 | - Study how an Internet Gateway bridges VPC public subnets with the public Internet <br> - Hands-on (Lab03-03.3): Create an Internet Gateway (Create an Internet Gateway) and attach it to the custom VPC | 21/10/2026 | 21/10/2026 | <https://000003.awsstudygroup.com/> |
| 5 | - Study explicit vs. implicit Subnet-to-Route-Table associations and default outbound routing <br> - Hands-on (Lab03-03.4): Create a custom Route Table for outbound Internet traffic (0.0.0.0/0 -> IGW) and explicitly associate it with the Public Subnets | 22/10/2026 | 22/10/2026 | <https://000003.awsstudygroup.com/> |
| 6 | - Design tier-based firewall rules following the Principle of Least Privilege (Public/Web tier vs. Private/Internal tier) <br> - Hands-on (Lab03-03.5): Create Security Groups for each application tier, restricting inbound SSH/HTTP/ICMP traffic to trusted sources and Security Group references | 23/10/2026 | 23/10/2026 | <https://000003.awsstudygroup.com/> |
| 7 | - Inspect the completed VPC topology using VPC Resource Map to verify every subnet, route table, IGW, and Security Group <br> - Update Week 5 Worklog | 24/10/2026 | 24/10/2026 | <https://000003.awsstudygroup.com/> |

### Week 5 Achievements:

- End-to-End Custom VPC Implementation (Module 02 – Lab 03, Part 3):
  - Created a custom Amazon VPC (Lab03-03.1) with properly planned IPv4 CIDR addressing and DNS support enabled.
  - Segmented the network into Multi-AZ Public Subnets and Private Subnets (Lab03-03.2).
  - Created and attached an Internet Gateway (Lab03-03.3) and configured Route Tables for outbound Internet connectivity (Lab03-03.4).
  - Built least-privilege Security Groups per workload tier (Lab03-03.5), preparing the network foundation for launching and testing EC2 instances in Week 6.
