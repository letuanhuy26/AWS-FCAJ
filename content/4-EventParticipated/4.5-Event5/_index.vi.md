---
title: "AWS Cloud Mastery Series #3 — Trụ cột bảo mật"
draft: true
weight: 1
chapter: false
pre: " <b> 4.5. </b> "
---

**29/11/2026, 08:30–12:00**  
Tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh

## Đề cương workshop về Security Pillar

Chương trình dùng trụ cột bảo mật của AWS Well-Architected để liên hệ mô hình chia sẻ trách nhiệm với quyền tối thiểu, Zero Trust và phòng thủ nhiều lớp. Nội dung đi qua năm nhóm quyết định triển khai, sau đó thảo luận tình huống thực tế và hỏi đáp.

| Nhóm chủ đề | Nội dung và dịch vụ được đề cập |
| --- | --- |
| Danh tính và truy cập | Chọn IAM user, role và policy. Dùng IAM Identity Center cho đăng nhập một lần và permission set, bật MFA, luân chuyển thông tin xác thực khi cần và rà quyền bằng IAM Access Analyzer. |
| Phát hiện và theo dõi | Xem hoạt động trong CloudTrail và tập trung kết quả từ GuardDuty, Security Hub. Lưu VPC Flow Logs, log load balancer và log truy cập S3. Quản lý quy tắc phát hiện dưới dạng có thể duyệt và lưu phiên bản. |
| Bảo vệ hạ tầng | Chia vùng mạng theo workload, phân biệt security group với network ACL, rồi cân nhắc AWS WAF, Shield và Network Firewall ở lớp thích hợp. |
| Bảo vệ dữ liệu | Mã hóa khi lưu và truyền, quản lý khóa qua AWS KMS, chọn Secrets Manager hoặc Systems Manager Parameter Store cho bí mật và cấu hình. |
| Ứng phó sự cố | Soạn quy trình cho tình huống lộ thông tin xác thực IAM hoặc vô tình mở bucket S3 công khai. Xác định bước có thể tự động hóa bằng Lambda và Step Functions. |

## Cách áp dụng vào công việc

Có thể bắt đầu rà dự án từ kết quả IAM Access Analyzer và rule của security group, rồi kiểm tra mã hóa ở S3, RDS và DynamoDB. GuardDuty và Security Hub giúp tập trung các tín hiệu cần theo dõi. Nhóm có thể diễn tập tình huống lộ khóa hoặc cấu hình lưu trữ công khai, thử quy trình và cập nhật lại tài liệu sau buổi diễn tập.

Cần định quyền từ đầu và thống nhất người phụ trách mỗi loại cảnh báo. Quyền tối thiểu và các lớp phòng thủ độc lập giúp thu hẹp phạm vi ảnh hưởng khi xảy ra sự cố.
