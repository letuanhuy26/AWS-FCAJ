---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LabelVoice – Công cụ đọc nhãn thực phẩm bằng tiếng Việt

## Ứng dụng web hỗ trợ đọc nhãn với kiến trúc AWS serverless

### 1. Tóm tắt

Chữ in nhỏ trên bao bì khiến người lớn tuổi và những người gặp khó khăn khi đọc khó tiếp cận thông tin về thành phần và dinh dưỡng. LabelVoice là ứng dụng web có thể cài đặt (PWA), ưu tiên thiết bị di động, giúp người dùng xem thông tin bằng chữ lớn và nghe nội dung đọc thành tiếng bằng tiếng Việt.

Người dùng có thể quét hoặc nhập mã vạch để tra cứu thông tin từ Open Food Facts, hoặc chụp ảnh nhãn để nhận dạng chữ ngay trên thiết bị. Khi dữ liệu tra cứu thiếu hoặc không tìm thấy sản phẩm, người dùng vẫn có thể đọc thông tin trực tiếp từ bao bì, xem lại nội dung nhận dạng và chỉnh sửa trước khi sử dụng. Ứng dụng hiển thị nguồn và trạng thái xác minh theo từng mục thông tin, bao gồm dữ liệu còn thiếu, khác nhau giữa các nguồn hoặc được nhận dạng từ ảnh và chưa xác minh. Việc kết hợp hai cách đọc giúp giảm phụ thuộc vào độ bao phủ của cơ sở dữ liệu sản phẩm.

Trên AWS, Amazon API Gateway và AWS Lambda phục vụ ứng dụng, tra cứu sản phẩm và xử lý yêu cầu tạo giọng nói trên đám mây khi dịch vụ được cấu hình. Amazon DynamoDB lưu bộ nhớ đệm và theo dõi hạn mức. AWS IAM quản lý quyền thực thi, Amazon CloudWatch thu thập nhật ký, còn AWS CDK và CloudFormation định nghĩa và triển khai hạ tầng. Kiến trúc serverless cho phép hệ thống điều chỉnh theo lưu lượng và dùng bộ nhớ đệm để giảm số lần gọi dịch vụ bên ngoài.

---

### 2. Vấn đề và giải pháp

#### Vấn đề

Thành phần, thông tin dinh dưỡng và cảnh báo in trên nhãn thực phẩm thường nằm trong vùng chữ nhỏ hoặc khó đọc do bao bì cong và phản sáng. Việc tra cứu qua mã vạch có thể nhanh hơn, nhưng dữ liệu trực tuyến có thể thiếu một số mục hoặc khác với bao bì đang cầm trên tay. Người dùng cần biết thông tin đến từ đâu và mục nào cần đối chiếu lại trên nhãn.

#### Giải pháp

1. **Tra cứu theo mã vạch.** Người dùng quét bằng camera hoặc nhập mã thủ công. Khi tích hợp Open Food Facts được bật, hệ thống trả về các mục có dữ liệu, chẳng hạn như thành phần, dinh dưỡng và thông tin chất gây dị ứng ghi trên nhãn.
2. **Đọc chữ trên bao bì.** Khi tra cứu thiếu dữ liệu, người dùng có thể chụp hoặc chọn ảnh, khoanh vùng chữ, rồi xem lại và chỉnh sửa kết quả OCR tiếng Việt. Ảnh được xử lý trên thiết bị. Văn bản nhận dạng được hiển thị là chưa xác minh và được giữ riêng với dữ liệu nguồn.
3. **Xem nguồn và nghe từng mục.** Giao diện ưu tiên chữ lớn và tốc độ đọc chậm. Thông tin chưa có dữ liệu hoặc có khác biệt giữa các nguồn được trình bày rõ. Người dùng có thể nghe từng mục và điều chỉnh tốc độ đọc.

Ứng dụng hỗ trợ so sánh hai sản phẩm và hiển thị nguồn theo từng mục, bật lịch sử mã vạch trên thiết bị và xuất bản tóm tắt dưới dạng văn bản. Người dùng có thể tìm từ khóa quan tâm trong nội dung nhãn hiện có. Kết quả đối sánh chỉ cho biết có từ khóa trong văn bản. Khi dữ liệu thiếu, chưa xác minh hoặc mâu thuẫn, cần đối chiếu bao bì thực tế, nhất là thông tin dị nguyên và cảnh báo có thể chứa. Phạm vi bàn giao hiện tại là PWA. [Phạm vi chức năng](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)

#### Lợi ích và cách đánh giá

- **Khả năng tiếp cận.** Chữ lớn và giọng đọc tiếng Việt hướng đến việc giúp người dùng tự tìm và đọc các mục quan trọng trên nhãn. Đánh giá bằng tỷ lệ hoàn thành tác vụ, thời gian thực hiện và mức hỗ trợ cần thiết trong buổi thử nghiệm.
- **Khả năng tra cứu khi nguồn trực tuyến thiếu dữ liệu.** Đánh giá tỷ lệ tìm thấy sản phẩm theo mã vạch và tỷ lệ người dùng đọc được mục cần tìm bằng ảnh nhãn khi tra cứu thiếu kết quả.
- **Mức độ rõ ràng của thông tin.** Kiểm tra người dùng có nhận ra nguồn dữ liệu, mục chưa xác minh và trường hợp các nguồn ghi khác nhau hay không. Đo độ trễ tra cứu và thời gian OCR riêng trên thiết bị thử nghiệm.

---

### 3. Kiến trúc giải pháp

LabelVoice chia luồng xử lý giữa trình duyệt và các dịch vụ serverless. Sơ đồ trình bày cấu hình production, môi trường thử nghiệm độc lập và môi trường phát triển local. Spoonacular phục vụ gợi ý món ăn trong môi trường local.

![Sơ đồ kiến trúc LabelVoice](/images/2-Proposal/labelvoice-architecture.jpg)

#### Các dịch vụ AWS sử dụng

| Dịch vụ | Chức năng |
| --- | --- |
| Amazon API Gateway | Cung cấp HTTP API công khai qua HTTPS, chuyển yêu cầu web và API đến Lambda, đồng thời giới hạn tốc độ yêu cầu ở production và môi trường thử nghiệm. |
| AWS Lambda | Chạy ba hàm production gồm Site để phục vụ PWA và kiểm tra trạng thái, Product để tra cứu mã vạch, và Speech để tạo giọng đọc trên đám mây. Môi trường thử nghiệm dùng một hàm với dữ liệu giả lập. |
| Amazon DynamoDB | Dùng các bảng theo nhu cầu để lưu kết quả tra cứu, bộ đếm hạn mức và khóa GTIN ngắn hạn. TTL đặt thời hạn cho các bản ghi tạm. |
| AWS Identity and Access Management (IAM) | Tạo vai trò thực thi Lambda và cấp quyền cần thiết cho nhật ký, DynamoDB và secret của giọng đọc tùy chọn. |
| Amazon CloudWatch | Thu thập nhật ký truy cập API và nhật ký Lambda trong CloudWatch Logs để theo dõi và xử lý sự cố. |
| Amazon Simple Storage Service (Amazon S3) | Lưu gói triển khai production trong bucket CDK bootstrap và lưu tạm tệp ZIP của Lambda thử nghiệm. |
| AWS CloudFormation | Triển khai và quản lý các stack production và thử nghiệm do AWS CDK tạo. |
| AWS Secrets Manager (tùy chọn) | Cung cấp khóa API Google Cloud Text-to-Speech từ secret hiện có cho hàm Speech khi đã cấu hình ARN của secret. |
| Amazon Route 53 (tham khảo AGREEME) | Quản lý bản ghi DNS và định tuyến lưu lượng theo tên miền. |
| Amazon Cognito (tham khảo AGREEME) | Xử lý đăng nhập và quản lý danh tính người dùng. |
| AWS Amplify (tham khảo AGREEME) | Xây dựng, triển khai và lưu trữ ứng dụng web qua Amplify Hosting. |
| Amazon Bedrock (tham khảo AGREEME) | Cung cấp quyền truy cập được quản lý vào các mô hình nền tảng cho AI tạo sinh. |

AWS CDK là công cụ định nghĩa hạ tầng LabelVoice. Bốn dòng ghi **tham khảo AGREEME** tương ứng với bảng chi phí tham khảo ở Mục 6. [Danh mục dịch vụ AWS của LabelVoice](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)

#### Thiết kế thành phần

- **Trình duyệt.** PWA giải mã mã vạch bằng BarcodeDetector hoặc ZXing và nhận dạng tiếng Việt bằng Tesseract.js. Service worker lưu giao diện và các tài nguyên OCR đã tải để dùng ngoại tuyến. Tra cứu sản phẩm cần kết nối mạng. Hình ảnh camera và ảnh nhãn ở lại trong trình duyệt. Nếu người dùng bật lịch sử, trình duyệt chỉ lưu mã vạch và thời điểm.
- **API và dữ liệu.** API Gateway HTTP API chuyển yêu cầu tải web và health check đến Site, tra cứu GTIN đến Product và yêu cầu âm thanh đến Speech. Hàm Product kiểm tra cache DynamoDB trước khi gọi Open Food Facts. Bảng theo nhu cầu này chứa cache của cả kết quả tìm thấy và không tìm thấy, bộ đếm hạn mức và khóa ngắn hạn. Cấu hình mặc định cho phép 100 lượt tra cứu sản phẩm mỗi ngày, với giới hạn riêng khi gọi Open Food Facts là 10 lượt/phút và 25 lượt/ngày. API công khai và không yêu cầu tài khoản người dùng.
- **Giọng đọc.** Khi tắt giọng đám mây, ứng dụng dùng giọng tiếng Việt có sẵn của thiết bị. Nút đọc trực tiếp bản chép từ ảnh cũng dùng giọng thiết bị. Khi bật giọng đám mây, luồng đọc kết quả sản phẩm có thể gửi văn bản qua `POST /v1/speech` tới Google Cloud Text-to-Speech. Lambda Speech kiểm tra hạn mức trước khi đọc khóa API từ Secrets Manager. Kiểm tra thông báo trên từng luồng đọc, kể cả khi ảnh dẫn đến tra cứu sản phẩm.
- **Phân quyền và giám sát.** IAM cấp vai trò riêng cho từng Lambda. CloudWatch thu thập log truy cập API và log Lambda, với thời gian lưu production là 14 ngày. Health check báo trạng thái hàm, phiên bản, chế độ và cấu hình giọng đọc. Cần kiểm tra kết nối tới nhà cung cấp riêng.
- **Triển khai.** AWS CDK định nghĩa các stack CloudFormation riêng cho production và thử nghiệm. Môi trường thử nghiệm phục vụ dữ liệu giả lập và lưu ZIP của Lambda trong bucket S3 tạm. Production xuất bản gói mã qua CDK bootstrap. Cần xác minh trạng thái triển khai trên tài khoản AWS đích. [Stack production](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)

---

### 4. Triển khai kỹ thuật

#### Các hạng mục triển khai

- **Luồng đọc nhãn trên thiết bị.** Xây dựng PWA với hai thao tác chính là quét mã vạch và đọc chữ từ ảnh. Duy trì lựa chọn nhập mã thủ công khi người dùng từ chối quyền camera hoặc trình duyệt gặp lỗi quét.
- **Tra cứu và hiển thị dữ liệu.** Kiểm tra mã GTIN, tích hợp Open Food Facts, lưu bộ nhớ đệm và hiển thị nguồn cũng như trạng thái theo từng mục. Giữ riêng thông tin được ghi nhận và cảnh báo “có thể chứa” khi nguồn cung cấp cả hai.
- **OCR và giọng đọc.** Cho phép chọn vùng chữ, xem lại văn bản nhận dạng, nghe từng mục và điều chỉnh tốc độ. Kiểm tra phương án dùng giọng thiết bị khi giọng đọc đám mây chưa được cấu hình hoặc không phản hồi.
- **Hạ tầng và kiểm thử.** Kiểm tra cấu hình CDK, định tuyến API, quyền IAM và các hạn mức. Chạy thử với dữ liệu giả lập, sau đó xác thực camera, OCR, giọng tiếng Việt và thao tác cài PWA trên điện thoại thật.

#### Yêu cầu kỹ thuật

- Dùng HTTPS cho môi trường thử trên điện thoại. Kiểm tra quyền camera, khả năng cài PWA và giọng tiếng Việt trên từng trình duyệt mục tiêu.
- Trước khi triển khai production, xác nhận tài khoản và vùng AWS, endpoint chính thức của Open Food Facts, email liên hệ thật trong User-Agent, yêu cầu ghi nguồn và điều khoản sử dụng. Ghi nhận kết quả rà soát nhà cung cấp trước khi triển khai stack. [API Open Food Facts](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- Lưu khóa Google Cloud Text-to-Speech tùy chọn trong secret có sẵn, chỉ cấp quyền đọc cho vai trò Speech. Xác nhận thông báo xuất hiện trước từng thao tác có thể gửi văn bản và kiểm tra phương án dùng giọng thiết bị khi có sẵn.

#### Bằng chứng kiểm thử và tiêu chí nghiệm thu pilot

Kho mã ghi nhận kiểm thử backend, CDK và trình duyệt trên môi trường local. Các bước cần xác thực tiếp gồm kiểm thử trên điện thoại thật, quan sát người tham gia tự đọc nhãn, kiểm tra nhà cung cấp và thu thập dữ liệu tính phí ở mục 6. Dùng môi trường thử nghiệm HTTPS với dữ liệu giả lập cho vòng kiểm tra thiết bị đầu tiên. [Báo cáo kiểm thử local](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/FEATURE_TEST_AUDIT.md) · [Kế hoạch xác thực trên điện thoại và nhãn sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

| Hạng mục nghiệm thu | Bằng chứng cần ghi nhận |
| --- | --- |
| Mã vạch và phương án dự phòng | Trên từng điện thoại mục tiêu, thử quyền camera, nhập tay, mã có dữ liệu, mã chưa có bản ghi và mất kết nối. Ghi thiết bị, trình duyệt, kết quả hoàn thành và lỗi. |
| OCR và khả năng tiếp cận | So sánh chữ nhận dạng với nhãn thật dễ đọc và khó đọc. Thử lần tải đầu, OCR ngoại tuyến sau khi tải, chữ lớn, điều hướng bằng bàn phím hoặc công cụ hỗ trợ và điều khiển giọng Việt. Ghi độ trễ, lỗi cần sửa và mức hỗ trợ. |
| Dữ liệu và mức sẵn sàng vận hành | Kiểm tra nhãn nguồn, mục chưa rõ hoặc mâu thuẫn, lưu cục bộ theo lựa chọn, thông báo giọng đọc và hạn mức. Ghi mức sử dụng tài nguyên, bằng chứng dọn môi trường thử và các quyết định trước khi duyệt vận hành lâu hơn. |

---

### 5. Tiến độ và mốc bàn giao dự kiến

Tiến độ dự kiến gồm sáu giai đoạn trong **12 tuần**. Xác nhận bằng chứng triển khai hoặc kiểm thử trước khi bàn giao từng mốc.

| Thời gian | Mốc bàn giao |
| --- | --- |
| Tuần 1–2 | Chốt đối tượng sử dụng, luồng đọc nhãn và tiêu chí đánh giá khả năng tiếp cận. |
| Tuần 3–4 | Dựng PWA và hoàn thành luồng tra cứu bằng mã nhập tay hoặc camera. |
| Tuần 5–6 | Tích hợp Open Food Facts và hiển thị nguồn, trạng thái dữ liệu theo từng mục. |
| Tuần 7–8 | Hoàn thành luồng ảnh nhãn, xem lại OCR, giọng đọc và phương án xử lý khi tra cứu thiếu dữ liệu. |
| Tuần 9–10 | Kiểm tra triển khai stack AWS thử nghiệm với dữ liệu giả lập, gồm định tuyến, bộ nhớ đệm, hạn mức và nhật ký. |
| Tuần 11–12 | Xác thực trên điện thoại và với người dùng mục tiêu, rà soát điều kiện vận hành production và bàn giao hướng dẫn. |

Ghi ngày chạy thử thực tế và kỳ theo dõi chi phí khi bắt đầu pilot.

---

### 6. Ước tính ngân sách

#### Chi phí hạ tầng theo tháng

Bảng dưới đây là dự toán tham khảo của dự án AGREEME trước đây. Dự toán của LabelVoice nằm ở mục **Đơn giá và cách tính chi tiết** bên dưới.

| Dịch vụ | Chi phí tháng (USD) | Chi phí 12 tháng (USD) |
| --- | ---: | ---: |
| Amazon S3 | 1,80 | 21,60 |
| Amazon API Gateway | 0,05 | 0,60 |
| Amazon DynamoDB | 4,02 | 48,24 |
| AWS Secrets Manager | 1,08 | 12,96 |
| Amazon Route 53 | 2,04 | 24,48 |
| Amazon Cognito | 1,00 | 12,00 |
| AWS Amplify | 16,25 | 195,00 |
| Amazon CloudWatch | 0,53 | 6,36 |
| Amazon Bedrock | 1,13 | 13,56 |
| Amazon Lambda | 0,01 | 0,12 |
| **Tổng cộng** | **27,91 USD/tháng** | **334,92 USD/12 tháng** |

[Dự toán AGREEME trên AWS Pricing Calculator](https://calculator.aws/#/estimate?id=6af211cf355aa8c5fdea086c5c93f422e7345f19)

#### Biện pháp tối ưu chi phí

- **OCR và giọng đọc trên thiết bị.** Chạy Tesseract trong trình duyệt và sử dụng giọng đọc của thiết bị khi có sẵn. Tính riêng chi phí giọng Google Cloud tùy chọn.
- **Bộ nhớ đệm.** Lưu kết quả tìm thấy và không tìm thấy trong DynamoDB để giảm số lần gọi nguồn dữ liệu. Service worker lưu giao diện PWA và tài nguyên OCR đã tải để giảm lưu lượng tải lại.
- **Giới hạn sử dụng.** Dùng DynamoDB theo nhu cầu và Lambda ARM64, đồng thời áp dụng giới hạn tốc độ API, số lượt Lambda chạy đồng thời và hạn mức trong ứng dụng.
- **Lưu nhật ký và dọn môi trường thử nghiệm.** Giữ nhật ký production trong 14 ngày. Kiểm tra stack thử nghiệm và gói triển khai trong S3 đã được xóa sau khi thử trên điện thoại.

#### Kiểm soát ngân sách

- **Theo dõi.** Phân công người theo dõi hóa đơn. Cấu hình cảnh báo chi phí thực tế và dự báo qua AWS Budgets, đối chiếu mức sử dụng qua Cost Explorer hoặc dữ liệu thanh toán xuất ra. Theo dõi riêng hóa đơn Google Cloud nếu bật giọng đọc đám mây. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- **Duyệt dự toán.** Dùng số liệu thử nghiệm để ước tính ba mức tải thấp, dự kiến và cao. Cộng phí production và thử nghiệm trên AWS, kiểm tra hạn mức, credit, phí hỗ trợ và thuế áp dụng, sau đó cộng phần Google Cloud và chi phí thực hiện đã được duyệt để tính tổng dự án.

<details>
<summary>Đơn giá và cách tính chi tiết</summary>

Các đơn giá công khai dưới đây tính bằng USD tại **Asia Pacific (Singapore), `ap-southeast-1`**, vùng mặc định của CDK, đối chiếu ngày **29/11/2026**. [AWS Pricing Calculator](https://calculator.aws/)

##### Chi phí production

| Hạng mục | Đơn giá công khai tại Singapore | Khối lượng cần xác định |
| --- | --- | --- |
| API Gateway HTTP API | 1,25 USD/triệu đơn vị yêu cầu tính phí ở bậc đầu | Tính lưu lượng tải trang, tài nguyên tĩnh, health check, tra cứu và giọng nói. Dùng đơn vị yêu cầu tính phí cho dự toán và theo dõi riêng số byte phản hồi để tính lưu lượng ra Internet. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonApiGateway/current/ap-southeast-1/index.json) |
| AWS Lambda ARM64 | 0,20 USD/triệu lượt gọi và 0,0000133334 USD/GB-giây ở bậc tính toán đầu | Site, Product và Speech đều dùng 256 MiB. Với từng hàm, nhân số lượt gọi với thời gian chạy trung bình được tính phí (giây) và 0,25 GB, rồi cộng GB-giây của ba hàm. Reserved concurrency giới hạn số lượt chạy đồng thời. Stack không cấu hình provisioned concurrency. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/ap-southeast-1/index.json) |
| DynamoDB Standard theo nhu cầu | 0,1425 USD/triệu đơn vị đọc (RRU), 0,71 USD/triệu đơn vị ghi (WRU), 0,285 USD/GB-tháng ở bậc lưu trữ tính phí | Tính dữ liệu đệm khi tìm thấy và không tìm thấy sản phẩm, bộ đếm tra cứu và giọng nói, cùng khóa GTIN. Số đơn vị đọc phụ thuộc kích thước và chế độ nhất quán. Khi ghi còn có cập nhật bộ đếm, khóa và ghi cache. Cần đo đơn vị tiêu thụ khi trúng cache, trượt cache, bị giới hạn hoặc điều kiện ghi thất bại. Xác nhận hạn mức lưu trữ miễn phí còn áp dụng cho tài khoản. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonDynamoDB/current/ap-southeast-1/index.json) |
| CloudWatch Logs | 0,70 USD/GB nhật ký Standard tiếp nhận ở bậc đầu áp dụng và 0,03 USD/GB-tháng lưu trữ | Theo dõi dung lượng tiếp nhận và lưu trữ ở một nhóm log API và ba nhóm log Lambda. Production giữ log 14 ngày. Tính thêm dung lượng truy vấn Logs Insights ở mức 0,007 USD/GB quét nếu sử dụng, cùng chi phí cảnh báo, chỉ số tùy chỉnh hoặc dashboard nếu bổ sung. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/ap-southeast-1/index.json) |
| Lưu lượng ra Internet | 0,12 USD/GB ở bậc tính phí đầu tại Singapore sau hạn mức miễn phí dùng chung nếu áp dụng | Đo riêng lần tải đầu và các lần dùng cache. Site Lambda trả PWA, bộ OCR và mô hình tiếng Việt qua API Gateway. Cộng cả phản hồi JSON và MP3 nếu bật giọng đọc đám mây. Dùng dung lượng truyền thực tế và kiểm tra hạn mức còn lại của tài khoản trước khi tính số GB chịu phí. [Giá API Gateway](https://aws.amazon.com/api-gateway/pricing/#Additional_Charges) · [Bảng giá truyền dữ liệu AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/ap-southeast-1/index.json) |
| S3 cho gói triển khai | Standard từ 0,025 USD/GB-tháng. PUT/COPY/POST/LIST giá 0,005 USD/1.000 lượt, GET và hầu hết yêu cầu khác giá 0,0004 USD/1.000 lượt. | Tính phần lưu gói mã qua CDK bootstrap, lượt tải gói lên/xuống và các bản ZIP còn giữ. Phân bổ phần sử dụng nếu bucket bootstrap dùng chung. Ảnh nhãn được xử lý trên trình duyệt. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ap-southeast-1/index.json) · [CDK bootstrap](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) |
| IAM, AWS CDK và CloudFormation | Không có phí dịch vụ riêng cho vai trò thực thi, công cụ CDK và việc CloudFormation dùng các loại tài nguyên AWS gốc trong các stack này | Tính chi phí tài nguyên được tạo và gói triển khai ở từng dòng tương ứng. [IAM](https://aws.amazon.com/iam/faqs/) · [Giá CloudFormation](https://aws.amazon.com/cloudformation/pricing/) |

**Ví dụ tính được từ giả định trong repo.** Dùng kịch bản minh họa 100.000 yêu cầu/tháng và thời gian chạy Lambda trung bình được tính phí là 250 ms. Ví dụ coi đây là 100.000 đơn vị HTTP API tính phí, mỗi yêu cầu gọi Lambda một lần. Ở cấu hình 256 MiB, tổng thời lượng quy đổi là 6.250 GB-giây. Phí yêu cầu API Gateway là 0,125 USD, phí lượt gọi Lambda là 0,020 USD và phí thực thi Lambda khoảng 0,0833 USD. Cộng ba khoản được **khoảng 0,23 USD/tháng hoặc 0,69 USD cho ba tháng giống nhau** trước khi áp dụng hạn mức miễn phí, credit và thuế. Đây là tổng riêng của yêu cầu và tính toán. Cần đo DynamoDB, CloudWatch, lưu lượng ra và gói triển khai trước khi chốt tổng production. Kịch bản Lambda 128 MiB trong repo thuộc cấu hình trước khi production tách ba hàm. [Giả định đầu vào](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/finops/ASSUMPTIONS.md)

Trong lần chạy Site handler trên máy với gzip, bộ OCR và mô hình tiếng Việt trả tổng cộng 2.204.518 byte. Ở bậc truyền dữ liệu tính phí đầu tiên, 1.000 lần tải như vậy tốn khoảng 0,25 USD cho riêng hai nội dung phản hồi đó. Dùng số liệu mạng của pilot để tính cả trang, các lần truy cập lặp lại và âm thanh.

##### Giọng đọc tùy chọn và môi trường thử nghiệm

| Hạng mục | Đơn giá và cách tính |
| --- | --- |
| AWS Secrets Manager | Nếu bật giọng đám mây, tính 0,40 USD/secret-tháng và 0,05 USD/10.000 lượt gọi API. Hàm Speech đọc secret có sẵn sau khi yêu cầu qua kiểm tra hạn mức. Tính số lần đọc thực tế và thời gian secret được lưu, kể cả khi secret còn tồn tại mà không có lượt đọc. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/current/ap-southeast-1/index.json) |
| Google Cloud Text-to-Speech | Adapter dùng giọng `vi-VN-Neural2-A`. Tính 16 USD/triệu ký tự chịu phí theo bảng giá Neural2 và xác nhận riêng hạn mức miễn phí của Google. Mã giới hạn 5 lượt/phút, 100 lượt/ngày UTC và 4.500 byte UTF-8/yêu cầu. Đây là giới hạn theo lượt và byte. Google tính phí theo ký tự. Phí Lambda Speech, ghi bộ đếm, đọc secret và truyền âm thanh thuộc các dòng AWS. [Bảng giá Google](https://cloud.google.com/text-to-speech/pricing) · [Adapter giọng đọc](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice/google_tts.py) |
| Thử nghiệm HTTPS ngắn hạn | Tính theo mỗi lần chạy, gồm yêu cầu HTTP, một Lambda ARM64 128 MiB, DynamoDB theo nhu cầu, log API và Lambda, lưu lượng ra và gói ZIP tạm trên S3. Log API giữ 3 ngày và log Lambda giữ 7 ngày. Chế độ kiểm tra bằng điện thoại tự kích hoạt dọn dẹp sau 30 phút. Tính cả thời gian dựng và dọn môi trường, rồi kiểm tra stack, ZIP và bucket đã được xóa. [Stack thử nghiệm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-trial-stack.js) · [Script thử nghiệm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh) |

Tính lưu lượng tải PWA và tài nguyên OCR trong các dòng chi phí AWS. Kiểm tra điều khoản, cách ghi nguồn và hạn mức Open Food Facts trước khi chạy production. Ghi chi phí mua hoặc mượn thiết bị, chi phí mạng và khoản hỗ trợ người tham gia đã duyệt vào ngân sách thực hiện. Dùng lưu lượng đo theo từng tháng để dự báo dài hạn.

</details>

---

### 7. Đánh giá rủi ro

| Rủi ro | Biện pháp giảm thiểu |
| --- | --- |
| Ảnh mờ, phản sáng hoặc nhãn cong làm OCR đọc sai. | Cho phép chọn lại vùng chữ, chụp lại hoặc chỉnh văn bản. Giữ trạng thái chưa xác minh cho nội dung OCR. |
| Open Food Facts thiếu dữ liệu hoặc có khác biệt với bao bì. | Hiển thị nguồn và trạng thái theo từng mục. Đánh dấu dữ liệu chưa rõ hoặc mâu thuẫn, đồng thời cho phép đọc trực tiếp từ ảnh nhãn để người dùng đối chiếu. |
| Trình duyệt không cấp quyền camera hoặc thiếu giọng tiếng Việt. | Duy trì nhập mã thủ công và hiển thị chữ lớn. Kiểm tra camera và giọng đọc trên thiết bị thật, đồng thời cho người dùng lựa chọn giọng đám mây khi dịch vụ đã được cấu hình. |
| Dịch vụ bên ngoài chậm, gián đoạn hoặc vượt hạn mức. | Dùng bộ nhớ đệm, giới hạn yêu cầu và theo dõi lỗi qua CloudWatch. Khi tra cứu không khả dụng, hướng người dùng tới luồng đọc ảnh nhãn. |
| Văn bản được gửi ra ngoài khi dùng giọng đám mây. | Xử lý ảnh trên thiết bị. Thông báo ngay tại nút nghe và chỉ gửi phần văn bản cần đọc. Giữ khóa API ở phía máy chủ. |
| Lưu lượng đột biến, tải tài nguyên lặp lại hoặc dùng giọng đám mây làm tăng chi phí. | Theo dõi đơn vị tính phí theo tuyến và nhà cung cấp, duy trì giới hạn yêu cầu và phân công người xử lý cảnh báo, kể cả tắt giọng tùy chọn khi cần. |
| Hạn chế tương thích thiết bị hoặc độ bao phủ nhãn ảnh hưởng triển khai. | Thử trên các mẫu Android và iOS cụ thể với bao bì thật và người dùng mục tiêu. Ghi nhận mức hoàn thành, lỗi và mức hỗ trợ trước khi kết luận về khả năng tiếp cận hoặc độ bao phủ. |

---

### 8. Kết quả kỳ vọng

- **Đối với người dùng.** Pilot đánh giá người lớn tuổi và người gặp khó khăn khi đọc chữ nhỏ có thể tự tra cứu, đọc bằng chữ lớn, nghe bằng tiếng Việt và nhận biết khi nào cần đối chiếu bao bì hay không.
- **Đối với hệ thống.** PWA hỗ trợ cả mã vạch và OCR tiếng Việt, với luồng thay thế khi nguồn trực tuyến thiếu dữ liệu. Hạ tầng AWS được định nghĩa bằng CDK, có cấu hình production và thử nghiệm riêng cùng cơ chế phân quyền, hạn mức và nhật ký để phục vụ vận hành.
- **Đối với bước xác thực.** Hoàn tất kiểm thử trên điện thoại thật và thử nghiệm với người dùng mục tiêu. Ghi nhận khả năng hoàn thành tác vụ, chất lượng nhận dạng và độ dễ nghe trước khi đánh giá mức độ sẵn sàng đưa vào sử dụng.

#### Tài liệu kỹ thuật

- [Mã nguồn và hướng dẫn triển khai LabelVoice](https://github.com/nhanhqq/LabelVoice)
- [Phạm vi chức năng của PWA](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [Danh mục dịch vụ AWS và vai trò trong kiến trúc](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
- [Kế hoạch xác thực trên điện thoại và nhãn sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

Các liên kết mã nguồn cần quyền truy cập repo LabelVoice.
