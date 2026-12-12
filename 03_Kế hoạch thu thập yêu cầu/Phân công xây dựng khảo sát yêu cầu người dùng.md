# Phân công xây dựng khảo sát yêu cầu người dùng

## 1. Mục tiêu và quy mô

- Thu thập yêu cầu cho hệ thống sinh bán tự động thao tác kiểm thử tái sử dụng từ trajectory GUI, có người review, rồi tự động thực thi qua Cua.
- Bảng hỏi gồm **36 câu trắc nghiệm, chia 9 phần, mỗi phần 4 câu**.
- Mục tiêu **60 phản hồi hợp lệ**. Đây là quy mô phục vụ thăm dò và ưu tiên yêu cầu MVP, không phải ngưỡng bảo đảm tính đại diện thống kê.
- Khảo sát thử với 5–8 người trước khi phát hành chính thức. Nếu thay đổi đáng kể câu hỏi, không gộp phản hồi thử vào mẫu chính.

## 2. Phân công viết câu hỏi

| Phần | Câu | Người phụ trách | Bốn nội dung cần làm sáng tỏ |
|---|---|---|---|
| **1. Đối tượng người dùng** | 1–4 | **Tường** | (1) Vai trò chính; (2) kinh nghiệm kiểm thử; (3) mức thành thạo lập trình; (4) mức kinh nghiệm sử dụng automation |
| **2. Bối cảnh kiểm thử hiện tại** | 5–8 | **Tú** | (1) Loại ứng dụng/nền tảng đang kiểm thử; (2) tần suất chạy kiểm thử; (3) quy mô bộ test thường dùng; (4) công cụ/cách thực hiện hiện tại |
| **3. Khó khăn và nhu cầu ưu tiên** | 9–12 | **Tường** | (1) Công đoạn tốn công nhất; (2) mức độ thao tác lặp lại; (3) khó khăn bảo trì khi UI hoặc dữ liệu thay đổi; (4) tối đa ba vấn đề ưu tiên giải quyết |
| **4. Cung cấp yêu cầu và thao tác mẫu** | 13–16 | **Nam Anh** | (1) Tài liệu/đầu vào người dùng đang có; (2) cách muốn cung cấp workflow mẫu; (3) mức sẵn sàng thực hiện và ghi mẫu; (4) mức chi tiết có thể cung cấp về dữ liệu và điều kiện nghiệp vụ |
| **5. Sinh và tái sử dụng thao tác kiểm thử** | 17–20 | **Nam Anh** | (1) Nhu cầu thay dữ liệu đầu vào cho cùng thao tác; (2) nhu cầu dùng lại thao tác giữa các test; (3) nhu cầu ghép thao tác thành workflow mới; (4) cách muốn quản lý/cập nhật phiên bản thao tác dùng chung |
| **6. Review và mức độ tự động hóa** | 21–24 | **Hòa** | (1) Nội dung cần xem trước khi duyệt; (2) hình thức chỉnh sửa phù hợp năng lực người dùng; (3) thời điểm hệ thống được tự chạy hoặc phải xin xác nhận; (4) cách xử lý khi AI không chắc chắn |
| **7. Thực thi và xử lý lỗi** | 25–28 | **Tú** | (1) Cách kích hoạt chạy test; (2) nhu cầu chạy nhiều bộ dữ liệu; (3) nhu cầu theo dõi/dừng/chạy lại; (4) hành vi mong muốn khi không tìm thấy phần tử hoặc UI thay đổi |
| **8. Xác minh kết quả và báo cáo** | 29–32 | **Toàn** | (1) Cách cung cấp kết quả mong đợi; (2) loại sai lệch/lỗi cần phát hiện; (3) bằng chứng cần xem để xác nhận kết quả; (4) đầu ra báo cáo hoặc định dạng xuất cần ưu tiên |
| **9. Ràng buộc và tiêu chí chấp nhận** | 33–36 | **Toàn** | (1) Công sức thiết lập/review chấp nhận được; (2) ưu tiên giữa tốc độ và độ tin cậy; (3) ngân sách chấp nhận; (4) ràng buộc triển khai và sử dụng dữ liệu với dịch vụ AI |

Mỗi nội dung tương ứng một câu chính. Không mở rộng thành nhiều câu con bắt buộc khiến số câu thực tế vượt 36. Với nội dung gồm nhiều lựa chọn, dùng câu chọn nhiều hoặc chọn ưu tiên thay vì hỏi đồng thời nhiều mức đánh giá độc lập.

## 3. Trách nhiệm bổ sung và rà soát chéo

| Thành viên | Số câu soạn | Công việc bổ sung | Phần rà soát chéo |
|---|---:|---|---|
| Tú | 8 | Kiểm tra các lựa chọn về môi trường và thao tác có sát trải nghiệm kiểm thử thực tế | Phần 4–5 |
| Nam Anh | 8 | Thống nhất cách gọi thao tác mẫu, dữ liệu đầu vào và thao tác tái sử dụng | Phần 1 và 3 |
| Toàn | 8 | Đề xuất cách mã hóa câu trả lời và tổng hợp kết quả theo nhóm người dùng | Phần 2 và 7 |
| Tường | 8 | Viết lời giới thiệu, điều kiện đối tượng phù hợp và hướng dẫn trả lời | Phần 8–9 |
| Hòa | 4 | Tổng hợp biểu mẫu, thống nhất thang đo, kiểm tra trùng lặp/phân nhánh và điều phối khảo sát thử | Toàn bộ biểu mẫu; phần 6 do Toàn rà soát thêm |

Hòa có ít câu hơn để dành công sức tích hợp và kiểm soát chất lượng biểu mẫu. Mỗi người bàn giao: câu hỏi, phương án trả lời, kiểu chọn, bắt buộc/tùy chọn, điều kiện hiển thị và quyết định yêu cầu sản phẩm mà câu trả lời sẽ hỗ trợ.

## 4. Đối tượng và lượng người cần khảo sát

| Đối tượng | Số phản hồi hợp lệ mục tiêu | Thông tin cần khai thác |
|---|---:|---|
| Manual tester / QA chủ yếu kiểm thử thủ công | **20** | Thao tác lặp lại, công sức ghi mẫu, nhu cầu review dễ hiểu và không cần lập trình |
| Automation tester / QA engineer chủ yếu làm automation | **20** | Công sức tạo/bảo trì test, tái sử dụng workflow và độ tin cậy khi chạy |
| Developer có trực tiếp viết/chạy GUI hoặc E2E test | **10** | Tích hợp quy trình phát triển, debug và xác minh kết quả |
| QA lead / Test lead / người phụ trách chất lượng | **5** | Ưu tiên sản phẩm, báo cáo, chi phí và điều kiện áp dụng |
| Sinh viên năm cuối / thực tập sinh có kinh nghiệm kiểm thử dự án | **5** | Khả năng học sử dụng, nhu cầu hướng dẫn và mức dễ hiểu của sản phẩm |
| **Tổng** | **60** | |

### Phân công tiếp cận người trả lời

| Thành viên | Manual QA | Automation QA | Developer | Lead | Sinh viên/thực tập sinh | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| Tú | 4 | 4 | 2 | 1 | 1 | **12** |
| Nam Anh | 4 | 4 | 2 | 1 | 1 | **12** |
| Toàn | 4 | 4 | 2 | 1 | 1 | **12** |
| Hòa | 4 | 4 | 2 | 1 | 1 | **12** |
| Tường | 4 | 4 | 2 | 1 | 1 | **12** |
| **Tổng** | **20** | **20** | **10** | **5** | **5** | **60** |

- Đây là phân bổ điều phối ban đầu; có thể đổi đầu mối theo quan hệ tiếp cận, nhưng giữ mục tiêu chung và tránh mời trùng người.
- Phân nhóm theo vai trò chính, mỗi người chỉ tính một lần. Ưu tiên người có kinh nghiệm kiểm thử ứng dụng thực tế; không yêu cầu biết Cua/MCP.
- Vai trò lead và sinh viên/thực tập sinh được tách riêng; người có nhiều vai trò chọn vai trò phản ánh công việc chính hiện tại.
- Có thể bắt đầu với tổng cộng 80–100 lời mời rồi điều chỉnh theo số phản hồi và cơ cấu thực nhận. Số lời mời không phải số phản hồi hợp lệ.
- Không thay mẫu chính bằng người chưa từng kiểm thử chỉ để đạt số lượng. Nếu thiếu nhóm nào, báo rõ cơ cấu thực tế và giới hạn kết luận.

## 5. Nguyên tắc soạn và xử lý khảo sát

- Hỏi về hiện trạng trước, sau đó mới giới thiệu ngắn và trung lập ý tưởng sản phẩm trước phần 4. Không khẳng định trước AI sẽ nhanh hơn, rẻ hơn hoặc chính xác hơn.
- Dùng ngôn ngữ người dùng: “thao tác kiểm thử dùng lại”, “ghi thao tác mẫu”; tránh yêu cầu chọn MCP, DSL hay kiến trúc backend.
- Ưu tiên chọn một, chọn nhiều có giới hạn, chọn khoảng hoặc thang mức độ nhất quán. Bổ sung “Không áp dụng/Chưa rõ” khi cần.
- Không mặc định mọi chức năng đều cần thiết; dùng câu chọn tối đa các ưu tiên để tạo cơ sở thu hẹp MVP.
- Có thể phân nhánh cho câu chuyên biệt; 36 là tổng số câu trong biểu mẫu, không bắt buộc mọi người trả lời đủ mọi câu.
- Phản hồi hợp lệ: đúng đối tượng, không trùng và hoàn thành các câu bắt buộc áp dụng. Không loại phản hồi chỉ vì người trả lời không thích AI hoặc không có nhu cầu dùng sản phẩm.
- Tổng hợp riêng manual QA và automation QA; thận trọng với tỷ lệ ở nhóm chỉ có năm người. Báo số người trả lời thực tế cho từng câu có phân nhánh.
- Mẫu tuyển qua quan hệ/cộng đồng/tự nguyện là mẫu phi xác suất: công bố cách tuyển và không suy rộng thành ý kiến của toàn ngành. Tham khảo [AAPOR Disclosure Standards](https://aapor.org/standards-and-ethics/disclosure-standards/).

## 6. Đầu ra cần hoàn thành

1. Bộ 36 câu trắc nghiệm được rà soát chéo và thống nhất phương án trả lời.
2. Biểu mẫu khảo sát cùng bản điều chỉnh sau khảo sát thử 5–8 người.
3. Tập phản hồi hợp lệ, mục tiêu 60 người, kèm thống kê cơ cấu đối tượng thực tế.
4. Bảng tổng hợp yêu cầu: nhu cầu → bằng chứng khảo sát → ưu tiên MVP/mở rộng → module liên quan.

Khảo sát xác định nhu cầu và tiêu chí chấp nhận của người dùng; hiệu quả kỹ thuật của hệ thống vẫn phải được chứng minh bằng thực nghiệm riêng.
