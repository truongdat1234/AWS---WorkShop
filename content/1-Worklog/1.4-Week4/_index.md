---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Understand VPC security controls (Security Groups vs. Network ACLs) and Multi-VPC architectures (VPC Peering, AWS Transit Gateway) from Module 02-02.
- Learn hybrid and advanced networking services (Site-to-Site VPN, AWS Direct Connect, and Elastic Load Balancing) from Module 02-03.
- Complete Module 02 – Lab 03 (Parts 1 & 2): analyze Security Groups, Network ACLs, and visualize network topologies using VPC Resource Map.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Module 02-02 – VPC Security and Multi-VPC features: compare Security Groups (stateful, instance-level, allow-only) and Network ACLs (stateless, subnet-level, allow/deny, rule evaluation order) <br> - Study Multi-VPC connectivity options: VPC Peering (non-transitive, non-overlapping CIDR) and AWS Transit Gateway (hub-and-spoke) | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 3 | - Study Module 02-03 – VPN - DirectConnect - LoadBalancer - ExtraResources: overview of AWS Site-to-Site VPN (IPsec over public internet), AWS Direct Connect (dedicated private link), and Elastic Load Balancing (ALB, NLB, GWLB) | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 4 | - Review lab architecture and prerequisites for Module 02 – Lab 03 <br> - Hands-on (Lab03-01): Get started with Amazon VPC and AWS Site-to-Site VPN overview, inspecting default VPC components in the AWS Console | 14/10/2026 | 14/10/2026 | <https://000003.awsstudygroup.com/> |
| 5 | - Hands-on (Lab03-02.1): Inspect and configure Security Group inbound/outbound rules, verifying stateful return-traffic behavior <br> - Hands-on (Lab03-02.2): Inspect and configure Network ACL inbound/outbound rules, verifying stateless rule numbering and ephemeral port requirements | 15/10/2026 | 15/10/2026 | <https://000003.awsstudygroup.com/> |
| 6 | - Hands-on (Lab03-02.3): Use VPC Resource Map in the AWS Console to visualize relationships between VPC, Subnets, Route Tables, and Network Connections <br> - Document a comparison table between Security Groups and Network ACLs for quick reference | 16/10/2026 | 16/10/2026 | <https://000003.awsstudygroup.com/> |
| 7 | - Review Week 4 theory and lab findings in preparation for building a full custom VPC next week <br> - Update Week 4 Worklog | 17/10/2026 | 17/10/2026 | <https://000003.awsstudygroup.com/> |

### Week 4 Achievements:

- VPC Security & Advanced Networking Theory (Module 02-02 & Module 02-03):
  - Clearly distinguished Security Groups (stateful) from Network ACLs (stateless) and understood defense-in-depth layering in AWS VPC.
  - Understood Multi-VPC interconnection patterns (VPC Peering vs. Transit Gateway) and hybrid/load-balancing architectures (Site-to-Site VPN, Direct Connect, ELB).
- Hands-on VPC Security & Visualization (Module 02 – Lab 03, Parts 1 & 2):
  - Completed Lab03-01 introduction to Amazon VPC and AWS VPN Site-to-Site.
  - Analyzed and configured Security Groups (Lab03-02.1) and Network ACLs (Lab03-02.2).
  - Used VPC Resource Map (Lab03-02.3) to visually trace subnet-to-route-table and gateway associations.
