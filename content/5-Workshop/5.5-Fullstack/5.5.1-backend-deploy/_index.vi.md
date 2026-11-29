---
title: "Triển khai AWS trial"
weight: 1
chapter: false
pre: " <b> 5.5.1 </b> "
---

## 1. Kiểm tra điều kiện đầu vào

Mở Git Bash tại thư mục gốc LabelVoice. Đảm bảo đã cài dependency CDK ở bài 5.2. Chọn profile và region cho phiên thử.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
export LV_BUILD_TRIAL_STACK=true
export LV_BUILD_PRODUCTION_STACK=false
aws sts get-caller-identity --profile "$AWS_PROFILE"
node --version
jq --version
curl --version
```

Trên Windows, đặt đường dẫn trình duyệt Chromium có sẵn bằng đường dẫn Git Bash. Ví dụ dưới đây dùng Edge, hãy đổi theo vị trí cài thực tế.

```bash
export LV_BROWSER_BIN="$(cygpath -m '/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe')"
test -x "$LV_BROWSER_BIN" && echo "Browser path ready"
bash scripts/aws_trial.sh status
```

Nếu Node chưa có trong PATH của Git Bash, đặt `LV_NODE_DIR` tới thư mục chứa `node.exe`. Nếu `LabelVoiceTrial` đã tồn tại, kiểm tra nguồn gốc và trạng thái ở bài 5.6 trước lượt mới. Script sẽ dừng khi stack cùng tên vẫn còn.

## 2. Chạy smoke tự động

```bash
bash scripts/aws_trial.sh trial
```

Script xác định tài khoản AWS, tạo bucket S3 riêng tư để lưu gói mã, tạo template và đối chiếu change set kiểu CREATE với danh sách 18 tài nguyên được phép. Sau đó script triển khai stack, nạp dữ liệu mẫu, chạy kiểm tra HTTP và trình duyệt rồi dọn tài nguyên qua cơ chế xử lý khi thoát. Tài nguyên có thể phát sinh phí trong thời gian tồn tại.

| Kiểm tra tự động | Kỳ vọng |
| --- | --- |
| `/`, `/styles.css`, `/app.js` | HTTP 200 và marker của đúng asset |
| `/v1/health` | `mode=aws-synthetic-trial` |
| `/v1/products/000000000000` | HTTP 200, `synthetic_fixture` |
| `/v1/products/123` | HTTP 400, `INVALID_GTIN` |
| `/v1/products/4006381333931` | HTTP 404, `LOCAL_DEMO_NOT_FOUND` |
| Trang chính | Có Content-Security-Policy mong đợi |
| Kết thúc | In xác nhận xóa stack và bucket tạm |

Script trả mã lỗi nếu bước kiểm tra hoặc dọn tài nguyên thất bại.

> **Ảnh cần bổ sung LV-16**  
> Chụp terminal có các dòng PASS và kết quả cleanup. Gợi ý tệp `5-5-trial-smoke.png`.

## 3. Giữ endpoint để thử trực tiếp

Chạy từ terminal tương tác.

```bash
bash scripts/aws_trial.sh phone
```

Sau khi smoke đạt, script in URL HTTPS và chờ. Mở URL trên điện thoại để đọc fixture, thử camera, OCR và cài PWA. Đây cũng là thời gian chụp S3, DynamoDB, Lambda, API Gateway và CloudFormation ở các bài trước.

Cửa sổ thử kết thúc khi nhấn Enter, Ctrl+C hoặc sau 30 phút. Giữ cửa sổ terminal mở trong lúc thử. Trial dùng fixture tổng hợp và tắt OFF/Google TTS. Dùng nhãn thử hoặc ảnh mẫu cho các thao tác camera/OCR.

> **Ảnh cần bổ sung LV-17**  
> Chụp CloudFormation `CREATE_COMPLETE`, tab Outputs có API URL và trang đang mở trên điện thoại. Gợi ý tệp `5-5-trial-outputs.png` và `5-5-phone-preview.png`.

## 4. Kiểm tra từ terminal thứ hai

Trong Git Bash thứ hai, chọn lại profile/region như bước 1, rồi lấy endpoint.

```bash
LV_TRIAL_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue | [0]" --output text)
curl -i "$LV_TRIAL_URL/v1/health"
curl -i "$LV_TRIAL_URL/v1/products/000000000000"
```

Sau khi xong, quay lại terminal `phone`, nhấn Enter và kiểm tra hai thông báo dọn tài nguyên.

## 5. Chẩn đoán khi lỗi

| Hiện tượng | Bước kiểm tra |
| --- | --- |
| Thiếu Chromium, jq hoặc Node | Sửa PATH hoặc `LV_BROWSER_BIN`, chạy lại prerequisite |
| STS lỗi | Làm mới phiên đăng nhập của profile |
| Change set không khớp allowlist | So sánh commit/script/template, xem resource bị lệch trong output |
| Stack tạo thất bại | Xem Events và thông báo resource FAILED trước cleanup |
| Smoke thất bại | Đọc body HTTP, log Lambda và báo cáo browser in ở terminal |
| Không xác nhận được cleanup | Thực hiện bài 5.6 trước khi chạy tiếp |

**Checkpoint** là ghi lại kết quả smoke, kết quả điện thoại nếu đã thử và bằng chứng tài nguyên tạm đã dọn.

[Script trial đang áp dụng](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
