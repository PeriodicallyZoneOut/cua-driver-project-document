# Tóm tắt định hướng và lưu ý triển khai đồ án

> **Tài liệu lịch sử — 12/12/2026:** “Định hướng đã chốt” bên dưới mô tả giai đoạn cũ. Hiện nhóm có khảo sát bảy ngách và danh sách ứng viên, chưa có quyết định cuối cùng trong nguồn. Đọc [04 — Định hướng cập nhật](<04_Định hướng cập nhật từ khảo sát hệ thống.md>), [05 — Kiến trúc ứng viên](<05_Kiến trúc và MVP ứng viên ưu tiên.md>) và [06 — Kế hoạch kiểm chứng](<06_Kế hoạch kiểm chứng và chuyển tiếp yêu cầu.md>) để theo dõi hướng mới.

## 1. Định hướng đã chốt

Xây dựng hệ thống **sinh bán tự động Business MCP Tool từ trajectory ghi qua Cua**, có người review, để agent tái sử dụng trong kiểm thử GUI. Đánh giá liệu lớp tool nghiệp vụ có giảm chi phí và thời gian thực thi so với agent gọi trực tiếp Cua primitives, trong khi vẫn bảo đảm kiểm tra đúng kết quả.

```text
Workflow mẫu thực hiện qua Cua → Trajectory + nhãn nghiệp vụ
    → AI sinh ToolDefinition + execution mapping DSL
    → Validate → Người review → Chạy xác minh → Publish MCP tool

Yêu cầu kiểm thử → Test Agent/Planner → Business MCP Tool
    → Executor → Cua primitives → Ứng dụng
    → Oracle độc lập + Log/metrics
```

**Đóng góp trọng tâm:** chuyển trajectory thành tool có tham số, xác minh khả năng tái sử dụng và đánh giá bằng thực nghiệm. MCP là giao diện công bố tool; Cua là driver có sẵn. Không xây lại hai thành phần này.

## 2. Scope MVP

- Một nền tảng, hai ứng dụng có thể reset; khoảng tám kịch bản và 3–5 business tool.
- Đầu vào generator: trajectory đã ghi qua Cua + nhãn nghiệp vụ ngắn; bổ sung requirement khi cần xác định ràng buộc và kết quả mong đợi.
- Đầu ra: schema tham số + execution mapping theo DSL giới hạn; chưa sinh mã nguồn tùy ý.
- Người review trước khi publish; các lượt thực thi thông thường chạy tự động.
- Tool phải chạy được với dữ liệu mới, không chỉ replay đúng dữ liệu demo.
- Ưu tiên UI tree/accessibility khi môi trường hỗ trợ. Nếu dùng tọa độ, giới hạn môi trường cửa sổ/layout và ghi rõ điều kiện chạy.
- Có test hợp lệ, không hợp lệ và một số lỗi cài có chủ đích để kiểm tra khả năng phát hiện lỗi.
- Giao diện chỉ cần đủ review tool, chạy test và xem kết quả/bằng chứng.

**Ngoài scope:** autonomous exploration toàn ứng dụng, full self-healing, hỗ trợ mọi layout/scale, benchmark đa nền tảng, huấn luyện model, DSL tổng quát.

## 3. Các module cần phát triển

| Module | Trách nhiệm |
|---|---|
| Cua Adapter & Trajectory Store | Kết nối Cua, tiếp nhận/chuẩn hóa trajectory, lưu action và metadata trạng thái |
| Tool Generator | Dùng AI đề xuất tên, mô tả, tham số, schema và execution mapping |
| Validator & Review | Kiểm tra schema, action hợp lệ, tham chiếu biến; cho người sửa/duyệt và chạy xác minh |
| Tool Registry / MCP Server | Lưu phiên bản và công bố tool để agent khám phá/gọi |
| Tool Executor | Diễn giải DSL, bind tham số, định vị phần tử trong phạm vi hỗ trợ, chờ trạng thái, gọi Cua và trả kết quả/lỗi |
| Test Agent / Planner | Nhận yêu cầu, chọn tool/dữ liệu và tạo kế hoạch kiểm thử có cấu trúc |
| Oracle & Experiment Logger | Đối chiếu actual với expected độc lập, lưu bằng chứng, phân loại lỗi và tổng hợp metrics |

Đây là các module logic; không bắt buộc triển khai thành các service riêng. Review UI/CLI và màn hình kết quả có thể nằm trong cùng một ứng dụng đơn giản.

## 4. Những điểm then chốt cần chú ý

### 4.1. Kiểm chứng khả năng của Cua trước khi xây phần còn lại

- Chốt phiên bản driver, nền tảng và ứng dụng thử nghiệm; kiểm tra schema/tool thực tế thay vì dựa vào ví dụ minh họa.
- Chạy thử một workflow hoàn chỉnh: quan sát → thao tác → ghi trajectory → reset → chạy lại.
- Xác nhận UI state có đủ dữ liệu để tìm phần tử hay không. Kết quả này quyết định chiến lược locator và phạm vi MVP.
- Không mặc định recorder ghi được mọi thao tác chuột/phím vật lý; MVP dùng bản ghi các thao tác được thực hiện qua Cua, trừ khi đã xác minh hoặc xây lớp capture riêng.

### 4.2. Phân biệt tham số hóa với replay

- Giá trị nhập trong demo phải được chuyển thành tham số khi phù hợp, thay vì giữ nguyên hằng số.
- Một demo không đủ để suy ra mọi business rule. Giới hạn số lượng, định dạng hoặc điều kiện nghiệp vụ phải có căn cứ từ requirement/người duyệt.
- Nếu người dùng đã cắt sẵn trajectory và gắn nhãn từng nghiệp vụ, không tuyên bố hệ thống tự phân đoạn workflow tùy ý.
- Schema hợp lệ chỉ chứng minh cấu trúc hợp lệ; không chứng minh tool đúng nghiệp vụ.

### 4.3. Định vị UI là phần phải triển khai thật

- Tên semantic như `username_field` chỉ là mô tả; executor phải có cách tìm được phần tử đó trên trạng thái hiện tại.
- Nếu dùng UI tree, định nghĩa rõ thuộc tính dùng để khớp và cách báo lỗi khi không tìm thấy hoặc có nhiều kết quả. Không mặc định ID/index cũ bền qua các session.
- Nếu dùng tọa độ, có thể lấy từ trajectory; tool không tự nhiên chịu được cửa sổ di chuyển hoặc đổi layout.
- Tọa độ tương đối có thể xử lý một số thay đổi vị trí, nhưng nhân tỷ lệ không bảo đảm đúng khi UI bố trí lại.
- Chốt điều kiện hỗ trợ cụ thể. Không biến xử lý mọi scale/layout thành yêu cầu ngầm của MVP.

### 4.4. Tách thao tác thành công khỏi test PASS

- Oracle bám vào expected outcome từ requirement được xác nhận độc lập, không chỉ tin tool/agent tự báo thành công.
- Ví dụ: sai mật khẩu và ứng dụng từ chối đúng → test PASS; sai mật khẩu nhưng vẫn đăng nhập được → test FAIL; không tìm được ô nhập → lỗi thực thi/chưa đánh giá được.
- Tool đăng nhập hợp lệ có thể dùng để chuẩn bị trạng thái. Negative test cần contract cho phép trả về kết quả bị từ chối để oracle đánh giá.
- Ngoài happy path, dùng một số lỗi cài có chủ đích như sai tổng tiền, bỏ validation hoặc không lưu dữ liệu để đo phát hiện lỗi, bỏ sót và báo lỗi nhầm.
- Không để generator tự suy ra cả hành vi lẫn expected outcome từ cùng demo rồi coi đó là bằng chứng độc lập về độ đúng.

### 4.5. Kiểm soát trạng thái và retry

- Mỗi task có: initial state, test data, expected state, reset procedure và oracle.
- Reset giữa các lượt để tránh dữ liệu/session của lượt trước ảnh hưởng kết quả.
- Dùng timeout và chờ điều kiện rõ ràng; giữ log khi thất bại.
- Không retry mù thao tác có tác dụng phụ như tạo đơn hàng: cần kiểm tra đã tạo hay chưa để tránh tạo trùng.
- Fallback về primitives phải được ghi riêng; không tính thành công nhờ fallback là bằng chứng tool sinh ra tự chạy đúng.

### 4.6. Đánh giá generator riêng với đánh giá agent

- Lưu bản AI sinh ban đầu và bản sau review; đo thời gian review, loại chỉnh sửa và tỷ lệ cần sửa.
- Tách dữ liệu demo, dữ liệu dùng để chỉnh/xác minh và dữ liệu đánh giá cuối. Không chỉnh tool theo tập đánh giá rồi báo đó là dữ liệu chưa thấy.
- Kiểm tra input mới và, nếu khả thi, workflow mới ghép từ các tool đã có. Không suy rộng kết quả này thành khả năng xử lý nghiệp vụ hoàn toàn mới.
- Nếu người duyệt viết lại phần lớn mapping, phải phản ánh điều đó khi kết luận về mức tự động hóa của generator.

## 5. Thực nghiệm cần thực hiện

### Hai cấu hình chính

| Cấu hình | Luồng thực thi |
|---|---|
| Baseline | Agent → Cua primitives → Ứng dụng → Oracle |
| Proposed | Agent → Tool AI sinh, đã review → Executor → Cua primitives → Ứng dụng → Oracle |

Dùng cùng model/version và thiết lập agent, task, dữ liệu, trạng thái ban đầu và oracle; chạy lặp nhiều lần. Ghi rõ proposed có tri thức được chuẩn bị từ demo và báo chi phí chuẩn bị riêng. Không lấy cùng số agent-visible tool calls làm giới hạn công bằng vì một business tool chứa nhiều primitives.

| Nhóm chỉ số | Nội dung |
|---|---|
| Thực thi | Task completion, lỗi executor, retry/fallback, latency, agent-visible calls và số primitives thực chạy |
| Chi phí | LLM calls/tokens của toàn pipeline, gồm cả resolver nếu dùng LLM; chi phí sinh/xác minh tool và chi phí chạy |
| Chất lượng tool | Schema validity, chạy đúng với input mới, mức và thời gian chỉnh sửa của người review |
| Chất lượng kiểm thử | Phát hiện lỗi đã cài, bỏ sót, báo lỗi nhầm; phân biệt test FAIL với lỗi thực thi |

Báo công sức con người riêng với chi phí API; xem xét số lần tái sử dụng cần để bù chi phí tạo tool. Báo kết quả theo task, gồm cả lượt thất bại; không chỉ chọn demo thành công. Hai ứng dụng/tám kịch bản là phạm vi thực nghiệm nhỏ, không đủ để khẳng định hiệu quả trên mọi GUI.

### Đối chứng mở rộng nếu còn thời gian

Người lập trình dùng cùng trajectory/requirement để tự viết schema và mapping, rồi chạy trên **cùng executor/resolver và Cua** như proposed. Tọa độ có thể lấy từ trajectory; không yêu cầu tự viết driver hoặc hệ thống định vị khác.

Đối chứng này đánh giá công sức và chất lượng **khâu tạo tool bằng AI**. Đây không phải cấu hình bắt buộc của MVP. Nếu không thực hiện, kết luận chính giới hạn ở hiệu quả pipeline so với primitive agent; chưa kết luận AI tạo tool tốt hơn viết tay.

## 6. Thứ tự triển khai

1. **Thử tính khả thi:** một app, một workflow, xác minh Cua/record/UI state/reset.
2. **Dựng baseline và oracle:** chạy primitives, chấm kết quả độc lập, thu metrics.
3. **Chốt ToolDefinition và DSL:** dựng executor chạy được một mapping mẫu để xác minh thiết kế trước khi nối generator.
4. **Thêm AI generator, validation và review:** kiểm tra tool với dữ liệu mới rồi publish qua MCP.
5. **Mở rộng phạm vi:** hoàn thiện hai app, các task, negative test và lỗi cài có chủ đích.
6. **Thực nghiệm và báo cáo:** chạy lặp, phân tích lỗi, tổng chi phí và giới hạn; không giả định proposed luôn thắng.

## 7. Cách trình bày khi bảo vệ

- Nhấn mạnh phần nhóm tự xây: trajectory-to-tool, validation, execution mapping, oracle và đánh giá thực nghiệm.
- Trình bày đóng góp theo phạm vi đã thực hiện; không lấy việc dùng MCP hoặc ghép nhiều framework làm bằng chứng về tính mới.
- Dùng cách viết “trong phạm vi nguồn đã khảo sát” thay cho khẳng định “chưa có công trình nào”.
- Cập nhật proposal/context thống nhất với quyết định MVP: DSL thay vì code tùy ý, phạm vi nền tảng, quy trình review và cấu hình model.
- Ưu tiên lõi chạy đúng và bằng chứng thực nghiệm trước dashboard hoặc tính năng mở rộng.

**Tiêu chí hoàn thành:** pipeline chạy xuyên suốt; tool tái sử dụng được với dữ liệu mới; oracle phân biệt kết quả ứng dụng với lỗi thực thi; có số liệu so sánh và báo cáo trung thực công sức review, chi phí chuẩn bị cùng giới hạn UI.
