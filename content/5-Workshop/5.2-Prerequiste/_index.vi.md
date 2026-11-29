---
title: "Chuẩn bị và chạy local"
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

## 1. Chuẩn bị công cụ

| Công cụ | Mục đích | Lệnh kiểm tra |
| --- | --- | --- |
| Git và Git Bash trên Windows | Clone repo và chạy script Bash | `git --version` |
| Python 3 | Server và kiểm thử backend | `py -3 --version` hoặc `python3 --version` |
| Node.js 22 trở lên và npm | CDK và smoke test trình duyệt | `node --version`, `npm --version` |
| AWS CLI v2 | Làm việc với tài khoản đích | `aws --version` |
| jq và curl trong Git Bash | Script trial đọc JSON và gọi HTTPS | `jq --version`, `curl --version` |
| Chromium, Chrome hoặc Edge | Thử giao diện và headless smoke | Ghi lại phiên bản trình duyệt |

Cài các công cụ từ nguồn chính thức. Trong repo, `infra/cdk/package-lock.json` ghim các gói CDK. Python Lambda hiện dùng runtime 3.14, ARM64. Ghi lại phiên bản Python local khi nộp kết quả.

## 2. Sao chép mã nguồn

Chạy trong PowerShell tại thư mục bạn muốn chứa mã nguồn.

```powershell
git clone https://github.com/nhanhqq/LabelVoice.git
Set-Location LabelVoice
git rev-parse HEAD
Get-ChildItem
```

Các thư mục chính gồm `backend/src/labelvoice/` chứa các handler Python, thư mục con `web/` chứa PWA, cùng với `backend/tests/`, `infra/cdk/`, `scripts/` và `docs/`.

> **Ảnh cần bổ sung LV-02**  
> Chụp terminal hiển thị commit và các thư mục trong repo. Gợi ý tệp `5-2-repository.png`.

## 3. Chạy website local

Từ thư mục gốc LabelVoice, dùng một trong hai terminal sau. Các provider được tắt rõ ràng cho lượt chạy đầu.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "false"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "false"
py -3 -m labelvoice.server
```

Hoặc trong Git Bash.

```bash
LABELVOICE_OFF_ENABLED=false LABELVOICE_GOOGLE_TTS_ENABLED=false \
PYTHONPATH=backend/src python3 -m labelvoice.server
```

Mở `http://127.0.0.1:8080/`. Terminal phải báo server đang lắng nghe. Giữ terminal này mở và dùng terminal thứ hai để chạy các bước tiếp theo. Nếu cổng 8080 bận, đặt `LABELVOICE_PORT=8081` trong môi trường rồi khởi động lại, đồng thời đổi URL kiểm tra.

## 4. Kiểm tra health và fixture

Trong terminal PowerShell thứ hai, từ thư mục gốc repo.

```powershell
Invoke-RestMethod http://127.0.0.1:8080/v1/health
$product = Invoke-RestMethod http://127.0.0.1:8080/v1/products/000000000000
$product | ConvertTo-Json -Depth 10
curl.exe -i http://127.0.0.1:8080/v1/products/123
curl.exe -i http://127.0.0.1:8080/v1/products/4006381333931
```

Kết quả cần đối chiếu lần lượt là health có `mode=local-fixtures`, fixture có `data_mode=synthetic_fixture`, mã `123` trả 400 và mã hợp lệ chưa có trong catalogue trả 404. Với OFF tắt, phản hồi 404 dùng `LOCAL_DEMO_NOT_FOUND`.

Nhập `000000000000` trên giao diện. Tên sản phẩm phải thể hiện đây là bản minh họa. Các mục thành phần, dị ứng và dinh dưỡng thiếu dữ liệu vẫn giữ trạng thái tương ứng trong API.

> **Ảnh cần bổ sung LV-03**  
> Chụp giao diện fixture kèm nhãn TEST ONLY và terminal health. Gợi ý tệp `5-2-local-home.png`.

## 5. Chạy các kiểm tra local

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -v
py -3 -m unittest discover -s scripts/finops -p "test_*.py" -v
py -3 scripts/smoke_local.py
```

Lưu số lượng ca đạt và lỗi thực tế. Bộ browser review đầy đủ có thêm yêu cầu OFF local và trình duyệt, được mô tả ở phần 5.5.

## 6. Chuẩn bị AWS cho những bài triển khai

Trong Git Bash, chọn profile đã được cấp quyền cho dự án, xác thực theo phương thức của tài khoản và kiểm tra danh tính.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
(cd infra/cdk && npm ci && npm test)
```

Nếu profile dùng IAM Identity Center, hoàn tất phiên đăng nhập SSO trước khi gọi STS. Điền tên profile thực tế của bạn thay cho tên ví dụ. Các bước AWS sau tạo tài nguyên có tính phí.

**Checkpoint** là website local, ba ca API và các lệnh kiểm tra chạy thành công, cùng profile/region đã xác định cho trial.

[Hướng dẫn chính thức của repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
