---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

**26/09/2026, từ 09:00**  
Hội trường AWS, tầng 26 tòa nhà Bitexco, TP. Hồ Chí Minh

## Nội dung buổi khởi động

Chương trình kết hợp bài tập thiết kế agent với phần trao đổi về AI tạo sinh trên AWS và định hướng nghề nghiệp cloud. Thien Lu và Phong Pham tham gia với vai trò quản lý chương trình FCAJ, còn Truong Bui đại diện CMC Global với vai trò Tech Lead. Phần hỏi đáp đề cập chứng chỉ và cách tham gia Buildrathon. Người tham dự cũng có cơ hội trao đổi với nhà tuyển dụng và làm quen với các bạn có thể cùng lập đội.

## Xác định việc trợ lý được phép làm

Qua ví dụ hỗ trợ nhân viên, CMC Global cho thấy yêu cầu thiết kế thay đổi theo hành động. Trả lời câu hỏi về chính sách cần trích được tài liệu đã phê duyệt. Tạo phiếu hỗ trợ cần xác thực người yêu cầu, kiểm tra quyền, đủ trường dữ liệu và có bước cho nhân viên xem lại nội dung. Từ đó nhóm có thể quyết định dữ liệu nào được đưa vào, công cụ nào được gọi và lúc nào chuyển yêu cầu cho bộ phận IT.

Trong bản mẫu trợ lý IT, mô hình xác định ý định, kho tri thức cung cấp đoạn chính sách và công cụ tạo phiếu nhận loại yêu cầu, tiêu đề và mô tả. Ứng dụng kiểm tra dữ liệu, lưu xác nhận của nhân viên và ghi mã phiếu sau khi gửi. Trạng thái đó giúp lần thử lại không tạo thêm phiếu trùng. Với yêu cầu thiếu thông tin, agent hỏi bổ sung. Trường hợp cần quyền quản trị hoặc công cụ liên tục thất bại được chuyển cho IT.

## Truy nguyên câu trả lời sai

Bài tập nhỏ kết hợp thiết kế prompt, truy xuất tăng cường và kho tri thức trên AWS. Nếu người dùng hỏi thời lượng cả mùa nhưng trợ lý trả thời lượng buổi khởi động, hãy xem đoạn nguồn trước. Nguồn nói về kickoff cho thấy cần xem lại nhãn hay cách chọn tài liệu. Nếu bộ truy xuất đã chọn đúng thông báo cả mùa, nhóm có thể tập trung sửa chỉ dẫn cho mô hình.

| Ca thử | Kết quả mong đợi |
| --- | --- |
| Hỏi cả mùa kéo dài bao lâu | Chọn thông báo cả mùa và dẫn đoạn nguồn làm căn cứ |
| Hỏi chung sự kiện kéo dài bao lâu | Hỏi lại người dùng muốn nói đến buổi khởi động hay cả mùa |
| Hỏi số thành viên tối đa khi tài liệu không đề cập | Nêu dữ liệu đang thiếu và chỉ người dùng đến ban tổ chức |

Giữ nguyên bộ câu hỏi giữa các lần thử giúp nhìn rõ tác động của từng thay đổi. Khi trao đổi với nhóm hoặc người hướng dẫn, có thể gửi kèm câu hỏi, đoạn truy xuất và câu trả lời để cùng đối chiếu.

## Chi phí vận hành và cách áp dụng

Câu hỏi tra cứu chính sách thường chỉ cần một lần gọi mô hình. Câu hỏi phải đối chiếu nhiều chính sách hoặc giải quyết ngữ cảnh không rõ ràng có thể cần mô hình mạnh hơn. Đặt giới hạn token, lượt gọi công cụ, lần thử lại và thời gian mỗi yêu cầu. Chỉ dùng lại kết quả truy xuất cho đúng phạm vi quyền và làm mới khi tài liệu đổi. Khi so sánh cấu hình, theo dõi độ chính xác, thời gian phản hồi và chi phí trên mỗi yêu cầu xử lý đúng.

Có thể đưa AI-DLC, Amazon Q Developer và Kiro vào một quy trình nhỏ bằng cách viết tiêu chí chấp nhận trước, dùng công cụ hỗ trợ soạn mã và kiểm thử, rồi ghi lại lý do khi duyệt thay đổi. Bản mẫu trợ lý IT cũng là ví dụ cụ thể để trình bày với nhà tuyển dụng về kỹ thuật đã chọn và cách kiểm tra kết quả.

## Hình ảnh chương trình

![Người tham dự trước poster buổi khởi động](/images/4-Event/Event-2/1.1.jpg)

![Các bạn tham gia buổi khai mạc Buildrathon](/images/4-Event/Event-2/1.2.jpg)

![Góc chụp trong hội trường](/images/4-Event/Event-2/1.3.jpg)

![Ảnh tập thể buổi khởi động Buildrathon](/images/4-Event/Event-2/1.4.jpg)

![Khán giả theo dõi chương trình](/images/4-Event/Event-2/1.5.jpg)
