---
title: "Dọn tài nguyên và xác nhận"
weight: 6
chapter: false
pre: " <b> 5.6 </b> "
---

## 1. Kết thúc lượt trial bình thường

Với `trial`, script tự chạy cleanup sau smoke. Với `phone`, nhấn Enter ở terminal đang chờ. Đối chiếu hai thông báo xác nhận xóa `LabelVoiceTrial` và bucket S3 tạm.

Ghi lại tên bảng và bucket trước khi kết thúc nếu cần bằng chứng Console. Trial stack dùng chính sách `DESTROY` cho bảng và log. Bucket staging do script quản lý ngoài stack.

## 2. Kiểm tra sau khi script kết thúc

Trong Git Bash từ gốc LabelVoice, dùng đúng profile/region của lượt thử.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
bash scripts/aws_trial.sh status
aws cloudformation describe-stacks --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Khi stack đã xóa, lệnh describe-stacks có thể báo stack không tồn tại. Lệnh `status` tự ẩn lỗi đọc, nên kiểm tra thêm danh tính STS và lệnh CLI trực tiếp khi output trống.

Kiểm tra S3 Console để xác nhận bucket đúng tên đã biến mất. Nếu có tên bảng trial đã ghi lại, dùng DynamoDB Console để xác nhận bảng đã được dọn.

> **Ảnh cần bổ sung LV-23**  
> Chụp kết quả cleanup trong terminal và Console sau khi lọc theo tên tài nguyên của lượt thử. Gợi ý tệp `5-6-trial-cleanup.png`.

## 3. Khôi phục khi phiên bị gián đoạn

Trước khi dọn, xem stack để xác định đúng tài nguyên của lượt trial.

```bash
aws sts get-caller-identity --profile "$AWS_PROFILE"
aws cloudformation describe-stack-resources --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
bash scripts/aws_trial.sh destroy
```

Lệnh `destroy` đợi stack xóa xong. Nếu `DELETE_FAILED`, đọc Events, kiểm tra resource lỗi và xử lý quyền/phụ thuộc rồi thực hiện lại.

Bucket tạm của lượt trước cần được kiểm tra riêng. Điền chính xác tên bucket đã ghi trong lượt trial, xem object trước khi xóa gói mã tạm và bucket.

```bash
read -r -p "Exact temporary trial bucket to remove: " LV_TRIAL_BUCKET
aws s3api list-objects-v2 --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-bucket --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Xác nhận bucket thuộc đúng lượt trial qua tên, nội dung và ghi chú triển khai trước khi chạy delete. Nếu còn object khác, kiểm tra nguồn gốc để quyết định dọn tiếp. Kết quả xóa stack và bucket phải được xác nhận riêng.

## 4. Ngừng production khi kết thúc sử dụng

Production có termination protection, bảng có deletion protection, bảng/log dùng `RETAIN`. Trước khi ngừng, lưu tên bảng, log group, endpoint và kết quả cần giữ. Thực hiện phần này khi chủ dự án quyết định ngừng môi trường.

Dùng production profile và region đã đặt ở bài 5.5.2.

```bash
aws cloudformation list-stack-resources --stack-name LabelVoiceProduction \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws cloudformation update-termination-protection --no-enable-termination-protection \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
(
  cd infra/cdk
  npx cdk destroy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Giữ cấu hình synth production từ bài 5.5.2 khi dùng CDK destroy, vì ứng dụng CDK kiểm tra account và provider lúc khởi tạo. Đọc danh sách stack trước khi xác nhận.

Sau khi stack xóa, bảng cache và log được giữ lại theo chính sách. Nếu tiếp tục dọn hoàn toàn, chọn đúng bảng trong DynamoDB Console, tắt deletion protection, rồi xóa sau khi xác nhận dữ liệu cần giữ. Chọn các log group LabelVoice đã ghi lại và xóa khi hết nhu cầu lưu.

Secrets Manager chứa secret tham chiếu có vòng đời riêng. Kiểm tra nơi khác đang dùng trước khi lên lịch xóa secret. CDK bootstrap có thể phục vụ các stack khác trong account/region. Rà soát asset và tài nguyên bootstrap theo phạm vi dự án trước khi quyết định gỡ.

CloudFormation có thể hoàn tất xóa stack trong khi tài nguyên `Retain` vẫn tồn tại và tiếp tục phát sinh phí tương ứng. [Tài liệu DeletionPolicy của AWS](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)

> **Ảnh cần bổ sung LV-24**  
> Nếu có ngừng production, chụp trạng thái stack cùng danh sách tài nguyên được giữ/xóa và xác nhận cuối cùng. Gợi ý tệp `5-6-production-retained.png`.

## 5. Kết thúc local và kiểm tra cuối

Dừng server local bằng Ctrl+C. Xóa dữ liệu lịch sử/từ cần chú ý bằng các nút trong app nếu đã bật lưu trên trình duyệt. Khi cần thử PWA từ đầu, gỡ ứng dụng và xóa site data qua cài đặt trình duyệt.

| Hạng mục | Bằng chứng hoàn thành |
| --- | --- |
| Trial stack | Đã xóa hoặc ghi rõ lỗi cần xử lý |
| Trial S3 | Bucket cụ thể đã được kiểm tra và dọn |
| Trial table/log | Đã dọn cùng stack |
| Production nếu có | Ghi rõ tiếp tục vận hành hay đã ngừng |
| Tài nguyên retained | Có danh sách và quyết định lưu/xóa |
| Local/PWA | Server dừng và dữ liệu thử cục bộ được quản lý |

Hoàn tất workshop khi các kết quả thực hành đã được ghi lại và tài nguyên có chủ sở hữu cùng trạng thái vòng đời rõ ràng.
