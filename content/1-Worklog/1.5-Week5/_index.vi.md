---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Thực hành xây dựng hoàn chỉnh kiến trúc mạng Amazon VPC tùy chỉnh từ đầu trong Module 02 – Lab 03 (Phần 3).
- Cấu hình đồng bộ Public/Private Subnet trên nhiều Availability Zone, gắn Internet Gateway, thiết lập Route Table cho lưu lượng Outbound Internet và xây dựng các Security Group theo nguyên tắc tối thiểu quyền truy cập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn tập nguyên tắc quy hoạch CIDR cho Custom VPC và tùy chọn DNS (DNS hostnames, DNS resolution) <br> - Thực hành (Lab03-03.1): Khởi tạo VPC tùy chỉnh (Create VPC) với dải IPv4 riêng và bật hỗ trợ DNS hostnames | 19/10/2026 | 19/10/2026 | <https://000003.awsstudygroup.com/> |
| 3 | - Thiết kế sơ đồ phân tách Subnet theo mô hình Multi-AZ để đảm bảo tính sẵn sàng cao và cô lập tài nguyên <br> - Thực hành (Lab03-03.2): Tạo các Public Subnet và Private Subnet trên nhiều Availability Zone (Create Subnet), bật tự động cấp Public IPv4 cho Public Subnet | 20/10/2026 | 20/10/2026 | <https://000003.awsstudygroup.com/> |
| 4 | - Tìm hiểu cơ chế kết nối giữa VPC và Internet thông qua Internet Gateway <br> - Thực hành (Lab03-03.3): Tạo và gắn Internet Gateway (IGW) vào VPC (Create an Internet Gateway) | 21/10/2026 | 21/10/2026 | <https://000003.awsstudygroup.com/> |
| 5 | - Tìm hiểu cơ chế liên kết Subnet với Route Table và định tuyến mặc định ra Internet <br> - Thực hành (Lab03-03.4): Tạo và cấu hình Route Table cho lưu lượng Outbound Internet (0.0.0.0/0 -> IGW) và gắn tường minh vào các Public Subnet | 22/10/2026 | 22/10/2026 | <https://000003.awsstudygroup.com/> |
| 6 | - Thiết kế bộ quy tắc tường lửa theo nguyên tắc tối thiểu quyền truy cập (Least Privilege) cho từng tầng ứng dụng <br> - Thực hành (Lab03-03.5): Khởi tạo các Security Groups cho tầng Public và tầng Private, giới hạn nguồn truy cập SSH/HTTP/ICMP chặt chẽ | 23/10/2026 | 23/10/2026 | <https://000003.awsstudygroup.com/> |
| 7 | - Kiểm tra tổng thể kiến trúc VPC vừa dựng trên VPC Resource Map để đảm bảo định tuyến và phân vùng chính xác <br> - Cập nhật Worklog Tuần 5 | 24/10/2026 | 24/10/2026 | <https://000003.awsstudygroup.com/> |

### Kết quả đạt được tuần 5:

- Xây dựng kiến trúc Amazon VPC hoàn chỉnh (Module 02 – Lab 03, Phần 3):
  - Khởi tạo thành công VPC tùy chỉnh (Lab03-03.1) và phân chia Public/Private Subnet trên nhiều Availability Zone (Lab03-03.2).
  - Gắn Internet Gateway (Lab03-03.3) và cấu hình Route Table định tuyến lưu lượng Outbound Internet chính xác cho các Public Subnet (Lab03-03.4).
  - Thiết lập hoàn chỉnh các Security Group theo nguyên tắc đặc quyền tối thiểu cho từng tầng ứng dụng (Lab03-03.5), sẵn sàng cho bước triển khai EC2 kiểm thử ở Tuần 6.
