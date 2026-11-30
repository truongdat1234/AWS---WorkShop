---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Tiếp tục lộ trình [cloudjourney.awsfcaj.com/1-explore/](https://cloudjourney.awsfcaj.com/1-explore/) với trọng tâm triển khai và tối ưu nhóm dịch vụ Điện toán (EC2 Instance Types, AMI, EBS, Auto Scaling).
- Nắm vững giải pháp Lưu trữ (Amazon S3, Storage Classes, S3 Bucket Policy) và Cơ sở dữ liệu (Amazon RDS, DynamoDB) trên AWS.
- Xem lại phiên chia sẻ AWS FCAJ Community Day trên kênh AWS Study Group để cập nhật kinh nghiệm thiết kế kiến trúc thực tế từ cộng đồng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu triển khai và tối ưu dịch vụ điện toán Amazon EC2: phân nhóm Instance Types, vòng đời AMI (Amazon Machine Image) và các mô hình tối ưu chi phí <br> - Thực hành: Tìm hiểu cấu hình EC2 Launch Template và thao tác quản lý AMI trên AWS Console | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 3 | - Nghiên cứu lưu trữ khối Amazon EBS (các loại volume gp3, io2, Snapshot, mã hóa) và cơ chế tự động co giãn EC2 Auto Scaling (Scaling Policy, Multi-AZ) <br> - Thực hành: Khảo sát quy trình gắn ổ đĩa EBS, tạo Snapshot và cấu hình các thông số Auto Scaling Group | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 4 | - Nghiên cứu giải pháp lưu trữ đối tượng Amazon S3: các Storage Classes (Standard, Intelligent-Tiering, Standard-IA, Glacier), Lifecycle Rule, Versioning và S3 Bucket Policy <br> - Thực hành: Tạo S3 bucket thử nghiệm, thiết lập Bucket Policy và Lifecycle chuyển lớp lưu trữ, sau đó dọn dẹp tài nguyên | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 5 | - Nghiên cứu triển khai cơ sở dữ liệu được quản lý: Amazon RDS (Multi-AZ, Read Replicas, sao lưu tự động) và Amazon DynamoDB (mô hình NoSQL, Partition/Sort Key, On-Demand vs. Provisioned) <br> - Thực hành: So sánh và khảo sát quy trình cấu hình RDS và DynamoDB trên AWS Console theo từng bài toán thực tế | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |
| 6 | - Xem lại phiên chia sẻ AWS FCAJ Community Day trên kênh AWS Study Group để cập nhật các kinh nghiệm kiến trúc và triển khai thực tế từ cộng đồng <br> - Tổng hợp ghi chú so sánh tiêu chí lựa chọn dịch vụ Compute, Storage và Database | 06/11/2026 | 06/11/2026 | Kênh YouTube AWS Study Group <br> <https://cloudjourney.awsfcaj.com/1-explore/> |
| 7 | - Ôn tập kiến thức Tuần 7 và rà soát dọn dẹp sạch các tài nguyên thử nghiệm trên AWS Console <br> - Cập nhật Worklog Tuần 7 | 07/11/2026 | 07/11/2026 | <https://cloudjourney.awsfcaj.com/1-explore/> |

### Kết quả đạt được tuần 7:

- Dịch vụ Điện toán AWS (Compute):
  - Hiểu rõ cách chọn EC2 Instance Types phù hợp bài toán, quản lý AMI/EBS và thiết kế khả năng mở rộng tự động với EC2 Auto Scaling.
- Dịch vụ Lưu trữ & Cơ sở dữ liệu (Storage & Database):
  - Nắm vững các Storage Classes của Amazon S3, tối ưu chi phí bằng Lifecycle Rules và kiểm soát quyền truy cập với S3 Bucket Policy.
  - Phân biệt rõ kịch bản áp dụng cơ sở dữ liệu quan hệ (Amazon RDS) và cơ sở dữ liệu NoSQL (Amazon DynamoDB).
- Kinh nghiệm thực tiễn từ cộng đồng:
  - Tiếp thu thêm nhiều bài học triển khai kiến trúc thực tế thông qua phiên chia sẻ AWS FCAJ Community Day trên kênh AWS Study Group.
