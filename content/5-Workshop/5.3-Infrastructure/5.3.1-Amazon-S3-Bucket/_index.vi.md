---
title: "Đóng gói mã và S3 tạm"
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

## 1. Vai trò của S3 trong trial

Script `scripts/aws_trial.sh` tạo một bucket riêng cho mỗi lượt chạy, dạng `labelvoice-trial-ACCOUNT-SUFFIX`. Bucket chứa object `labelvoice-trial-lambda.zip`. Gói ZIP gồm thư mục Python `labelvoice/` và các tệp web, bao gồm thư viện OCR.

Tên package và thư mục bên trong quyết định Python có import được handler `labelvoice.aws_web_handler.handler` hay không. Script bỏ các file `__pycache__` và `.pyc`.

## 2. Theo dõi các bước script thực hiện

Đọc hàm `deploy_trial` trong `scripts/aws_trial.sh` theo thứ tự sau.

1. Xác định account bằng STS và tạo hậu tố ngẫu nhiên cho bucket.
2. Tạo bucket trong region đã chọn.
3. Bật đầy đủ bốn thiết lập Block Public Access và mã hóa AES256.
4. Đóng thư mục `backend/src/labelvoice` thành ZIP.
5. Upload object với server-side encryption.
6. Truyền tên bucket và key qua `LV_LAMBDA_ASSET_BUCKET`, `LV_LAMBDA_ASSET_KEY`.
7. Synth stack trial, tạo change set rồi triển khai Lambda dùng `Code.fromBucket`.

Trong bài thực hành, chạy các bước này thông qua script ở phần 5.5.1. Giữ terminal `phone` mở để có thời gian xem bucket trên Console.

## 3. Kiểm tra bucket khi trial còn hoạt động

Tìm đúng bucket trong S3 Console và xem các thẻ **Permissions**, **Properties** và **Objects**. Trong terminal Git Bash thứ hai, dùng cùng profile và tên bucket được in ở terminal chạy thử.

```bash
read -r -p "Temporary bucket name: " LV_TRIAL_BUCKET
aws s3api get-public-access-block --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api get-bucket-encryption --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api head-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE"
```

Kiểm tra kích thước object lớn hơn 0 và `ServerSideEncryption=AES256`. Chép lại chính xác bucket vào ghi chú cleanup nếu cần khôi phục sau một phiên bị ngắt.

> **Ảnh cần bổ sung LV-05**  
> Chụp Objects có ZIP, cùng Permissions thể hiện Block Public Access. Có thể dùng hai ảnh `5-3-s3-package.png` và `5-3-s3-permissions.png`.

## 4. Vòng đời gói mã

Khi trial kết thúc bình thường, trap cleanup xóa stack, object ZIP và bucket tạm. Nếu script bị tắt đột ngột, cần kiểm tra cả stack và bucket theo bài 5.6. Lệnh `destroy` của script chỉ dọn stack, còn bucket tạm từ lượt cũ cần được kiểm tra riêng.

Ở production, `Code.fromAsset` và các tài nguyên CDK bootstrap được dùng để xuất bản gói mã.

## Checkpoint và xử lý lỗi

| Hiện tượng | Kiểm tra |
| --- | --- |
| Thiếu biến asset bucket/key khi synth | Dùng script trial để có giá trị thật hoặc khối synth minh họa ở 5.3 |
| Lambda báo không import được module | ZIP phải chứa `labelvoice/` ngay ở cấp đầu và đúng tên handler |
| Upload thất bại | Danh tính STS, region bucket và quyền S3 của profile |
| Bucket vẫn còn sau thử nghiệm | Đọc kết quả cleanup, kiểm tra object còn lại và làm bài 5.6 |

[Script đóng gói và triển khai trial](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
