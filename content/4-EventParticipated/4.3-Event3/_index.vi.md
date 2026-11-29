---
title: "Cloud Mastery"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**14/11/2026, từ 09:00**  
Hội trường AWS, tầng 26 tòa nhà Bitexco, TP. Hồ Chí Minh

## Từ quy trình học máy đến trợ lý IT

Chương trình mở đầu bằng phần kết nối người tham dự và tổng quan AI/ML trên AWS. Phần SageMaker đi theo vòng đời mô hình, từ chuẩn bị dữ liệu, huấn luyện đến triển khai và giám sát. Sau đó workshop chuyển sang mô hình nền tảng và trình diễn AgentCore. Trợ lý IT nội bộ là ví dụ xuyên suốt để xem một bản mẫu cần thêm gì trước khi phục vụ người dùng thường xuyên.

Trong demo, nhân viên hỏi cách xin quyền truy cập VPN. Trợ lý tìm hướng dẫn nội bộ, tổng hợp các bước cần làm và dẫn nguồn. Bộ kiểm thử nên có câu hỏi nằm trong tài liệu, câu cần hỏi lại và câu phải chuyển cho IT. Qua đó có thể kiểm tra câu trả lời có bám nguồn khi tài liệu thay đổi hoặc thiếu thông tin hay không.

## Công cụ, bộ nhớ và phạm vi truy cập

Với Strands Agents, nhóm có thể đóng gói tìm kiếm tài liệu thành công cụ chỉ đọc và chỉ rõ khi nào cần dùng. AgentCore Memory giữ ngữ cảnh về việc xin VPN khi người dùng hỏi tiếp nơi gửi yêu cầu. Đoạn hướng dẫn truy xuất vẫn là căn cứ cho câu trả lời mới. [Strands Agents SDK](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/) · [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

Khi đưa trợ lý vào vận hành, cần định rõ ai được gọi trợ lý và bản thân trợ lý được truy cập tài nguyên nào. AgentCore Identity hỗ trợ quản lý các quyền đó. Bedrock Guardrails thực thi chính sách nội dung và cần được kiểm tra với cả yêu cầu hợp lệ lẫn yêu cầu phải chặn. [Xác thực AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)

## Chỉ số cần theo dõi khi chạy thử

Trace trong CloudWatch giúp xác định thời gian nằm ở bước lấy tài liệu, gọi mô hình hay gọi công cụ ngoài. Đặt thời gian chờ và số lần thử lại có giới hạn. Nếu công cụ vẫn không phản hồi, trợ lý có thể thông báo bước đã làm được và thông tin đã kiểm chứng. [Giám sát AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) · [Xử lý lỗi công cụ](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops04-bp03.html)

Chạy cùng một bộ câu hỏi qua các cấu hình mô hình và prompt. Theo dõi câu trả lời có căn cứ, thời gian phản hồi và chi phí trên mỗi tác vụ thành công để điều chỉnh mô hình, ngân sách token và số lượt gọi công cụ. Nhóm có thể áp dụng cách này cho trợ lý Bedrock tra tài liệu dự án, cùng bộ mẫu prompt và ca kiểm thử Guardrails dùng chung. [Tối ưu chi phí](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/cost-optimization.html)

## Hình ảnh chương trình

![Slide về cấp quyền cho AgentCore Gateway](/images/4-Event/Event-3/3.1.jpg)

![Người tham dự tại hội trường Cloud Mastery](/images/4-Event/Event-3/3.2.jpg)

![Một phần trình bày trong chương trình](/images/4-Event/Event-3/3.3.jpg)

![Ảnh tập thể tại địa điểm AWS](/images/4-Event/Event-3/3.4.jpg)
