---
title: "Bản đề xuất"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# ProShop v2 — E-Commerce Platform on AWS
## Giải pháp triển khai nền tảng thương mại điện tử MERN Stack tích hợp Amazon EC2, Amazon S3 và Amazon SES

### 1. Tóm tắt điều hành

**ProShop v2** được thiết kế và triển khai bởi nhóm 5 thành viên trong chương trình **First Cloud AI Journey (FCAJ)** nhằm đưa ứng dụng thương mại điện tử **MERN Stack** (MongoDB, Express.js, React 18 + Redux Toolkit, Node.js 20 LTS) từ môi trường phát triển cục bộ (`localhost`) lên hạ tầng đám mây **Amazon Web Services (AWS)** tại Region **Asia Pacific (Singapore) — `ap-southeast-1`**. Nền tảng kết hợp **Amazon EC2** để vận hành ứng dụng web, **Amazon S3** để lưu trữ và phân phối toàn bộ 30/30 hình ảnh sản phẩm, **Amazon SES** để tự động gửi email HTML xác nhận đơn hàng, **AWS IAM Role** để cấp quyền không dùng khóa cứng và **MongoDB Atlas** lưu trữ dữ liệu qua TLS/SRV. Toàn bộ giải pháp hoạt động gọn trong **AWS Free Tier** (\$0.00/tháng).

### 2. Tuyên bố vấn đề

*Vấn đề hiện tại*  
Ứng dụng ProShop v2 khi chạy trên máy cá nhân (`localhost:3000` và `localhost:5000`) gặp 3 hạn chế lớn khiến hệ thống chưa thể vận hành thực tế:
- Không có hạ tầng lưu trữ công khai 24/7 trên Internet; mọi thao tác phụ thuộc hoàn toàn vào máy trạm phát triển.
- Ảnh sản phẩm lưu cục bộ trong thư mục `uploads/` (`multer.diskStorage`), dễ mất dữ liệu khi thay mới máy chủ và khó mở rộng về sau.
- Chưa có cơ chế tự động gửi email xác nhận đơn hàng khi khách hàng đặt mua (`POST /api/orders`), làm giảm trải nghiệm và độ tin cậy giao dịch.

*Giải pháp*  
Hệ thống được chuyển dịch lên AWS với các dịch vụ trọng tâm:
- Triển khai Express REST API và bản build tĩnh React (`frontend/build`) lên **Amazon EC2** (`t3.micro`, Ubuntu LTS), dùng **Nginx** làm Reverse Proxy và **PM2** quản lý tiến trình tự phục hồi.
- Thay thế lưu trữ ảnh cục bộ trong `backend/routes/uploadRoutes.js` bằng **Amazon S3** (`proshop-v2-images`) thông qua `@aws-sdk/client-s3`, trả về đường dẫn HTTPS công khai trực tiếp từ S3.
- Tích hợp **Amazon SES** (`@aws-sdk/client-ses`) qua `backend/utils/sendOrderEmail.js` và `backend/controllers/orderController.js` để tự động gửi email hóa đơn HTML sau khi lưu đơn hàng.
- Dùng **IAM Role (`ProShop-EC2-Role`)** gắn trực tiếp cho EC2 thay cho Access Key tĩnh, quản trị máy chủ qua **AWS SSM Session Manager** (không mở cổng SSH 22 công khai) và kết nối **MongoDB Atlas (`ap-southeast-1`)** qua TLS/SRV.

*Lợi ích và hoàn vốn đầu tư (ROI)*  
Giải pháp tách biệt hoàn toàn tầng tính toán (EC2) khỏi tầng lưu trữ ảnh (S3, độ bền `99,999999999%`) và tầng gửi email giao dịch (SES), giúp hệ thống sẵn sàng mở rộng Multi-AZ khi lượng người dùng tăng. Trong 12 tháng đầu, toàn bộ hạ tầng tận dụng **AWS Free Tier** với chi phí **\$0.00/tháng** (sau Free Tier ước tính khoảng **\$12.36/tháng**), không phát sinh chi phí mua phần cứng vật lý.

### 3. Kiến trúc giải pháp

Nền tảng áp dụng kiến trúc 3 tầng trên **AWS Cloud (`ap-southeast-1`)** tách bạch giữa tầng ứng dụng, tầng lưu trữ đối tượng, tầng thông báo email và tầng cơ sở dữ liệu. Yêu cầu từ người dùng đi qua **Internet Gateway** vào **Default VPC (`172.31.0.0/16`)**, qua **Security Group (cổng 80/443)** tới **Nginx Reverse Proxy** và ứng dụng **Node.js/Express + PM2** trên **Amazon EC2**. Khi Admin tải ảnh sản phẩm, backend dùng **IAM Role (`ProShop-EC2-Role`)** đẩy ảnh lên **Amazon S3**; khi khách đặt hàng, backend lưu dữ liệu lên **MongoDB Atlas** và gọi **Amazon SES** gửi email hóa đơn tới hộp thư khách hàng.

{{< asset-image src="images/proshop/arch-diagram-live.jpg" alt="Sơ đồ kiến trúc AWS triển khai thực tế của ProShop v2 tại ap-southeast-1" >}}

{{< asset-image src="images/proshop/erd-diagram.png" alt="Sơ đồ ERD cơ sở dữ liệu ProShop v2" >}}

*Dịch vụ AWS sử dụng*
- *Amazon EC2*: 1 máy chủ ảo Ubuntu LTS (`t3.micro`, 20 GB `gp3`, 2 GB Swap) chạy Nginx, PM2, Express API và bản build React.
- *Amazon S3*: Bucket `proshop-v2-images` lưu trữ tập trung 30/30 ảnh sản phẩm (`images/`) và ảnh Admin tải lên (`uploads/`).
- *Amazon SES*: Gửi email HTML xác nhận đơn hàng tự động khi phát sinh giao dịch.
- *AWS IAM*: Tạo IAM Role `ProShop-EC2-Role` (Instance Profile) gắn trực tiếp cho EC2 để gọi S3, SES và SSM mà không lưu Access Key cứng.
- *AWS Systems Manager (Session Manager)*: Kết nối terminal quản trị EC2 an toàn trên trình duyệt thay cho SSH cổng 22.
- *Amazon VPC & Security Group*: Sử dụng Default VPC (`172.31.0.0/16`) và Security Group mở cổng `80`/`443` cho lưu lượng web.
- *AWS Budgets*: Thiết lập `My Zero-Spend Budget` (\$0.00 / \$1.00) cảnh báo sớm nếu phát sinh chi phí.

*Thiết kế thành phần*
- *Tầng trình diễn & Reverse Proxy*: **Nginx** lắng nghe cổng `80`, cấu hình `client_max_body_size 10M` và chuyển tiếp request tới Express tại `127.0.0.1:5000`.
- *Tầng xử lý ứng dụng*: **Node.js 20 LTS + Express 4** chạy dưới **PM2**, phục vụ REST API (`/api/products`, `/api/users`, `/api/orders`, `/api/upload`) và giao diện React (`frontend/build`).
- *Tầng lưu trữ tệp tĩnh*: **Amazon S3** mở quyền đọc công khai (`s3:GetObject`) và giữ quyền ghi riêng tư (`s3:PutObject`) cho IAM Role của EC2.
- *Tầng gửi email giao dịch*: Module `backend/utils/sendOrderEmail.js` bọc trong `try/catch` độc lập để lỗi email không ảnh hưởng đến việc tạo đơn hàng.
- *Tầng cơ sở dữ liệu*: **MongoDB Atlas M0** (`ap-southeast-1`) lưu 3 collection `users`, `products`, `orders`, khóa truy cập theo địa chỉ IP của EC2 (`/32`).
- *Tầng bảo mật & định danh*: Xác thực bằng **JWT HTTP-only Cookie** (hỗ trợ biến `COOKIE_SECURE`) kết hợp **IAM Role**.

### 4. Triển khai kỹ thuật

*Các giai đoạn triển khai*  
Dự án gồm 2 phần — **tích hợp dịch vụ AWS vào mã nguồn** và **triển khai hạ tầng trực tuyến** — trải qua 4 giai đoạn:
1. *Thiết kế kiến trúc & cấu hình tài nguyên AWS*: Tạo S3 Bucket `proshop-v2-images` + Bucket Policy/CORS, xác minh SES Identity, tạo `ProShop-EC2-Role` và bật AWS Zero-Spend Budget.
2. *Tích hợp mã nguồn S3 & SES*: Cài `@aws-sdk/client-s3` và `@aws-sdk/client-ses`; chuyển `uploadRoutes.js` sang `multer.memoryStorage()` + `PutObjectCommand`; viết `sendOrderEmail.js` gắn vào `orderController.js`; bổ sung `COOKIE_SECURE` trong `generateToken.js`.
3. *Triển khai lên Amazon EC2 & MongoDB Atlas*: Tạo EC2 Ubuntu `t3.micro` gắn IAM Role, allowlist IP trên MongoDB Atlas; kết nối qua SSM Session Manager tạo 2 GB Swap, cài Node.js 20, PM2, Nginx, build React và đồng bộ 30/30 ảnh lên S3.
4. *Kiểm thử E2E & hoàn thiện bàn giao*: Kiểm thử đăng nhập, Admin tải ảnh lên S3, đặt hàng & thanh toán thử nghiệm nhận email SES thật trong Gmail, kiểm tra log PM2/Nginx và hoàn thiện tài liệu Workshop.

*Yêu cầu kỹ thuật*
- *Ứng dụng ProShop v2*: Node.js 20 LTS, Express 4, Mongoose 7, React 18, Redux Toolkit, Multer (`memoryStorage`, lọc `jpg/jpeg/png/webp`).
- *Tích hợp AWS SDK v3*: `@aws-sdk/client-s3` và `@aws-sdk/client-ses` sử dụng chuỗi chứng thực mặc định từ EC2 Instance Metadata (IAM Role).
- *Hạ tầng máy chủ*: Ubuntu LTS 24.04/22.04, 2 GB Swap file chống thiếu RAM khi build React trên instance 1 GB RAM, PM2 (`pm2 save`) và Nginx Reverse Proxy.

### 5. Lộ trình & Mốc triển khai

- *Giai đoạn 1 — Học nền tảng AWS (Tuần 1 – Tuần 7)*: Hoàn thành trọn bộ 16 bài học *Explore AWS Services* (Account, Budgets, Support, IAM, IAM Role, Cloud9, VPC, EC2, AWS CLI, Lightsail, S3, RDS, Auto Scaling, CloudWatch, Route 53, Highly Available Web App).
- *Giai đoạn 2 — Chuẩn bị & Tích hợp dự án (Tuần 8 – Tuần 9)*: Chốt đề tài nhóm 5 thành viên, vẽ kiến trúc/ERD, tích hợp S3 & SES vào backend, hoàn thiện giao diện 30 sản phẩm và đẩy code lên GitHub `Phuc0705/ProShop-v2`.
- *Giai đoạn 3 — Triển khai Live & Kiểm thử E2E (Tuần 10)*: Dựng hạ tầng AWS (`ap-southeast-1`), triển khai live lên EC2 (`http://56.10.69.119`), di chuyển 30/30 ảnh lên S3 và kiểm thử nhận email SES thật.
- *Giai đoạn 4 — Hoàn thiện, Bảo vệ & Dọn dẹp (Tuần 11 – Tuần 12, dự kiến)*: Quay video demo, theo dõi vận hành/chi phí, tổng duyệt bảo vệ đồ án cuối khóa và dọn dẹp tài nguyên sau khi chấm điểm.

### 6. Ước tính ngân sách

Chi phí được đối chiếu theo đơn giá Region **`ap-southeast-1` (Singapore)** trên [AWS Pricing Calculator](https://calculator.aws/), giả định chạy 24/7 (730 giờ/tháng):

*Chi phí hạ tầng*
- **Amazon EC2 (`1 × t3.micro`, 730 giờ/tháng):** \$0.00 trong Free Tier *(750 giờ miễn phí)* — sau Free Tier: ~\$9.64/tháng.
- **Amazon EBS (`20 GB gp3`):** \$0.00 trong Free Tier *(30 GB miễn phí)* — sau Free Tier: ~\$1.92/tháng.
- **Amazon S3 (Standard, < 5 GB ảnh sản phẩm):** \$0.00 trong Free Tier — sau Free Tier: ~\$0.30/tháng.
- **Amazon SES (< 3.000 email/tháng):** \$0.00 trong Free Tier — sau Free Tier: ~\$0.50/tháng.
- **IAM / VPC / Security Group / SSM Session Manager / AWS Budgets:** \$0.00.
- **MongoDB Atlas (M0 Shared Cluster, 512 MB):** \$0.00 trọn đời.

*Tổng*: **\$0.00/tháng** (**\$0.00/12 tháng**) trong AWS Free Tier; sau Free Tier ước tính **~\$12.36/tháng** (**~\$148.32/năm** chưa gồm tên miền riêng).

### 7. Đánh giá rủi ro

*Ma trận rủi ro*
- **Amazon SES bị giới hạn ở chế độ Sandbox** (chỉ gửi được tới email đã xác minh): Ảnh hưởng cao, xác suất cao.
- **Lỗi mất phiên đăng nhập (`COOKIE_SECURE=true`) khi chạy qua HTTP thuần:** Ảnh hưởng cao, xác suất trung bình.
- **EC2 hết RAM (OOM) khi build React trên máy 1 GB RAM:** Ảnh hưởng trung bình, xác suất trung bình.
- **Đứt kết nối MongoDB Atlas do đổi Public IP khi tắt/mở EC2:** Ảnh hưởng cao, xác suất trung bình.
- **Rò rỉ khóa AWS hoặc cấu hình sai quyền ghi công khai trên S3:** Ảnh hưởng rất cao, xác suất thấp.
- **Phát sinh chi phí ngoài Free Tier do quên tắt tài nguyên sau chấm điểm:** Ảnh hưởng trung bình, xác suất thấp.

*Chiến lược giảm thiểu*
- **SES Sandbox:** Xác minh sẵn email dùng để demo trong SES Identities; khi đưa lên Production sẽ gắn Domain Identity và gửi yêu cầu *Request Production Access*.
- **Cookie & HTTPS:** Tách biến `COOKIE_SECURE=false` cho demo HTTP; bật `true` khi gắn tên miền + SSL.
- **Tài nguyên EC2:** Tạo sẵn **2 GB Swap** trước khi chạy `npm run build --prefix frontend`; giới hạn dung lượng upload `10M` trên Nginx.
- **Bảo mật & Chi phí:** Dùng **IAM Role (`ProShop-EC2-Role`)** thay cho Access Key cứng; chỉ mở `s3:GetObject` công khai; bật **AWS Zero-Spend Budget** (\$0.00 / \$1.00).

*Kế hoạch dự phòng*
- Bọc lời gọi gửi email SES trong `try/catch` độc lập để lỗi email không làm thất bại đơn hàng trên MongoDB Atlas.
- Lưu sẵn cụm lệnh triển khai tự động (Swap, Node, PM2, Nginx) và cấu trúc `.env` mẫu để có thể dựng lại toàn bộ EC2 mới trong dưới 15 phút nếu gặp sự cố.

### 8. Kết quả kỳ vọng

*Cải tiến kỹ thuật*: Chuyển đổi hoàn toàn ProShop v2 từ máy cục bộ lên hạ tầng AWS thực tế với 30/30 ảnh sản phẩm phục vụ từ Amazon S3, email xác nhận đơn hàng tự động qua Amazon SES, bảo mật không dùng khóa cứng với IAM Role và vận hành ổn định trong Free Tier.

*Giá trị dài hạn*: Tạo nền tảng kiến trúc đám mây gọn nhẹ theo chuẩn **AWS Well-Architected Framework**, dễ dàng mở rộng ở giai đoạn tiếp theo với **Amazon CloudFront CDN**, **Application Load Balancer + Auto Scaling Group (Multi-AZ)**, **HTTPS/SSL**, **SES Production Access** và **CI/CD (GitHub Actions)**.

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="Giao diện ProShop Cloud chạy trực tuyến trên AWS EC2 với 30/30 ảnh từ Amazon S3" >}}
