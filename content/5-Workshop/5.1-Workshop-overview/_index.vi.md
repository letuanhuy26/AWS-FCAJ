---
title: "Tổng quan"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

## Bài toán và người sử dụng

LabelVoice hỗ trợ người lớn tuổi và người gặp khó khăn khi đọc chữ nhỏ trên nhãn thực phẩm đóng gói. Ứng dụng cho phép tra cứu bằng mã vạch, đọc chữ từ ảnh và phát nội dung bằng giọng tiếng Việt. Nguồn và trạng thái dữ liệu được thể hiện theo từng mục để người dùng đối chiếu với bao bì.

## Kiến trúc tổng thể

![Sơ đồ kiến trúc LabelVoice](/images/2-Proposal/labelvoice-architecture.jpg)

Sơ đồ dùng chung với Proposal. Các thành phần trong sơ đồ được đối chiếu với `infra/cdk/lib/labelvoice-production-stack.js` và `labelvoice-trial-stack.js`.

| Thành phần | Vai trò |
| --- | --- |
| PWA trên trình duyệt | Camera, giải mã mã vạch, OCR, chữ lớn, điều khiển đọc |
| Amazon API Gateway | Nhận HTTP request và định tuyến đến Lambda |
| AWS Lambda | Phục vụ tệp web, tra cứu sản phẩm, xử lý speech |
| Amazon DynamoDB | Cache sản phẩm, kết quả không tìm thấy, quota và khóa GTIN |
| AWS IAM | Quyền thực thi riêng cho các Lambda |
| Amazon CloudWatch | Access log API và log của từng Lambda |
| AWS CloudFormation và CDK | Định nghĩa, tổng hợp template và triển khai stack |
| Amazon S3 | Gói mã tạm của trial và asset triển khai theo cơ chế CDK |
| AWS Secrets Manager | Tham chiếu secret có sẵn cho Google TTS khi được bật |

## Ba luồng thao tác

1. **Tra cứu mã vạch.** Camera hoặc ô nhập tay tạo GTIN. API kiểm tra mã, tra cache và gọi Open Food Facts nếu cần. Kết quả giữ nguồn, thời điểm và trạng thái của từng trường.
2. **Đọc ảnh nhãn.** Người dùng chọn ảnh, khoanh vùng và xem lại chữ Tesseract.js nhận dạng. Ảnh ở trên thiết bị. Văn bản OCR mang trạng thái chưa xác minh, có thể chỉnh trước khi dùng.
3. **Nghe thông tin.** Khi cloud speech chưa cấu hình, trình duyệt dùng giọng tiếng Việt của thiết bị. Khi bật dịch vụ Google TTS, yêu cầu đọc được gửi qua Lambda speech. Nút đọc bản chép ảnh dùng đường đọc trên thiết bị.

> **Ảnh cần bổ sung LV-01**  
> Chụp trang LabelVoice với hai thao tác chính quét mã vạch và chọn ảnh nhãn, chữ lớn và nút nghe. Gợi ý tệp `5-1-main-actions.png`.

## Các môi trường trong bài

| Môi trường | Dữ liệu và tài nguyên | Cách kiểm tra |
| --- | --- | --- |
| Local | Python HTTP server, fixture minh họa, OFF tùy chọn và cache RAM | Website cổng 8080 và health API |
| AWS trial | Một Lambda, HTTP API, DynamoDB và gói S3 tạm | Script `trial` hoặc `phone`, fixture `000000000000` |
| AWS production | Ba Lambda riêng, cache và quota chung, OFF được cấu hình rõ | CDK synth, diff, deploy và kiểm tra endpoint đích |

Trial dùng dữ liệu giả lập. Việc tra cứu sản phẩm thật thuộc luồng OFF local được bật có chủ ý hoặc môi trường production đã cấu hình.

## Tiêu chí hoàn thành

Giải thích được ảnh xử lý ở đâu, khi nào văn bản đi đến nhà cung cấp giọng đọc, và khi nào một kết quả được hiển thị là thiếu hoặc chưa xác minh. Xác định được môi trường đang chạy từ `GET /v1/health`.

[Đọc README và sơ đồ trong repo](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb)
