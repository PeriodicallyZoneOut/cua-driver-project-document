# Danh mục tài liệu đồ án

## Định hướng hiện tại — cập nhật 12/12/2026

Nguồn mới: [Báo cáo khảo sát hệ thống: MCP Tools, Headless Browser và Computer Use](<Báo cáo Khảo sát Hệ thống _ AI Agent sử dụng MCP Tools, Headless Browser và Computer Use.md>) ([PDF nguồn](<Báo cáo Khảo sát Hệ thống _ AI Agent sử dụng MCP Tools, Headless Browser và Computer Use.pdf>)).

Khảo sát mở rộng từ Cua trajectory-to-tool sang bảy ngách ứng dụng dùng lõi quan sát, thực thi và kiểm chứng. Frontend Debugging là ứng viên ưu tiên sơ bộ, tiếp theo là Legacy Desktop RPA và Testing Desktop/Canvas. Điểm xếp hạng chưa phải kết quả thực nghiệm hoặc quyết định chính thức của nhóm/thầy.

Đọc bộ tài liệu cập nhật theo thứ tự:

1. [04 — Định hướng và thay đổi so với phương án cũ](<02_Proposal và định hướng/04_Định hướng cập nhật từ khảo sát hệ thống.md>).
2. [05 — Kiến trúc và MVP ứng viên ưu tiên](<02_Proposal và định hướng/05_Kiến trúc và MVP ứng viên ưu tiên.md>).
3. [06 — Kế hoạch kiểm chứng và chuyển tiếp khảo sát người dùng](<02_Proposal và định hướng/06_Kế hoạch kiểm chứng và chuyển tiếp yêu cầu.md>).

Ba tài liệu định hướng cũ bên dưới được giữ làm lịch sử và có thông báo ở đầu file. PDF nguồn chưa được biên soạn lại theo bộ tài liệu cập nhật.

## 1. Khảo sát thị trường

Thư mục: `01_Khảo sát thị trường/`

| Tài liệu | Vai trò |
|---|---|
| [Tài liệu khảo sát thị trường.md](<01_Khảo sát thị trường/Tài liệu khảo sát thị trường.md>) | Nội dung khảo sát chi tiết về công nghệ, sản phẩm và nghiên cứu liên quan |
| [Báo cáo khảo sát thị trường.md](<01_Khảo sát thị trường/Báo cáo khảo sát thị trường.md>) | Bản báo cáo khảo sát |
| [Báo cáo khảo sát thị trường.pdf](<01_Khảo sát thị trường/Báo cáo khảo sát thị trường.pdf>) | Bản PDF của báo cáo |

## 2. Proposal và định hướng

Thư mục: `02_Proposal và định hướng/`

| Tài liệu | Vai trò |
|---|---|
| [gui_agent_project_context.md](<02_Proposal và định hướng/gui_agent_project_context.md>) | Context đề tài, khung proposal, kiến trúc và giả thuyết thực nghiệm; chưa mặc định là bản proposal chính thức |
| [Định hướng tiếp theo đồ án.md](<02_Proposal và định hướng/Định hướng tiếp theo đồ án.md>) | Các quyết định thiết kế và định hướng triển khai |
| [Tóm tắt định hướng và lưu ý triển khai đồ án.md](<02_Proposal và định hướng/Tóm tắt định hướng và lưu ý triển khai đồ án.md>) | Scope MVP, module, lưu ý kỹ thuật và kế hoạch thực nghiệm đã tổng hợp |

## 3. Kế hoạch thu thập yêu cầu

Thư mục: `03_Kế hoạch thu thập yêu cầu/`

| Tài liệu | Vai trò |
|---|---|
| Kế hoạch thu thập yêu cầu người dùng.md (bản local chưa đưa vào commit này) | Kế hoạch về đối tượng, nội dung, phương pháp, tiến độ, phân công và xử lý yêu cầu; chưa có kết quả khảo sát |
| [Phân công xây dựng khảo sát yêu cầu người dùng.md](<03_Kế hoạch thu thập yêu cầu/Phân công xây dựng khảo sát yêu cầu người dùng.md>) | Phân công 36 câu/9 phần, đối tượng, quy mô mẫu và tổ chức khảo sát |
| Phân công triển khai khảo sát thử và chính thức.md (bản local) | Nhiệm vụ từng người, kênh tuyển mẫu, lịch thử/chính thức, theo dõi phản hồi và mẫu lời mời |
| Survey_form_content.md (bản local) | Bản nội dung câu hỏi để rà soát |
| Google Biểu mẫu — bản HTML (bản local) | Bản lưu form để kiểm tra nội dung và cấu hình tại thời điểm lưu |
| Thư mục cùng tên HTML, hậu tố `_files` | Tài nguyên đi kèm bản HTML; giữ cùng thư mục để bảo toàn đường dẫn tương đối |
| Example/Nhóm_09.pdf (bản local) | Tài liệu mẫu tham khảo, không phải kế hoạch hoặc kết quả khảo sát của đồ án hiện tại |

Bản kế hoạch dùng dàn ý: mục đích/phạm vi → đối tượng/nguồn → nội dung cần thu thập → phương pháp/công cụ → lịch/phân công → cách xử lý/phân tích → đầu ra/tiêu chí hoàn thành → phụ lục bảng hỏi. Proposal và khảo sát thị trường được dẫn chiếu để cung cấp bối cảnh.

Các file form hiện tại là tài liệu chuẩn bị khảo sát, không phải kết quả thu thập yêu cầu. Việc sắp xếp thư mục không chỉnh sửa câu hỏi hoặc cấu hình form.

Các bảng hỏi hiện tại hướng tới GUI testing; chưa đại diện cho nhu cầu frontend debugging hoặc các ngách mới. Kế hoạch điều chỉnh đối tượng và nội dung được ghi tại tài liệu 06, chưa tự động thay đổi form đang có.
