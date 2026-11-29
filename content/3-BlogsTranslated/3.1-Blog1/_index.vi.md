---
title: "Khi backend không cần xử lý mọi thứ ngay lập tức: Amazon SQS và AWS Lambda"
menuTitle: "SQS và Lambda"
description: "Thiết kế backend xử lý bất đồng bộ với Amazon SQS và AWS Lambda, từ hàng đợi đến retry, DLQ và giám sát."
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Hãy tưởng tượng chúng ta đang xây dựng một hệ thống cho phép người dùng tải ảnh lên, sau đó sử dụng AI để phân tích nội dung của ảnh.

Nếu backend phải đợi toàn bộ quá trình phân tích hoàn tất mới phản hồi người dùng, thời gian chờ sẽ phụ thuộc trực tiếp vào tốc độ của mô hình AI. Khi lượng người dùng tăng cao, backend cũng có nguy cơ bị quá tải.

Từ bài toán này, mình muốn tìm hiểu một hướng thiết kế khá phổ biến trên AWS: kết hợp Amazon Simple Queue Service (SQS) với AWS Lambda để xây dựng hệ thống xử lý bất đồng bộ.

## 1. Tại sao cần một hàng đợi trong hệ thống?

Amazon SQS là dịch vụ hàng đợi tin nhắn được AWS quản lý, giúp các thành phần trong hệ thống giao tiếp mà không cần xử lý công việc đồng thời.

Thay vì yêu cầu backend thực hiện ngay một tác vụ, backend có thể đưa thông tin về tác vụ đó vào hàng đợi và phản hồi rằng yêu cầu đã được tiếp nhận.

SQS có hai loại hàng đợi chính:

- **Standard Queue:** Phù hợp với hệ thống cần khả năng xử lý lớn và không yêu cầu thứ tự tuyệt đối giữa các message.
- **FIFO Queue:** Phù hợp với các nghiệp vụ cần duy trì thứ tự xử lý trong từng nhóm message, đồng thời hỗ trợ cơ chế chống gửi trùng.

Điểm mình thấy đáng chú ý là hàng đợi không làm cho từng tác vụ AI chạy nhanh hơn, nhưng giúp hệ thống quản lý khối lượng công việc tốt hơn khi lượng request tăng đột biến.

## 2. Thiết kế kiến trúc với SQS và Lambda

Giả sử hệ thống cần phân tích ảnh bằng AI sau khi người dùng upload ảnh thành công.

Luồng hoạt động có thể được thiết kế như sau:

1. Người dùng gửi yêu cầu phân tích ảnh thông qua Amazon API Gateway.
2. Lambda tiếp nhận yêu cầu, tạo mã định danh cho tác vụ (Job ID), lưu trạng thái ban đầu trong Amazon DynamoDB và gửi message chứa Job ID cùng vị trí ảnh trên Amazon S3 đến Amazon SQS.
3. API trả về `HTTP 202 Accepted` cùng với Job ID.
4. Lambda Event Source Mapping đọc các message từ SQS và gọi Worker Lambda để xử lý.
5. Worker Lambda lấy ảnh từ Amazon S3, gọi dịch vụ AI và lưu kết quả vào Amazon DynamoDB.
6. Người dùng sử dụng Job ID để kiểm tra trạng thái và nhận kết quả qua API tra cứu. API cần kiểm tra quyền truy cập của người dùng đối với tác vụ tương ứng.

Nếu tại một thời điểm có hàng nghìn yêu cầu, các message có thể nằm trong hàng đợi để được xử lý dần theo khả năng của hệ thống.

Backend tiếp nhận yêu cầu và thành phần thực hiện tác vụ không còn phụ thuộc trực tiếp vào thời gian hoạt động của nhau.

{{< blog-figure src="images/3-Blog/3.1-Blog1/sqs-lambda-architecture.png" alt="Client gửi tác vụ qua API Gateway và Lambda đến SQS; Worker Lambda đọc ảnh từ S3, gọi AI và lưu kết quả vào DynamoDB; có DLQ và API tra cứu trạng thái." caption="Hình 1. Luồng tiếp nhận tác vụ và xử lý ảnh bất đồng bộ với Amazon SQS, AWS Lambda, Amazon S3 và Amazon DynamoDB." >}}

## 3. Điều gì xảy ra khi Lambda xử lý thất bại?

Đây là phần quan trọng nhất khi đưa kiến trúc này vào một hệ thống thực tế.

### Visibility Timeout

Khi một message được Lambda nhận để xử lý, SQS sẽ tạm thời ẩn message đó khỏi các consumer khác trong khoảng Visibility Timeout. Khi cả batch được xử lý thành công, Lambda xóa các message tương ứng khỏi hàng đợi. Nếu xử lý thất bại, message có thể xuất hiện trở lại sau khi khoảng thời gian này kết thúc.

AWS khuyến nghị cấu hình Visibility Timeout tối thiểu bằng sáu lần Function Timeout, cộng thêm thời gian batching window nếu sử dụng.

### Dead-Letter Queue (DLQ)

Một message có dữ liệu không hợp lệ có thể liên tục gây lỗi. Thay vì để message đó được xử lý lại mãi, chúng ta có thể cấu hình redrive policy của hàng đợi SQS để chuyển message đến Dead-Letter Queue khi vượt ngưỡng `maxReceiveCount`. DLQ này được cấu hình trên SQS, khác với DLQ dành cho lời gọi Lambda bất đồng bộ.

### Partial Batch Response

Lambda có thể nhận nhiều message trong cùng một lần thực thi. Nếu chỉ một message gặp lỗi, việc xử lý lại toàn bộ batch sẽ gây lãng phí tài nguyên.

Để sử dụng Partial Batch Response, cần bật `ReportBatchItemFailures` trên Event Source Mapping và để Worker trả về danh sách `batchItemFailures` chứa ID của các message thất bại. Với FIFO Queue, Worker cần dừng sau lỗi đầu tiên và trả về cả các message thất bại lẫn chưa xử lý để giữ đúng thứ tự.

### Idempotency

Một message có khả năng được xử lý nhiều lần. Vì vậy, logic của Worker cần được thiết kế sao cho việc thực hiện lại cùng một tác vụ không tạo ra kết quả ngoài mong muốn, chẳng hạn như ghi trùng dữ liệu hoặc tính phí hai lần.

## 4. Những chỉ số nên theo dõi

Khi triển khai hệ thống, mình sẽ ưu tiên theo dõi một số chỉ số trên Amazon CloudWatch:

- `ApproximateNumberOfMessagesVisible`: Số lượng message đang chờ xử lý.
- `ApproximateAgeOfOldestMessage`: Thời gian chờ của message cũ nhất.
- **Lambda Errors:** Số lần thực thi Lambda gặp lỗi.
- **Lambda Throttles:** Số lần Lambda bị giới hạn thực thi.

Ngoài ra, có thể giới hạn concurrency của Worker để tránh tạo quá nhiều kết nối đến database hoặc dịch vụ AI cùng lúc.

## 5. Tổng kết

SQS và Lambda là một sự kết hợp đáng cân nhắc đối với các hệ thống xử lý ảnh, gửi email, tạo báo cáo hoặc thực hiện tác vụ AI trong nền.

Điều mình rút ra từ kiến trúc này là không phải mọi request đều cần trả về kết quả ngay lập tức. Đôi khi, việc tách riêng quá trình tiếp nhận và xử lý công việc chính là cách giúp backend trở nên ổn định, linh hoạt và dễ mở rộng hơn.

## Tài liệu tham khảo

- [Sử dụng AWS Lambda với Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Cấu hình SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
- [Xử lý lỗi và phản hồi từng phần của batch](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
- [Cấu hình khả năng mở rộng cho SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html)
