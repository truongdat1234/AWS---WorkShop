---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Triển khai thực tế toàn bộ các dịch vụ AWS cho bài Workshop ProShop v2 (VPC và Public Subnet, IAM Role cho EC2, Amazon S3, Amazon SES, Amazon EC2 kết nối qua SSM, Nginx/PM2 và MongoDB Atlas) tại ap-southeast-1 và kiểm thử luồng hoạt động từ đầu đến cuối.
- Hoàn thiện sơ đồ kiến trúc chuẩn AWS, sơ đồ ERD, ảnh màn hình minh họa từng bước cấu hình và đóng gói đầy đủ tài liệu song ngữ cho mục 5-Workshop (từ 5.1-Workshop-overview đến 5.10-Cleanup).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thiết lập các tài nguyên nền tảng cho Workshop ProShop v2 tại ap-southeast-1 gồm VPC và Public Subnet, ProShop-EC2-Role, Amazon S3 bucket lưu ảnh sản phẩm và xác minh Amazon SES <br> - Thực hành: Triển khai cấu hình ban đầu trên AWS Console và kiểm tra phân quyền IAM Role | 23/11/2026 | 23/11/2026 | AWS Documentation <br> <https://cloudjourney.awsfcaj.com/> |
| 3 | - Thực hành: Khởi chạy Amazon EC2, kết nối bảo mật bằng AWS Systems Manager (SSM), triển khai ứng dụng MERN Stack ProShop v2 với Node.js, PM2, Nginx và mở IP trên MongoDB Atlas <br> - Chạy kiểm thử end-to-end toàn bộ luồng hiển thị ảnh từ S3, giỏ hàng, thanh toán thử nghiệm và gửi email HTML xác nhận đơn hàng tự động qua Amazon SES | 24/11/2026 | 24/11/2026 | AWS Documentation |
| 4 | - Chuẩn hóa sơ đồ kiến trúc AWS và sơ đồ ERD cơ sở dữ liệu của ProShop v2 <br> - Thực hành: Chụp, chú thích và sắp xếp toàn bộ ảnh minh họa cấu hình Console và giao diện ứng dụng trong thư mục static/images/proshop/ | 25/11/2026 | 25/11/2026 | AWS Architecture Icons |
| 5 | - Biên soạn hoàn chỉnh nội dung bài Workshop ProShop v2 bản tiếng Anh (_index.md) trong content/5-Workshop/ gồm đầy đủ 10 phần (từ 5.1-Workshop-overview đến 5.10-Cleanup) | 26/11/2026 | 26/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Biên soạn và đồng bộ nội dung bài Workshop ProShop v2 bản tiếng Việt (_index.vi.md) trong content/5-Workshop/, đảm bảo thống nhất thuật ngữ kỹ thuật, đường dẫn ảnh và định dạng Markdown với bản tiếng Anh | 27/11/2026 | 27/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Rà soát lại toàn bộ 10 mục hướng dẫn và đường dẫn ảnh trong mục 5-Workshop <br> - Cập nhật Worklog Tuần 10 | 28/11/2026 | 28/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 10:

- Triển khai thực tế bài Workshop ProShop v2:
  - Triển khai và kiểm thử thành công kiến trúc ba tầng của ProShop v2 trên AWS (EC2, S3, SES, IAM Role, SSM và MongoDB Atlas) với đầy đủ ảnh sản phẩm trên S3 và email xác nhận đơn hàng từ SES.
- Đóng gói tài liệu kỹ thuật song ngữ (5-Workshop):
  - Hoàn thiện sơ đồ kiến trúc chuẩn AWS, sơ đồ ERD và bộ ảnh minh họa đầy đủ trong static/images/proshop/.
  - Hoàn thiện trọn bộ 10 phần hướng dẫn của Workshop ProShop v2 (từ 5.1-Workshop-overview đến 5.10-Cleanup) bằng cả tiếng Anh và tiếng Việt.
