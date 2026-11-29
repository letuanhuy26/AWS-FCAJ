---
title: "Hạ tầng CDK và dữ liệu"
weight: 3
chapter: false
pre: " <b> 5.3 </b> "
---

## Mục tiêu

Đối chiếu cấu hình hạ tầng trước khi triển khai. Trong LabelVoice, CDK tạo template CloudFormation, sau đó CloudFormation tạo và quản lý tài nguyên. Hai file stack định nghĩa cấu hình trial và production riêng.

## 1. Đọc các file hạ tầng

| File | Nội dung cần tìm |
| --- | --- |
| `infra/cdk/bin/labelvoice.js` | Account, region, biến bật stack và kiểm tra tài khoản production |
| `infra/cdk/lib/labelvoice-trial-stack.js` | TrialData, TrialHandler, HTTP API và log |
| `infra/cdk/lib/labelvoice-production-stack.js` | ProductionCache, ba Lambda, route và quota |
| `infra/cdk/test/production.test.js` | Kiểm tra template và quyền của từng handler |
| `scripts/aws_trial.sh` | Đóng ZIP, S3, change set, smoke và cleanup |

## 2. So sánh cấu hình

| Thuộc tính | Trial | Production |
| --- | --- | --- |
| Stack | `LabelVoiceTrial` | `LabelVoiceProduction` |
| Lambda | Một `LabelVoiceTrialHandler` | Site, Product và Speech riêng |
| Nguồn sản phẩm | Fixture giả lập | Open Food Facts được cấu hình |
| DynamoDB | TrialData, on-demand, TTL | ProductionCache, on-demand, TTL |
| Khi xóa stack | Bảng/log theo `DESTROY` | Bảng/log theo `RETAIN` |
| Bảo vệ dữ liệu | Tài nguyên dùng ngắn hạn | Bảng có deletion protection, stack có termination protection |
| Triển khai mã | ZIP trong S3 tạm do script tạo | Asset do CDK đóng gói và xuất bản |
| Vòng đời | Tự dọn cuối lượt chạy | Vận hành đến khi chủ động ngừng |

## 3. Kiểm tra cấu hình mà chưa triển khai

Trong Git Bash, từ thư mục gốc repo đã cài dependency.

```bash
(cd infra/cdk && npm test)
```

Để học cách synth trial, dùng giá trị minh họa chỉ cho thao tác tổng hợp template.

```bash
(
  export CDK_DEFAULT_ACCOUNT=111111111111
  export LV_AWS_REGION=ap-southeast-1
  export LV_BUILD_TRIAL_STACK=true
  export LV_BUILD_PRODUCTION_STACK=false
  export LV_LAMBDA_ASSET_BUCKET=labelvoice-template-example
  export LV_LAMBDA_ASSET_KEY=labelvoice-trial-lambda.zip
  cd infra/cdk
  npx cdk synth LabelVoiceTrial --strict --quiet
)
```

Mở `infra/cdk/cdk.out/LabelVoiceTrial.template.json`. Account và bucket trong khối này là dữ liệu minh họa để đọc template. Ở lượt triển khai thực tế, script trial tự đặt account và bucket thật.

> **Ảnh cần bổ sung LV-04**  
> Chụp template được synth, có các loại tài nguyên Lambda, DynamoDB và API Gateway. Gợi ý tệp `5-3-cdk-template.png`.

## 4. Kiểm tra trên Console sau khi trial chạy

Trong phiên thử trên điện thoại ở bài 5.5.1, mở **CloudFormation → LabelVoiceTrial** và xem **Resources**, **Outputs** và **Events**. Ghi lại URL của API, tên bảng thực tế và tên bucket tạm. CloudFormation tạo tên tài nguyên vật lý từ các construct của CDK.

Tiếp tục với [gói mã và S3](5.3.1-Amazon-S3-Bucket/), sau đó [DynamoDB và quota](5.3.2-DynamoDB/).

[Tham khảo AWS CDK CLI](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)
