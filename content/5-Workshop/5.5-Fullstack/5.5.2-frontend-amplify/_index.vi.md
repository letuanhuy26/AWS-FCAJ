---
title: "Triển khai production và PWA"
weight: 2
chapter: false
pre: " <b> 5.5.2 </b> "
---

## 1. Đối chiếu cấu hình production

Production triển khai website qua Site Lambda và API Gateway trên cùng origin với API. Thư mục `backend/src/labelvoice/web/` được đóng gói trong asset Lambda. CDK tạo ba hàm độc lập và bảng cache được bảo vệ.

Chuẩn bị profile có quyền triển khai vào tài khoản dự án, region đích, email liên hệ OFF thực tế và kết quả rà soát sử dụng nguồn. Có thể để cloud speech tắt trong lượt đầu.

## 2. Đặt account và cấu hình nguồn

Trong Git Bash tại thư mục gốc LabelVoice.

```bash
export AWS_PROFILE=labelvoice-production
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
read -r -p "Expected 12-digit production account ID: " LABELVOICE_EXPECTED_AWS_ACCOUNT
export LABELVOICE_EXPECTED_AWS_ACCOUNT
export CDK_DEFAULT_ACCOUNT="$(aws sts get-caller-identity --profile "$AWS_PROFILE" --query Account --output text)"
export CDK_DEFAULT_REGION="$LV_AWS_REGION"
export LV_BUILD_TRIAL_STACK=false
export LV_BUILD_PRODUCTION_STACK=true
export LABELVOICE_OFF_ENABLED=true
read -r -p "Real project contact email: " LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_BASE_URL=https://world.openfoodfacts.org
```

Đối chiếu account vừa in với tài khoản dự định triển khai. Repo kiểm tra chéo profile, account CDK và `LABELVOICE_EXPECTED_AWS_ACCOUNT`.

Sau khi người vận hành đã rà soát điều kiện sử dụng OFF và cách ghi nguồn, đặt biến xác nhận mà repo yêu cầu. Nếu cần cloud speech, đặt ARN theo bài 5.4.3 trước khi synth.

```bash
export LABELVOICE_OFF_PRODUCTION_APPROVED=true
```

## 3. Tổng hợp, xem thay đổi và triển khai

```bash
(
  cd infra/cdk
  npm ci
  npm test
  npx cdk synth LabelVoiceProduction --strict
  npx cdk bootstrap "aws://$CDK_DEFAULT_ACCOUNT/$LV_AWS_REGION" --profile "$AWS_PROFILE"
  npx cdk diff LabelVoiceProduction --profile "$AWS_PROFILE"
  npx cdk deploy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Đọc diff trước khi xác nhận deploy, đặc biệt các thay đổi IAM và thay thế bảng. Bootstrap tạo tài nguyên hỗ trợ CDK trong account/region, dùng cho việc xuất bản asset. Production duy trì tài nguyên sau khi lệnh kết thúc.

> **Ảnh cần bổ sung LV-18**  
> Chụp CDK diff và CloudFormation `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE`, kèm Outputs production. Gợi ý tệp `5-5-production-stack.png`.

## 4. Lấy URL và kiểm tra

Trong cùng Git Bash terminal.

```bash
LV_PRODUCTION_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ProductionWebsiteUrl'].OutputValue | [0]" --output text)
echo "$LV_PRODUCTION_URL"
curl -i "$LV_PRODUCTION_URL/v1/health"
curl --silent --show-error --dump-header - --output /dev/null "$LV_PRODUCTION_URL/"
```

Health dự kiến có `mode=aws-production` và cờ speech theo cấu hình. Mở trang, chọn một mã vạch trên sản phẩm thật, xem nguồn và đối chiếu nội dung trả về. Quan sát Network để xác nhận asset và API cùng endpoint.

Thử nghe một mục. Nếu cloud speech tắt, dùng giọng thiết bị. Nếu bật, kiểm tra phản hồi speech và log Speech Lambda. Với 202/429/503, dùng hướng dẫn xử lý ở phần 5.4.

## 5. Cài PWA

Trên Android với trình duyệt hỗ trợ, dùng **Cài ứng dụng** hoặc **Thêm vào màn hình chính**. Trên iPhone, mở bằng Safari, chọn **Chia sẻ → Thêm vào màn hình chính**.

Sau lần tải đầu, mở lại ứng dụng và kiểm tra cache giao diện, mô hình OCR và thông báo khi tra cứu mất mạng. Các response sản phẩm, health và speech sử dụng mạng. Thực hiện ma trận chi tiết ở bài 5.5.3.

> **Ảnh cần bổ sung LV-19**  
> Chụp thao tác cài PWA, biểu tượng trên màn hình chính và ứng dụng mở độc lập. Gợi ý tệp `5-5-pwa-install.png`.

## 6. Cập nhật phiên bản

Khi sửa giao diện hoặc backend, commit thay đổi, chạy lại test, synth, diff và deploy cùng stack. Đối chiếu asset mới trên Network và reload ứng dụng sau khi service worker nhận phiên bản mới. Ghi commit và thời điểm cập nhật để theo dõi kết quả.

**Checkpoint** là production URL, ba Lambda đúng role/route, lookup có nguồn, speech theo cấu hình và kết quả kiểm tra PWA.

[Hướng dẫn production của repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
