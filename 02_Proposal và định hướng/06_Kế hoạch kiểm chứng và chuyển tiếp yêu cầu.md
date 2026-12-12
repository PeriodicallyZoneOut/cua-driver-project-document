# Kế hoạch kiểm chứng và chuyển tiếp yêu cầu

Ngày cập nhật: 12/12/2026. Đây là kế hoạch, chưa có kết quả chạy mới. Căn cứ: mục 6.3.2 và 7.2.3 của báo cáo khảo sát; xem [định hướng](<04_Định hướng cập nhật từ khảo sát hệ thống.md>) và [kiến trúc ứng viên](<05_Kiến trúc và MVP ứng viên ưu tiên.md>).

## 1. Các mốc quyết định

| Mốc | Công việc | Đầu ra/điều kiện qua mốc |
|---|---|---|
| Chọn ngách | Biểu quyết, kiểm tra trọng số, thống nhất với thầy | Biên bản chọn một ngách, người dùng, scope, baseline/oracle |
| Kiểm tra khả thi | Một host, fixture và collector; capture/verify một lỗi | Bằng chứng tái hiện, baseline ổn định, lỗi được oracle xác nhận |
| MVP | Hoàn thiện plugin/sidecar và các module cần thiết | Cài/chạy được theo hướng dẫn, có log và xử lý lỗi |
| Đánh giá | Chạy testbench cố định và các đối chứng | Dữ liệu cả ca đúng, lỗi, timeout và giới hạn |
| Handoff | Tổng hợp nguồn, kết quả, hạn chế và tài liệu sử dụng | Báo cáo phân biệt kết quả thực nghiệm với giả thuyết |

## 2. Testbench của ứng viên frontend debugging

Báo cáo đề xuất 18 lỗi thuộc sáu nhóm, mỗi nhóm ba lỗi. Đây là quy mô mục tiêu sau mốc khả thi, chưa phải dữ liệu đã xây.

| Nhóm | Ca lỗi dự kiến |
|---|---|
| Runtime JavaScript | Handler exception; dữ liệu chưa tải; vòng render lặp |
| Mạng/tài nguyên | CORS; ảnh/font 404; sai API URL |
| Bố cục/CSS | Tràn chữ; modal bị che; lỗi breakpoint |
| Trạng thái hiển thị | Disabled sai; màu dark mode khó đọc; danh sách không cập nhật |
| Layout shift/hiệu năng | Ảnh thiếu kích thước; font tải muộn; tác vụ dài chặn nhập |
| Hồi quy khi sửa | CSS rò component; z-index che menu; đổi class làm mất style |

Mỗi ca cần commit sạch, patch cài lỗi, bước tái hiện, dữ liệu/viewport, expected behavior và oracle độc lập. Bổ sung thay đổi hợp lệ và lượt không đổi để đo báo nhầm. Oracle kết hợp assertion hành vi, bằng chứng ảnh được duyệt và runtime theo từng ca; console sạch không đủ chứng minh đúng UI.

## 3. Đối chứng và tiêu chí đánh giá

- B0: coding agent có mã/test nhưng không có trình duyệt.
- B1: coding agent với một bộ browser MCP primitive được chọn và cố định.
- B2: cùng agent với plugin/sidecar đề xuất.

B1–B2 là đối chứng chính cho giá trị tổng hợp bằng chứng; B0 cho thấy ảnh hưởng của việc bổ sung truy cập trình duyệt, không cô lập riêng đóng góp plugin. Giữ cùng model/config, fixture, nhiệm vụ, quyền sửa mã và điều kiện đầu. Không chỉ dùng số tool call bằng nhau làm ngân sách công bằng vì một tool tổng hợp có thể làm nhiều thao tác; ghi cả giới hạn thời gian và tài nguyên thực tế.

Báo cáo đề xuất mỗi lỗi chạy ba lần: 18 × 3 × 3 cấu hình = 162 lượt sửa lỗi, chưa gồm ca sạch và ablation. Đây là kế hoạch cần kiểm tra ngân sách. Reset độc lập từng lượt và không lấy bản vá của cấu hình trước làm đầu vào cấu hình sau.

Chỉ số chính: tỷ lệ phát hiện lỗi đúng loại/vị trí, tỷ lệ sửa đúng không gây hồi quy, tỷ lệ báo nhầm trên ca hợp lệ, thời gian và mức can thiệp của lập trình viên. Ghi mẫu số, lỗi không phát hiện, timeout và phiên bản. Nếu báo cáo tài nguyên, ghi toàn pipeline. Ablation ảnh toàn trang/cắt vùng và có/không Source Mapper thực hiện sau khi MVP ổn định, với cùng tập ca.

## 4. Phân công theo module, chưa gán lại thành viên

Theo đề xuất năm vai trò trong báo cáo: (1) fixture và patch lỗi; (2) collector và source mapper; (3) baseline/diff; (4) MCP plugin và host integration; (5) harness/oracle/báo cáo. Nhóm xác nhận người phụ trách sau khi chốt ngách; tên người khảo sát một ngách không mặc nhiên là người sở hữu module triển khai.

## 5. Chuyển tiếp khảo sát người dùng

Các tài liệu trong `03_Kế hoạch thu thập yêu cầu/` được soạn cho hướng hỗ trợ kiểm thử GUI trước đây. Giữ nguyên câu trả lời/bảng hỏi lịch sử; không trình bày chúng như bằng chứng đã xác nhận nhu cầu frontend debugging.

Nếu chọn ngách ưu tiên, bảng hỏi phiên bản mới cần hướng tới frontend/full-stack developer dùng coding agent:

| Nội dung cần thu thập | Liên hệ yêu cầu sản phẩm |
|---|---|
| Quy trình tái hiện và gửi ảnh/log cho agent | Tool capture/verify và định dạng evidence |
| Các lỗi UI/runtime thường gặp | Ưu tiên nhóm lỗi và fixture sát thực tế |
| Host, framework, browser, dev server | Phạm vi tương thích đầu tiên |
| Cách xác nhận thay đổi chủ ý và hồi quy | Baseline approval, oracle, xử lý diff |
| Quyền truy cập source, local server và log | Profile riêng, allowlist, dữ liệu được phép lưu |
| Tình huống báo sai và thời gian chờ chấp nhận | Tiêu chí khả dụng và đánh giá |

Chỉ phát hành bảng hỏi mới sau khi nhóm chốt đối tượng. Nếu chọn ngách khác, thay các câu chuyên biệt theo đúng người dùng của ngách đó. Cập nhật phạm vi không đồng nghĩa đã thu thập được phản hồi mới.

## 6. Truy nguyên và trạng thái tài liệu

| Quyết định/nội dung | Nguồn trong báo cáo | Trạng thái |
|---|---|---|
| Computer Use Enhance là lõi chung | 6.1.2 | Định vị từ khảo sát |
| Bảy ngách, ba ứng viên ưu tiên | 6.4, 7.1, 7.2.2 | Xếp hạng dự thảo |
| Frontend plugin + local sidecar | 6.3.2 | Kiến trúc ứng viên |
| Testbench 18 lỗi và B0/B1/B2 | 6.3.2 | Kế hoạch, chưa có kết quả |
| Giữ execution contract, oracle riêng | 5.2, 6.2.1 | Nguyên tắc cần duy trì |
| Triển khai một host trước, dấu vết working tree | Bản cập nhật kiến trúc | Đề xuất cụ thể hóa, cần kiểm chứng |

Các bản context/định hướng cũ đã được gắn thông báo lịch sử. Khi có quyết định chính thức, cập nhật trạng thái ở bộ tài liệu 04–06 trước rồi viết proposal và kế hoạch khảo sát tương ứng; không dùng câu “đã chốt” trong bản lịch sử làm căn cứ cho scope hiện tại.
