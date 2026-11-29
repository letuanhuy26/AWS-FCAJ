---
title: "Kiểm thử PWA và người dùng"
weight: 3
chapter: false
pre: " <b> 5.5.3 </b> "
---

## 1. Chuẩn bị phiên kiểm tra

Dùng URL HTTPS production hoặc phiên `phone` đang hoạt động. Với trial, giữ fixture và nhãn mẫu. Với production, chọn các sản phẩm thật có bao bì để đối chiếu. Ghi model điện thoại, hệ điều hành, trình duyệt, kết nối mạng, trạng thái đã cài PWA và phiên bản mã nguồn.

Chuẩn bị một ảnh chữ rõ, một ảnh nhãn cong/phản sáng và một mã vạch thiếu dữ liệu trong môi trường đang dùng. Trước khi thử với người dùng mục tiêu, cho họ biết cách dừng phiên và thống nhất việc lưu kết quả quan sát.

## 2. Kiểm tra camera và nhập tay

1. Mở app bằng URL HTTPS, nhấn quét và cấp quyền camera.
2. Quét mã mẫu, đối chiếu dãy số, rồi tra cứu.
3. Đóng camera, rời tab hoặc đưa app về nền và kiểm tra camera dừng.
4. Thu hồi quyền camera rồi thử lại để xem thông báo phục hồi.
5. Nhập mã thủ công và tiếp tục cùng luồng tra cứu.

Ghi lại khó khăn khi lấy nét, thời gian nhận mã và bước người dùng cần trợ giúp.

## 3. Kiểm tra ảnh và speech

Thực hiện OCR trên hai ảnh đã chuẩn bị. Ghi vùng chọn, thời gian chờ, phần chữ sai và cách người dùng chỉnh lại. Xác nhận họ nhận ra nhãn chưa xác minh.

Nghe một đoạn trên loa điện thoại, sau đó tạm dừng, tiếp tục và nghe lại. Đánh giá phát âm tiếng Việt, độ dễ nghe của số, đơn vị dinh dưỡng và tên thành phần. Thử đổi tốc độ và chữ lớn.

> **Ảnh cần bổ sung LV-20**  
> Chụp màn hình điện thoại có vùng chọn OCR và trạng thái xem lại, kèm bảng ghi thiết bị và thời gian thực tế. Gợi ý tệp `5-5-device-ocr.png`.

## 4. Kiểm tra PWA và offline

1. Khi có mạng, mở website và chạy OCR ít nhất một lần để tải tài nguyên.
2. Cài PWA, đóng rồi mở lại từ màn hình chính.
3. Bật chế độ máy bay, mở lại giao diện và chọn ảnh chữ đã chuẩn bị.
4. Kiểm tra OCR với tài nguyên đã cache và giọng có sẵn trên thiết bị.
5. Thử tra cứu sản phẩm để kiểm tra thông báo cần mạng.
6. Bật lại mạng và thử lại một lượt tra cứu.

Trong Developer Tools trên desktop có thể xem **Application → Manifest**, **Service Workers** và **Cache Storage** để đối chiếu. Kết quả trên điện thoại được ghi riêng theo từng model.

> **Ảnh cần bổ sung LV-21**  
> Chụp manifest/service worker và thông báo tra cứu khi mất mạng. Gợi ý tệp `5-5-pwa-offline.png`.

## 5. Kiểm tra các công cụ bổ sung

| Tính năng | Bước thực hiện | Điều cần đối chiếu |
| --- | --- | --- |
| So sánh | Chọn hai mã có dữ liệu trong môi trường hiện tại | Giá trị và nguồn của từng sản phẩm |
| Lịch sử gần đây | Bật tùy chọn, tra mã, tải lại rồi xóa | Lưu trên trình duyệt và xóa được |
| Từ cần chú ý | Thêm cụm từ có trong văn bản, tìm rồi xóa | Kết quả khớp văn bản và trạng thái thiếu chữ |
| Tóm tắt TXT | Tải kết quả sau một lượt tra cứu | Mục hiển thị, đơn vị, nguồn và trạng thái |
| Bàn phím | Tab, Shift+Tab, Enter trên desktop | Focus rõ và thao tác được nút chính |

> **Ảnh cần bổ sung LV-22**  
> Chụp so sánh hai bản ghi hoặc file TXT có nguồn/trạng thái. Gợi ý tệp `5-5-compare-export.png`.

## 6. Ghi nhận kết quả thực tế

| Tác vụ | Thiết bị | Hoàn thành | Thời gian | Hỗ trợ cần thiết hoặc lỗi |
| --- | --- | --- | --- | --- |
| Quét và tra cứu mã | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền quan sát |
| Đọc nhãn khi tra cứu thiếu | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền chữ OCR sai |
| Nghe thành phần | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền chất lượng giọng |
| Nhận ra nguồn/chưa xác minh | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền phản hồi |
| Cài và mở lại PWA | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền lỗi |
| Thử offline và khôi phục mạng | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền thông báo |

**Checkpoint** là một bộ kết quả có thiết bị và tác vụ cụ thể, ảnh bằng chứng đã bổ sung, cùng danh sách lỗi cần sửa trước khi đánh giá sẵn sàng vận hành.

[Kế hoạch kiểm tra và hướng dẫn phỏng vấn trong repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
