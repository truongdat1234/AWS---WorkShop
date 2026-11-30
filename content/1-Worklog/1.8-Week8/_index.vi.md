---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Nắm vững khung giám sát và khả năng quan sát hệ thống (Monitoring & Observability) trên AWS với Amazon CloudWatch (Metrics, Logs, Alarms) và AWS CloudTrail.
- Hoàn thành học phần "3. Tối ưu hóa hệ thống" trên [cloudjourney.awsfcaj.com/](https://cloudjourney.awsfcaj.com/) và vận dụng các trụ cột của AWS Well-Architected Framework.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu Amazon CloudWatch: các chỉ số Metrics (mặc định và tùy chỉnh), Log Groups/Log Streams, Dashboard và thiết lập CloudWatch Alarms gửi cảnh báo qua Amazon SNS <br> - Thực hành: Khảo sát CloudWatch Metrics và tạo thử Alarm cảnh báo ngưỡng kèm thông báo email qua SNS | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Nghiên cứu AWS CloudTrail phục vụ kiểm toán bảo mật và truy vết sự kiện API (Management Events, Data Events, Event History và lưu log về S3) <br> - Thực hành: Tra cứu lịch sử thao tác IAM và VPC trong CloudTrail Event History để phân tích nguồn gọi API | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Học phần "3. Tối ưu hóa hệ thống" trên [cloudjourney.awsfcaj.com/](https://cloudjourney.awsfcaj.com/) và tìm hiểu 3 trụ cột đầu của AWS Well-Architected Framework: Operational Excellence, Security và Reliability <br> - Đối chiếu các nguyên tắc thiết kế và dịch vụ AWS tương ứng cho từng trụ cột | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Học tiếp các trụ cột Performance Efficiency và Cost Optimization trong AWS Well-Architected Framework <br> - Thực hành: Khảo sát giao diện AWS Well-Architected Tool và AWS Trusted Advisor để nắm cách rà soát kiến trúc hệ thống theo chuẩn AWS | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Xây dựng checklist rà soát kiến trúc kết hợp Observability (CloudWatch + CloudTrail) và 5 trụ cột Well-Architected làm cơ sở thiết kế Proposal và Workshop <br> - Dọn dẹp các CloudWatch Alarm/SNS topic thử nghiệm | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Hệ thống lại toàn bộ ghi chú Tuần 8 và cập nhật Worklog Tuần 8 | 14/11/2026 | 14/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 8:

- Giám sát & Quan sát hệ thống (Observability):
  - Hiểu rõ vai trò bổ trợ giữa Amazon CloudWatch (giám sát hiệu năng, log và cảnh báo sự cố) và AWS CloudTrail (ghi nhận lịch sử gọi API, phục vụ kiểm toán bảo mật).
- Tối ưu hóa kiến trúc theo AWS Well-Architected Framework:
  - Hoàn thành nội dung "3. Tối ưu hóa hệ thống" trên [cloudjourney.awsfcaj.com/](https://cloudjourney.awsfcaj.com/).
  - Hình thành bộ tiêu chí đánh giá kiến trúc theo các trụ cột (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization) để áp dụng trực tiếp vào phần Proposal và Workshop từ Tuần 9.
