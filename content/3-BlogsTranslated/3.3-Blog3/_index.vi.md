---
title: "Từ tài liệu doanh nghiệp đến AI Chatbot: Xây dựng hệ thống RAG với Amazon Bedrock Knowledge Bases"
menuTitle: "RAG với Amazon Bedrock"
description: "Tìm hiểu kiến trúc RAG với Amazon Bedrock Knowledge Bases, từ đồng bộ tài liệu đến truy xuất và sinh câu trả lời."
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Một mô hình ngôn ngữ lớn có thể trả lời rất nhiều câu hỏi, nhưng điều gì sẽ xảy ra nếu chúng ta hỏi nó về quy trình nội bộ của một doanh nghiệp, nội dung của một tài liệu vừa được cập nhật hoặc một bộ dữ liệu chuyên ngành?

Mô hình có thể không biết câu trả lời, sử dụng kiến thức đã lỗi thời hoặc đưa ra thông tin nghe có vẻ hợp lý nhưng không chính xác.

Đây là một trong những lý do Retrieval-Augmented Generation (RAG) trở thành hướng tiếp cận đáng quan tâm khi xây dựng các ứng dụng Generative AI.

Trong bài viết này, mình muốn tìm hiểu cách Amazon Bedrock Knowledge Bases hỗ trợ triển khai RAG và những vấn đề cần quan tâm khi xây dựng một AI Chatbot dựa trên dữ liệu riêng.

## 1. RAG khác gì với một Chatbot thông thường?

Với một Chatbot sử dụng LLM thông thường, câu hỏi của người dùng được đưa trực tiếp vào mô hình để sinh câu trả lời.

RAG bổ sung thêm một bước truy xuất thông tin trước khi mô hình thực hiện quá trình sinh nội dung.

Ví dụ, khi một nhân viên hỏi về chính sách nghỉ phép, hệ thống sẽ tìm kiếm các đoạn thông tin liên quan trong tài liệu nhân sự, sau đó cung cấp chúng cho LLM để tạo câu trả lời.

Thay vì phải huấn luyện lại mô hình mỗi khi tài liệu thay đổi, chúng ta có thể cập nhật nguồn dữ liệu và đồng bộ lại Knowledge Base.

Amazon Bedrock Knowledge Bases hỗ trợ quản lý nhiều thành phần trong quy trình này, từ xử lý tài liệu, tạo embedding, lập chỉ mục đến truy xuất thông tin. Ví dụ trong bài sử dụng nguồn tài liệu trên Amazon S3 và một vector store như Amazon OpenSearch Serverless; đây là một cách triển khai, không phải yêu cầu bắt buộc cho mọi hệ thống RAG.

## 2. Bên trong kiến trúc RAG trên AWS có những gì?

Có thể chia kiến trúc thành hai luồng độc lập.

### Luồng thứ nhất – Data Ingestion

1. Tài liệu PDF, TXT hoặc các định dạng được hỗ trợ được lưu trữ trong Amazon S3.
2. Amazon Bedrock Knowledge Bases tiếp nhận dữ liệu thông qua quá trình đồng bộ.
3. Tài liệu được phân tích và chia thành những đoạn nhỏ, gọi là chunk.
4. Embedding Model chuyển nội dung các chunk thành vector biểu diễn ngữ nghĩa.
5. Các vector cùng thông tin liên quan được lập chỉ mục trong Vector Store, chẳng hạn Amazon OpenSearch Serverless.

### Luồng thứ hai – Retrieval and Generation

1. Người dùng gửi câu hỏi thông qua giao diện Chatbot.
2. Backend gọi Amazon Bedrock Knowledge Bases.
3. Hệ thống truy xuất các đoạn tài liệu liên quan từ Vector Store.
4. Câu hỏi và ngữ cảnh được cung cấp cho Foundation Model.
5. Mô hình tạo câu trả lời dựa trên thông tin được truy xuất và trả về các trích dẫn nguồn tương ứng khi sử dụng API hỗ trợ.

Hai luồng này không nhất thiết phải chạy cùng lúc. Tài liệu có thể được xử lý trước, còn quá trình truy xuất diễn ra khi người dùng đặt câu hỏi.

{{< blog-figure src="images/3-Blog/3.3-Blog3/bedrock-rag-architecture.png" alt="Tài liệu S3 được chia đoạn, tạo embedding và lập chỉ mục; câu hỏi truy xuất vector store trước khi foundation model tạo câu trả lời có trích dẫn." caption="Hình 3. Hai luồng của hệ thống RAG: nạp và lập chỉ mục tài liệu; truy xuất ngữ cảnh và sinh câu trả lời." >}}

## 3. `Retrieve` và `RetrieveAndGenerate` khác nhau như thế nào?

Amazon Bedrock Knowledge Bases cung cấp hai API đáng chú ý:

### `Retrieve`

API này trả về nội dung liên quan được tìm thấy trong Knowledge Base. Lập trình viên có thể tự xây dựng các bước tiếp theo như reranking, xử lý context, thiết kế prompt hoặc lựa chọn mô hình sinh câu trả lời.

### `RetrieveAndGenerate`

API này kết hợp quá trình truy xuất thông tin và sinh câu trả lời trong một thao tác, phù hợp khi muốn xây dựng một ứng dụng RAG với ít thành phần tự quản lý hơn.

Theo mình, `Retrieve` sẽ phù hợp với các dự án nghiên cứu hoặc hệ thống cần kiểm soát sâu pipeline RAG. Trong khi đó, `RetrieveAndGenerate` là lựa chọn đáng cân nhắc khi muốn nhanh chóng triển khai một ứng dụng hỏi đáp tài liệu.

## 4. Những yếu tố ảnh hưởng đến chất lượng câu trả lời

Không phải cứ đưa tài liệu vào Knowledge Base là Chatbot sẽ trả lời chính xác.

### Chunking Strategy

Nếu chunk quá nhỏ, nội dung có thể bị mất ngữ cảnh. Nếu chunk quá lớn, nhiều thông tin không liên quan có thể được đưa vào prompt.

### Embedding Model

Khả năng biểu diễn ngữ nghĩa của mô hình embedding có ảnh hưởng đến việc tìm kiếm thông tin, đặc biệt với tài liệu tiếng Việt hoặc dữ liệu chuyên ngành.

### Metadata Filtering

Có thể sử dụng các thuộc tính như loại tài liệu, phòng ban hoặc thời gian cập nhật để thu hẹp phạm vi tìm kiếm. Backend cần áp dụng quy tắc phân quyền đáng tin cậy để tránh truy xuất tài liệu mà người dùng không được phép xem.

### Data Synchronization

Khi tài liệu trong S3 thay đổi, cần thực hiện quá trình đồng bộ tương ứng để Knowledge Base phản ánh dữ liệu mới.

Ngoài ra, việc có trích dẫn nguồn không đồng nghĩa với câu trả lời chắc chắn chính xác. Hệ thống vẫn cần được đánh giá về mức độ liên quan của tài liệu truy xuất, tính chính xác của câu trả lời và mức độ bám sát nguồn dữ liệu.

## 5. Chi phí và khả năng ứng dụng

Một hệ thống RAG có thể phát sinh chi phí từ nhiều thành phần như lưu trữ dữ liệu, tạo embedding, Vector Store và token sử dụng khi gọi Foundation Model.

Do đó, khi xây dựng một dự án nhỏ, mình sẽ cân nhắc lựa chọn mô hình phù hợp, giới hạn lượng context và theo dõi chi phí của Vector Store thay vì mặc định sử dụng cấu hình mạnh nhất.

Một số hướng ứng dụng tiềm năng bao gồm Chatbot hỗ trợ sinh viên tra cứu tài liệu, trợ lý tìm kiếm kiến thức doanh nghiệp, hệ thống hỗ trợ khách hàng và trợ lý nghiên cứu khoa học.

## 6. Tổng kết

Amazon Bedrock Knowledge Bases giúp giảm bớt khối lượng công việc hạ tầng khi xây dựng ứng dụng RAG trên AWS.

Tuy nhiên, điều mình nhận thấy là chất lượng của một hệ thống AI không chỉ phụ thuộc vào việc lựa chọn LLM mạnh đến đâu. Cách tổ chức dữ liệu, chiến lược truy xuất, kiểm soát quyền truy cập và đánh giá câu trả lời cũng quan trọng không kém.

Một Chatbot hữu ích không nhất thiết phải biết mọi thứ, nhưng cần biết cách tìm đúng thông tin và trả lời dựa trên những gì nó tìm được.

## Tài liệu tham khảo

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Truy xuất dữ liệu từ Knowledge Base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html)
- [Chiến lược chia đoạn tài liệu](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html)
- [Đồng bộ dữ liệu với Knowledge Base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html)
- [Truy vấn và sinh câu trả lời từ dữ liệu truy xuất](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html)
