---
title: "Cloud Mastery"
menuTitle: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

Ngày 14/11/2026, em tham dự **Cloud Mastery** và tìm hiểu cách doanh nghiệp sử dụng **Amazon Bedrock AgentCore** để kết nối tác nhân AI (AI agent) với các hệ thống sẵn có.

## Trải nghiệm tại sự kiện

Điều em nhớ nhất là phần hỏi đáp tưởng chừng **“không có hồi kết”**. Cứ sau một câu trả lời, các bạn sinh viên lại đặt thêm câu hỏi. Em thích cách các bạn đưa ra những vấn đề rất thực tế, từ việc nên bắt đầu học gì để theo đuổi nghề điện toán đám mây đến những câu hỏi chuyên sâu về kỹ thuật.

Cuối buổi, các bạn sinh viên cũng hào hứng tham gia trò chơi đố vui (quiz). Đây là dịp để em cùng các bạn ôn lại những gì vừa học trong không khí sôi nổi.

## Từ một tình huống hỗ trợ khách hàng

Một tình huống trong buổi chia sẻ khiến em suy nghĩ. Khi khách hàng hỏi về một đơn hàng mà hệ thống không tìm thấy, agent nên hỏi lại mã đơn hay chuyển yêu cầu cho nhân viên hỗ trợ?

**AgentCore Runtime** quản lý tài nguyên tính toán, cách ly các phiên làm việc và điều chỉnh tài nguyên theo tải. Đội ngũ phát triển vẫn phải xác định khi nào agent cần hỏi thêm thông tin, khi nào cần chuyển yêu cầu cho nhân viên hỗ trợ và cách kiểm thử từng tình huống.

## Nội dung kỹ thuật nổi bật

- **Quyền sử dụng công cụ.** Em học được cách kiểm tra riêng quyền của người gửi yêu cầu đến agent và quyền của agent khi thay mặt người đó sử dụng công cụ. Trong ví dụ minh họa, AgentCore Gateway cho phép agent gọi các API dưới dạng công cụ thông qua giao thức MCP (Model Context Protocol) và phối hợp với AgentCore Identity để quản lý quyền truy cập.
- **Bộ nhớ giữa các phiên.** AgentCore Memory lưu tin nhắn và trạng thái phiên trong bộ nhớ ngắn hạn. Một tiến trình chạy nền có thể trích xuất thông tin như ngôn ngữ khách hàng thường dùng để phục vụ những lần trao đổi sau. Qua đó, em hiểu vì sao cần phân biệt thông tin chỉ liên quan đến một đơn hàng với sở thích có thể dùng lâu dài.
- **Điều phối và phê duyệt.** Trong ví dụ sử dụng Strands Agents, bộ định tuyến chuyển từng yêu cầu đến agent chuyên tra cứu chính sách, soạn phiếu hỗ trợ hoặc tìm kiếm thông tin trên web. Agent phụ trách phiếu hỗ trợ có thể soạn bản nháp. Ứng dụng FastAPI xử lý riêng bước phê duyệt.

## Ví dụ triển khai tại doanh nghiệp

**Cox Automotive** sử dụng chung một môi trường thực thi cho nhiều nhóm và giới hạn quyền của từng agent theo vai trò. Với **Mobileye**, hệ thống quản lý phiếu hỗ trợ nằm trong mạng nội bộ và AWS không thể truy cập trực tiếp. Một dịch vụ chạy tại chỗ đảm nhiệm việc lấy phiếu và đăng phản hồi. Agent trên AWS dùng các công cụ MCP để kiểm tra trạng thái hiện tại của luồng xử lý dữ liệu, xem nhật ký và tra cứu lỗi.

## Bài học rút ra

Ví dụ giúp em hiểu rõ nhất về việc theo dõi agent là yêu cầu xem thời tiết và tính **10 + 10**. Bản ghi thực thi (trace) trong AgentCore Observability cho thấy agent gọi mô hình hai lần, tra cứu thời tiết và sử dụng công cụ tính toán. Toàn bộ yêu cầu mất khoảng **6,38 giây**, trong đó phép tính chỉ mất **0,04 giây**. Với trường hợp này, em sẽ kiểm tra thời gian của hai lần gọi mô hình trước tiên.

Qua ví dụ này, em cũng phân biệt được **theo dõi quá trình thực thi** và **đánh giá kết quả**. Bản ghi cho biết agent đã gọi cả hai công cụ. Để đánh giá câu trả lời, em còn phải đối chiếu thông tin thời tiết với dữ liệu công cụ trả về và kiểm tra xem kết quả phép cộng có đúng là 20 hay không.

## Liên hệ với dự án thực tập

Em có thể áp dụng cách phân tích này vào **MARSTRIAGE-AI**. Dựa vào mã tác vụ, em có thể theo dõi quá trình xử lý ảnh và kiểm tra xem hệ thống đã trả đủ 13 tệp đầu ra chưa. Để đánh giá chất lượng dự đoán, em cần đối chiếu lớp phủ phân vùng với ảnh gốc. Một tác vụ vẫn có thể hoàn tất thành công dù đường biên dự đoán lại bám theo mép bóng đổ thay vì mép tảng đá.

## Hình ảnh sự kiện

![Sinh viên tham dự Cloud Mastery ngày 14/11/2026](../../../static/images/4-EventParticipated/event-2.png)
