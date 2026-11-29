---
title: "Tuần 2 — DNS lai, quản lý EC2 và website trên S3"
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

## Trọng tâm

Kết nối phân giải tên giữa AWS và mạng nội bộ, thực hành quản lý EC2 bằng IAM, rồi dùng Cloud9 và AWS CLI trong bài triển khai web tĩnh.

## Các đầu việc

| Thứ | Nội dung | Từ ngày | Đến ngày | Tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Dùng Lab 10 để kiểm tra phân giải tên theo cả hai chiều. Thiết lập Route 53 Resolver inbound/outbound endpoint và rule chuyển tiếp, rồi thử truy vấn qua hai môi trường. | 28/09/2026 | 29/09/2026 | <https://000010.awsfcaj.com/> |
| 3 | Theo dõi chương trình AWS CLOUD & AI DAY 2026 qua buổi chiếu tại TP.HCM. | 29/09/2026 | 29/09/2026 | [Ghi chép sự kiện]({{< relref "/4-EventParticipated/4.1-Event1" >}}) |
| 4 | Trong Lab 04, đổi loại EC2, quản lý snapshot EBS, tạo AMI riêng và khôi phục quyền truy cập instance. Cài AWS User Management và xem vai trò của IAM trong quản trị chi phí. | 30/09/2026 | 01/10/2026 | <https://000004.awsfcaj.com/> |
| 5 | Tìm hiểu các chia sẻ dành cho builder tại Vietnam Cloud Day 2026, phiên kết nối TP.HCM. | 01/10/2026 | 01/10/2026 |  |
| 6 | Tạo bucket và xem cách ứng dụng xác thực bằng access key trước khi gắn IAM role vào EC2 trong Lab 48. Dùng AWS CLI trong Cloud9 với Lab 49. Ở Lab 57, đưa web tĩnh lên S3 và thử thiết lập truy cập công khai, CloudFront, Versioning và Cross-Region Replication. | 02/10/2026 | 03/10/2026 | <https://000048.awsfcaj.com/><br><https://000049.awsfcaj.com/><br><https://000057.awsfcaj.com/> |

## Kết quả trong tuần

Các bài thực hành bao quát DNS lai, kết nối giữa VPC, khôi phục EC2 và lưu trữ tĩnh. Vietnam Cloud Day bổ sung ví dụ từ cộng đồng.
