---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Gắn AWS Lambda vào VPC để nối RDS: Tại sao lại mất Internet và xử lý sao cho đỡ tốn tiền?

### 1. Vấn đề đặt ra

Mặc định khi khởi tạo, AWS Lambda chạy bên trong VPC do AWS quản lý nên có sẵn khả năng truy cập Internet và gọi trực tiếp tới các dịch vụ AWS khác. Tuy nhiên, khi cần kết nối bảo mật tới cơ sở dữ liệu nội bộ như Amazon RDS nằm trong Private Subnet của VPC người dùng, chúng ta phải gắn AWS Lambda vào chính Private Subnet đó.

Ngay khi được gắn vào Private Subnet trong VPC tùy chỉnh, AWS Lambda sẽ không được cấp Public IP. Do đó, dù VPC đã có Internet Gateway, hàm Lambda vẫn không thể đi trực tiếp ra Internet hay gọi tới các dịch vụ AWS nằm ngoài VPC, dẫn đến lỗi timeout khi thực thi nếu không có cơ chế định tuyến phù hợp.

### 2. Phân tích kiến trúc 3 luồng kết nối tối ưu (Region ap-southeast-1)

Để vừa đảm bảo bảo mật dữ liệu nội bộ, vừa khôi phục kết nối cần thiết mà không làm đội chi phí vận hành, kiến trúc tại Region ap-southeast-1 được tách rõ thành 3 luồng mạng:

- Luồng 1 – Truy vấn cơ sở dữ liệu nội bộ: AWS Lambda đặt trong Private Subnet kết nối trực tiếp tới Amazon RDS nằm cùng VPC thông qua mạng riêng nội bộ, hoàn toàn không đi qua Internet công cộng.
- Luồng 2 – Truy cập dịch vụ nội bộ AWS miễn phí: Thay vì để toàn bộ lưu lượng gọi tới Amazon S3 và Amazon DynamoDB đi vòng qua NAT Gateway gây phát sinh phí xử lý dữ liệu theo GB, ta triển khai VPC Gateway Endpoint (hoàn toàn miễn phí). Nhờ đó, Lambda kết nối thẳng tới Amazon S3 và Amazon DynamoDB ngay trong hạ tầng mạng nội bộ AWS.
- Luồng 3 – Ra Internet hoặc gọi API bên ngoài (tốn phí theo giờ): Chỉ những yêu cầu bắt buộc phải kết nối ra Internet hoặc gọi API bên thứ ba mới được định tuyến từ Private Subnet đi qua NAT Gateway (đặt tại Public Subnet) rồi đi ra Internet Gateway.

### 3. Các lưu ý tối ưu chi phí và bảo mật

- Tận dụng tối đa VPC Gateway Endpoint cho Amazon S3 và Amazon DynamoDB để loại bỏ hoàn toàn phí truyền tải dữ liệu qua NAT Gateway cho hai dịch vụ phổ biến này.
- Chỉ triển khai NAT Gateway khi hàm Lambda thực sự cần gọi API bên ngoài hoặc truy cập Internet; tránh tạo NAT Gateway dư thừa ở nhiều Availability Zone trên môi trường học tập/thử nghiệm để kiểm soát chi phí theo giờ.
- Thiết lập Security Group chặt chẽ giữa AWS Lambda và Amazon RDS, chỉ mở đúng cổng cơ sở dữ liệu từ Security Group của Lambda thay vì mở rộng cho cả dải CIDR của VPC.

### 4. Sơ đồ kiến trúc

![Sơ đồ kiến trúc AWS Lambda trong VPC kết nối RDS, S3/DynamoDB và Internet](/images/3-blog/blog1-lambda-vpc.jpg)

### 5. Liên kết bài viết cộng đồng

[Xem bài viết gốc trên AWS Study Group VN](https://web.facebook.com/groups/awsstudygroupfcj/posts/2353591405405818)
