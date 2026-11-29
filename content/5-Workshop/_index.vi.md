---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Workshop hướng dẫn chạy và triển khai LabelVoice, ứng dụng web giúp người lớn tuổi đọc thông tin trên nhãn thực phẩm bằng chữ lớn và giọng tiếng Việt. Người học thực hành từ bản chạy local đến một phiên thử nghiệm HTTPS trên AWS, sau đó tìm hiểu cấu hình production trong repo.

Nội dung dựa trên mã nguồn `ac13457658214a346d6437fe648685a0287fbfbb`. Các lệnh PowerShell dùng trên Windows, còn những khối Bash chạy trong Git Bash từ thư mục gốc của repo LabelVoice. Khi chuyển terminal, kiểm tra lại thư mục bằng `pwd`.

## Kết quả sau workshop

- Chạy website và API Python trên `http://127.0.0.1:8080/`.
- Quét hoặc nhập mã vạch, đọc ảnh nhãn bằng Tesseract.js và nghe từng mục.
- Nhận biết nguồn dữ liệu, trường còn thiếu và nội dung OCR chưa xác minh.
- Đọc cấu hình ba Lambda production, bảng DynamoDB, IAM và nhật ký CloudWatch.
- Chạy stack thử nghiệm, kiểm tra PWA qua HTTPS và xác nhận tài nguyên tạm đã được dọn.

## Lộ trình thực hành

| Phần | Nội dung | Kết quả cần kiểm tra |
| --- | --- | --- |
| [5.1 Tổng quan](5.1-Workshop-overview/) | Đối tượng sử dụng và ba luồng xử lý | Hiểu phần chạy trên thiết bị và phần chạy trên AWS |
| [5.2 Chuẩn bị và chạy local](5.2-Prerequiste/) | Công cụ, clone repo, chạy Python, kiểm tra API | Website local và bản ghi minh họa hoạt động |
| [5.3 Hạ tầng AWS](5.3-Infrastructure/) | CDK, gói mã S3, cache và quota DynamoDB | Đối chiếu đúng tài nguyên của từng môi trường |
| [5.4 Xử lý và tích hợp](5.4-Backend/) | Tra cứu, OCR, speech, API và quyền | Xử lý thành công, dữ liệu thiếu và lỗi |
| [5.5 Triển khai và xác thực](5.5-Fullstack/) | Trial, điện thoại và production | Có bằng chứng kiểm tra theo từng môi trường |
| [5.6 Dọn tài nguyên](5.6-Cleanup/) | Stack tạm, S3 và tài nguyên được giữ lại | Kiểm tra kết quả dọn bằng CLI và Console |

## Cách bổ sung hình

Các hộp **Ảnh cần bổ sung** ghi mã hình, nội dung cần chụp và tên tệp gợi ý. Khi có ảnh, lưu tại `static/images/5-Workshop/labelvoice/` của website workshop rồi thay hộp ghi chú bằng cú pháp Markdown.

```markdown
![Mô tả nội dung ảnh](/images/5-Workshop/labelvoice/5-2-local-home.png)
```

Mỗi ảnh nên thể hiện bước vừa thực hiện cùng kết quả quan sát được. Với AWS Console, giữ tên dịch vụ và trạng thái tài nguyên trong khung ảnh. Che khóa API, token và thông tin tài khoản trước khi đưa ảnh vào tài liệu.

## Tài liệu nguồn

- [Repo LabelVoice và hướng dẫn chạy](https://github.com/nhanhqq/LabelVoice)
- [Phạm vi PWA đang áp dụng](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [Danh mục dịch vụ AWS](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
