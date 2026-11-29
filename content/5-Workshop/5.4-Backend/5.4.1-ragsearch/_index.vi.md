---
title: "Tra cứu mã vạch và nguồn dữ liệu"
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

## 1. Kiểm tra mã đầu vào

Mở website local. Nhập các mã sau và ghi lại phản hồi.

| Mã | Mục đích | Kết quả local khi OFF tắt |
| --- | --- | --- |
| `000000000000` | Fixture tổng hợp | Hiển thị sản phẩm minh họa |
| `123` | Sai độ dài | Giao diện báo mã không hợp lệ, API trả 400 |
| `4006381333931` | Mã có check digit hợp lệ, ngoài fixture | API trả 404 `LOCAL_DEMO_NOT_FOUND` |

GTIN được giữ dưới dạng chuỗi để giữ số 0 ở đầu. Đầu vào số trần hỗ trợ EAN-8, UPC-A và EAN-13. Với UPC-E, helper cần thông tin symbology để mở rộng sang UPC-A. Quét camera dùng BarcodeDetector và phương án ZXing đã đóng gói.

Thử từ chối quyền camera. Ô nhập tay vẫn giúp tiếp tục tra cứu. Đóng vùng camera hoặc rời trang để kiểm tra camera đã dừng.

> **Ảnh cần bổ sung LV-08**  
> Chụp mã hợp lệ có kết quả và mã sai có thông báo hướng dẫn nhập lại. Gợi ý tệp `5-4-lookup-validation.png`.

## 2. Bật Open Food Facts ở local

Dừng server bằng Ctrl+C. Trong PowerShell từ thư mục gốc repo, đặt email liên hệ thực tế.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "true"
$env:LABELVOICE_OFF_CONTACT_EMAIL = Read-Host "Email lien he cua du an"
$env:LABELVOICE_OFF_BASE_URL = "https://world.openfoodfacts.net"
py -3 -m labelvoice.server
```

Host `.net` là staging mặc định của adapter, phù hợp kiểm tra tích hợp. Để tra catalogue production trong một lượt thử local có chủ ý, đổi biến `LABELVOICE_OFF_BASE_URL` thành `https://world.openfoodfacts.org` sau khi rà soát yêu cầu sử dụng và ghi nguồn, rồi khởi động lại server. Email liên hệ được đưa vào User-Agent.

Nhập đúng mã vạch trên bao bì và kiểm tra tên cùng biến thể mà ứng dụng trả về. Nếu thiếu sản phẩm hoặc trường thông tin, chuyển sang đọc ảnh nhãn. Bộ nhớ đệm và hạn mức trên máy local nằm trong RAM và được đặt lại khi khởi động lại server. Môi trường AWS chia sẻ trạng thái qua DynamoDB.

## 3. Đọc nguồn và trạng thái từng mục

Mở Developer Tools, tab **Network**, chọn request `/v1/products/...`, xem **Response**. Với mỗi trường trong `fields`, quan sát `value`, `evidence_state`, `source_refs`, `observed_at` nếu có và `warnings`.

| Trạng thái hoặc nhãn | Cách hiểu khi đọc kết quả |
| --- | --- |
| `PRESENT` | Có giá trị được nguồn ghi nhận, cần xem nguồn đi kèm |
| `MAY_CONTAIN` | Nguồn ghi cảnh báo có thể chứa |
| `UNKNOWN` | Thiếu bằng chứng cho trường đó |
| `CONFLICT` | Các nguồn có khác biệt hoặc biến thể bao bì không khớp |
| `OCR_UNVERIFIED` | Chữ được nhận dạng từ ảnh trên thiết bị, cần xem lại |

Đọc riêng thành phần dị ứng được ghi nhận và cảnh báo vết chất “có thể chứa”. Khi dữ liệu thiếu, ứng dụng giữ trạng thái thiếu dữ liệu. Khi nguồn mâu thuẫn, xem các giá trị thay thế và đối chiếu nhãn.

> **Ảnh cần bổ sung LV-09**  
> Chụp một kết quả có nguồn OFF cùng một trường thiếu dữ liệu, và Response JSON tương ứng. Nếu có nguồn mâu thuẫn trong bộ test, chụp trạng thái đó và ghi rõ dữ liệu kiểm thử. Gợi ý tệp `5-4-source-evidence.png`.

## 4. Theo dõi mã HTTP trên AWS

| HTTP | Ý nghĩa | Xử lý trên giao diện |
| --- | --- | --- |
| 200 | Có bản ghi | Hiển thị các mục và nguồn |
| 202 `LOOKUP_PENDING` | Một lượt khác đang xử lý cùng GTIN | Chờ và thử lại theo `Retry-After` |
| 400 `INVALID_GTIN` | Mã sai | Sửa dãy số |
| 404 | Chưa có bản ghi theo môi trường hiện tại | Chọn đọc chữ trên bao bì |
| 429 | Hết hạn mức | Hiển thị thời gian chờ, tiếp tục với OCR |
| 503 | Nguồn hoặc dịch vụ chưa khả dụng | Thử lại sau hoặc dùng ảnh |

## 5. Kiểm tra bằng test

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_off_adapter.py" -v
py -3 -m unittest discover -s backend/tests -p "test_local_service.py" -v
```

Đọc các ca hợp nhất nguồn, không tìm thấy và dữ liệu dị ứng trong test. Lưu kết quả cùng commit đang thử.

[Adapter OFF và xử lý nguồn](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
