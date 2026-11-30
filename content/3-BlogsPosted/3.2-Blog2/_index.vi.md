---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

## Upload File qua Backend hay dùng Amazon S3 Presigned URL: Đừng để Server của bạn "ngộp thở" vì lưu lượng file!

### 1. Vấn đề đặt ra

Khi triển khai tính năng tải tệp tin theo mô hình truyền thống, Client gửi toàn bộ dữ liệu tệp đi qua Backend Server đóng vai trò trung gian (proxy) trước khi lưu trữ lên Amazon S3. Cách tiếp cận này khiến máy chủ ứng dụng phải gánh trọn băng thông mạng, RAM và CPU chỉ để trung chuyển dữ liệu nhị phân. Khi có nhiều người dùng tải lên các tệp dung lượng lớn cùng lúc, Backend rất dễ rơi vào trạng thái quá tải ("ngộp thở"), làm tăng độ trễ cho mọi API nghiệp vụ khác và kéo theo chi phí mở rộng hạ tầng không cần thiết.

### 2. Giải pháp kiến trúc Serverless với Amazon S3 Presigned URL (Region ap-southeast-1)

Bằng cách tách luồng dữ liệu tệp ra khỏi Backend và sử dụng Amazon S3 Presigned URL kết hợp các dịch vụ Serverless, toàn bộ quy trình tải lên, hậu xử lý và phân phối tệp tin được tổ chức thành 6 bước rõ ràng:

1. Bước 1 – Yêu cầu cấp quyền: Người dùng / Client (Browser) gửi yêu cầu xin cấp quyền tải tệp kèm thông tin File Metadata tới Amazon API Gateway và chuyển tiếp vào AWS Lambda (Generate URL).
2. Bước 2 – Xác thực, ghi log và trả Presigned URL: AWS Lambda (Generate URL) thực hiện xác thực người dùng, kiểm tra điều kiện hợp lệ của tệp, ghi nhận trạng thái PENDING vào Amazon DynamoDB và trả về một S3 Presigned URL có giới hạn thời gian cho Client.
3. Bước 3 – Tải file trực tiếp lên S3: Client sử dụng Presigned URL để tải tệp trực tiếp lên Amazon S3 (Secure Upload Bucket) bằng phương thức HTTP PUT/POST mà không đi qua Backend.
4. Bước 4 – Kích hoạt hậu xử lý bất đồng bộ: Ngay khi tệp được tải lên thành công, Amazon S3 tự động kích hoạt sự kiện s3:ObjectCreated để gọi AWS Lambda (Processor) chạy bất đồng bộ thực hiện hậu xử lý (kiểm tra định dạng, nén ảnh hoặc tạo thumbnail).
5. Bước 5 – Cập nhật trạng thái hoàn tất: Sau khi xử lý xong, AWS Lambda (Processor) cập nhật trạng thái bản ghi tệp tin sang COMPLETED trong Amazon DynamoDB.
6. Bước 6 – Phân phối tệp an toàn tới người dùng: Khi người dùng cần xem hoặc đọc tệp (Read Assets), lưu lượng được phân phối qua Amazon CloudFront kết nối bảo mật tới S3 thông qua OAC (Origin Access Control), giúp giữ S3 Bucket hoàn toàn riêng tư đồng thời tăng tốc độ tải trên toàn cầu.

### 3. Điểm mạnh và lưu ý triển khai

- Giảm tải tối đa cho Backend: Máy chủ chỉ xử lý yêu cầu metadata nhẹ và cấp phát chữ ký số, không tốn băng thông hay bộ nhớ cho dữ liệu tệp.
- Mở rộng tự động theo nhu cầu: Toàn bộ chuỗi xử lý sử dụng dịch vụ Serverless (API Gateway, Lambda, S3, DynamoDB, CloudFront) nên tự động co giãn linh hoạt khi lưu lượng tăng đột biến.
- Thiết lập thời gian hết hạn Presigned URL ngắn: Chỉ cấp thời gian hiệu lực vừa đủ cho thao tác tải tệp (thường 1 đến 5 phút) để hạn chế rủi ro lộ liên kết.
- Cấu hình CORS hợp lý trên S3 Bucket: Giới hạn chính xác tên miền frontend được phép gọi PUT/POST thay vì mở rộng toàn bộ nguồn.
- Bật OAC (Origin Access Control) kết hợp Block Public Access: Chặn mọi truy cập trực tiếp vào S3 Bucket, đảm bảo tệp tin chỉ được phân phối an toàn thông qua Amazon CloudFront.

### 4. Sơ đồ kiến trúc

![Sơ đồ kiến trúc tải tệp tin Serverless với Amazon S3 Presigned URL và CloudFront OAC](/images/3-blog/blog2-s3-presigned-url.jpg)

### 5. Liên kết bài viết cộng đồng

[Xem bài viết gốc trên AWS Study Group VN](https://web.facebook.com/groups/awsstudygroupfcj/posts/2353577718740520)
