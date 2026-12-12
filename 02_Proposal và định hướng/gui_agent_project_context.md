# Context Đồ án – AI tự động kiểm thử ứng dụng GUI

> **Tài liệu lịch sử — cập nhật trạng thái 12/12/2026:** các mục “đã chốt” bên dưới thuộc giai đoạn trajectory-to-tool. Định hướng hiện hành được tổng hợp tại [04 — Định hướng cập nhật](<04_Định hướng cập nhật từ khảo sát hệ thống.md>). Khảo sát mới mở rộng bảy ngách; chưa ghi nhận quyết định chọn đề tài cuối cùng. Giữ nội dung này để tham chiếu phương án cũ, không dùng như scope triển khai hiện tại.

> Tài liệu này tổng hợp context đã chốt trong cuộc trao đổi: ý tưởng/proposal project, kiến trúc hệ thống, cấu trúc proposal/báo cáo, phân công nhóm, phạm vi thực nghiệm và cấu trúc khảo sát thị trường/công nghệ đã thực hiện.
>
> **Nhóm:** Tú, Toàn, Tường, Anh, Hòa.

---

## 1. Tổng quan đề tài

### Ý tưởng cốt lõi

Đề tài tập trung vào:

**AI tự động kiểm thử ứng dụng GUI bằng cách sinh Business MCP Tool từ GUI demonstration/trajectory, sau đó dùng các high-level tool này để thực thi Test Plan.**

Ý tưởng chính là xây dựng một lớp abstraction ở mức nghiệp vụ phía trên Cua Driver:

```text
Human / Controlled Demonstration
        ↓
Cua Trajectory
        ↓
Tool Generator AI
        ↓
Generated Business MCP Tool
        ↓
MCP Tool Registry
        ↓
Test Planner / Agent
        ↓
Cua Driver primitives
        ↓
Target GUI Application
        ↓
Test Oracle
        ↓
PASS / FAIL
```

### Giả thuyết / đóng góp cần kiểm chứng

So sánh hai cách tiếp cận:

```text
Baseline:
Agent → Cua primitives → Application

Proposed:
Agent → Generated Business MCP Tool → Cua primitives → Application
```

Mục tiêu thực nghiệm là kiểm tra liệu lớp abstraction nghiệp vụ có giúp agent thực hiện task hiệu quả hơn hay không.

Không nên tuyên bố rằng hệ thống chắc chắn tốt hơn. Cần dùng cách diễn đạt như:

- expected to improve
- hypothesis
- evaluates whether...
- có khả năng giảm...

### Metrics chính

Các metrics đã thống nhất:

- **Success Rate** – task có hoàn thành đúng hay không.
- **Primitive Action Count** – số lần gọi Cua primitive.
- **LLM Calls / Tokens** – số lần gọi model và lượng token sử dụng.
- **Cost** – chi phí API nếu có.
- **Latency** – thời gian thực thi toàn task.
- Có thể bổ sung **error rate / failed primitive calls / restart count**.

Lưu ý quan trọng:

> Generated MCP Tool không nhất thiết làm giảm số Cua primitive mà task thực tế cần. Điểm kỳ vọng chính là giảm số lần LLM phải suy luận/chọn tool, giảm reasoning overhead và giảm khả năng lỗi tích lũy ở tầng agent.

---

# 2. Proposal project

## 2.1. Phát biểu bài toán sơ lược

Bài toán hướng tới tự động hóa kiểm thử các ứng dụng GUI bằng AI.

GUI testing hiện nay có hai hướng chính:

1. **Traditional GUI automation:** workflow được viết thủ công bằng các framework/driver.
2. **Computer-use agent:** LLM trực tiếp quan sát giao diện và gọi các primitive như click, type, scroll, screenshot.

Computer-use agent linh hoạt hơn nhưng phải suy luận và thực hiện nhiều thao tác mức thấp. Với workflow lặp lại, agent phải liên tục tái hiện cùng chuỗi primitive, dẫn đến:

- nhiều tool calls;
- reasoning overhead;
- lỗi tích lũy theo chuỗi thao tác;
- khó tái sử dụng workflow ở mức nghiệp vụ.

Đề tài đề xuất tạo một lớp **Business MCP Tool** ở phía trên Cua Driver. Một thao tác GUI được demo/ghi lại thành trajectory, sau đó Tool Generator AI phân tích trajectory và sinh một MCP Tool có schema/parameters để tái sử dụng.

Ví dụ:

```text
Raw GUI workflow:
click login
type username
click password
type password
click login button

↓ Tool Generator

Business MCP Tool:
login(username, password)
```

Khi Test Planner/Agent cần đăng nhập, agent có thể gọi:

```text
login(username, password)
```

thay vì tự suy luận và gọi từng primitive.

---

# 3. Giải pháp đề xuất

## 3.1. Phần mềm

### 3.1.1. Danh sách chức năng

**F01. Tiếp nhận yêu cầu kiểm thử**

Hệ thống tiếp nhận mục tiêu, yêu cầu hoặc mô tả chức năng cần kiểm thử của ứng dụng.

**F02. Sinh MCP Tool từ thao tác mẫu**

Hệ thống tiếp nhận trajectory do Cua Driver ghi lại từ thao tác mẫu. Tool Generator AI sử dụng LLM API với model nhỏ hơn để phân tích trajectory, xác định thao tác và tham số, sau đó sinh Business MCP Tool.

**F03. Quản lý MCP Tool**

Lưu trữ và quản lý các MCP Tool đã sinh:

- tên;
- mô tả;
- parameters;
- schema;
- implementation;
- version.

**F04. Lập kế hoạch kiểm thử**

Test Planner AI sử dụng LLM API với model mạnh hơn để phân tích yêu cầu kiểm thử và sinh Test Plan theo YAML/DSL có schema cố định.

**F05. Biên dịch Test Plan**

Parse, validate và chuyển Test Plan thành các lệnh gọi MCP Tool tương ứng.

**F06. Thực thi kiểm thử trên ứng dụng GUI**

Business MCP Tool được thực thi thông qua Cua Driver, sử dụng các Cua primitive như:

- click;
- type_text;
- press_key;
- scroll;
- screenshot;
- window management;
- UI/accessibility inspection.

**F07. Đánh giá kết quả kiểm thử**

Thu thập trạng thái thực thi và dữ liệu liên quan để xác định PASS/FAIL.

**F08. Giám sát quá trình kiểm thử**

Dashboard hiển thị Test Plan, trạng thái thực thi, MCP Tool được sử dụng, logs và kết quả.

**F09. Human-in-the-loop**

Cho phép người dùng xác nhận hoặc hiệu chỉnh khi hệ thống có confidence thấp trong quá trình sinh tool hoặc khi cần xử lý trường hợp không chắc chắn.

---

## 3.1.2. Kiến trúc tổng thể

```text
React Dashboard
       │
       ▼
Agent Backend (Node.js/NestJS)
       │
       ├──────────────► Test Planner AI
       │                      │
       │                      ▼
       │               Test Plan (YAML/DSL)
       │                      │
       │                      ▼
       │               Plan Compiler
       │                      │
       │                      ▼
       │               Business MCP Server
       │                      │
       │                      ▼
       │                 Cua Driver
       │                      │
       │                      ▼
       │              Target Application
       │                      │
       │                      ▼
       │                  Test Oracle
       │
       └──────────────► Tool Generator AI
                              │
                         Cua Trajectory
                              │
                              ▼
                       Generated MCP Tool
                              │
                              ▼
                        MCP Tool Registry
```

### Vai trò các thành phần

#### Test Planner AI

- Nhận requirement.
- Dùng LLM API.
- Sinh Test Plan.
- Hoạt động ở tầng lập kế hoạch nghiệp vụ.

#### Tool Generator AI

- Nhận Cua trajectory.
- Dùng LLM API với model nhỏ hơn.
- Phân tích chuỗi primitive.
- Xác định tham số.
- Sinh tool name, description, schema và implementation/logic.

#### Plan Compiler

- Parse YAML/DSL.
- Validate schema.
- Mapping action trong plan → Business MCP Tool.
- Chuẩn bị execution.

#### Business MCP Server / Registry

- Đăng ký Business MCP Tool.
- Cung cấp tool schema.
- Quản lý version và metadata.
- Đây là lớp abstraction nghiệp vụ.

#### Cua Driver

- Execution layer.
- Cung cấp Cua primitive.
- Không xây dựng lại Cua Driver.
- Không tự phát triển lại MCP protocol.

#### Test Oracle

Đánh giá kết quả dựa trên:

- execution result;
- UI/accessibility state;
- screenshot;
- logs;
- rule/assertion.

Không nên khóa Oracle vào CSS selector/DOM vì target có thể là web/desktop/mobile.

#### Dashboard

- Theo dõi test run.
- Xem Test Plan.
- Xem tool được gọi.
- Xem logs/results.
- Theo dõi metrics.

---

# 4. Hai luồng chính của hệ thống

## 4.1. Luồng sinh MCP Tool

```text
Human Demonstration
        ↓
Cua Trajectory
        ↓
Tool Generator AI
        ↓
Parameter + Tool Schema
        ↓
Generated Business MCP Tool
        ↓
Validation
        ↓
MCP Tool Registry
```

## 4.2. Luồng thực thi kiểm thử

```text
Requirement
    ↓
Test Planner AI
    ↓
Test Plan (YAML/DSL)
    ↓
Plan Compiler
    ↓
Business MCP Tool
    ↓
Cua Driver
    ↓
Application
    ↓
Test Oracle
    ↓
PASS / FAIL
```

---

# 5. Baseline và Proposed

## 5.1. Baseline

```text
Requirement
    ↓
Agent / Planner
    ↓
Cua primitive trực tiếp
    ↓
Application
    ↓
Oracle
```

Agent trực tiếp gọi các thao tác như click/type/scroll/screenshot.

## 5.2. Proposed

```text
Requirement
    ↓
Agent / Planner
    ↓
Business MCP Tool
    ↓
Execution mapping
    ↓
Cua primitive
    ↓
Application
    ↓
Oracle
```

Business MCP Tool vẫn được thực thi thông qua Cua Driver.

### Nguyên tắc

> Business MCP Tool không thay thế Cua Driver.

> Business MCP Tool là abstraction layer ở mức nghiệp vụ phía trên Cua primitive.

---

# 6. Phạm vi

## In-scope

- AI tự động kiểm thử GUI.
- Test Planner AI bằng LLM API.
- Tool Generator AI bằng LLM API.
- GUI demonstration / Cua trajectory.
- Generated Business MCP Tool.
- MCP Tool Registry.
- Plan Compiler.
- Cua Driver làm execution layer.
- Test Oracle.
- Dashboard.
- Thực nghiệm baseline vs proposed.
- Thử nghiệm trên khoảng **2–3 ứng dụng GUI mục tiêu**.
- Đo success rate, primitive actions, LLM calls/tokens/cost, latency.

## Out-of-scope

- Không xây dựng lại Cua Driver.
- Không tự xây MCP protocol.
- Autonomous GUI exploration toàn hệ thống.
- Full self-healing GUI testing.
- Training/fine-tuning một foundation model riêng.
- DSL trở thành một programming language tổng quát.

Self-healing và autonomous exploration chỉ là hướng mở rộng.

---

# 7. Phần cứng / hạ tầng

Hệ thống cần:

- CPU đa nhân.
- RAM đủ chạy backend + Cua + target GUI application.
- Kết nối mạng để gọi LLM API.
- VM hoặc máy thật để chạy ứng dụng GUI.
- GPU **không bắt buộc** vì cả Test Planner AI và Tool Generator AI đều dùng LLM API.

Prototype có thể chạy trên một máy phát triển duy nhất.

---

# 8. Công nghệ dự kiến

- React
- Tailwind CSS
- React Query
- Node.js
- NestJS
- TypeScript
- MCP SDK
- Cua Driver
- YAML
- JSON Schema
- LLM APIs

---

# 9. Cấu trúc Proposal chính thức

```text
1. Bảng thông tin thành viên

2. Phát biểu bài toán sơ lược

3. Giải pháp đề xuất
3.1. Phần mềm
    3.1.1. Danh sách các chức năng phần mềm
    3.1.2. Kiến trúc tổng thể phần mềm
3.2. Phần cứng

4. Kế hoạch phát triển
4.1. Phân tích yêu cầu
    4.1.1. Mục tiêu
    4.1.2. Phạm vi hệ thống
    4.1.3. Đối tượng sử dụng
    4.1.4. Yêu cầu chức năng
    4.1.5. Yêu cầu phi chức năng
    4.1.6. Kết quả đầu ra

4.2. Thiết kế phần mềm
    4.2.1. Thiết kế kiến trúc
    4.2.2. Thiết kế dữ liệu
    4.2.3. Thiết kế giao diện
    4.2.4. Thiết kế xử lý

4.3. Cài đặt phần mềm
    4.3.1. Mục tiêu
    4.3.2. Phân chia module
    4.3.3. Kế hoạch và lộ trình

4.4. Kiểm thử phần mềm
    4.4.1. Chuẩn bị kế hoạch và dữ liệu kiểm thử
    4.4.2. Unit Testing
    4.4.3. Integration Testing
    4.4.4. System Testing
    4.4.5. User Acceptance Testing
    4.4.6. Đánh giá thực nghiệm của đề tài

4.5. Triển khai, bảo trì
    4.5.1. Mục tiêu
    4.5.2. Triển khai
    4.5.3. Bảo trì hệ thống

5. Kế hoạch nhân sự
    5.1. Cấu trúc nhân sự
    5.2. Kế hoạch thời gian làm việc
```

---

# 10. Phân công Proposal

| Thành viên | Phần phụ trách | Nội dung chính |
|---|---|---|
| **Tường** | **2 + 4.1** | Problem & Requirement: bối cảnh, vấn đề, mục tiêu, phạm vi, đối tượng sử dụng, yêu cầu chức năng/phi chức năng, output |
| **Tú** | **3.1.1 + 3.1.2 + 3.2** | Function, Architecture, Infrastructure |
| **Anh** | **4.2** | Software Design: architecture, data, UI, processing, Test Plan schema, MCP tool schema, registry, execution mapping |
| **Toàn** | **4.3 + 4.4** | Implementation + Testing + Evaluation |
| **Hòa** | **4.5 + 5** | Deployment, Maintenance, Human Resources, coordination/final synthesis |

### Vai trò chi tiết

**Tường – Problem & Requirement**

Trả lời:

> Tại sao cần làm? Làm gì? Làm đến đâu?

Phải chốt In-scope / Out-of-scope.

**Tú – Architecture, Function & Infrastructure**

Trả lời:

> Hệ thống gồm những gì và các thành phần kết nối với nhau thế nào?

Phải giữ hai luồng:

1. demonstration/trajectory → Business MCP Tool;
2. Test Plan → MCP Tool → Cua execution.

**Anh – Software Design**

Chuyển architecture thành thiết kế có thể implement:

- interfaces;
- schemas;
- Test Plan;
- MCP Tool;
- registry;
- execution mapping;
- Oracle.

**Toàn – Implementation, Testing & Evaluation**

Trả lời:

> Làm hệ thống thế nào và chứng minh phương pháp đề xuất có hiệu quả ra sao?

Trọng tâm quan trọng nhất là baseline vs proposed.

**Hòa – Deployment, Maintenance & Coordination**

Trả lời:

> Triển khai, duy trì và tổ chức dự án thế nào?

Đồng thời kiểm scope, timeline và tính nhất quán toàn proposal.

---

# 11. Khảo sát thị trường / công nghệ

## 11.1. Nguyên tắc khảo sát

Phần khảo sát nên có **hai tầng**:

### Tầng 1 – Công nghệ / thành phần

Khảo sát từng nhóm kỹ thuật liên quan:

- Computer-use / GUI execution.
- GUI agent benchmark.
- Traditional GUI automation.
- MCP / tool calling.
- Trajectory / demonstration.
- AI tool generation.

### Tầng 2 – Sản phẩm / nền tảng tương tự

Ngoài khảo sát từng component, cần khảo sát một số sản phẩm/nền tảng có cách tiếp cận gần với bài toán tổng thể:

- AI computer-use / computer agent.
- AI GUI testing / autonomous testing.
- Agentic browser testing.
- Enterprise test automation có AI.
- GUI automation platforms.

Mục tiêu là trả lời:

> Công nghệ thành phần đã có gì?

và:

> Trên thị trường / nghiên cứu đã có hệ thống nào làm gần giống bài toán của đề tài chưa?

Từ đó mới xác định được research/engineering gap.

---

# 12. Cấu trúc phân tích từng đối tượng khảo sát

Mỗi đối tượng nên theo cùng một format:

### A. Name / Type / Goal
- Tên.
- Loại: framework / benchmark / product / API / research system.
- Mục tiêu.

### B. Input
- Task description.
- Screenshot / UI state.
- Trajectory.
- API/tool input.

### C. Mechanism
- Kiến trúc.
- Execution loop.
- Agent flow.

### D. GUI / Platform
- Web / desktop / mobile.
- Windows / macOS / Linux / cross-platform.

### E. AI / LLM
- Có AI hay không.
- Model sử dụng nếu có.
- AI ở planner, executor hay cả hai.

### F. Primitive action / interaction model
- click
- type
- scroll
- keyboard
- screenshot
- accessibility/UI tree
- coordinate-based interaction
- element-based interaction

### G. Trajectory / Record-Replay
- Có record không?
- Có trajectory không?
- Replay được không?
- Human demonstration có hỗ trợ không?

### H. MCP / Tool Calling
- MCP có hay không.
- Tool schema.
- API/tool interface.

### I. Evaluation / Benchmark
- Có benchmark không?
- Task count.
- Success rate.
- Metrics.

### J. Reusable workflow/tool
- Có tạo reusable workflow không?
- Có high-level tool không?
- Có parameterization không?

### K. Advantages
- Điểm mạnh.

### L. Limitations
- Giới hạn.

### M. Direct relevance
- Liên quan trực tiếp thế nào tới đề tài.
- Có thể dùng làm baseline, execution layer, benchmark hay inspiration hay không.

### N. Official / Paper / Repo
- Official documentation.
- Original paper.
- Official GitHub.

---

# 13. Các đối tượng khảo sát đã làm / đang dùng làm khung tham chiếu

## 13.1. Cua Driver

### Vai trò

**Execution layer / low-level GUI control.**

Cua Driver cung cấp các Cua primitive và MCP interface để agent điều khiển GUI.

Các nhóm primitive tiêu biểu:

- inspection;
- window management;
- mouse;
- keyboard;
- scrolling;
- screenshots;
- accessibility state;
- recording;
- trajectory replay.

Cua Driver có hỗ trợ:

```text
start_recording
stop_recording
replay_trajectory
```

và cung cấp MCP server.

### Relevance

Đây là nền tảng execution layer của đề tài.

Không xây lại Cua.

Baseline:

```text
Agent → Cua primitive
```

Proposed:

```text
Agent → Business MCP Tool → Cua primitive
```

### Official sources đã dùng

- Cua Driver GitHub:
  https://github.com/trycua/cua
- Cua MCP tools:
  https://cua.ai/docs/reference/cua-driver/mcp-tools
- Cua Driver installation/docs:
  https://cua.ai/docs

> Số lượng MCP tools có thể thay đổi theo phiên bản; không nên hard-code con số trong proposal nếu không cần thiết.

---

## 13.2. Anthropic Computer Use

### Vai trò

**Computer-use agent / primitive-based GUI agent.**

Kiến trúc tiêu biểu:

```text
Screenshot
    ↓
LLM reasoning
    ↓
computer tool calls
    ↓
GUI action
    ↓
new screenshot
    ↓
...
```

Các tương tác chính:

- mouse;
- click;
- keyboard;
- type;
- screenshot.

### Relevance

Là ví dụ tiêu biểu cho paradigm:

```text
LLM → low-level computer interaction
```

Phù hợp để làm tham chiếu cho baseline/primitive agent.

Điểm khác của đề tài:

```text
Our system:
LLM/Planner → high-level Business MCP Tool
               ↓
             Cua
               ↓
          primitive actions
```

---

## 13.3. OSWorld

### Loại

**Benchmark + execution environment**

Không phải agent.

### Mục tiêu

Đánh giá multimodal computer-use agents trên các task desktop/web thực tế.

OSWorld cung cấp:

- môi trường máy tính thật/ảo;
- applications;
- task definitions;
- execution-based evaluation;
- reproducible evaluation.

Đã tham chiếu benchmark khoảng **369 tasks** trong phiên bản khảo sát ban đầu.

### Relevance

Dùng làm nguồn tham khảo cho:

- task design;
- benchmark methodology;
- PASS/FAIL evaluation;
- success rate;
- realistic GUI tasks.

Không nên nhầm OSWorld là một GUI automation tool hoặc AI agent.

---

## 13.4. Windows Agent Arena (WAA)

### Loại

**Windows-only benchmark / environment**

### Mục tiêu

Đánh giá multimodal OS agents trên Windows.

Initial benchmark đã có khoảng **154 diverse tasks** trên các application như:

- LibreOffice;
- Edge/Chrome;
- File Explorer;
- Settings;
- VS Code;
- VLC;
- Notepad;
- Clock;
- Paint.

### Điểm đáng chú ý

WAA khảo sát nhiều dạng screen representation:

- Windows UI Automation tree;
- DOM;
- OCR;
- icon/image detection;
- Set-of-Marks.

### Relevance

- Benchmark/task design.
- Windows GUI agent evaluation.
- UI Automation insight.
- Tham khảo cho GUI state/Oracle.

---

# 14. Nhóm khảo sát theo bản chất

| Nhóm | Đối tượng tiêu biểu | Vai trò |
|---|---|---|
| **Computer-use Agent / Execution** | Cua Driver, Anthropic Computer Use | Cho agent khả năng điều khiển GUI |
| **Benchmark / Evaluation** | OSWorld, Windows Agent Arena | Cung cấp task, environment, evaluation |
| **Traditional GUI Automation** | pywinauto, FlaUI, WinAppDriver | Automation dựa trên framework/driver, không phải computer-use agent hoàn chỉnh |
| **MCP / Tooling** | MCP SDK/spec và các MCP server/tool systems | Chuẩn hóa tool interface |
| **AI testing products** | nhóm platform AI testing tương tự | So sánh ở góc độ sản phẩm / workflow |

---

# 15. So sánh tổng hợp dự kiến

Bảng comparison nên dùng các cột:

| Object | Type | Platform | AI/LLM | Primitive GUI control | Demonstration/Trajectory | Record/Replay | MCP/Tool Calling | Evaluation | Reusable Workflow/Tool | Relevance |
|---|---|---|---|---|---|---|---|---|---|---|

Mục đích không phải chỉ so công nghệ, mà phải làm nổi bật:

> **Đề tài khác ở đâu?**

---

# 16. Research / Engineering Gap

Gap cần tập trung vào:

> Có nhiều hệ thống đã cung cấp GUI primitives, computer-use agents, GUI automation frameworks và benchmark để đánh giá agent. Tuy nhiên, đề tài tập trung vào việc dùng GUI demonstration/trajectory để tự động sinh các **high-level Business MCP Tool có schema và parameters**, sau đó đánh giá định lượng tác động của lớp abstraction này đối với hiệu quả của agent, trong khi vẫn giữ Cua Driver làm execution layer.

Điểm mới cần bảo vệ:

```text
GUI Demonstration / Trajectory
            ↓
     Tool Generator AI
            ↓
Generated Business MCP Tool
            ↓
      Agent uses tool
            ↓
       Cua primitives
```

và đặc biệt:

```text
Baseline:
Agent → Cua primitive

vs.

Proposed:
Agent → Generated Business MCP Tool → Cua primitive
```

---

# 17. Thiết kế thực nghiệm

## 17.1. Đối tượng

Chọn khoảng:

- **2–3 GUI applications**
- mỗi app khoảng 4–6 representative tasks nếu nguồn lực cho phép.

Task nên có độ phức tạp khác nhau:

- simple;
- multi-step;
- text input;
- mouse navigation;
- repeated workflow.

## 17.2. Hai biến thể

### Baseline Agent

Dùng trực tiếp Cua primitives.

### Proposed Agent

Dùng generated Business MCP Tools.

Hai biến thể phải:

- dùng cùng app;
- dùng cùng task;
- dùng cùng environment;
- dùng cùng family/model nếu có thể;
- chỉ khác abstraction layer.

## 17.3. Metrics

| Metric | Ý nghĩa |
|---|---|
| Success Rate | Task completion |
| Primitive Action Count | Execution complexity |
| LLM Calls | Reasoning/tool-use overhead |
| Tokens | API usage |
| Cost | Financial cost |
| Latency | End-to-end execution time |
| Error Rate | Stability |

## 17.4. Hypothesis

Ví dụ:

> Proposed Agent achieves comparable or higher task success while requiring fewer LLM interactions and lower reasoning/execution overhead than the primitive-based baseline.

Không nên giả định trước kết quả.

---

# 18. Flowchart thống nhất

Phiên bản terminology đã thống nhất:

```mermaid
flowchart TD
    subgraph "Hàng 1"
        direction LR
        A[Cài đặt & Chạy Cua Driver<br/>(trên VM hoặc máy thật)] --> B[Tác tử cơ sở (Baseline Agent):<br/>Gọi trực tiếp các Cua primitive]
        B --> C[Ghi lại thao tác mẫu<br/>(dùng chức năng record start/stop của Cua)]
    end

    subgraph "Hàng 2"
        direction LR
        D[AI sinh công cụ (Tool Generator):<br/>Phân tích JSON trajectory từ thao tác mẫu] --> E[Sinh định nghĩa MCP Tool<br/>(schema & mã nguồn) cho tác vụ]
        E --> F[Khởi động MCP Server:<br/>Đăng ký các Business MCP Tool mới]
    end

    subgraph "Hàng 3"
        direction LR
        G[Tác tử đề xuất (Proposed Agent):<br/>Gọi các Business MCP Tool cấp cao] --> H[Cua Driver thực thi phía dưới<br/>thông qua các Cua primitive đã ánh xạ]
        H --> I[Thu thập metrics & So sánh]
    end

    C --> D
    F --> G
```

### Terminology đã chốt

- **Cua primitive** — không dùng “lệnh nguyên thủy Cua”.
- **Baseline Agent** — agent dùng primitive trực tiếp.
- **Proposed Agent** — agent dùng generated Business MCP Tool.
- **trajectory** — giữ thuật ngữ trajectory.
- **Business MCP Tool** — tool ở mức nghiệp vụ/high-level.
- **Tool Generator** — AI sinh tool.
- “Ghi lại thao tác mẫu” thay cho “Ghi hình Bản Demo”.
- “Cua Driver thực thi phía dưới” chính xác hơn “Cua Driver ngầm thực thi”.

---

# 19. Những nguyên tắc cần giữ nhất quán trong toàn đồ án

1. **Cua Driver là execution layer có sẵn.**
2. **Không xây lại Cua.**
3. **Không tự implement MCP protocol.**
4. **Cả Test Planner AI và Tool Generator AI đều dùng LLM API.**
5. Tool Generator dùng model nhỏ hơn; Test Planner dùng model mạnh hơn.
6. Test Plan dùng YAML/DSL có schema cố định.
7. Business MCP Tool là abstraction layer phía trên Cua primitives.
8. Generated tool cuối cùng vẫn map xuống Cua primitives.
9. Human-in-the-loop là fallback/assistance, không bắt buộc mọi lần chạy.
10. Benchmark phải so sánh baseline/proposed trên cùng task set.
11. Không tuyên bố trước rằng proposed chắc chắn tốt hơn.
12. Autonomous exploration, full self-healing và model training không thuộc core scope.
13. Oracle nên đủ abstraction để làm việc với web/desktop/mobile thay vì chỉ DOM/CSS.
14. Cần phân biệt rõ:
   - agent;
   - execution driver;
   - benchmark;
   - traditional automation framework;
   - MCP/tool abstraction.

---

# 20. Cấu trúc báo cáo khảo sát tổng thể đề xuất

Vì các khảo sát thành phần đã làm xong, phần market survey hoàn chỉnh nên ghép thành:

```text
1. Mục tiêu khảo sát

2. Phương pháp và tiêu chí khảo sát

3. Khảo sát công nghệ / nền tảng thành phần
   3.1. Computer-use / GUI execution
   3.2. GUI Agent
   3.3. GUI Benchmark
   3.4. Traditional GUI Automation
   3.5. MCP / Tool Calling
   3.6. Trajectory / Demonstration / Tool Generation

4. Khảo sát sản phẩm / nền tảng tương tự
   4.1. AI Computer-use products
   4.2. AI GUI Testing products
   4.3. AI Test Automation products
   4.4. Agentic Browser / GUI testing platforms

5. Bảng so sánh tổng hợp

6. Phân nhóm
   6.1. Computer-use Agent
   6.2. Benchmark / Evaluation
   6.3. Traditional GUI Automation
   6.4. AI Testing Platform

7. Nhận xét
   7.1. Ưu điểm hiện trạng
   7.2. Hạn chế hiện trạng
   7.3. Khoảng trống

8. Research / Engineering Gap

9. Vị trí của đề tài

10. Thiết kế thực nghiệm tham chiếu
    10.1. Baseline
    10.2. Proposed
    10.3. Tasks
    10.4. Metrics

11. Kết luận khảo sát
```

---

# 21. Cách phân công khảo sát

Đã xác định nguyên tắc:

> Không chỉ chia mỗi người khảo sát một công nghệ riêng lẻ. Cần có cả khảo sát **component/technology** và khảo sát **product/platform tương tự**, sau đó có một người/nhóm tổng hợp để xây comparison + gap.

Một cách chia phù hợp với nhóm 5 người:

| Người | Nhóm khảo sát |
|---|---|
| **Tú** | Cua Driver + Computer-use execution + kiến trúc/tool abstraction |
| **Toàn** | AI Computer-use / Agent systems + baseline agent |
| **Tường** | GUI testing / AI testing products + problem/market perspective |
| **Anh** | MCP / tool calling + trajectory / demonstration / tool generation |
| **Hòa** | Benchmark (OSWorld, WAA) + tổng hợp comparison/gap/report |

### Vai trò tổng hợp

Hòa hoặc người được chỉ định cần:

- chuẩn hóa format;
- loại bỏ trùng lặp;
- lập comparison table;
- phân nhóm;
- rút research gap;
- liên hệ gap với proposal.

Tuy nhiên mỗi thành viên vẫn phải chịu trách nhiệm kiểm chứng nguồn cho phần mình.

---

# 22. Nguồn tham chiếu cốt lõi đã dùng trong khảo sát

### Cua

- https://github.com/trycua/cua
- https://cua.ai/docs/reference/cua-driver/mcp-tools
- https://cua.ai/docs

### Anthropic Computer Use

- https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool

### OSWorld

- https://osworld-v1.xlang.ai/
- Paper / official repository liên quan OSWorld

### Windows Agent Arena

- https://microsoft.github.io/WindowsAgentArena/
- Official repository / paper

### Nghiên cứu liên quan abstraction

Một hướng tham chiếu quan trọng là các nghiên cứu chỉ ra hạn chế của computer-use agents khi chỉ dựa trên primitive GUI actions, và hướng hybrid/high-level tool execution.

Ví dụ đã thấy trong khảo sát:

- **UltraCUA: A Foundation Model for Computer Use Agents with Hybrid Action**

Cần phân biệt rõ trong báo cáo:

> Đề tài không phải copy nguyên một nghiên cứu/model cụ thể; contribution của nhóm tập trung vào workflow/tool-generation + Business MCP abstraction + evaluation.

---

# 23. Trạng thái hiện tại của context

### Đã chốt

- Core architecture.
- Proposal outline.
- Phân công proposal.
- Baseline vs proposed.
- Metrics.
- Scope/out-of-scope.
- Terminology.
- Component survey framework.
- Cua / Computer Use / OSWorld / WAA survey baseline.
- Nhu cầu bổ sung product/platform survey để hoàn chỉnh market survey.

### Cần tiếp tục khi hoàn thiện market survey

1. Chọn khoảng 4–6 sản phẩm/platform tương tự để phân tích.
2. Chuẩn hóa comparison table.
3. Kết nối component survey + product survey.
4. Viết research/engineering gap.
5. Chốt vị trí của đề tài.
6. Chuyển survey từ “danh sách công nghệ” thành một lập luận:

```text
Current technologies
        ↓
Current products/platforms
        ↓
Strengths / limitations
        ↓
Gap
        ↓
Our proposed abstraction
        ↓
Experimental hypothesis
```

---

# 24. One-page mental model

```text
                 ┌──────────────────────┐
                 │  Test Requirement    │
                 └──────────┬───────────┘
                            ↓
                 ┌──────────────────────┐
                 │   Test Planner AI    │
                 │       LLM API        │
                 └──────────┬───────────┘
                            ↓
                 ┌──────────────────────┐
                 │   Test Plan YAML/DSL │
                 └──────────┬───────────┘
                            ↓
                 ┌──────────────────────┐
                 │     Plan Compiler    │
                 └──────────┬───────────┘
                            ↓
                 ┌──────────────────────┐
                 │ Business MCP Tool    │◄─────────────┐
                 └──────────┬───────────┘              │
                            ↓                           │
                 ┌──────────────────────┐       ┌──────┴────────┐
                 │     Cua Driver       │       │ Tool Generator│
                 │  Cua primitives      │       │    LLM API    │
                 └──────────┬───────────┘       └──────┬─────────┘
                            ↓                           │
                 ┌──────────────────────┐       Cua Trajectory
                 │   Target GUI App     │◄─────────────┘
                 └──────────┬───────────┘
                            ↓
                 ┌──────────────────────┐
                 │     Test Oracle      │
                 └──────────┬───────────┘
                            ↓
                      PASS / FAIL
```

**Core statement của đề tài:**

> **Sinh Business MCP Tool từ GUI demonstration/trajectory và đánh giá liệu lớp abstraction này có giúp computer-use testing agent thực hiện GUI tasks hiệu quả hơn so với việc gọi trực tiếp Cua primitives hay không.**
