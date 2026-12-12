# Báo cáo khảo sát thị trường và công nghệ

## Đề tài: AI tự động kiểm thử ứng dụng GUI bằng Business MCP Tool sinh từ trajectory

**Phạm vi khảo sát:** các tài liệu, bài báo, repository và trang sản phẩm đã được tổng hợp trong `Tài liệu khảo sát thị trường.md`.  
**Mốc nguồn:** phần lớn nguồn thương mại trong tài liệu gốc được truy cập đến 05/09/2026. Tính năng, tên sản phẩm và chính sách cấp phép có thể thay đổi sau mốc này.

---

## 1. Mục tiêu khảo sát

Khảo sát nhằm xác định hiện trạng của các thành phần và sản phẩm liên quan đến bài toán tự động kiểm thử GUI bằng AI; từ đó định vị đóng góp của đề tài một cách hẹp, kiểm chứng được và không phủ nhận các tiền lệ đã có.

Câu hỏi trung tâm là:

> Các hệ thống hiện có đã hỗ trợ đến đâu trong chuỗi *GUI demonstration/trajectory → reusable automation/tool → agent execution → evaluation*, và phần nào còn lại cho đề tài?

Đề tài được đối chiếu theo pipeline sau:

```text
GUI demonstration / Cua trajectory
        ↓
Tool Generator AI
        ↓
Generated Business MCP Tool (name, description, input schema)
        ↓
Execution mapping
        ↓
Cua primitives → Cua Driver → Target GUI application
        ↓
Test Oracle → PASS / FAIL
```

Phạm vi không bao gồm việc phát triển lại Cua Driver hay giao thức MCP, huấn luyện foundation model, hoặc xây một hệ thống self-healing/autonomous exploration hoàn chỉnh.

## 2. Phương pháp và tiêu chí khảo sát

Nguồn ưu tiên là tài liệu chính thức, repository chính thức và bài báo gốc. Những nhận định về khoảng trống chỉ được hiểu là **chưa tìm thấy bằng chứng công khai trong phạm vi nguồn đã khảo sát**, không phải khẳng định tuyệt đối rằng không có sản phẩm hoặc nghiên cứu nào khác.

Mỗi đối tượng được xem xét theo các tiêu chí: loại và mục tiêu; đầu vào; cơ chế; nền tảng GUI; AI/LLM; primitive interaction; trajectory/record-replay; MCP/tool calling; evaluation; reusable artifact; ưu điểm, hạn chế và liên quan trực tiếp đến đề tài.

| Nhóm khảo sát | Vai trò trong lập luận |
|---|---|
| Computer-use / GUI execution | Xác định execution layer và baseline primitive-based agent |
| MCP / agent tooling | Xác định chuẩn để publish/discover Business MCP Tool |
| Demonstration → automation/tool generation | So sánh khả năng chuyển thao tác mẫu thành artifact tái sử dụng |
| Benchmark, oracle và evaluation | Xác định cách chấm PASS/FAIL và đo hiệu quả agent |
| Nền tảng AI testing thương mại | Kiểm tra mức độ gần với pipeline đầu ra ở góc độ thị trường |

---

## 3. Khảo sát công nghệ và nền tảng thành phần

### 3.1. Computer-use và GUI execution

#### Cua Driver

Cua Driver là driver computer-use mã nguồn mở, chạy trên macOS, Windows và Linux, expose các thao tác desktop qua MCP. Nó có các nhóm primitive quan sát trạng thái ứng dụng/cửa sổ, quản lý cửa sổ, chuột, bàn phím, clipboard, screenshot và record/replay trajectory.

Vai trò trong đề tài là **execution layer**:

- Baseline Agent trực tiếp gọi Cua primitives như `click`, `type_text`, `press_key`, `scroll` và các thao tác đọc UI state.
- Proposed Agent gọi Business MCP Tool; tool này mới ánh xạ xuống các Cua primitives.
- Trajectory do Cua ghi lại là đầu vào chính cho Tool Generator.

Cua không tự thực hiện reasoning, lập kế hoạch hay đánh giá test. Các trách nhiệm đó thuộc Test Planner, Tool Generator và Test Oracle của đề tài. Lợi thế của Cua là giao diện MCP sẵn có, đa nền tảng và có khả năng ghi/phát lại; hạn chế là thao tác thấp cấp vẫn đòi hỏi agent hoặc tool phía trên hiểu được ý nghĩa nghiệp vụ và xử lý state/focus của GUI.

#### Anthropic Computer Use

Anthropic Computer Use là ví dụ của mô hình vision-action loop: mô hình nhận screenshot và hướng dẫn tác vụ, suy luận, sau đó phát ra thao tác chuột/bàn phím rồi quan sát lại trạng thái. Nó minh họa rõ baseline computer-use dựa trên primitive action.

Điểm liên quan là agent phải lặp lại chuỗi quan sát–suy luận–thao tác cho từng bước GUI. Đây là nguồn reasoning overhead và lỗi tích lũy mà lớp Business MCP Tool của đề tài muốn đánh giá. Computer Use không phải execution layer hoặc MCP server được đề tài sử dụng.

#### Playwright MCP

Playwright MCP bọc Playwright thành MCP server cho web automation. Ở snapshot mode, agent làm việc với accessibility tree và các element reference; ở vision mode, agent có thể dùng screenshot/tọa độ. Nó cung cấp primitive web actions như navigate, snapshot, click, type, select, press key, upload file, đọc console/network log.

Playwright MCP là tham chiếu tốt về tool schema, quan sát state có cấu trúc và giảm phụ thuộc vào toạ độ. Tuy nhiên tool của nó vẫn chủ yếu là thao tác từng phần tử DOM; agent phải tự lắp ráp nghiệp vụ như đăng nhập hay đặt hàng. Do đó nó là đối chứng về **MCP ở mức primitive/web automation**, không phải pipeline sinh business tool từ demonstration.

### 3.2. MCP và tool abstraction

#### Model Context Protocol (MCP)

MCP là giao thức client–server dùng JSON-RPC để host/agent khám phá và gọi tool, đọc resource hoặc dùng prompt. Trong đề tài, phần quan trọng nhất là `tools/list`, `tools/call` và JSON Schema của input tool.

MCP không phải GUI engine, không tự sinh trajectory và không có AI. Giá trị của nó với đề tài là chuẩn hóa artifact đầu ra: Business MCP Tool có tên, mô tả, tham số, schema và kết quả/lỗi để agent có thể discover, chọn và gọi. Nhờ đó output của Tool Generator không chỉ là script nội bộ mà là một interface có thể được agent tiêu thụ.

#### Katalon MCP

Katalon cho thấy MCP có thể expose các thao tác ở cấp platform/business: quản lý test asset, requirement, insight và trong cấu hình phù hợp có thể trigger test execution. Katalon cũng có MCP server local trong Studio và remote ở True Platform; hai biến thể này có phạm vi tool khác nhau.

Đây là tiền lệ quan trọng cho việc thiết kế high-level tool và tách playbook/skill khỏi primitives. Tuy nhiên các tool được nhà cung cấp định nghĩa trước, nghiêng về quản trị test assets và orchestration; tài liệu khảo sát không cho thấy chuỗi tự suy diễn một action nghiệp vụ mới từ GUI trajectory rồi publish thành MCP schema mới.

### 3.3. Benchmark và môi trường đánh giá

#### OSWorld

OSWorld là benchmark cho multimodal computer agents với 369 real-computer tasks trên web và desktop, đi kèm cấu hình initial state và evaluator thực thi. Nó không cung cấp LLM, GUI driver hay MCP; nó cung cấp task/environment/evaluation.

OSWorld là nguồn tham khảo cho task success rate, reset initial state, evaluator dựa trên end state và việc báo cáo theo task/domain. Nếu áp dụng vào prototype, chỉ nên chọn tập con phù hợp với driver, môi trường và nguồn lực của nhóm.

#### Windows Agent Arena (WAA)

Windows Agent Arena là benchmark Windows với hơn 150 task trên nhiều ứng dụng/domain. Nó sử dụng evaluator đọc trạng thái cuối của application và so với expected outcome. Benchmark hỗ trợ agent đa phương thức, nhưng không khóa vào một agent hay MCP tool cụ thể.

WAA bổ sung góc nhìn Windows/UI Automation và end-state evaluation. Nó hữu ích nếu thực nghiệm chọn Windows, nhưng hạ tầng VM và setup phải được xác nhận trước khi đưa vào kế hoạch chính thức.

### 3.4. Test oracle và framework đánh giá agent

#### Applitools Eyes

Applitools Eyes là lớp visual validation: tạo checkpoint trực quan, so sánh với baseline và cho phép reviewer chấp nhận hoặc từ chối thay đổi. Nó không điều khiển GUI như Cua, nhưng có thể là nguồn tham khảo cho visual oracle ở web/application/document.

Trong đề tài, visual comparison chỉ nên là một loại oracle. Với task có trạng thái nghiệp vụ, cần bổ sung assertion state hoặc evaluator đặc thù để tránh kết luận PASS/FAIL chỉ dựa trên ảnh.

#### DeepEval và Ragas

DeepEval và Ragas là framework đánh giá LLM application/agent. Chúng cung cấp các metric như tool correctness, argument correctness, tool call accuracy/F1 và agent goal accuracy.

Chúng phù hợp làm **diagnostic metrics**: giải thích tool được chọn có đúng hay không, argument có hợp lệ không, agent có đạt mục tiêu không. Chúng không thay thế Test Oracle của GUI vì oracle vẫn phải xác định trạng thái thật của ứng dụng mục tiêu.

---

## 4. Demonstration, record-replay và tool generation

### 4.1. Playwright Codegen

Playwright Codegen quan sát thao tác trên trình duyệt và sinh mã kiểm thử có thể chỉnh sửa. Đây là cách hiệu quả để biến demonstration web thành script tuyến tính. Tuy nhiên giá trị nhập trong demonstration thường bị hằng số hóa; việc cắt workflow, đặt biến, định nghĩa business boundary và mô tả cho agent không tự được suy ra.

Vì vậy, Codegen chứng minh record-to-code đã trưởng thành nhưng không phải generated Business MCP Tool có schema tham số.

### 4.2. Selenium IDE

Selenium IDE hỗ trợ record/playback và lưu automation dưới dạng lệnh/script. Nó hỗ trợ biến và tái sử dụng ở một mức độ nhất định, song con người vẫn chủ động quyết định đâu là parameter và đâu là đơn vị nghiệp vụ cần đóng gói.

Tương tự Playwright Codegen, nó là baseline tốt cho artifact automation có thể phát lại, nhưng chưa cung cấp schema machine-readable hoặc cơ chế để agent discover một business action mới.

### 4.3. LATM — Large Language Models as Tool Makers

LATM là related work gần nhất về ý tưởng *tool maker → reusable tool → tool user*. Tool maker dùng mô hình mạnh tạo hàm Python từ demonstration dạng text; tool user/dispatcher sử dụng các hàm đã tạo để giải task tiếp theo. LATM đánh giá tác động của tool reuse và nêu tầm quan trọng của chất lượng tool maker.

Ánh xạ khái niệm sang đề tài:

| LATM | Đề tài |
|---|---|
| Tool maker | Tool Generator AI |
| Wrapped Python tool | Business MCP Tool + JSON Schema |
| Functional cache | MCP Tool Registry |
| Tool user/dispatcher | Test Planner + Plan Compiler |

Khác biệt bản chất là tool của LATM là hàm Python thuần túy, demonstration là text và có thể kiểm chứng bằng unit test. Tool của đề tài tác động lên GUI có trạng thái, trajectory không tự mang đầy đủ ngữ nghĩa nghiệp vụ và cần được xác minh trong môi trường thật có reset state. MCP cũng là chuẩn giao diện khác với wrapped-tool format của LATM.

Một hàm ý thiết kế cần chốt: tài liệu LATM cho thấy khâu sinh tool có thể cần model mạnh hơn khâu sử dụng tool. Vì Tool Generator chạy ít lần nhưng quyết định khả năng tổng quát hóa, nhóm nên coi việc chọn model là biến thiết kế/thực nghiệm, thay vì mặc định Tool Generator luôn dùng model nhỏ hơn Test Planner.

### 4.4. AppAgent

AppAgent nghiên cứu GUI agent trên Android, dùng ảnh và tài liệu mô tả phần tử UI. Nó có thể tự khám phá hoặc quan sát human demonstration; kết quả của learning là tài liệu ngôn ngữ tự nhiên giúp agent tương tác với phần tử, không phải tool có schema.

Kết quả được tổng hợp trong tài liệu gốc cho thấy tri thức từ human demonstration cải thiện thành công so với tự khám phá, và action space có mức abstraction/định danh phần tử phù hợp tốt hơn baseline primitive. Điều này là bằng chứng trực tiếp cho giả thuyết rằng demonstration và abstraction có thể giảm gánh reasoning của agent.

Hạn chế đối với đề tài là AppAgent chỉ hỗ trợ Android, không dùng MCP, không publish callable tool, và không có test oracle theo nghĩa PASS/FAIL kiểm thử phần mềm.

### 4.5. Thang mức độ của artifact sinh từ demonstration

| Mức | Artifact | Ví dụ |
|---|---|---|
| 1. Replay nguyên văn | Phát lại chuỗi thao tác cũ | Macro/recording đơn giản |
| 2. Script sửa được | Mã/lệnh tuyến tính, thường hằng số hóa dữ liệu | Playwright Codegen, Selenium IDE |
| 3. Tri thức tham khảo | Tài liệu để agent tự suy luận action | AppAgent |
| 4. Tool tham số hóa gọi được | Tên, mô tả, input schema, validation và callable interface | LATM ở miền hàm thuần; mục tiêu của đề tài ở miền GUI |

Đề tài hướng tới nấc 4 cho GUI: tự suy diễn parameter, business boundary, precondition và success condition, sau đó tạo Business MCP Tool mà agent có thể gọi trực tiếp.

---

## 5. Khảo sát nền tảng AI testing thương mại

### 5.1. Phạm vi

Khảo sát bốn nền tảng mabl, Katalon, Tricentis và Autify. Các nền tảng này không đồng nhất về phạm vi web/desktop/mobile, license hoặc module; vì vậy “có” trong bảng chỉ nghĩa là tài liệu công khai mô tả capability liên quan, không nghĩa là chúng có cùng cách triển khai với đề tài.

### 5.2. Tóm tắt từng nền tảng

| Nền tảng | Capability gần đề tài nhất | Khác biệt cốt lõi với đề tài |
|---|---|---|
| mabl | Recorded steps được tổ chức thành reusable, parameterized Flow; có MCP | Thiên về web/low-code và asset nội bộ, không chứng minh pipeline trajectory → MCP tool mới → Cua mapping |
| Katalon | Recorder → test asset/Object Repository; AI testing và MCP platform | Tool/asset phụ thuộc hệ sinh thái Katalon, không phải tool sinh tự động từ GUI trajectory bất kỳ |
| Tricentis | Automation Recording Assistant, model/module reuse, business process, governance | Artifact là module/business process của platform, không phải MCP tool mới sinh từ trajectory và đo trên computer-use agent |
| Autify | Nexus/MCP/shared group và Aximo selectorless agentic GUI testing | Capability nằm ở các module khác nhau; chưa có bằng chứng công khai về end-to-end pipeline theo kiến trúc đề tài |

### 5.3. Ma trận capability

| Capability | mabl | Katalon | Tricentis | Autify |
|---|:---:|:---:|:---:|:---:|
| AI test generation / natural-language testing | Có | Có | Có | Có |
| Record → test/reusable asset | Có | Có | Có | Có |
| Reusable workflow/component | Có | Có | Có | Có |
| Self-healing/repair | Có | Có | Có | Có |
| Visual testing/validation | Có | Có | Theo module | Có |
| MCP integration | Có | Có | Có | Có |
| Agentic testing | Có/giới hạn theo sản phẩm | Có | Có | Có |
| Trajectory → generated business MCP tool có schema mới | Chưa thấy bằng chứng công khai | Chưa thấy bằng chứng công khai | Chưa thấy bằng chứng công khai | Chưa thấy bằng chứng công khai |

### 5.4. Nhận xét thị trường

Thị trường đã thương mại hóa nhiều thành phần quan trọng: natural language → test, record → test, reusable asset, AI maintenance/self-healing, visual validation, MCP integration và human review. Vì vậy đóng góp không thể được phát biểu là “lần đầu dùng AI cho GUI testing” hoặc “lần đầu có reusable workflow”.

Khoảng cách được giữ ở mức cụ thể hơn: asset của các nền tảng thường là test case, flow, module, object repository hoặc shared group do platform quản lý. Trong phạm vi tài liệu công khai đã khảo sát, chưa thấy mô tả đầy đủ việc tự động chuyển một GUI trajectory tùy ý thành **business-level MCP tool mới** có name/description/input schema, có execution mapping xuống primitive driver và được đánh giá định lượng như một abstraction layer cho computer-use agent.

---

## 6. Bảng so sánh tổng hợp

| Đối tượng | Loại | Phạm vi GUI | Trajectory/demo | Artifact tái sử dụng | Tự suy parameter | MCP | Evaluation | Liên quan chính |
|---|---|---|---|---|---|---|---|---|
| Cua Driver | Execution driver | Desktop đa nền tảng | Record/replay | Trajectory | Không | Có | Không tích hợp | Execution layer và baseline primitive |
| Anthropic Computer Use | Computer-use agent/tool | Desktop sandbox | Không phải trọng tâm | Không | Không | Tool API riêng | Benchmark bên ngoài | Ví dụ primitive vision-action loop |
| Playwright MCP | Web automation MCP | Web | Không phải record-to-tool | Primitive web actions | Không | Có | Log/assertion browser | Tham chiếu schema, snapshot/UI state |
| OSWorld | Benchmark | Web + desktop | Monitoring trajectory | Không | Không | Không | Execution-based success | Task set/evaluator tham khảo |
| WAA | Benchmark | Windows | Không phải tool generation | Không | Không | Không | End-state evaluator | Benchmark Windows tham khảo |
| Applitools Eyes | Visual oracle | Web/app/document | Không | Visual baseline | Không | Không phải trọng tâm | Visual comparison | Một thành phần oracle |
| DeepEval / Ragas | Agent evaluation | Không thực thi GUI | Không | Metric/evaluation | Không | Có metric tool-related | Tool/goal correctness | Diagnostic metrics |
| Playwright Codegen | Record-to-code | Web | Có | Script | Không | Không | Assertion do người thêm | Baseline demonstration → script |
| Selenium IDE | Record/playback | Web | Có | Test case/script | Chủ yếu thủ công | Không | Assertion do người thêm | Baseline reusable automation |
| LATM | Tool-making research | Không thao tác GUI | Text demonstration | Python tool | Có | Không | Unit test/task result | Closest tool-maker related work |
| AppAgent | GUI-agent research | Android | Human demo/exploration | UI knowledge document | Không | Không | Task success/reward | Evidence cho abstraction + demonstration |
| mabl/Katalon/Tricentis/Autify | Commercial AI testing | Khác nhau theo product | Có record hoặc asset liên quan | Flow/module/test asset/shared group | Một phần | Có | Platform report/validation | Market precedents, không cùng end-to-end pipeline |
| Đề tài | Hệ thống đề xuất | GUI qua Cua | Cua trajectory | Business MCP Tool | Có, là lõi | Có | Oracle + experiment | Baseline vs proposed evaluation |

---

## 7. Nhận xét, khoảng trống và vị trí đề tài

### 7.1. Hiện trạng

Các hệ thống có sẵn đã giải quyết từng mảnh của bài toán:

- Driver/agent cho GUI primitives: Cua Driver, Computer Use, Playwright MCP.
- Record-to-automation: Playwright Codegen, Selenium IDE và các recorder thương mại.
- AI tạo và tái sử dụng tool/workflow: LATM, flows/modules/shared groups trong nền tảng commercial.
- Học từ human demonstration để hỗ trợ GUI agent: AppAgent.
- Evaluation/oracle: OSWorld, WAA, visual validation và agent-tool metrics.

### 7.2. Research/engineering gap

Trong phạm vi khảo sát, chưa thấy bằng chứng công khai cho một pipeline thống nhất có toàn bộ các bước sau:

1. Nhận GUI demonstration/trajectory có cấu trúc.
2. Suy diễn business boundary, name/description, parameter, type/constraint, precondition và success condition.
3. Sinh và publish một Business MCP Tool mới có JSON Schema để agent discover/call.
4. Sinh hoặc kiểm soát execution mapping từ tool đến GUI primitives của driver.
5. Xác minh tool trong môi trường GUI có trạng thái và reset state được.
6. Đo tác động của abstraction này đối với computer-use agent so với direct primitive use.

Đây là **engineering/research gap** mà đề tài có thể bảo vệ. Nó không giả định kết quả tốt hơn; nó đặt một giả thuyết để kiểm chứng.

### 7.3. Vị trí và đóng góp dự kiến

```text
Baseline: Agent → Cua primitives → Application → Oracle
Proposed: Agent → Generated Business MCP Tool → Cua primitives → Application → Oracle
```

Đóng góp dự kiến nằm ở Tool Generator, tool schema/registry, execution mapping, validation và thực nghiệm so sánh. Cua Driver là nền tảng thực thi tái sử dụng; MCP là chuẩn interface; OSWorld/WAA/oracle frameworks là nguồn tham khảo cho evaluation.

---

## 8. Thiết kế thực nghiệm tham chiếu

### 8.1. Biến thể và kiểm soát thực nghiệm

| Biến thể | Toolset agent thấy | Execution layer |
|---|---|---|
| Baseline Agent | Cua primitives trực tiếp | Cua Driver |
| Proposed Agent | Generated Business MCP Tools | Tool mapping → Cua Driver |

Hai biến thể cần dùng cùng application, cùng task set, cùng environment, cùng test data/reset procedure và, trong khả năng cho phép, cùng model family/configuration. Khác biệt chính phải là abstraction layer.

### 8.2. Task và oracle

Nên chọn 2–3 ứng dụng GUI, mỗi ứng dụng 4–6 task đại diện: simple action, multi-step flow, text input, navigation và repeated workflow. Mỗi task cần có initial state, dữ liệu đầu vào, expected state, reset procedure và oracle rõ ràng.

Oracle nên ưu tiên state assertion/execution-based evaluator; visual checkpoint là bổ sung khi cần kiểm tra layout. Cần ghi rõ side effect và cơ chế làm sạch môi trường, đặc biệt với task tạo/sửa dữ liệu.

### 8.3. Metrics

| Tầng | Metric | Cách diễn giải |
|---|---|---|
| Outcome | Task success rate, PASS/FAIL, state correctness | Kết quả cuối, là metric chính |
| Agent | LLM calls, input/output/total tokens, cost, tool selection/argument correctness | Reasoning overhead và lỗi quyết định |
| Execution | Agent-visible tool calls, executed primitive actions, latency, failed primitive calls, restart/recovery count | Chi phí/thao tác thực thi |
| Generalization | Success với input/UI-state mới, parameter-binding accuracy | Tool có tái dùng vượt demonstration hay không |

**Lưu ý:** số primitive actions thực tế có thể không giảm vì tool vẫn phải click/type để hoàn thành workflow. Do đó phải phân biệt *agent-visible tool calls* với *executed primitive actions*, và không dùng primitive count một mình để kết luận lớp abstraction tốt hơn.

### 8.4. Hypothesis

> Proposed Agent đạt success rate tương đương hoặc cao hơn Baseline Agent, đồng thời giảm LLM interactions và reasoning overhead cho những workflow có Business MCP Tool phù hợp.

Chi phí sinh tool cần được báo cáo riêng và, nếu so chi phí dài hạn, được phân bổ theo số lần tool được tái sử dụng. Chất lượng model ở Tool Generator và Test Planner là một biến thiết kế cần được chốt hoặc làm ablation nhỏ.

---

## 9. Kết luận

Khảo sát cho thấy đề tài đứng trên các nền tảng kỹ thuật và thương mại đã trưởng thành, không phát triển lại driver, MCP protocol hay recorder từ đầu. Điểm cần kiểm chứng là cách nối các thành phần này: dùng GUI trajectory để tạo Business MCP Tool có schema/parameter, thực thi qua Cua và đánh giá định lượng tác động của abstraction layer đối với GUI testing agent.

Do thị trường đã có recorder, flows, modules, AI test generation, MCP và agentic testing, novelty phải được viết hẹp theo pipeline và protocol/evaluation nêu trên. Bước tiếp theo không phải mở rộng số lượng sản phẩm khảo sát, mà là xây prototype nhỏ, chốt task/oracle/reset state và thực hiện baseline-versus-proposed experiment.

---

## 10. Nguồn tham chiếu chính

### Chuẩn và execution

- Model Context Protocol: <https://modelcontextprotocol.io/introduction>
- MCP repository: <https://github.com/modelcontextprotocol>
- Cua: <https://github.com/trycua/cua>
- Cua Driver MCP tools: <https://cua.ai/docs/reference/cua-driver/mcp-tools>
- Anthropic Computer Use: <https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool>
- Playwright MCP: <https://github.com/microsoft/playwright-mcp>

### Benchmark và evaluation

- OSWorld: <https://osworld-v1.xlang.ai/>; <https://arxiv.org/abs/2404.07972>
- Windows Agent Arena: <https://microsoft.github.io/WindowsAgentArena/>; <https://arxiv.org/abs/2409.08264>
- Applitools Eyes: <https://applitools.com/>
- DeepEval tool correctness: <https://deepeval.com/docs/metrics-tool-correctness>
- Ragas metrics: <https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/>

### Demonstration và tool generation

- Playwright Codegen: <https://playwright.dev/docs/codegen>
- Selenium IDE: <https://www.selenium.dev/selenium-ide/>
- LATM: <https://arxiv.org/abs/2305.17126>
- AppAgent: <https://arxiv.org/abs/2312.13771>; <https://github.com/TencentQQGYLab/AppAgent>

### Nền tảng thương mại

- mabl AI Test Automation: <https://www.mabl.com/ai-test-automation>
- mabl MCP Server: <https://www.mabl.com/mabl-mcp-server>
- Katalon AI testing: <https://katalon.com/ai-powered-testing-platform>
- Katalon MCP: <https://katalon.com/katalon-mcp>
- Tricentis agentic test automation: <https://www.tricentis.com/blog/agentic-test-automation>
- Tricentis MCP server: <https://www.tricentis.com/learn/mcp-server-for-test-automation>
- Autify Aximo: <https://autify.com/products/aximo>
- Autify Nexus: <https://autify.com/products/autify-nexus>
- Autify Nexus MCP: <https://helpcenter.autify.com/docs/nexus-mcp-server>

## Phụ lục A. Audit bản khảo sát gốc

| Hạng mục | Kết quả audit | Cách xử lý trong báo cáo này |
|---|---|---|
| Độ phủ nội dung | Đủ 5 nhóm: execution, MCP, benchmark/oracle, demonstration/tool generation, commercial platforms | Giữ toàn bộ nhóm, tổng hợp theo một outline |
| Cấu trúc | File gốc là nhiều báo cáo thành phần ghép nối tiếp nhau | Dùng một hệ heading và một mục nguồn thống nhất |
| Mục lục/đánh số | Mục lục đầu chỉ bao phủ phần đầu; numbering bị reset nhiều lần | Tạo 10 phần tuần tự |
| Trùng lặp | Có lặp mô tả MCP và terminology | Giữ một phần MCP, chỉ nhắc lại khi phục vụ so sánh |
| Citation | Có liên kết `bookmark` kiểu Word không hoạt động khi render Markdown | Thay bằng danh mục URL chính; cần chuẩn hóa format trích dẫn trước khi nộp học thuật |
| Định dạng | Có bảng/line break và một số ký tự điều khiển không ổn định | Viết lại bằng Markdown chuẩn |
| Claim novelty | Một số câu có nguy cơ đọc như khẳng định tuyệt đối | Dùng “chưa thấy bằng chứng công khai trong phạm vi khảo sát” |
| Thực nghiệm | Metrics có mặt nhưng dễ trộn primitive count với overhead agent | Tách outcome, agent, execution và generalization metrics |

