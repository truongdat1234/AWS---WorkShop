---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

## Tụi mình đóng cổng 22 rồi mà vẫn vào server ngon lành

### 1. Vấn đề thực tế khi làm đồ án nhóm

Khi nhiều thành viên cùng làm việc trên một máy chủ Amazon EC2 trong các đồ án nhóm, cách làm quen thuộc thường là tạo một tệp khóa .pem rồi gửi qua nhóm chat để mọi người cùng SSH vào máy. Cách làm này rất dễ làm thất lạc hoặc rò rỉ khóa bí mật, đồng thời buộc nhóm phải mở luật inbound cổng 22 cho mọi địa chỉ IP trên Security Group, tạo ra bề mặt tấn công lớn trước các cuộc quét mật khẩu tự động trên Internet.

### 2. Cơ chế đảo ngược chiều kết nối của AWS Systems Manager Session Manager

AWS Systems Manager Session Manager giải quyết triệt để vấn đề trên bằng cách đảo ngược chiều thiết lập kết nối tại Region ap-southeast-1. Thay vì mở cổng chờ kết nối đi vào từ bên ngoài, dịch vụ SSM Agent chạy sẵn bên trong EC2 chủ động tạo kết nối đi ra (outbound) tới các endpoint của AWS Systems Manager thông qua giao thức HTTPS trên cổng 443.

Nhờ cơ chế này, người dùng sử dụng tài khoản IAM có bật MFA có thể mở phiên làm việc trực tiếp ngay trên AWS Management Console hoặc thông qua AWS CLI mà không cần dựng bastion host, không cần quản lý hay chia sẻ tệp .pem, và có thể xóa sạch hoàn toàn luật inbound cổng 22 trên Security Group của EC2.

### 3. Điều kiện cấu hình và bài học thực tế

Để SSM Agent có thể đăng ký thành công máy chủ EC2 với AWS Systems Manager, EC2 Instance bắt buộc phải được gắn một IAM Instance Profile chứa chính sách quyền AmazonSSMManagedInstanceCore. Đây là lỗi rất phổ biến khi mới triển khai: khởi tạo máy xong nhưng không thấy instance xuất hiện trong danh sách của Session Manager chỉ vì thiếu vai trò IAM này.

### 4. Quản lý phân quyền và kiểm toán (Auditing)

Khi chuyển sang Session Manager, quyền truy cập máy chủ được kiểm soát tập trung hoàn toàn bằng IAM Policy. Nếu một thành viên rời nhóm hoặc kết thúc dự án, quản trị viên chỉ cần thu hồi quyền IAM của tài khoản đó mà không phải tạo lại cặp khóa hay cập nhật khóa cho toàn bộ thành viên còn lại.

Về mặt kiểm toán bảo mật, nhóm có thể kết hợp AWS CloudTrail để ghi nhận chính xác ai đã mở phiên truy cập vào thời điểm nào, đồng thời bật tính năng Session Logging để đẩy toàn bộ lịch sử câu lệnh đã nhập cùng kết quả trả về sang Amazon S3 hoặc Amazon CloudWatch Logs phục vụ rà soát khi cần.

### 5. Các lưu ý kỹ thuật quan trọng

- Giới hạn của Session Logging với SSH qua Session Manager: Tính năng ghi log chi tiết từng câu lệnh và output không hoạt động đối với phiên SSH chạy xuyên qua Session Manager (chẳng hạn khi cấu hình ProxyCommand với AWS-StartSSHSession để dùng scp truyền tệp) hoặc các phiên port forwarding. Do đó, cần cân nhắc kỹ nếu tổ chức đóng cổng 22 vì yêu cầu kiểm toán nghiêm ngặt.
- Yêu cầu kết nối mạng trong Private Subnet: Khi đặt EC2 trong Private Subnet không có Public IP, máy chủ vẫn cần đường mạng đi ra tới các endpoint của AWS Systems Manager thông qua NAT Gateway hoặc hệ thống VPC Interface Endpoint (ssm, ssmmessages, ec2messages).

### 6. Sơ đồ kiến trúc

![Sơ đồ kiến trúc truy cập Amazon EC2 không mở cổng 22 với AWS Systems Manager Session Manager](/images/3-blog/blog3-ssm-session-manager.jpg)

### 7. Tài liệu tham khảo và bài viết gốc

- [Bài viết gốc trên cộng đồng AWS Study Group VN](https://web.facebook.com/groups/awsstudygroupfcj/posts/2352733262158299/)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Ghi log phiên làm việc (Session Logging)](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html)
- [Kết nối SSH qua Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
