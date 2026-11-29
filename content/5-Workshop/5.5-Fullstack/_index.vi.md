---
title: "Triển khai và xác thực"
weight: 5
chapter: false
pre: " <b> 5.5 </b> "
---

## Chọn lượt triển khai

Bắt đầu bằng trial để kiểm tra HTTPS, API và đóng gói tài nguyên. Tiếp theo, dùng chế độ `phone` nếu cần trực tiếp thao tác và chụp Console. Production có cấu hình nguồn dữ liệu và kiểm tra tài khoản riêng.

| Luồng | Lệnh chính | Vòng đời |
| --- | --- | --- |
| Smoke tự động | `bash scripts/aws_trial.sh trial` | Tạo, kiểm tra rồi tự xóa |
| Thử điện thoại | `bash scripts/aws_trial.sh phone` | Giữ URL đến Enter, Ctrl+C hoặc hết 30 phút |
| Production | `npx cdk deploy LabelVoiceProduction` | Duy trì trong tài khoản đích |

[5.5.1 Trial AWS và điện thoại](5.5.1-backend-deploy/) mô tả toàn bộ lượt thử. [5.5.2 Production và PWA](5.5.2-frontend-amplify/) hướng dẫn cấu hình nguồn và triển khai ba Lambda. [5.5.3 Kiểm thử PWA và người dùng](5.5.3-validation/) có các tác vụ xác thực và bảng ghi kết quả.

## Chuẩn bị kiểm thử giao diện

Repo có các bài kiểm tra tại `backend/tests/browser/`. Runner PowerShell cần local server ở cổng 8080 với OFF đã bật vì có ca đọc dữ liệu thật. Theo bài 5.4.1, cấu hình endpoint phù hợp rồi chạy từ thư mục gốc.

```powershell
& ./backend/tests/browser/run_reviews.ps1
```

Runner ghim `@playwright/cli@0.1.24`, mở trình duyệt cho mỗi file review và lưu báo cáo tại `.playwright-cli/review-report.json` cùng log từng bài. Đọc prerequisite trong `FEATURE_TEST_AUDIT.md` trước khi chạy. Lưu kết quả của lượt chạy hiện tại.

## Ma trận kiểm tra thủ công

| Nhóm | Thao tác | Bằng chứng cần ghi |
| --- | --- | --- |
| Nhập mã | Fixture, mã sai và mã thiếu | Phản hồi, nguồn và đường phục hồi |
| Camera | Cho phép, từ chối, đóng và rời trang | Camera bật/dừng đúng lúc |
| OCR | Ảnh rõ, ảnh khó, vùng chọn và hủy | Chữ nhận dạng, thời gian, phần phải sửa |
| Speech | Nghe, pause, resume, replay, tốc độ | Phát âm thực tế trên loa/thiết bị |
| Nguồn dữ liệu | Trường có, thiếu và mâu thuẫn | Nhãn nguồn và trạng thái theo mục |
| Công cụ bổ sung | So sánh, lịch sử tùy chọn, tìm từ và xuất TXT | Giữ nguồn trong kết quả, xóa dữ liệu cục bộ được |
| PWA | Cài, mở lại, dùng OCR đã cache và mất mạng | Hành vi online/offline rõ ràng |
| AWS | Route, bảng, quota và log | Tên môi trường và request tương ứng |

> **Ảnh cần bổ sung LV-15**  
> Chụp báo cáo test thực tế cùng commit, thời gian và kết quả. Gợi ý tệp `5-5-test-report.png`.

## Hồ sơ bàn giao

Ghi commit, tên profile/region, môi trường, thiết bị và phiên bản trình duyệt. Với mỗi tác vụ, ghi kết quả đạt/chưa đạt, thời gian và lỗi quan sát được. Repo có kế hoạch kiểm tra điện thoại và người dùng mục tiêu để bạn bổ sung kết quả thực địa.

[Kế hoạch xác thực điện thoại và sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
