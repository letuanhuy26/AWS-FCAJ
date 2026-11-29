---
title: "Tuần 10 — Tìm kiếm lai, CI/CD và quan sát serverless"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

## Trọng tâm

Thiết kế truy xuất kết hợp, kết nối frontend với các dịch vụ AWS và thực hành theo dõi một bản triển khai tự động.

## Các đầu việc

### 23/11/2026 – 24/11/2026

Mô tả hai nhánh truy xuất bằng từ khóa và vector, cách mỗi nhánh tạo ứng viên và cách backend kết hợp kết quả.

**Tài liệu tham khảo**

- [Bài nghiên cứu Hybrid Search](https://arxiv.org/pdf/2408.09236)
- [Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/)

### 24/11/2026

Ở Lab 22, dùng sự kiện S3 để kích hoạt Lambda đổi kích thước ảnh. Ghi kết quả vào DynamoDB, kiểm tra execution role và dọn tài nguyên khi thử xong.

**Tài liệu tham khảo**

- [Lab 22](https://000078.awsfcaj.com/en/1-introduce/)

### 25/11/2026

Trong Lab 23, kết nối frontend mẫu với các thao tác đọc, ghi và xóa DynamoDB qua API Gateway và Lambda. Đặt CORS rồi thử trên Postman và giao diện.

**Tài liệu tham khảo**

- [Lab 23](https://000079.awsfcaj.com/en/1-introduce/)

### 26/11/2026

Thống nhất luồng workshop cùng nhóm, rà lại kiến trúc và hướng dẫn thao tác. Chạy demo để lấy phản hồi và xử lý các điểm còn vướng.

**Tài liệu tham khảo**

- [Hướng dẫn Workshop]({{< relref "/5-Workshop" >}})

### 27/11/2026

Dựng pipeline cho frontend và backend AWS SAM từ kho nguồn trong Lab 24–25. Kiểm tra một lượt triển khai, rồi đối chiếu log, metric, cảnh báo CloudWatch và trace X-Ray khi xảy ra lỗi.

**Tài liệu tham khảo**

- [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)
- [Lab 25 — CloudWatch và X-Ray](https://000085.awsfcaj.com/en/1-preparation/)

### 28/11/2026

Chạy một truy vấn có từ khóa chính xác và một truy vấn diễn đạt lại, rồi ghi nhận nhánh truy xuất phù hợp với từng trường hợp.

**Tài liệu tham khảo**

- [Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/)

Xem lại lượt chạy pipeline và xác định log cùng trace cần dùng để lần theo một yêu cầu lỗi.

**Tài liệu tham khảo**

- [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)
- [Lab 25](https://000085.awsfcaj.com/en/1-preparation/)

## Kết quả trong tuần

Bài thực hành nối S3, Lambda, DynamoDB và API Gateway với CORS. Việc theo dõi một commit qua CodePipeline, CloudWatch và X-Ray bổ sung quy trình chẩn đoán. Nhóm cũng hoàn tất workshop.
