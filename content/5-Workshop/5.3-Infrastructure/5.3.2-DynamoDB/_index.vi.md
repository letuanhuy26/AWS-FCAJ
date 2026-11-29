---
title: "DynamoDB, cache và hạn mức"
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

## 1. Cấu trúc bảng

Cả hai stack dùng khóa phân vùng `pk` kiểu String, billing mode `PAY_PER_REQUEST`, mã hóa AWS-managed và thuộc tính TTL `expiresAt`. Mỗi môi trường có bảng riêng. Tên bảng thực tế nằm trong output `DataTableName` của trial hoặc `ProductionCacheTableName` của production.

| Nhóm bản ghi | Dạng khóa | Ý nghĩa |
| --- | --- | --- |
| Sản phẩm | `product#GTIN` | Payload sản phẩm hoặc kết quả không tìm thấy |
| Quota tra cứu | `quota#lookup#day#YYYYMMDD` | Tổng lượt tra cứu hợp lệ theo ngày UTC |
| Quota OFF | `quota#off#minute#...`, `quota#off#day#...` | Hạn mức gọi nguồn bên ngoài |
| Khóa xử lý | `lock#off#GTIN` | Hạn chế nhiều Lambda đồng thời gọi cùng sản phẩm |
| Quota speech | `quota#speech#minute#...`, `quota#speech#day#...` | Theo dõi yêu cầu Google TTS |

Các counter được cập nhật có điều kiện trong DynamoDB. Hạn mức vẫn được chia sẻ khi có nhiều Lambda instance.

## 2. Giá trị mặc định production

| Cấu hình | Giá trị trong repo |
| --- | --- |
| Lookup hợp lệ | 100 lượt/ngày, chỉnh qua `LABELVOICE_DAILY_LOOKUP_LIMIT` |
| Đọc OFF chưa có cache | 10 lượt/phút và 25 lượt/ngày |
| Cache tìm thấy | 7 ngày |
| Cache OFF xác nhận không tìm thấy | 6 giờ |
| Lease khóa GTIN | 8 giây |
| Google speech | 5 lượt/phút và 100 lượt/ngày |
| Độ dài văn bản speech | Tối đa 4.500 byte UTF-8 |

Mỗi lookup hợp lệ có thể tiêu thụ quota lookup kể cả khi cache có kết quả. Đọc cache giúp giảm số lần gọi OFF. Với quota theo ngày, mốc reset dùng UTC.

TTL giúp DynamoDB dọn bản ghi đã hết hạn sau đó. Handler vẫn kiểm tra thời gian hết hạn khi đọc để tránh dùng cache cũ. Thời điểm xóa vật lý có thể trễ hơn thời điểm hết hạn. [Tài liệu DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)

## 3. Xem dữ liệu trial

Trong phiên `phone` ở phần 5.5.1, lấy tên bảng.

```bash
LV_TRIAL_TABLE=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='DataTableName'].OutputValue | [0]" --output text)
aws dynamodb describe-table --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query 'Table.{Name:TableName,Keys:KeySchema,Billing:BillingModeSummary.BillingMode}'
aws dynamodb describe-time-to-live --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Mở DynamoDB Console, chọn bảng, vào **Explore table items** và xem `product#000000000000`. Script đã seed fixture trước smoke test. Sau yêu cầu tra cứu, có thể xem counter quota của ngày hiện tại. Trial tắt OFF nên không tạo được bằng chứng cache OFF thật từ phiên này.

> **Ảnh cần bổ sung LV-06**  
> Chụp khóa `pk`, cấu hình TTL `expiresAt` và item fixture/quota trong bảng trial. Gợi ý tệp `5-3-dynamodb-items.png`.

## 4. Kiểm tra hành vi bằng test

Từ thư mục gốc repo trong PowerShell.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_aws_web_handler.py" -v
py -3 -m unittest discover -s backend/tests -p "test_split_handlers.py" -v
```

Đọc các ca cache hit/miss, hạn mức và khóa đồng thời trong file test. Với môi trường thật, tránh lặp nhiều request chỉ để làm đầy quota. Ghi lại HTTP status và `Retry-After` khi có lỗi.

**Checkpoint** là giải thích được cache hit, cache miss, 202 chờ xử lý và 429 giới hạn yêu cầu, đồng thời xác định đúng bảng của môi trường.
