---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Complete Module 02 – Lab 03 (Part 4) by launching EC2 instances in both Public and Private Subnets and verifying end-to-end network connectivity.
- Consolidate all VPC networking lab lessons and perform thorough resource clean-up to avoid unintended AWS charges.
- Participate in / follow "First Cloud AI Journey: Community Day 31/10" on the AWS Study Group channel and summarize insights on Agentic AI and real-world AWS services.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review EC2 launch parameters inside a custom VPC (AMI, Instance Type, Key Pair, Subnet placement, Security Group assignment) <br> - Hands-on (Lab03-04.1): Launch an EC2 Instance in the Public Subnet with a public IPv4 address and an EC2 Instance in the Private Subnet without a public IP | 26/10/2026 | 26/10/2026 | <https://000003.awsstudygroup.com/> |
| 3 | - Study SSH tunneling / bastion host access patterns and ICMP ping troubleshooting in AWS VPC <br> - Hands-on (Lab03-04.2): Connect via SSH to the Public EC2 instance, verify outbound Internet access, and test internal connectivity (SSH/Ping) from the Public instance to the Private EC2 instance | 27/10/2026 | 27/10/2026 | <https://000003.awsstudygroup.com/> |
| 4 | - Hands-on (Lab03-04.2 cont.): Intentionally test and verify Security Group and Route Table rules by observing how traffic behaves when inbound/outbound rules are tightened or modified | 28/10/2026 | 28/10/2026 | <https://000003.awsstudygroup.com/> |
| 5 | - Summarize the complete Module 02 – Lab 03 VPC architecture and key troubleshooting lessons <br> - Hands-on: Clean up all lab resources (terminate EC2 instances, release Elastic IPs if any, detach/delete Internet Gateway, delete custom VPC) and check AWS Billing to verify zero unexpected charges | 29/10/2026 | 29/10/2026 | <https://000003.awsstudygroup.com/> |
| 6 | - Review all Module 01 & Module 02 notes (IAM, Budgets, Support, VPC) to prepare for Compute, Storage, and Database modules next week | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 7 | - Saturday, 31/10/2026: Attend / follow "First Cloud AI Journey: Community Day 31/10" on the AWS Study Group channel (covering Agentic AI and practical AWS service architectures) <br> - Organize event notes for the 4-EventParticipated section and update Week 6 Worklog | 31/10/2026 | 31/10/2026 | AWS Study Group YouTube Channel |

### Week 6 Achievements:

- EC2 Deployment & VPC Connectivity Verification (Module 02 – Lab 03, Part 4):
  - Successfully launched EC2 instances in both Public and Private Subnets (Lab03-04.1).
  - Verified SSH/Ping connectivity across Public and Private Subnets and outbound Internet routing, validating Security Group and Route Table rules in practice (Lab03-04.2).
  - Completed clean-up of all VPC lab resources to maintain strict cost hygiene.
- Community Event – First Cloud AI Journey: Community Day 31/10:
  - Followed sessions on Agentic AI and real-world AWS architectures shared by speakers and community practitioners.
  - Captured structured notes and lessons learned for inclusion in the Events report section.
