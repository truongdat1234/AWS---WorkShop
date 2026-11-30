---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Hoàn thành Module 02 – Lab 03 (Phần 4): triển khai EC2 Instance trong Public Subnet và Private Subnet, kiểm thử kết nối mạng thực tế và đối chiếu luật Security Group, Route Table.
- Tổng hợp toàn bộ bài thực hành mạng VPC và dọn dẹp sạch tài nguyên lab nhằm tránh phát sinh chi phí.
- Tham gia / theo dõi sự kiện "First Cloud AI Journey: Community Day 31/10" trên kênh AWS Study Group và tổng hợp ghi chú cho mục Events.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn tập các thông số khởi tạo EC2 trong Custom VPC (AMI, Instance Type, Key Pair, Subnet, Security Group) <br> - Thực hành (Lab03-04.1): Khởi tạo các EC2 Instance trong Public Subnet (có Public IPv4) và Private Subnet (chỉ có Private IP) | 26/10/2026 | 26/10/2026 | <https://000003.awsstudygroup.com/> |
| 3 | - Tìm hiểu cách kết nối SSH từ máy cục bộ qua Public Instance vào Private Instance và kiểm tra kết nối ICMP <br> - Thực hành (Lab03-04.2): Kiểm thử kết nối mạng (SSH/Ping) từ máy cá nhân vào Public EC2, từ Public EC2 sang Private EC2 và kiểm tra truy cập ra ngoài Internet | 27/10/2026 | 27/10/2026 | <https://000003.awsstudygroup.com/> |
| 4 | - Thực hành (Lab03-04.2 tiếp theo): Kiểm chứng lại hành vi của các luật Security Group và Route Table bằng cách điều chỉnh rule và quan sát kết quả truyền gói tin thực tế | 28/10/2026 | 28/10/2026 | <https://000003.awsstudygroup.com/> |
| 5 | - Tổng hợp lại toàn bộ kiến thức và sơ đồ mạng của Module 02 – Lab 03 <br> - Thực hành: Dọn dẹp toàn bộ tài nguyên lab (Terminate EC2, gỡ và xóa Internet Gateway, xóa Custom VPC) và kiểm tra AWS Billing để đảm bảo không phát sinh chi phí | 29/10/2026 | 29/10/2026 | <https://000003.awsstudygroup.com/> |
| 6 | - Hệ thống lại kiến thức Module 01 & Module 02 (IAM, Budgets, Support, VPC) để chuẩn bị chuyển sang nhóm dịch vụ Compute, Storage và Database | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 7 | - Thứ 7, ngày 31/10/2026: Tham gia / theo dõi sự kiện "First Cloud AI Journey: Community Day 31/10" trên kênh AWS Study Group (chủ đề Agentic AI và ứng dụng dịch vụ AWS thực tế) <br> - Tổng hợp ghi chú cho mục Events và cập nhật Worklog Tuần 6 | 31/10/2026 | 31/10/2026 | Kênh YouTube AWS Study Group |

### Kết quả đạt được tuần 6:

- Triển khai EC2 & Kiểm thử kết nối VPC (Module 02 – Lab 03, Phần 4):
  - Khởi tạo thành công các EC2 Instance trong Public Subnet và Private Subnet (Lab03-04.1).
  - Kiểm thử thành công kết nối SSH/Ping giữa các subnet và ra Internet, kiểm chứng rõ cơ chế hoạt động của Security Group và Route Table (Lab03-04.2).
  - Hoàn tất dọn dẹp tài nguyên lab an toàn, không phát sinh chi phí ngoài ý muốn.
- Sự kiện First Cloud AI Journey: Community Day 31/10:
  - Cập nhật kiến thức thực tế về xu hướng Agentic AI và cách kết hợp các dịch vụ AWS trong dự án thực tiễn.
  - Hoàn thiện ghi chú chi tiết để đưa vào báo cáo mục Events (4-EventParticipated).
