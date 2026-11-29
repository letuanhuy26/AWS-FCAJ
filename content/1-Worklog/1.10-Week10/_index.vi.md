---
title: "Tuần 10 — Tìm kiếm lai, CI/CD và quan sát serverless"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

## Trọng tâm

Thiết kế truy xuất kết hợp, kết nối frontend với các dịch vụ AWS và thực hành theo dõi một bản triển khai tự động.

## Các đầu việc

| Thứ | Nội dung | Từ ngày | Đến ngày | Tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Mô tả hai nhánh truy xuất bằng từ khóa và vector, cách mỗi nhánh tạo ứng viên và cách backend kết hợp kết quả. | 23/11/2026 | 24/11/2026 | [Bài nghiên cứu Hybrid Search](https://arxiv.org/pdf/2408.09236)<br>[Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 3 | Ở Lab 22, dùng sự kiện S3 để kích hoạt Lambda đổi kích thước ảnh. Ghi kết quả vào DynamoDB, kiểm tra execution role và dọn tài nguyên khi thử xong. | 24/11/2026 | 24/11/2026 | [Lab 22](https://000078.awsfcaj.com/en/1-introduce/) |
| 4 | Trong Lab 23, kết nối frontend mẫu với các thao tác đọc, ghi và xóa DynamoDB qua API Gateway và Lambda. Đặt CORS rồi thử trên Postman và giao diện. | 25/11/2026 | 25/11/2026 | [Lab 23](https://000079.awsfcaj.com/en/1-introduce/) |
| 5 | Thống nhất luồng workshop cùng nhóm, rà lại kiến trúc và hướng dẫn thao tác. Chạy demo để lấy phản hồi và xử lý các điểm còn vướng. | 26/11/2026 | 26/11/2026 | [Hướng dẫn Workshop]({{< relref "/5-Workshop" >}}) |
| 6 | Dựng pipeline cho frontend và backend AWS SAM từ kho nguồn trong Lab 24–25. Kiểm tra một lượt triển khai, rồi đối chiếu log, metric, cảnh báo CloudWatch và trace X-Ray khi xảy ra lỗi. | 27/11/2026 | 27/11/2026 | [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25 — CloudWatch và X-Ray](https://000085.awsfcaj.com/en/1-preparation/) |
| 7 | Chạy một truy vấn có từ khóa chính xác và một truy vấn diễn đạt lại, rồi ghi nhận nhánh truy xuất phù hợp với từng trường hợp. | 28/11/2026 | 28/11/2026 | [Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 7 | Xem lại lượt chạy pipeline và xác định log cùng trace cần dùng để lần theo một yêu cầu lỗi. | 28/11/2026 | 28/11/2026 | [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25](https://000085.awsfcaj.com/en/1-preparation/) |

## Kết quả trong tuần

Bài thực hành nối S3, Lambda, DynamoDB và API Gateway với CORS. Việc theo dõi một commit qua CodePipeline, CloudWatch và X-Ray bổ sung quy trình chẩn đoán. Nhóm cũng hoàn tất workshop.
