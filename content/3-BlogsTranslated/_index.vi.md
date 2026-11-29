---
title: "Các bài blog đã đăng"
description: "Ba bài viết về xử lý bất đồng bộ với SQS và Lambda, tải tệp bằng S3 Presigned URL và xây dựng RAG với Amazon Bedrock."
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Ba bài viết dưới đây ghi lại quá trình mình tìm hiểu cách thiết kế ứng dụng trên AWS: tách tác vụ khỏi luồng xử lý request, tải tệp trực tiếp lên S3 và xây dựng chatbot sử dụng dữ liệu riêng. Mỗi bài có sơ đồ kiến trúc và liên kết đến tài liệu AWS để tham khảo thêm.

## [Blog 1 · Amazon SQS và AWS Lambda]({{< relref "/3-BlogsTranslated/3.1-Blog1" >}})

Khi backend không cần xử lý mọi thứ ngay lập tức, Amazon SQS có thể giữ các tác vụ trong hàng đợi để AWS Lambda xử lý ở chế độ nền. Bài viết minh họa hệ thống phân tích ảnh bằng AI, từ tiếp nhận yêu cầu và trả Job ID đến lưu kết quả và tra cứu trạng thái.

**Nội dung chính:** Standard/FIFO Queue, Visibility Timeout, Dead-Letter Queue, Partial Batch Response, idempotency và giám sát bằng CloudWatch.

## [Blog 2 · Amazon S3 Presigned URL]({{< relref "/3-BlogsTranslated/3.2-Blog2" >}})

Thay vì chuyển toàn bộ tệp qua backend, ứng dụng có thể cấp URL tạm thời để người dùng tải trực tiếp lên Amazon S3. Bài viết giải thích luồng upload và các điều kiện cần để giảm tải backend trong khi bucket vẫn được giữ private.

**Nội dung chính:** Cấp quyền upload, thời hạn URL, Object Key, Least Privilege, Conditional Writes, CORS và xử lý tệp lớn.

## [Blog 3 · RAG với Amazon Bedrock Knowledge Bases]({{< relref "/3-BlogsTranslated/3.3-Blog3" >}})

Một chatbot có thể sử dụng tài liệu doanh nghiệp làm ngữ cảnh thay vì chỉ dựa vào kiến thức sẵn có của mô hình. Bài viết trình bày hai luồng nạp dữ liệu và truy xuất để sinh câu trả lời, cùng những yếu tố ảnh hưởng đến chất lượng hệ thống RAG.

**Nội dung chính:** Chunking, embedding, vector store, Retrieve, RetrieveAndGenerate, metadata filtering, đồng bộ dữ liệu và đánh giá câu trả lời.
