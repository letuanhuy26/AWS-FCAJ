---
title: "Xây dựng Agentic AI — Tối ưu ngữ cảnh với Amazon Bedrock"
draft: true
weight: 1
chapter: false
pre: " <b> 4.6. </b> "
---

**Dự kiến 05/12/2026, từ 09:00**  
Tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh

## Lịch nội dung dự kiến

Theo đề cương, Nguyen Gia Hung mở đầu với các luồng agentic trên AWS, tiếp theo là phần kiến trúc AgentCore của Kien Nguyen, kiến trúc sư giải pháp AWS. Phiên đối tác có Viet Pham, nhà sáng lập Diaflow, Thang Ton, đồng sáng lập CloudThinker, và Henry Bui, phụ trách kỹ thuật CloudThinker. Kha Van phụ trách bài thực hành với vai trò dẫn dắt cộng đồng AWS.

## Các thành phần xây dựng trên AWS

Phiên AWS mô tả quá trình từ giao diện chat đến agent biết dùng công cụ, rồi hệ thống nhiều vai trò phối hợp. Đề cương nêu CrewAI, Google ADK, LangGraph, LangChain, LlamaIndex, OpenAI Agents SDK và Strands Agents như các lựa chọn framework.

| Nhóm thành phần AgentCore | Vai trò trong quy trình |
| --- | --- |
| Bộ nhớ và công cụ | Giữ ngữ cảnh qua nhiều lượt, lưu dữ liệu dài hạn và hỗ trợ lưu trữ tự quản lý. Gateway đưa API và Lambda đã phê duyệt vào bộ công cụ qua MCP và IAM. Trình duyệt và trình thông dịch hỗ trợ tác vụ web và phân tích trong phạm vi quyền. |
| Runtime và danh tính | Chạy agent trong các phiên tách biệt, kể cả tác vụ kéo dài. Gán danh tính, giới hạn API và công cụ được gọi, đồng thời duy trì khả năng kiểm toán. |
| Giám sát | Theo dõi quyết định và lượt gọi công cụ qua trace. Dùng log, số token và độ trễ để kiểm tra hành vi và chi phí. |

Các thành phần được quản lý hỗ trợ mở rộng và quản trị hạ tầng. Đề cương cũng giới thiệu giải pháp trên AWS Marketplace và bản demo kiểm chứng ý tưởng. [Demo AgentCore](http://agentcore.builderstudio.marketing.aws.dev)

## Quy trình đối tác và tối ưu ngữ cảnh

Diaflow hướng đến tự động hóa công việc trong hạ tầng doanh nghiệp để giữ dữ liệu trong phạm vi yêu cầu. Bộ dựng luồng nhiều agent có thể đóng gói kết quả thành widget hoặc tích hợp vào hệ thống có sẵn. Ví dụ gồm trích xuất và phân tích dữ liệu, mua sắm, quy trình lâm sàng, số hóa chỉ số từ hệ thống cũ và thanh toán trực tuyến.

CloudThinker tập trung vào vận hành nhiều môi trường cloud, gồm duyệt mã, quan sát, phản hồi sự cố và tự động hóa. Quản lý Kubernetes và Cloud Keeper nằm trong kế hoạch tiếp theo. Kiến trúc bắt đầu bằng luồng ReAct nhỏ, có đánh giá và giám sát từ sớm. Khi khối lượng tăng, có thể chia phiên hoặc phối hợp agent chuyên trách qua người giám sát và quy tắc chuyển giao. Bài thực hành dự kiến xem xét lưu đệm prompt, rút gọn ngữ cảnh, gộp công cụ trùng chức năng và gọi song song các công cụ độc lập.

## Điều cần đánh giá sau buổi học

Với bản mẫu dự án, có thể bắt đầu từ tác vụ hẹp và ít công cụ, rồi thêm bộ nhớ và giám sát tại những bước cần đo. Khi so sánh cấu hình, theo dõi tỷ lệ hoàn thành đúng, lượng ngữ cảnh thực sự cần, thời gian và chi phí. Diaflow là ví dụ cho quy trình nghiệp vụ cần giữ dữ liệu nội bộ. CloudThinker minh họa bài toán vận hành cloud và hạ tầng.
