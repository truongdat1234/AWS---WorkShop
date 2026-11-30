---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong kỳ thực tập AWS First Cloud AI Journey (FCAJ), tôi đã biên soạn và đăng tải các bài blog kỹ thuật AWS trên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj). Nội dung tập trung vào các bài toán thực tế về tối ưu hóa kiến trúc mạng, hiệu năng xử lý và chi phí vận hành trên hạ tầng AWS.

### [Blog 1 - Gắn AWS Lambda vào VPC để nối RDS: Tại sao lại mất Internet và xử lý sao cho đỡ tốn tiền?](3.1-blog1/)

Bài viết phân tích nguyên nhân khiến AWS Lambda mất kết nối Internet khi gắn vào Private Subnet để truy cập Amazon RDS trong cùng VPC. Đồng thời trình bày mô hình 3 luồng kết nối tối ưu chi phí kết hợp giữa kết nối nội bộ tới RDS, VPC Gateway Endpoint miễn phí cho Amazon S3 và DynamoDB, và chỉ định tuyến qua NAT Gateway cho lưu lượng bắt buộc ra Internet.

### [Blog 2 - Upload File qua Backend hay dùng Amazon S3 Presigned URL: Đừng để Server của bạn "ngộp thở" vì lưu lượng file!](3.2-blog2/)

Bài viết so sánh cách tải tệp tin qua Backend Proxy truyền thống với kiến trúc Serverless dùng Amazon S3 Presigned URL. Nội dung trình bày chi tiết luồng 6 bước kết hợp API Gateway, AWS Lambda, Amazon DynamoDB, Amazon S3 và Amazon CloudFront (OAC) giúp giảm tải tối đa cho máy chủ ứng dụng và đảm bảo an toàn dữ liệu.

### [Blog 3 - Tụi mình đóng cổng 22 rồi mà vẫn vào server ngon lành](3.3-blog3/)

Bài viết chia sẻ giải pháp truy cập Amazon EC2 an toàn bằng AWS Systems Manager Session Manager mà không cần mở cổng 22, không cần bastion host hay chia sẻ tệp khóa .pem qua nhóm chat. Nội dung đi sâu vào cơ chế kết nối ngược qua HTTPS (cổng 443), cấu hình Instance Profile với AmazonSSMManagedInstanceCore, kiểm toán truy cập bằng CloudTrail/S3/CloudWatch Logs và các lưu ý thực tế khi triển khai trong Private Subnet.
