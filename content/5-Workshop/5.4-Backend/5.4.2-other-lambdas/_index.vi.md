---
title: "Đọc ảnh nhãn và phát giọng nói"
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

## 1. Đọc ảnh trên thiết bị

Mở local website và chọn chức năng đọc chữ trên bao bì.

1. Chọn ảnh nhãn có vùng chữ tiếng Việt rõ. App kiểm tra định dạng và kích thước file, với giới hạn ảnh 12 MiB trong phiên bản hiện tại.
2. Nếu ảnh có mã vạch đọc được, đối chiếu mã trước khi tra cứu.
3. Chuyển sang đọc chữ và khoanh vùng thành phần hoặc dinh dưỡng.
4. Bắt đầu OCR, chờ tài nguyên Tesseract.js và mô hình tiếng Việt tải xong.
5. So sánh chữ nhận dạng với ảnh, sửa nội dung trong ô xem lại rồi mới sử dụng.
6. Thử hủy khi đang nhận dạng và chọn ảnh khác để kiểm tra kết quả cũ đã được bỏ.

Lần đầu cần tải thư viện và mô hình. Khi tài nguyên đã được cache, lượt sau có thể dùng lại. Thời gian nhận dạng phụ thuộc thiết bị, vùng ảnh và điều kiện chụp.

> **Ảnh cần bổ sung LV-10**  
> Chụp ảnh gốc, vùng khoanh đọc và ô xem lại OCR có nhãn chưa xác minh. Gợi ý tệp `5-4-ocr-review.png`.

## 2. Kiểm tra kết quả chưa chắc chắn

Trong bản mã nguồn hiện tại, confidence từ 70 trở lên đi vào ô chỉnh sửa. Mức 35–69 có thể được mở như bản chép tạm theo yêu cầu. Kết quả rất thấp cần chụp/chọn vùng khác. Điểm confidence là ước lượng của OCR, còn việc đối chiếu chữ vẫn do người dùng thực hiện.

Thử một ảnh chữ rõ và một ảnh cong hoặc phản sáng. Ghi lại thời gian, nội dung sai và thao tác cần sửa. Khi dùng bản chép tạo dữ liệu xem trên thiết bị, giữ cảnh báo OCR chưa xác minh.

## 3. Nghe bằng giọng thiết bị

Giữ `LABELVOICE_GOOGLE_TTS_ENABLED=false` ở server local. Trên giao diện, chọn nghe tóm tắt hoặc từng mục có nội dung. Thử lần lượt đọc, tạm dừng, tiếp tục, nghe lại, đổi tốc độ và dừng.

Giọng đọc trên thiết bị dùng Web Speech API. Nút đọc bản chép từ ảnh cũng dùng giọng của thiết bị. Nếu thiếu giọng tiếng Việt, kiểm tra cài đặt giọng đọc của hệ điều hành và thử trên thiết bị khác.

> **Ảnh cần bổ sung LV-11**  
> Chụp nút điều khiển âm thanh, tốc độ đọc và một mục đang nghe. Gợi ý tệp `5-4-speech-controls.png`.

## 4. Google TTS local tùy chọn

Giọng đọc Google trên máy local dùng Application Default Credentials. Chuẩn bị dự án Google Cloud đã bật API Text-to-Speech và tính năng thanh toán, rồi chạy lệnh sau trong PowerShell từ thư mục gốc của repo.

```powershell
py -3 -m pip install -r backend/requirements-tts.txt
gcloud init
gcloud auth application-default login
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "true"
py -3 -m labelvoice.server
```

Dừng server cũ trước khi chạy. Khi người dùng yêu cầu nghe, Network có thể có `POST /v1/speech` và phản hồi `audio/mpeg`. Nếu dịch vụ lỗi hoặc chưa sẵn sàng, giao diện có cơ chế quay về giọng thiết bị.

Trên AWS production, speech Lambda dùng khóa API từ Secrets Manager theo bài 5.4.3. Giới hạn là 4.500 byte UTF-8 mỗi đoạn, 5 lượt/phút và 100 lượt/ngày. Các lời gọi Google có thể phát sinh phí.

## 5. Xác minh ảnh ở trên thiết bị

Mở Network, xóa danh sách request, chọn một ảnh và chạy OCR. Kiểm tra không có request upload file ảnh. Khi thực hiện lookup, request chứa GTIN. Khi dùng cloud speech, request chứa văn bản được đọc.

## Tiêu chí hoàn thành

Ghi kết quả hai ảnh OCR, một lượt nghe bằng thiết bị và tình trạng Google TTS nếu đã thử. Với ảnh lỗi, ghi lại thông báo và cách phục hồi thay vì chỉ chụp kết quả thành công.

[Luồng OCR và giọng đọc trong repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/README.md)
