---
title: "Tuần 12 — Kế hoạch chuyển RAG lên AWS và kiểm tra vận hành"
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

## Trọng tâm

Chuẩn bị phương án RDS for PostgreSQL, pgvector và Bedrock cho RAG. Mô tả hạ tầng bằng Terraform và chuẩn bị IAM cùng tín hiệu giám sát.

## Lịch thực hiện dự kiến

### 07/12/2026

Vạch cách lưu tài liệu, embedding và chỉ mục tìm kiếm văn bản trong PostgreSQL cùng pgvector. Xác định thành phần sẽ gửi yêu cầu tạo câu trả lời đến Bedrock.

**Tài liệu tham khảo**

- [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)
- [pgvector](https://github.com/pgvector/pgvector)
- [Amazon Bedrock](https://aws.amazon.com/bedrock/)

### 08/12/2026 – 09/12/2026

Trong Lab 30–32, giới hạn Region, loại EC2 và cấu hình EBS bằng IAM. Bật VPC Flow Logs để quan sát lưu lượng và tạo màn hình Grafana mẫu với số liệu AWS.

**Tài liệu tham khảo**

- [Lab 30 — Quản trị IAM](https://000064.awsfcaj.com/vi/1-preparation/)
- [Lab 31 — VPC Flow Logs](https://000074.awsfcaj.com/vi/1-introduce/)
- [Lab 32 — Grafana](https://000029.awsfcaj.com/vi/1-introduce/)

### 10/12/2026

Khai báo tài nguyên RAG bằng Terraform và xem plan trước khi áp dụng. Kiểm tra kết nối, kết quả truy xuất và lượt gọi mô hình sau khi dựng môi trường.

**Tài liệu tham khảo**

- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)

### 11/12/2026

Trong Lab 33, thử biểu thức metric, Logs Insights và metric filter. Tạo cảnh báo và dashboard phục vụ kiểm tra sau triển khai.

**Tài liệu tham khảo**

- [Lab 33 — CloudWatch](https://000036.awsfcaj.com/vi/1-introduce/)

### 12/12/2026

Rà các quyền IAM cần áp dụng để giới hạn việc tạo tài nguyên trong lúc kiểm thử.

**Tài liệu tham khảo**

- [Lab 30](https://000064.awsfcaj.com/vi/1-preparation/)

Đối chiếu thay đổi Terraform, câu trả lời RAG mẫu và tín hiệu theo dõi trước khi kết luận đã sẵn sàng di chuyển.

**Tài liệu tham khảo**

- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Lab 33](https://000036.awsfcaj.com/vi/1-introduce/)

## Đầu ra dự kiến

Các mốc dự kiến kiểm chứng luồng truy xuất và gọi mô hình, làm rõ quyền tạo tài nguyên, rồi xác định vai trò của Flow Logs, Grafana và CloudWatch khi chẩn đoán.
