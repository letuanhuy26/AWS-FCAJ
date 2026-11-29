---
title: "Tuần 11 — Lịch dự kiến tích hợp RAG và thực hành SageMaker"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

## Trọng tâm

Đưa tìm kiếm lai vào luồng hỏi đáp, thực hành triển khai qua SAM, chuẩn bị dữ liệu và đánh giá XGBoost trên SageMaker. Khảo sát trợ lý lập trình trong VS Code.

## Lịch thực hiện dự kiến

| Thứ | Nội dung | Từ ngày | Đến ngày | Tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Xác định các đoạn nguồn được chuyển từ bộ truy xuất sang mô hình như thế nào, rồi phác thảo luồng chat dựa trên các đoạn đó. | 30/11/2026 | 30/11/2026 | [Bài nghiên cứu RAG](https://arxiv.org/pdf/2005.11401)<br>[Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |
| 3 | Chạy frontend mẫu và thử yêu cầu bằng Postman. Dùng SAM dựng backend Lambda và API Gateway, kiểm tra hai chức năng tính thời gian chuyến đi và xử lý ảnh, rồi dọn tài nguyên. | 01/12/2026 | 01/12/2026 | [Lab 26 — Frontend và API Gateway](https://000135.awsfcaj.com/en/1-front-end-deployment/)<br>[Lab 27 — AWS SAM](https://000066.awsfcaj.com/vi/1-introduce/) |
| 4 | Trong Immersion Day, chuẩn bị và xuất bộ dữ liệu qua SageMaker Data Wrangler. Theo dõi các bước huấn luyện, tinh chỉnh, triển khai và đánh giá XGBoost. | 02/12/2026 | 02/12/2026 |  |
| 5 | Tạo ca thử từ tài liệu đã thu thập và so sánh câu trả lời với đoạn nguồn. Ghi riêng những ca truy xuất thiếu dữ kiện hoặc trả nhầm ngữ cảnh. | 03/12/2026 | 03/12/2026 | [Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[Bài nghiên cứu RAG](https://arxiv.org/pdf/2005.11401) |
| 6 | Xem cách cài và xác thực AWS Toolkit trong VS Code, rồi xác định tác vụ lập trình mà Amazon Q và nội dung CodeWhisperer trong bài lab có thể hỗ trợ. | 04/12/2026 | 04/12/2026 | [Lab 29 — AWS Toolkit](https://000087.awsfcaj.com/vi/1-introduce/) |
| 7 | Xem lại các ca kiểm thử để phân biệt chất lượng truy xuất, câu trả lời tạo sinh và kết quả đánh giá mô hình SageMaker. | 05/12/2026 | 05/12/2026 | [Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |

## Đầu ra dự kiến

Đầu ra dự kiến gồm luồng RAG có thể đối chiếu nguồn, một stack SAM đã kiểm thử và ghi chú về đánh giá mô hình XGBoost cùng công cụ VS Code.
