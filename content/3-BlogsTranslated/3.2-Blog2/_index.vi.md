---
title: "Upload file trực tiếp lên Amazon S3: Làm thế nào để giảm tải Backend mà vẫn đảm bảo bảo mật?"
menuTitle: "S3 Presigned URL"
description: "Tải tệp trực tiếp lên Amazon S3 bằng Presigned URL, giảm tải backend và kiểm soát quyền truy cập."
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Trong quá trình tìm hiểu kiến trúc Cloud, mình nhận thấy một vấn đề khá thú vị: backend không nhất thiết phải trực tiếp tiếp nhận tất cả dữ liệu mà người dùng gửi lên hệ thống.

Ví dụ, một ứng dụng cho phép người dùng tải ảnh, video hoặc tài liệu PDF. Theo cách triển khai truyền thống, file sẽ được gửi từ frontend đến backend, sau đó backend tiếp tục chuyển file đến hệ thống lưu trữ.

Cách làm này khá dễ triển khai, nhưng khi kích thước file và số lượng người dùng tăng lên, backend sẽ phải dành nhiều tài nguyên chỉ để trung chuyển dữ liệu.

Amazon S3 Presigned URL là một giải pháp giúp chúng ta thay đổi cách tiếp cận bài toán này.

## 1. Presigned URL hoạt động như thế nào?

Presigned URL là một đường dẫn được ký bằng thông tin xác thực AWS, cho phép người sở hữu đường dẫn thực hiện một thao tác nhất định trên Amazon S3 trong khoảng thời gian giới hạn.

Điều thú vị là người dùng không cần sở hữu tài khoản AWS hoặc AWS Access Key để upload file.

Backend chỉ cần kiểm tra quyền của người dùng, sau đó tạo một đường dẫn upload tạm thời thông qua AWS SDK.

Người dùng có thể sử dụng đường dẫn này để gửi file trực tiếp đến S3, trong khi bucket vẫn có thể duy trì trạng thái private.

## 2. Thay đổi luồng upload trong kiến trúc hệ thống

Một kiến trúc Serverless sử dụng Presigned URL có thể hoạt động như sau:

1. Người dùng đăng nhập và lựa chọn file cần upload.
2. Frontend gửi yêu cầu đến Amazon API Gateway, kèm theo thông tin như tên file, định dạng và kích thước dự kiến.
3. AWS Lambda xác thực quyền truy cập, tạo Object Key riêng và sử dụng AWS SDK để sinh Presigned URL.
4. Backend trả đường dẫn đã ký về frontend.
5. Frontend sử dụng `HTTP PUT` để upload file trực tiếp lên Amazon S3.
6. Sau khi file được lưu thành công, S3 Event Notification có thể kích hoạt một Lambda khác để kiểm tra file, xử lý ảnh hoặc cập nhật thông tin vào database.

Trong kiến trúc này, backend đóng vai trò cấp quyền và điều phối, thay vì trở thành nơi trung chuyển toàn bộ nội dung file.

Đây cũng là một ví dụ khá rõ về việc phân tách Control Plane và Data Plane trong thiết kế ứng dụng Cloud.

{{< blog-figure src="images/3-Blog/3.2-Blog2/s3-presigned-url-architecture.png" alt="Luồng truyền thống gửi tệp qua backend; luồng Presigned URL nhận URL từ backend rồi dùng HTTP PUT gửi tệp trực tiếp đến S3 private." caption="Hình 2. So sánh luồng tải tệp qua backend với luồng tải trực tiếp lên Amazon S3 bằng Presigned URL." >}}

## 3. Presigned URL có thực sự an toàn không?

Presigned URL giúp tránh việc cung cấp AWS Credentials cho người dùng, nhưng điều đó không có nghĩa là hệ thống tự động trở nên an toàn.

Có một số nguyên tắc mình cho rằng cần được chú ý:

- **Giới hạn thời gian sử dụng:** Chỉ cấp URL trong khoảng thời gian vừa đủ để hoàn thành thao tác upload, chẳng hạn 5 phút đối với file nhỏ. URL cũng có thể hết hạn sớm hơn nếu thông tin xác thực dùng để ký không còn hiệu lực.
- **Sử dụng Object Key duy nhất:** Có thể kết hợp User ID và UUID để giảm nguy cơ người dùng ghi đè file của nhau.
- **Áp dụng Least Privilege:** IAM Role của Lambda chỉ nên có quyền trên bucket và prefix thực sự cần thiết.
- **Không công khai bucket:** Không cần tắt S3 Block Public Access chỉ để sử dụng Presigned URL.
- **Kiểm tra file sau khi upload:** Không nên tin tưởng hoàn toàn vào tên file hoặc `Content-Type` do frontend cung cấp.

Một điểm đặc biệt cần lưu ý là Presigned URL không mặc định chỉ được sử dụng một lần. Người sở hữu URL có thể tiếp tục sử dụng nó trong thời gian còn hiệu lực.

Nếu hệ thống cần ngăn việc ghi đè, có thể xem xét Conditional Writes với header `If-None-Match: *` và chính sách bucket phù hợp. Header này cần được đưa vào yêu cầu đã ký và gửi nhất quán khi upload.

## 4. Một số vấn đề có thể gặp khi triển khai

### Lỗi CORS

Nếu frontend và S3 thuộc hai origin khác nhau, trình duyệt có thể chặn yêu cầu upload. Khi đó, cần cấu hình CORS trên S3 để cho phép origin, HTTP method và các header cần thiết. CORS không thay thế cơ chế xác thực và phân quyền truy cập bucket.

### Lỗi `SignatureDoesNotMatch`

Có thể xuất hiện khi URL bị thay đổi hoặc các header đã ký không khớp với request thực tế.

### File quá lớn

Đối với video hoặc tài liệu có kích thước lớn, có thể kết hợp Presigned URL với S3 Multipart Upload để chia file thành nhiều phần, hỗ trợ việc truyền lại các phần bị lỗi.

### Giới hạn kích thước

Nếu cần áp đặt giới hạn kích thước file trước khi S3 chấp nhận upload, có thể cân nhắc Presigned POST với điều kiện `content-length-range`. Chỉ kiểm tra kích thước do frontend khai báo là chưa đủ.

## 5. Góc nhìn về tối ưu kiến trúc

Điều mình thích ở Presigned URL không chỉ nằm ở khả năng upload file mà còn ở tư duy thiết kế đằng sau nó.

Thay vì mở rộng backend để tiếp nhận ngày càng nhiều dữ liệu, chúng ta có thể xem xét việc loại bỏ những công việc không cần thiết khỏi backend ngay từ đầu.

Đối với các ứng dụng quản lý tài liệu, thương mại điện tử, nền tảng AI xử lý ảnh hoặc hệ thống lưu trữ video, đây là một phương án đáng cân nhắc để giảm tải thành phần xử lý request và tận dụng khả năng mở rộng của Amazon S3.

## Tài liệu tham khảo

- [Tải lên và tải xuống với Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Tải đối tượng lên S3 bằng Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Conditional Writes trong Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [Cấu hình CORS cho Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html)
