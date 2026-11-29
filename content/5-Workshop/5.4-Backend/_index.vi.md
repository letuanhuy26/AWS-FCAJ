---
title: "Tra cứu, OCR và giọng đọc"
weight: 4
chapter: false
pre: " <b> 5.4 </b> "
---

## Mục tiêu

Phần này nối hành vi người dùng với các file xử lý trong repo. Website dùng Python ở phía server và JavaScript trên trình duyệt. API Gateway chuyển request theo route, còn ba Lambda production tách các trách nhiệm thực thi.

| Hàm production | Python handler | Công việc |
| --- | --- | --- |
| `LabelVoiceSiteHandler` | `labelvoice.aws_site_handler.handler` | Tệp web, thư viện OCR và health |
| `LabelVoiceProductionHandler` | `labelvoice.aws_product_handler.handler` | Lookup và xử lý cache/quota |
| `LabelVoiceSpeechHandler` | `labelvoice.aws_speech_handler.handler` | Google TTS khi cấu hình được bật |

## Thứ tự thực hành

1. [Tra cứu và trạng thái dữ liệu](5.4.1-ragsearch/) giúp kiểm tra mã vạch, nguồn OFF, kết quả thiếu và xung đột.
2. [OCR và giọng đọc](5.4.2-other-lambdas/) hướng dẫn chọn ảnh, sửa bản chép và kiểm tra các nút âm thanh.
3. [API, IAM và cấu hình secret](5.4.3-api-secrets/) đối chiếu route, quyền và log.

## Các file liên quan

| File | Nội dung cần đọc |
| --- | --- |
| `gtin.py` | Định dạng và check digit mã vạch |
| `off.py`, `evidence.py` | Adapter nguồn và trạng thái từng trường |
| `aws_web_handler.py` | Logic dùng chung cho cache, quota và trial |
| `web/app.js`, `web/features.js` | Giao diện, camera, OCR, so sánh và xuất tóm tắt |
| `web/speech.js` | Thiết bị, cloud speech và phục hồi lỗi |
| `google_tts.py` | Gọi nhà cung cấp giọng đọc |
| `web/sw.js` | Cache giao diện và tài nguyên OCR của PWA |

Dùng fixture `000000000000` cho luồng mặc định và trial. Để đọc dữ liệu thật ở local, bật OFF theo bài 5.4.1 với email liên hệ thực tế. Ghi lại môi trường và nguồn trong từng ảnh kết quả.

> **Ảnh cần bổ sung LV-07**  
> Chụp ba hàm production trong Lambda Console khi đã triển khai production. Nếu chỉ làm trial, chụp `LabelVoiceTrialHandler` và ghi rõ môi trường trial. Gợi ý tệp `5-4-lambda-functions.png`.

## Tiêu chí hoàn thành

Thực hiện được một lượt nhập mã, một lượt đọc ảnh và một lượt nghe, sau đó chỉ ra nguồn dữ liệu và trạng thái của từng kết quả. Kiểm tra thêm mã không hợp lệ, quyền camera bị từ chối và thiếu giọng tiếng Việt để thấy phương án phục hồi trên giao diện.

[Danh mục handler trong repo](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
