# Định hướng tiếp theo của đồ án

> **Tài liệu lịch sử — 12/12/2026:** các quyết định và số lượng app/tool trong bản này là đề xuất của hướng Cua trajectory-to-tool trước đây. Xem [định hướng cập nhật theo khảo sát hệ thống](<04_Định hướng cập nhật từ khảo sát hệ thống.md>) và các tài liệu 05–06 trước khi lập kế hoạch mới.

## AI kiểm thử GUI bằng Business MCP Tool sinh từ Cua trajectory

## 1. Mục tiêu của tài liệu

Tài liệu này biến kết quả khảo sát thị trường thành các quyết định thiết kế cụ thể. Mục tiêu không phải mở thêm phạm vi, mà là chốt một MVP có thể triển khai, đánh giá và bảo vệ được.

Core statement đề xuất:

> Hệ thống nhận trajectory GUI do Cua Driver ghi lại, sinh hoặc hỗ trợ người dùng hoàn thiện Business MCP Tool có schema tham số và execution mapping, sau đó đánh giá liệu abstraction này có giảm reasoning overhead của agent so với việc agent gọi trực tiếp Cua primitives hay không.

---

## 2. Ví dụ: từ Cua primitives đến Business MCP Tool

### 2.1. Tình huống kiểm thử

Task: đăng nhập bằng một tài khoản hợp lệ và xác nhận dashboard xuất hiện.

Ví dụ này minh họa một workflow đơn giản; API/argument chính xác của Cua có thể khác đôi chút theo hệ điều hành và phiên bản, nên implementation phải lấy schema runtime bằng `cua-driver describe <tool>`.

### 2.2. Baseline: agent gọi primitives trực tiếp

```text
Agent quan sát Login page
  1. get_window_state / screenshot
  2. click username field
  3. type_text("demo@example.com")
  4. click password field
  5. type_text("P@ssw0rd")
  6. click Login button
  7. get_window_state / screenshot
  8. kiểm tra Dashboard xuất hiện
```

Một trace khái niệm có thể được biểu diễn như sau:

```json
[
  { "tool": "click", "arguments": { "pid": 8421, "x": 488, "y": 322 } },
  { "tool": "type_text", "arguments": { "text": "demo@example.com" } },
  { "tool": "click", "arguments": { "pid": 8421, "x": 487, "y": 379 } },
  { "tool": "type_text", "arguments": { "text": "P@ssw0rd" } },
  { "tool": "click", "arguments": { "pid": 8421, "x": 537, "y": 446 } }
]
```

Khi `start_recording` đang bật, Cua ghi từng action-tool invocation thành một turn. Mỗi turn có `action.json` với tool/arguments/kết quả và, tùy platform/capture, các screenshot cùng UI state trước/sau action. Cua có thể replay đúng chuỗi đã ghi, nhưng bản thân replay chưa hiểu đó là thao tác “đăng nhập”.

### 2.3. Cách đơn giản nhất: YAML replay

Ta có thể chuyển trace thành YAML:

```yaml
name: replay_login_demo
steps:
  - click: { pid: 8421, x: 488, y: 322 }
  - type_text: { text: demo@example.com }
  - click: { pid: 8421, x: 487, y: 379 }
  - type_text: { text: P@ssw0rd }
  - click: { pid: 8421, x: 537, y: 446 }
```

Đây là một artifact hữu ích để replay/regression, nhưng **vẫn là macro/script**:

- dữ liệu bị hằng số hóa;
- tọa độ có thể hỏng khi layout thay đổi;
- agent không biết tên/ý nghĩa nghiệp vụ của workflow;
- không có schema để agent truyền input mới;
- không có precondition hoặc success condition chuẩn;
- không có cách phân biệt lỗi locator, lỗi input và lỗi nghiệp vụ.

Việc “xâu chuỗi YAML primitives rồi đặt tên `login`” chỉ là **bước khởi đầu**, chưa đủ để gọi là Tool Generator AI.

### 2.4. Abstraction mong muốn: Business MCP Tool

Tool Generator nhận trajectory, UI state, requirement hoặc một nhãn ngắn của người dùng; sau đó tạo đề xuất tool ở mức nghiệp vụ:

```yaml
name: login
description: Đăng nhập vào ứng dụng bằng tài khoản hợp lệ và xác nhận dashboard được mở.
inputSchema:
  type: object
  required: [username, password]
  properties:
    username:
      type: string
      description: Email hoặc tên đăng nhập hợp lệ.
    password:
      type: string
      description: Mật khẩu tương ứng.
      format: password
preconditions:
  - Login form is visible.
successCondition:
  - Main dashboard is visible.
executionMapping:
  - observe: { target: login_form }
  - click: { target: username_field }
  - type_text: { value: "$username" }
  - click: { target: password_field }
  - type_text: { value: "$password" }
  - click: { target: login_button }
  - assert: { target: dashboard }
failureHandling:
  - if: login_error_visible
    return: INVALID_CREDENTIALS_OR_LOGIN_FAILURE
```

Sau validation, tool được publish qua MCP. Proposed Agent chỉ cần gọi:

```json
{
  "name": "login",
  "arguments": {
    "username": "new.user@example.com",
    "password": "new-password"
  }
}
```

Tool executor/interpreter đọc `executionMapping`, resolve target UI thành element/coordinate hợp lệ ở runtime, rồi gọi Cua primitives. Như vậy, Cua vẫn thực hiện các thao tác vật lý; abstraction chỉ thay đổi những gì agent phải suy luận và gọi trực tiếp.

### 2.5. Phần thực sự phải giải trong đề tài

| Thành phần | Macro/YAML replay | Business MCP Tool của đề tài |
|---|---|---|
| Tên workflow | Có thể đặt thủ công | Sinh/đề xuất từ trajectory + ngữ cảnh, có review |
| Giá trị nhập | Hằng số | Parameter có type và constraint |
| Định vị UI | Tọa độ/element cũ | Target semantic hoặc locator có kiểm tra runtime |
| Ý nghĩa nghiệp vụ | Không có | Name, description, precondition, success condition |
| Gọi bởi agent | Không discover tự nhiên | Publish với MCP schema |
| Kiểm tra trước chạy | Ít hoặc không có | Validate schema và precondition |
| Kết quả | Thành công/lỗi primitive | Result/error nghiệp vụ có cấu trúc |
| Khả năng tái sử dụng | Chạy lại demo cũ | Chạy với input mới và state hợp lệ |

MVP không cần giải hoàn hảo mọi hàng trong bảng. Tuy nhiên phải giải ít nhất parameterization, schema publication, validation và end-state assertion; nếu không, đóng góp chỉ là record/replay được bọc bằng MCP.

---

## 3. Các câu hỏi cần chốt và câu trả lời đề xuất

### Q1. Đóng góp cốt lõi của đồ án là gì?

**Câu trả lời đề xuất:** Không tuyên bố phát minh GUI automation, record/replay hay MCP. Đóng góp là pipeline bán tự động chuyển Cua trajectory thành **Business MCP Tool có parameter schema, execution mapping và validation**, rồi so sánh định lượng với direct Cua primitive use.

**Quyết định:** Chọn mức đóng góp “tool generation có human review”, không hứa fully autonomous tool synthesis.

### Q2. Trajectory đầu vào sẽ được tạo như thế nào?

**Câu trả lời đề xuất:** Dùng Baseline Agent hoặc một harness điều khiển Cua để thực hiện một workflow mẫu trong khi `start_recording` đang bật. Người dùng/người kiểm thử cung cấp thêm nhãn nghiệp vụ ngắn, ví dụ `login` hoặc `create_order`.

**Lý do:** Cua recorder lưu các tool call do Cua nhận được. Không nên mô tả nó là bộ ghi mọi thao tác chuột/bàn phím vật lý của người dùng nếu chưa có lớp capture human input riêng.

**Quyết định MVP:** `Trajectory + short business label + optional human edit` là đầu vào của Tool Generator.

### Q3. Có cần sinh code thực thi TypeScript/Python không?

**Câu trả lời đề xuất:** Không trong MVP. Sinh JSON/YAML theo schema cố định và dùng interpreter do nhóm viết để map step sang Cua primitive.

**Lý do:** Code tự sinh tùy ý tạo rủi ro bảo mật, khó validate, khó debug và khó tái lập thí nghiệm. DSL giới hạn giúp Plan Compiler kiểm tra tool name, parameter và action được phép trước khi thao tác GUI.

**Quyết định:** Generated artifact là `ToolDefinition + ExecutionMapping DSL`, không phải arbitrary generated source code.

### Q4. YAML primitive chain khác gì Tool abstraction?

**Câu trả lời đề xuất:** YAML chain là implementation detail của tool. Tool abstraction là contract agent-facing gồm name, description, input schema, preconditions, success condition, version và structured result.

**Quyết định:** Báo cáo và prototype phải lưu cả hai lớp:

```text
Business MCP Tool contract
        ↓
Execution mapping DSL/YAML
        ↓
Cua primitives
```

### Q5. Parameter nào được sinh tự động, parameter nào do người duyệt?

**Câu trả lời đề xuất:** Tool Generator đề xuất parameter candidates từ `type_text`, `set_value`, lựa chọn dropdown và một số giá trị action. Người dùng duyệt/chỉnh sửa tên, kiểu, required/optional và constraint trước khi publish.

**Quyết định MVP:** Chỉ hỗ trợ parameter kiểu `string`, `number`, `boolean`, enum đơn giản; chưa tự suy regex phức tạp hoặc business rule sâu.

### Q6. Tool sẽ định vị phần tử GUI thế nào?

**Câu trả lời đề xuất:** Ưu tiên accessibility/UI-tree/element reference khi driver và app hỗ trợ; dùng tọa độ chỉ như fallback được ghi rõ trong tool definition.

**Lý do:** Replaying element index có thể không ổn định giữa session; tọa độ càng dễ hỏng khi layout, scale hoặc cửa sổ thay đổi. Tool cần có bước observe trước action và xác minh target đủ điều kiện.

**Quyết định MVP:** Giới hạn target app/platform mà Cua trả được UI state hữu ích; không lấy browser pixel-only làm benchmark chính.

### Q7. Ranh giới một Business MCP Tool được xác định thế nào?

**Câu trả lời đề xuất:** Một tool tương ứng với một outcome nghiệp vụ có thể kiểm chứng được, ví dụ `login`, `search_product`, `add_to_cart`, `create_invoice`; không đóng gói quá nhỏ như `click_login_button`, cũng không quá lớn như `complete_entire_checkout`.

**Quy tắc:** Tool có 1 mục tiêu rõ, 1 success condition rõ, thường 3–10 primitive actions và có khả năng tái dùng với input mới.

### Q8. Test Oracle nằm ở đâu?

**Câu trả lời đề xuất:** Tách Test Oracle khỏi Tool Generator. Tool có thể có local success condition để báo kết quả action; system-level oracle mới quyết định PASS/FAIL của test task.

**Ví dụ:** `login()` xác minh dashboard visible; test oracle còn có thể xác minh đúng user name/session hoặc trạng thái backend nếu task yêu cầu.

**Quyết định:** Mỗi task cần `initial state`, `test data`, `expected state`, `reset procedure` và `oracle` trước khi chạy experiment.

### Q9. Baseline và Proposed được thiết kế thế nào cho công bằng?

**Câu trả lời đề xuất:** Cùng application, task, initial state, test data, model family, prompt budget, run count và oracle. Baseline được phép dùng đầy đủ Cua tools cần thiết; Proposed chỉ khác ở toolset agent thấy.

```text
Baseline Agent:  requirement → Cua primitives → application → oracle
Proposed Agent:  requirement → Business MCP Tool → Cua primitives → application → oracle
```

**Quyết định:** Không hard-code kết quả thắng thua; hypothesis là proposed đạt comparable/higher success với ít LLM interaction hơn cho workflow đã có tool phù hợp.

### Q10. Metrics nào là bắt buộc?

**Câu trả lời đề xuất:**

| Tầng | Metrics bắt buộc |
|---|---|
| Outcome | PASS/FAIL, success rate |
| Agent | LLM calls, input/output tokens, estimated cost |
| Execution | Agent-visible tool calls, primitive action count, latency, failed action/retry count |
| Tool quality | Schema validity, parameter binding accuracy, success with unseen input |

**Nguyên tắc:** Primitive action count không nhất thiết giảm. Tool `login` vẫn cần các primitive click/type phía dưới; metric trọng tâm là agent reasoning/tool-use overhead và outcome.

### Q11. Tool được xác minh và version như thế nào trước khi publish?

**Câu trả lời đề xuất:** Pipeline gồm generate → static validation → human review → dry-run/sandbox run → publish version 1 → log execution. Khi tool thất bại do UI thay đổi hoặc mapping không đúng, không tự overwrite tool cũ; tạo version mới hoặc đưa lại vào review.

**Quyết định MVP:** Human-in-the-loop bắt buộc ở bước publish, không phải bắt buộc ở mọi lần execution.

### Q12. Chọn ứng dụng và task nào để triển khai kịp?

**Câu trả lời đề xuất:** Chỉ dùng 2 ứng dụng có thể reset state dễ dàng. Mỗi app 4 task, gồm input form, navigation, repeated workflow và một task multi-step. Tránh thanh toán thật, cấu hình mạng/hệ thống hoặc app có side effect khó rollback.

**Ví dụ hướng phù hợp:** một web demo/e-commerce sandbox và một desktop app đơn giản có dữ liệu mẫu/VM snapshot.

**Quyết định:** Không cố phủ web + desktop + mobile trong MVP.

### Q13. Model mạnh/yếu phân vai ra sao?

**Câu trả lời đề xuất:** Tool Generator có thể dùng model mạnh hơn vì chạy ít lần và cần tổng quát hóa; Test Planner có thể dùng model vừa/nhẹ hơn ở lượt chạy thường xuyên. Đây là giả thuyết cấu hình, không phải claim đã được chứng minh trong hệ thống của nhóm.

**Quyết định MVP:** Chọn một cấu hình trước để giảm biến số; nếu còn thời gian, làm ablation nhỏ đổi model cho Tool Generator.

### Q14. Điều gì nằm ngoài MVP?

**Câu trả lời đề xuất:** Không làm full autonomous exploration, self-healing hoàn chỉnh, code generation tùy ý, multi-platform benchmark quy mô lớn, model training/fine-tuning hay một DSL tổng quát.

**Quyết định:** Nếu agent không tìm được tool phù hợp, fallback về Cua primitives hoặc yêu cầu human tạo/review trajectory mới.

---

## 4. Kiến trúc MVP đề xuất

```text
1. Người kiểm thử/agent chạy workflow mẫu qua Cua
2. Cua start_recording ghi trajectory
3. Người dùng gắn nhãn nghiệp vụ ngắn
4. Tool Generator đề xuất ToolDefinition + DSL mapping
5. Validator kiểm tra schema, action whitelist và biến tham số
6. Người dùng review/chỉnh sửa/publish
7. Registry đăng ký Business MCP Tool
8. Proposed Agent gọi tool theo test plan
9. Tool executor map DSL → Cua primitives
10. Test Oracle chấm PASS/FAIL và logger thu metrics
```

Các module tối thiểu:

| Module | Trách nhiệm |
|---|---|
| Trajectory Store | Lưu action.json, state/screenshot metadata và nhãn nghiệp vụ |
| Tool Generator | Đề xuất tool contract và execution mapping |
| Tool Validator | Validate JSON Schema, DSL, allowed Cua actions, parameter reference |
| Tool Registry/MCP Server | Version, publish, `tools/list`, `tools/call` |
| Tool Executor | Interpret mapping, resolve target, gọi Cua, log result |
| Test Planner | Sinh Test Plan chỉ dùng các tool đã registry công bố |
| Test Oracle | Chấm expected end state và PASS/FAIL |
| Experiment Logger | Lưu run, token, cost, latency, tool call và primitive action |

---

## 5. Lộ trình đề xuất

### Giai đoạn 1 — Chốt scope và dữ liệu (ngắn hạn)

1. Chọn 2 ứng dụng và 8 task.
2. Viết task card cho từng task: initial state, input, expected state, reset, oracle.
3. Chọn 3–5 business actions có thể record, ví dụ `login`, `search_product`, `add_to_cart`.
4. Xác nhận Cua UI state/primitive phù hợp trên môi trường đã chọn.

### Giai đoạn 2 — Baseline chạy được

1. Kết nối Cua qua MCP.
2. Chạy task bằng direct primitives.
3. Bật recording và lưu trajectory.
4. Thiết kế log format cho metrics.

### Giai đoạn 3 — Proposed MVP

1. Định nghĩa ToolDefinition/DSL schema.
2. Tạo Tool Generator có output có cấu trúc.
3. Implement validator + interpreter.
4. Thêm UI/CLI review và publish tool.
5. Chạy tool với input demo và input mới.

### Giai đoạn 4 — Thực nghiệm và báo cáo

1. Chạy baseline/proposed trên cùng task set nhiều lần.
2. Reset environment giữa các lượt.
3. Tổng hợp metric theo outcome, agent và execution.
4. Phân tích failure case: parameter lỗi, locator lỗi, precondition lỗi, tool selection lỗi.
5. Kết luận theo dữ liệu, không giả định proposed luôn thắng.

---

## 6. Quyết định khuyến nghị để nhóm chốt ngay

1. Chọn **semi-automatic Business MCP Tool generation có human review**.
2. Chọn **trajectory do các Cua tool calls tạo ra**, kèm nhãn nghiệp vụ ngắn.
3. Chọn **ToolDefinition + YAML/JSON DSL interpreter**, không generated arbitrary code.
4. Chọn **2 ứng dụng, 8 task, 3–5 reusable business tools**.
5. Tách **tool-local success condition** khỏi **system Test Oracle**.
6. Đo riêng **agent-visible calls** và **executed Cua primitives**.
7. Dùng primitive fallback khi registry không có tool phù hợp.
8. Ghi novelty theo hướng: *trajectory-to-schema-to-published-MCP-tool-to-Cua-mapping-to-controlled-evaluation*.

Với các quyết định này, đồ án có một MVP rõ ràng: đủ khác record/replay, đủ nhỏ để xây được, và đủ điều kiện để thực nghiệm baseline/proposed công bằng.
