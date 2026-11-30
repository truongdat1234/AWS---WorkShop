---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Nắm vững cơ chế bảo mật mạng VPC (Security Group và Network ACLs) cùng kiến trúc kết nối đa VPC (VPC Peering, Transit Gateway) qua Module 02-02.
- Hiểu tổng quan các giải pháp kết nối mạng nâng cao và cân bằng tải (Site-to-Site VPN, AWS Direct Connect, Elastic Load Balancing) qua Module 02-03.
- Hoàn thành Module 02 – Lab 03 (Phần 1 & 2): cấu hình, phân tích Security Group, Network ACLs và trực quan hóa kiến trúc mạng bằng VPC Resource Map.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học lý thuyết Module 02-02 – VPC Security and Multi-VPC features: so sánh chi tiết Security Group (stateful, cấp instance, chỉ có rule Allow) và Network ACLs (stateless, cấp subnet, hỗ trợ Allow/Deny theo số thứ tự) <br> - Tìm hiểu các mô hình kết nối đa VPC: VPC Peering và AWS Transit Gateway | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 3 | - Học lý thuyết Module 02-03 – VPN - DirectConnect - LoadBalancer - ExtraResources: tổng quan AWS Site-to-Site VPN, AWS Direct Connect và Elastic Load Balancing (ALB, NLB, GWLB) | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 4 | - Đọc kiến trúc tổng quan và chuẩn bị môi trường cho Module 02 – Lab 03 <br> - Thực hành (Lab03-01): Bắt đầu với Amazon VPC và AWS VPN Site-to-Site, khảo sát các thành phần mạng mặc định trên AWS Console | 14/10/2026 | 14/10/2026 | <https://000003.awsstudygroup.com/> |
| 5 | - Thực hành (Lab03-02.1): Cấu hình và phân tích luật Inbound/Outbound của Security Group, kiểm chứng cơ chế stateful <br> - Thực hành (Lab03-02.2): Cấu hình và phân tích luật của Network ACLs, hiểu rõ cơ chế stateless và dải ephemeral ports | 15/10/2026 | 15/10/2026 | <https://000003.awsstudygroup.com/> |
| 6 | - Thực hành (Lab03-02.3): Sử dụng VPC Resource Map trên AWS Console để trực quan hóa mối liên kết giữa VPC, Subnet, Route Table và Gateway <br> - Lập bảng so sánh nhanh giữa Security Group và Network ACLs để áp dụng cho các bài lab sau | 16/10/2026 | 16/10/2026 | <https://000003.awsstudygroup.com/> |
| 7 | - Ôn tập lại lý thuyết bảo mật mạng, Multi-VPC và kết nối lai để chuẩn bị dựng VPC hoàn chỉnh vào tuần tới <br> - Cập nhật Worklog Tuần 4 | 17/10/2026 | 17/10/2026 | <https://000003.awsstudygroup.com/> |

### Kết quả đạt được tuần 4:

- Lý thuyết Bảo mật VPC & Mạng nâng cao (Module 02-02 & Module 02-03):
  - Phân biệt rõ bản chất và phạm vi áp dụng của Security Group (stateful) và Network ACLs (stateless).
  - Nắm được cách kết nối nhiều VPC với VPC Peering, Transit Gateway cũng như bức tranh tổng quan về Site-to-Site VPN, Direct Connect và Elastic Load Balancing.
- Thực hành bảo mật & trực quan hóa VPC (Module 02 – Lab 03, Phần 1 & 2):
  - Hoàn thành Lab03-01 làm quen Amazon VPC và AWS VPN Site-to-Site.
  - Cấu hình và phân tích thành thạo Security Group (Lab03-02.1) và Network ACLs (Lab03-02.2).
  - Sử dụng thành thạo VPC Resource Map (Lab03-02.3) để kiểm tra nhanh sơ đồ định tuyến và kết nối mạng.
