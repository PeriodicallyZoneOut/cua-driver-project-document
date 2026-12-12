# Định hướng cập nhật từ khảo sát hệ thống

Ngày cập nhật: 12/12/2026. Trạng thái: định hướng làm việc từ báo cáo khảo sát; chưa thay cho quyết định chọn đề tài của nhóm và giảng viên.

## 1. Nguồn và thứ tự đọc

Nguồn chính là [Báo cáo khảo sát hệ thống](<../Báo cáo Khảo sát Hệ thống _ AI Agent sử dụng MCP Tools, Headless Browser và Computer Use.md>), đặc biệt mục 5.2, 6.1, 6.3.2 và 7.1–7.2. Báo cáo gốc được giữ nguyên để truy nguyên lập luận và nguồn tham khảo. Bản cập nhật này tổng hợp nội dung đã có, không xác nhận lại độc lập mọi thông tin sản phẩm hoặc kết quả nghiên cứu được dẫn trong báo cáo.

Đọc tiếp [Kiến trúc và MVP ứng viên ưu tiên](<05_Kiến trúc và MVP ứng viên ưu tiên.md>) và [Kế hoạch kiểm chứng và chuyển tiếp yêu cầu](<06_Kế hoạch kiểm chứng và chuyển tiếp yêu cầu.md>).

## 2. Thay đổi trọng tâm

Hướng trước đây tập trung sinh Business MCP Tool từ Cua trajectory phục vụ kiểm thử GUI. Khảo sát mới mở rộng sang hệ thống agent sử dụng công cụ có cấu trúc, quan sát DOM/accessibility, trình duyệt và computer use; chọn một bài toán ứng dụng có người dùng, đầu ra và oracle rõ ràng trước khi chốt kỹ thuật.

| Nội dung | Định hướng trước | Định hướng theo khảo sát mới |
|---|---|---|
| Bài toán | Sinh tool từ thao tác mẫu để kiểm thử GUI | Lựa chọn một trong bảy ngách dựa trên nhu cầu và khả năng kiểm chứng |
| Vai trò Cua | Execution layer bắt buộc | Một phương án driver khi cần điều khiển desktop/GUI; không bắt buộc cho mọi ngách |
| Record và Tool Generator | Trung tâm pipeline | Tùy bài toán; trajectory phục vụ log, memory hoặc distillation khi cần |
| Plugin | Đầu ra có thể sinh từ workflow | Hình thức cung cấp năng lực cho agent; có thể là plugin do nhóm phát triển kèm sidecar |
| Quan sát | Chủ yếu state/screenshot của Cua | Chọn DOM/AX, ảnh, runtime log và trạng thái OS theo bài toán |
| Quy mô | Một số app, task và tool theo phương án cũ | Chốt fixture, oracle, baseline và giới hạn kỹ thuật riêng cho ngách được chọn |

MCP là giao thức, không phải một đường thực thi loại trừ DOM hoặc GUI: một MCP tool có thể bọc browser automation, API hoặc Cua. Headless là chế độ chạy trình duyệt, không đồng nghĩa DOM và không thay thế driver desktop. Phân biệt này cần được giữ trong proposal.

## 3. Bảy ngách và trạng thái lựa chọn

Các điểm dưới đây được chép từ bảng 7.1b của báo cáo: điểm dự thảo của người tổng hợp, chưa phải biểu quyết nhóm hoặc kết quả benchmark.

| Ngách | Người dùng chính | Điểm dự thảo | Điều kiện quan trọng |
|---|---|---:|---|
| Frontend Debugging & Visual-Runtime Inspection | Lập trình viên dùng coding agent | 8,60 | Baseline theo thay đổi mã, diff vùng, liên kết bằng chứng runtime với mã nguồn |
| Local-First Legacy Desktop RPA | Nhân viên vận hành, IT nội bộ | 8,28 | Một app desktop, dữ liệu mẫu, UIA/ảnh và oracle DB/tệp |
| AI-Augmented Software Testing | QA/kỹ sư phần mềm | 8,20 | Thu hẹp Desktop/Canvas; oracle độc lập, tránh che lỗi bằng self-healing |
| WebMCP / Browser Plugin | Người dùng tác vụ web trên phiên được phép | 8,08 | Fixture, quyền theo origin và giới hạn phiên |
| Deep Web Extraction & Monitoring | Người thu thập/theo dõi dữ liệu | 7,85 | Nguồn được phép, ground truth về trường và độ đầy đủ |
| Assistive OS / Accessibility Copilot | Người cần hỗ trợ tiếp cận máy tính | 7,80 | Đánh giá khả dụng với người dùng phù hợp, quyền dừng/hủy |
| Non-Realtime Game QA | Nhà phát triển game, QA game | 7,75 | Game theo lượt, seed cố định, bug oracle; không chỉ đo thắng game |

Ba ứng viên ưu tiên trong báo cáo là frontend debugging, desktop RPA và testing Desktop/Canvas. Không triển khai cả bảy. Frontend debugging là phương án được mô tả chi tiết để chuẩn bị lựa chọn; chưa ghi nhận nhóm hoặc thầy đã phê duyệt.

## 4. Lõi chung và hình thức sản phẩm

Computer Use Enhance được hiểu là nhóm kỹ thuật lựa chọn theo nhu cầu: rút gọn quan sát, grounding, kiểm chứng trạng thái, quản lý phiên/bộ nhớ và kiểm soát quyền. Không yêu cầu cài toàn bộ kỹ thuật đã khảo sát.

| Hình thức | Phù hợp khi |
|---|---|
| Plugin mỏng | Tích hợp đơn giản, ít trạng thái; riêng việc bọc công cụ chưa đủ làm đóng góp |
| Plugin + local sidecar | Agent host sẵn có, cần giữ phiên, xử lý ảnh/log và lưu bằng chứng cục bộ |
| Browser extension + local relay | Cần làm việc trên tab/phiên trình duyệt được người dùng cấp quyền |
| Standalone runtime | Cần vòng lặp dài hoặc giao diện độc lập cho người dùng |

Nếu chọn frontend debugging, sản phẩm là một plugin debug kèm dịch vụ cục bộ do nhóm xây dựng. Không cần mỗi action thành một plugin; không bắt buộc người dùng record để sinh plugin; không xây marketplace. Nếu chọn RPA/testing, trajectory-to-workflow có thể được giữ lại với execution contract và kiểm định riêng.

## 5. Nội dung còn phải chốt

1. Nhóm thống nhất điểm và kiểm tra độ nhạy trọng số theo phần 7 của báo cáo; ghi biên bản lựa chọn ngách.
2. Xác nhận phạm vi với giảng viên: người dùng, đầu ra, câu hỏi đánh giá và giới hạn.
3. Chọn một host/môi trường đầu tiên, fixture, oracle và baseline cụ thể.
4. Chỉ sau đó khóa proposal, phân công triển khai và cập nhật bảng hỏi người dùng.

Không suy diễn điểm xếp hạng thành bằng chứng hệ thống đã hiệu quả; không dùng kết quả đếm payload DOM/AX trong mini PoC làm kết quả end-to-end; không giữ cam kết cũ về số app/tool hoặc phân vai model khi chưa đối chiếu với ngách mới.
