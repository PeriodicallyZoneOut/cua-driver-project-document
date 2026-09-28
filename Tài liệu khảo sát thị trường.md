# UI automation and AI agents

**BÁO CÁO NGHIÊN CỨU:**   
**CÁC HỆ THỐNG TỰ ĐỘNG HÓA GIAO DIỆN VÀ TÁC TỬ AI (UI AUTOMATION & AI AGENTS)**

**MỤC LỤC**

[**1\. Cua Driver	3**](#1.-cua-driver)

[**2\. Anthropic Computer Use (Claude Computer Use)	4**](#2.-anthropic-computer-use-\(claude-computer-use\))

[**3\. Môi trường / Điểm chuẩn OSWorld	5**](#3.-môi-trường-/-Điểm-chuẩn-osworld)

[**4\. Đấu trường Tác tử Windows (Windows Agent Arena \- WAA)	6**](#4.-Đấu-trường-tác-tử-windows-\(windows-agent-arena---waa\))

[**5\. Bảng So sánh Tổng hợp	6**](#5.-bảng-so-sánh-tổng-hợp)

[**6\. Tổng hợp & Ý nghĩa Thiết kế (Synthesis / Design Implications)	7**](#6.-tổng-hợp-&-Ý-nghĩa-thiết-kế-\(synthesis-/-design-implications\))

[**7\. Đề xuất Thiết lập Thử nghiệm và Chỉ số Đo lường	7**](#7.-Đề-xuất-thiết-lập-thử-nghiệm-và-chỉ-số-Đo-lường)

[**8\. Lưu ý Triển khai (Implementation Notes)	8**](#8.-lưu-ý-triển-khai-\(implementation-notes\))

[**9\. Sơ đồ Luồng Tích hợp (Integration Flowchart)	8**](#9.-sơ-đồ-luồng-tích-hợp-\(integration-flowchart\))

## **1\. Cua Driver**

1. **Tổng quan (Overview):** Cua Driver là một *trình điều khiển thao tác máy tính chạy ngầm (background computer-use driver)* mã nguồn mở, cung cấp các hành động GUI cấp thấp cho các tác tử (agents). Nó được phát triển bởi TryCua, tài liệu tại [cua.ai](https://cua.ai) và GitHub. Cua chạy trên macOS, Windows và Linux. Nó giao tiếp bằng Giao thức Ngữ cảnh Mô hình (MCP) qua stdio và cung cấp một tập hợp lớn các công cụ GUI nguyên thủy mà không làm mất tiêu điểm (focus) của màn hình desktop.  
2. **Mục tiêu (Goal):** Cung cấp cho các tác tử quyền điều khiển desktop thực một cách minh bạch, chạy ngầm. Mục tiêu của Cua là cho phép AI thực hiện các tác vụ GUI bất kỳ (nhấp, gõ, điều hướng, v.v.) như thể nó có tay và mắt, trừu tượng hóa các chi tiết đầu vào riêng biệt của từng hệ điều hành.  
3. **Đầu vào (Input):** Lệnh của tác tử (gọi MCP hoặc lệnh CLI) như "nhấp vào tọa độ" hoặc "nhập văn bản vào trường". Tác tử AI (LLM) phát ra các hành động này dưới dạng JSON-RPC tới cua-driver mcp hoặc qua CLI cua-driver \<tool\>. Dữ liệu đầu vào cũng bao gồm màn hình hiện tại và trạng thái ứng dụng mà tác tử có thể truy vấn (ví dụ: get\_screen\_size, get\_window\_state).  
4. **Cơ chế (Mechanism):** Cua chạy một daemon truy cập khả năng hỗ trợ hệ điều hành gốc (OS-accessibility daemon) để đưa vào các sự kiện đầu vào (chuột/bàn phím) và truy vấn trạng thái UI qua API nền tảng. Nó có thể "nhấp" hoặc "gõ" trong các cửa sổ nền bằng cách xác định các phần tử qua ID hoặc tọa độ. Nó được cài đặt như một trình điều khiển không gian người dùng (VD: *CuaDriver.app* trên macOS) và khởi động bằng cua-driver mcp. Tác tử giao tiếp với nó qua stdio MCP hoặc SDK (Python/TypeScript).  
5. **Năng lực GUI/Tự động hóa (GUI/Automation Capability):** Cua cung cấp **56 lệnh primitives** tích hợp sẵn để kiểm tra và điều khiển desktop, bao gồm:  
   * *Kiểm tra:* list\_apps, list\_windows, get\_window\_state, get\_desktop\_state, get\_accessibility\_tree, v.v.  
   * *Quản lý cửa sổ:* launch\_app, bring\_to\_front, set\_window\_frame, kill\_app, v.v.  
   * *Hành động chuột:* click, double\_click, right\_click, drag (bằng tọa độ hoặc ID phần tử).  
   * *Hành động bàn phím:* type\_text (nhập văn bản vào trường), press\_key (nhấn phím đơn), hotkey (tổ hợp phím).  
   * *Khác:* set\_value (đặt giá trị cho một trường), scroll, move\_cursor (con trỏ thực hoặc con trỏ của tác tử).  
   * *Tiện ích:* zoom (chụp một phần cửa sổ), page (trình duyệt cũ), clipboard\_read/write.  
   * *Ghi hình:* start\_recording, stop\_recording, replay\_trajectory để lưu và phát lại chuỗi hành động. Tất cả công cụ trả về định dạng JSON CallTool.Result chuẩn của MCP kèm theo đầu ra (văn bản, hình ảnh).  
6. **Năng lực AI/LLM:** Bản thân Cua không có AI – nó chỉ thực thi lệnh. Tuy nhiên, các tác tử có thể kết nối bất kỳ LLM nào để lập kế hoạch hành động. Cua cung cấp tính năng *Lịch sử Máy tính (Computer History)* (trên macOS) để hiển thị các hành động trước đó, nhưng không bao gồm khả năng lập luận AI riêng.  
7. **Khả năng MCP/Công cụ (MCP/Tool Capability):** Hỗ trợ toàn diện. Bản thân Cua *chính là* một máy chủ MCP. Chạy cua-driver mcp sẽ khởi động một máy chủ JSON-RPC đăng ký toàn bộ 56 công cụ. Không có lớp "tạo công cụ" riêng biệt; các lệnh nguyên thủy chính là cấp độ thấp nhất.  
8. **Hỗ trợ Demo/Quỹ đạo (Trajectory Support):** Có. Cua hỗ trợ ghi lại thao tác của tác tử thành một **quỹ đạo (trajectory)** thông qua start\_recording và stop\_recording (có thể tạo video); replay\_trajectory dùng để phát lại. Điều này cho phép chụp lại các bản demo của con người hoặc tác tử để phân tích hoặc tạo công cụ sau này. Quỹ đạo được ghi lại như một chuỗi các lệnh gọi nguyên thủy, do đó có thể tái tạo hoàn toàn.  
9. **Đánh giá (Evaluation):** Cua không có hệ thống đánh giá tích hợp, mà dựa vào các điểm chuẩn (benchmarks) bên ngoài (như OSWorld hay WAA). Nó cung cấp việc thực thi mang tính xác định. Tác tử dùng Cua sẽ ghi lại kết quả qua ảnh chụp màn hình hoặc kiểm tra trạng thái.  
10. **Điểm mạnh (Strengths):**  
    * **Lệnh nguyên thủy toàn diện:** Với hơn 50 công cụ, bao quát gần như mọi hành động desktop cấp thấp.  
    * **Điều khiển nền:** Không chiếm tiêu điểm con trỏ chuột, chạy ẩn được (tốt cho kịch bản đa nhiệm).  
    * **Đa nền tảng:** Giao diện đồng nhất trên macOS, Windows, Linux.  
    * **Tuân thủ MCP:** Dễ dàng tích hợp với bất kỳ tác tử nào hỗ trợ MCP (Claude, Codex).  
    * **Ghi lại quỹ đạo:** Tích hợp sẵn tính năng ghi/phát lại demo.  
11. **Hạn chế (Limitations):**  
    * **Không có khả năng lập luận tự thân:** LLM phải tự lên kế hoạch gọi lệnh.  
    * **Vấn đề tiêu điểm (Focus):** Một số hành động (như gõ) phụ thuộc vào tiêu điểm chính xác; sai tọa độ hoặc ID có thể gây lỗi.  
    * **Sự khác biệt nền tảng:** Quyền truy cập và khác biệt UI giữa các hệ điều hành có thể gây ra hành vi không mong muốn (ví dụ: hộp thoại bảo mật).  
    * **Không phân tích cú pháp GUI:** Trả về cấu trúc thô; việc hiểu ngữ nghĩa (ví dụ: "nút xóa là gì?") là việc của tác tử.  
12. **Mức độ liên quan đến Dự án:** Cua Driver là **lớp thực thi cơ sở (baseline)** của chúng ta. Trong hệ thống cơ sở, tác tử sẽ gọi trực tiếp các lệnh nguyên thủy của Cua. Trong hệ thống đề xuất, chúng ta vẫn dùng Cua để thực thi cấp thấp, nhưng tạo ra các *công cụ MCP cấp nghiệp vụ* nằm bên trên nó (Ví dụ: thay vì một chuỗi lệnh Cua, tác tử chỉ gọi 1 công cụ login, công cụ này sẽ ngầm gọi các lệnh click/type).  
13. **Nguồn:** Tài liệu chính thức của Cua và GitHub README.

## **2\. Anthropic Computer Use (Claude Computer Use)**

1. **Tổng quan:** Đây là công cụ độc quyền của Anthropic dành cho AI Claude, cho phép tương tác với desktop ảo qua thị giác (ảnh chụp màn hình) và đầu vào cấp thấp. Tính năng này (bản beta cuối 2024\) biến Claude thành một tác tử máy tính thực thụ.  
2. **Mục tiêu:** Cho phép tự động hóa desktop dựa trên thị giác. Claude "nhìn" màn hình và đưa ra lệnh chuột/bàn phím. Trừu tượng hóa môi trường Linux thành tập hợp các lời gọi công cụ.  
3. **Đầu vào:** Ảnh chụp toàn màn hình (PNG) cùng với lịch sử hành động và hướng dẫn tác vụ. Claude nhận mô tả văn bản của cửa sổ hiện tại và trả về JSON chứa các lệnh gọi công cụ (nhấp, gõ...).  
4. **Cơ chế:** Sử dụng **Vòng lặp Thị giác \- Hành động (Vision-Action Loop)**:  
   * *Bước 1 (Quan sát):* Chụp ảnh màn hình.  
   * *Bước 2 (Suy luận):* Claude phân tích ảnh chụp và hướng dẫn.  
   * *Bước 3 (Hành động):* Claude phát ra chuỗi lệnh gọi công cụ (ví dụ: nhấp tại x,y, gõ phím) và môi trường hộp cát (sandbox) sẽ thực thi. Lặp lại quá trình.  
5. **Năng lực GUI/Tự động hóa:** Cung cấp công cụ computer bao gồm: Điều khiển chuột, nhập bàn phím, chụp màn hình. Có thêm tiện ích text\_editor và bash. Gộp tất cả hành động cấp thấp để thao tác với cửa sổ.  
6. **Năng lực AI/LLM:** AI được tích hợp sẵn (Claude). Mô hình tự phân tích ảnh, ra quyết định và có thể lập kế hoạch lại nếu hành động thất bại.  
7. **Khả năng MCP/Công cụ:** Tương tự MCP nhưng theo định dạng độc quyền của Anthropic (JSON tool\_use). Công cụ computer hoạt động như một hộp đen (black box) được gắn chặt với API của Anthropic.  
8. **Hỗ trợ Demo/Quỹ đạo:** Không có. Hệ thống chạy trực tiếp qua vòng lặp thị giác, không thiết kế để ghi hoặc học từ các bản demo.  
9. **Đánh giá:** Hiệu suất được đo lường trên các điểm chuẩn như OSWorld (Claude 3.5 Sonnet đạt \~72.5% thành công).  
10. **Điểm mạnh:**  
    * Tích hợp LLM trưởng thành, khả năng lập kế hoạch và thị giác ngay lập tức.  
    * Dựa trên thị giác nên xử lý giao diện linh hoạt.  
    * Giao diện công cụ phong phú.  
    * Hiệu suất được chứng minh là rất cao.  
11. **Hạn chế:**  
    * Chỉ hoạt động trong môi trường hộp cát (máy ảo Linux).  
    * Hệ thống đóng, không thể tùy chỉnh tập công cụ.  
    * Độ trễ và chi phí cao do gọi API liên tục.  
    * Dễ lỗi nếu UI thay đổi nhỏ (do phụ thuộc vào tọa độ pixel).  
12. **Mức độ liên quan đến Dự án:** Đây là hình mẫu của một *"tác tử dựa trên lệnh nguyên thủy"* \- hoàn toàn giống với kịch bản Cơ sở (Baseline) của chúng ta. Nó làm nổi bật nhược điểm của việc sử dụng lệnh nguyên thủy thuần túy (cần nhiều bước, dễ lỗi), tạo động lực để chúng ta phát triển các công cụ MCP cấp cao hơn.

## **3\. Môi trường / Điểm chuẩn OSWorld**

1. **Tổng quan:** OSWorld là một môi trường và bộ điểm chuẩn nguồn mở dành cho các tác tử máy tính đa phương thức, cung cấp 369 tác vụ bao gồm các ứng dụng web và desktop trên Ubuntu/Windows/macOS.  
2. **Mục tiêu:** Cung cấp phương pháp đánh giá nghiêm ngặt, có thể tái tạo về khả năng thực hiện tác vụ máy tính thực tế của AI, nhằm chỉ ra thiếu sót của các tác tử hiện tại.  
3. **Đầu vào:** Tác tử nhận mô tả tác vụ (văn bản) và trạng thái ban đầu. Đầu vào có thể là ảnh chụp màn hình hoặc cây trạng thái UI.  
4. **Cơ chế:** OSWorld khởi tạo các ứng dụng (Chrome, Word...) trong hộp cát. Nó theo dõi tác tử và có tập lệnh đánh giá dựa trên thực thi (execution-based) để xác minh thành công (ví dụ: kiểm tra file đã tạo).  
5. **Năng lực GUI / AI / MCP:** Bản thân OSWorld KHÔNG có công cụ tự động hóa, KHÔNG có AI và KHÔNG hỗ trợ MCP. Nó chỉ là một môi trường chứa các tác vụ và ứng dụng thực tế; tác tử phải tự mang công cụ (như Cua) và AI vào để kiểm thử.  
6. **Đánh giá:** Chỉ số chính là *Tỷ lệ thành công của tác vụ (Task success rate)*.  
7. **Điểm mạnh & Hạn chế:** Rất thực tế, đa hệ điều hành và quy mô lớn. Tuy nhiên thiết lập phức tạp và đòi hỏi chạy nhiều lần để có thống kê tin cậy.  
8. **Mức độ liên quan đến Dự án:** OSWorld là **MỤC TIÊU ĐÁNH GIÁ** của dự án. Chúng ta sẽ dùng một phần của OSWorld để làm thước đo Đạt/Không đạt nhằm đánh giá độ hiệu quả của hệ thống.

## **4\. Đấu trường Tác tử Windows (Windows Agent Arena \- WAA)**

1. **Tổng quan:** Khung kiểm thử nguồn mở của Microsoft dành cho tác tử trên Windows 11, với 154 tác vụ đa dạng. Tối ưu cho việc chạy song song trên Azure.  
2. **Cơ chế & Đầu vào:** Chạy máy ảo Windows 11 trong Docker. Tác tử nhận thông tin từ cây UI Automation (UIA) của Windows và OCR.  
3. **Năng lực GUI / AI / MCP:** Giống OSWorld, WAA là môi trường kiểm thử (không chứa AI, không MCP). Khuyến khích sử dụng thông tin UI của HĐH thay vì chỉ dùng ảnh chụp thuần túy.  
4. **Đánh giá:** Dựa trên *Tỷ lệ thành công*. Kết quả cho thấy việc sử dụng dữ liệu UI (UIA) giúp cải thiện đáng kể hiệu suất so với chỉ dùng thị giác (OCR).  
5. **Mức độ liên quan đến Dự án:** Cung cấp tập tác vụ để thử nghiệm trên Windows. Khẳng định việc sử dụng dữ liệu trạng thái cửa sổ (tương tự get\_window\_state của Cua) là một hướng đi đúng đắn và hiệu quả.

## **5\. Bảng So sánh Tổng hợp**

| Tiêu chí | Cua Driver | Claude Computer Use | OSWorld | Windows Agent Arena (WAA) |
| ----- | ----- | ----- | ----- | ----- |
| **Mô hình Thực thi** | Tác tử → Cua → Sự kiện OS | Vòng lặp Thị giác \- Hành động | Môi trường / Điểm chuẩn | Môi trường / Điểm chuẩn |
| **Lệnh Nguyên thủy** | Hơn 50 công cụ cấp thấp | Click, type, scroll... | N/A (Sử dụng app thực) | N/A (Sử dụng app Windows) |
| **Giao diện MCP/Công cụ** | Máy chủ MCP hoàn chỉnh | API Công cụ độc quyền (JSON) | N/A | N/A |
| **Tính năng Ghi hình** | Có (start/stop/replay) | Không | Không | Không |
| **Hệ điều hành** | macOS, Windows, Linux | Máy ảo Linux (X11) | Đa nền tảng | Windows 11 |
| **Tác vụ / Benchmark** | Không (Chỉ là lớp thực thi) | Không | 369 tác vụ (Web & Desktop) | 154 tác vụ (Windows) |
| **Chỉ số Đo lường** | Tùy thuộc môi trường test | Tỷ lệ thành công (trên OSWorld) | Tỷ lệ thành công tác vụ | Tỷ lệ thành công tác vụ |

## **6\. Tổng hợp & Ý nghĩa Thiết kế (Synthesis / Design Implications)**

1. **Lựa chọn lớp thực thi:** Cua Driver là lớp thực thi hoàn hảo cho dự án vì nó cung cấp bộ thao tác tương tự Claude Computer Use nhưng linh hoạt hơn và chạy được trên desktop thực.  
2. **Thiết kế Cơ sở (Baseline):** Tác tử LLM sẽ gọi trực tiếp các lệnh nguyên thủy của Cua (như nhấp, gõ).  
3. **Hệ thống Đề xuất (Proposed):** Xây dựng một máy chủ MCP phía trên Cua, cung cấp các *Công cụ Cấp nghiệp vụ (Business-level tools)* (vd: add\_to\_cart). Tác tử sẽ gọi công cụ này, và hệ thống sẽ dịch nó thành chuỗi lệnh Cua tương ứng.  
4. **Phân bổ vai trò AI:** Cần 2 LLM: **Test Planner** (Lập kế hoạch và gọi công cụ) và **Tool Generator** (Phân tích quỹ đạo demo để sinh ra công cụ).

## **7\. Đề xuất Thiết lập Thử nghiệm và Chỉ số Đo lường**

**Danh sách Ứng dụng & Tác vụ:**

1. *App Web Mua sắm:* Tìm kiếm sản phẩm, thêm vào giỏ hàng, điền form thanh toán.  
2. *App Desktop Văn phòng (LibreOffice):* Mở file, lọc dữ liệu, copy sang sheet mới, lưu.  
3. *Tiện ích Hệ thống:* Mở cài đặt mạng, đổi cấu hình DNS.

**Các Chỉ số (Metrics) cần thu thập:**

* **Tỷ lệ thành công (Success Rate):** Đạt/Không đạt cho từng tác vụ.  
* **Số lượng lệnh nguyên thủy (Primitive Action Count):** Càng thấp càng tốt.  
* **Số lần gọi LLM / Tokens:** Đánh giá chi phí và độ trễ.  
* **Độ trễ (Latency):** Tổng thời gian thực thi tác vụ.  
* **Tỷ lệ lỗi (Error Rate):** Số lệnh thất bại.

\=\> So sánh các chỉ số này giữa hệ thống **Cơ sở (Baseline)** và hệ thống **Đề xuất (Proposed)**.

## **8\. Lưu ý Triển khai (Implementation Notes)**

* **Các lệnh Cua cốt lõi:** Đảm bảo sử dụng thành thạo click, type\_text, press\_key, scroll, list\_windows, get\_window\_state. Dùng screenshot để gỡ lỗi và start\_recording/stop\_recording để lấy bản demo.  
* **Tích hợp MCP:** Dùng cua-driver mcp làm backend. Viết MCP Server riêng bằng TypeScript SDK. Các công cụ cấp cao sẽ gọi Cua qua tiến trình phụ (subprocess) hoặc SDK.  
* **Rủi ro & Quyền truy cập:** Trên macOS cần cấp quyền Accessibility và Screen Recording. Cần tính toán hệ số tỷ lệ hiển thị trên các màn hình độ phân giải cao (Retina). Chú ý xử lý các hộp thoại (pop-ups) bất ngờ trên Windows.

## **9\. Sơ đồ Luồng Tích hợp (Integration Flowchart)**

![][image1]

# MCP & Agent Tooling

**BÁO CÁO KHẢO SÁT: MCP & AGENT TOOLING**

**Note: N/A tức là không tồn tại/ không có** 

1\. **MODEL CONTEXT PROTOCOL (MCP** \- CORE STANDARD)

1.1. Tổng quan  
    \- Tên: **Model Context Protocol (MCP)**  
    \- Loại: Open Standard / Protocol  
    \- Nhà phát triển / tác giả: Anthropic  
    \- Link chính thức: https://modelcontextprotocol.io/  
   
1.2. Mục tiêu  
**Chuẩn hóa** và **đơn giản hóa** cách các **mô hình AI** (LLM / **Agent**s) **kết nối an toàn** với các nguồn dữ liệu (**Resources**) và công cụ (**Tools**) bên ngoài,  
    giải quyết bài toán **phân mảnh** (mỗi công cụ phải viết một API/Integration  
    giải quyết bài toán phân mảnh (mỗi công cụ phải viết một API/Integration  
    riêng cho từng LLM). **Model Context Protocol (MCP)** được xây dựng dựa trên nền tảng đã được  
    kiểm chứng: dùng lại **JSON-RPC 2.0** và lấy cảm hứng thiết kế từ **Language Server Protocol (LSP)** của giới lập trình \- vốn cũng giải quyết bài  
    Server Protocol (LSP) của giới lập trình \- vốn cũng giải quyết bài  
    toán phân mảnh tương tự (mỗi IDE từng phải tự viết tích hợp riêng  
    cho từng ngôn ngữ lập trình).  
   
1.3. Input  
    \- Giao thức nhận **JSON-RPC 2.0** requests từ Client (**Agent**) gửi đến Server.  
    \- Bao gồm các định dạng request chuẩn:  
        \+ **initialize**    (**bước bắt tay** khởi tạo, xem chi tiết ở mục 1.4)  
        \+ **tools/list**    (khám phá danh sách tool khả dụng)  
        \+ **tools/call**    (gọi thực thi tool)  
        \+ resources/list, resources/read  
        \+ prompts/list, prompts/get  
   
1.4. Cơ chế hoạt động  
    Kiến trúc **Client-Server**. Host application (ví dụ: Claude Desktop, Cursor)  
    đóng vai trò Client, kết nối tới các MCP Server độc lập thông qua:  
        \+ **stdio** (local process), hoặc  
        \+ **Streamable HTTP** (transport chuẩn hiện tại kể từ spec 2025-03-26,  
          thay thế cho HTTP+SSE độc lập trước đây; SSE giờ chỉ còn là cơ chế  
          stream tùy chọn nằm bên trong **Streamable HTTP**).  
   
    Vòng đời một kết nối MCP gồm 2 giai đoạn:  
   
    GIAI ĐOẠN 1 \- Khởi tạo (Initialization / **Capability Negotiation**):  
        (0a) Client gửi request "**initialize**" kèm protocolVersion (ví dụ  
             "2025-06-18") và capabilities phía client (ví dụ: roots,  
**sampling**, elicitation).  
        (0b) Server phản hồi lại protocolVersion tương thích cùng  
             capabilities phía server (**Tools**, **Resources**, **Prompts**...) và  
             thông tin server.  
        (0c) Client gửi notification xác nhận sẵn sàng. Từ đây, hai bên  
             đã "**thương lượng**" xong sẽ dùng phiên bản giao thức nào và  
             server có những primitive gì \- chỉ sau bước này các thao  
             tác (**tools/list**, **tools/call**...) mới được phép diễn ra.  
   
    GIAI ĐOẠN 2 \- Vận hành (Operation) \- chu trình gọi tool điển hình:  
        (1) Client gọi **tools/list** để lấy danh sách tool \+ schema từ Server  
        (2) LLM đọc mô tả/schema, suy luận và chọn tool phù hợp  
        (3) Client gửi **tools/call** kèm tham số  
        (4) Server thực thi logic nội bộ, trả về tool\_result hoặc error  
            đã chuẩn hóa  
        (5) Nếu lỗi (sai schema, thiếu tham số), LLM tự sửa và gọi lại  
            ở lượt tiếp theo  
   
**Model Context Protocol (MCP)** định nghĩa 3 "primitive" phía Server, khác nhau về "ai kiểm soát":  
        \- **Tools** (model-controlled): AI tự quyết định khi nào gọi \- đây  
          là primitive duy nhất đề tài sử dụng.  
        \- **Resources** (application-controlled): dữ liệu ngữ cảnh do ứng  
          dụng chủ động cung cấp cho AI (ví dụ nội dung file).  
        \- **Prompts** (user-controlled): các template câu lệnh dựng sẵn, do  
          người dùng chủ động chọn để dùng (ví dụ slash command).  
    Ngoài ra còn có các primitive phía Client (roots, sampling,  
    elicitation) \- trong đó "**sampling**" đáng chú ý vì đảo ngược chiều  
    gọi: Server có thể xin ngược Client/Host chạy hộ một lượt LLM  
    completion (server \-\> client: sampling/createMessage), giúp Server  
    có "trí tuệ" mà không cần tự giữ API key riêng.  
   
1.5. GUI / Automation capability  
    N/A (Không có). Bản thân **Model Context Protocol (MCP)** chỉ là một giao thức truyền tin và định  
    nghĩa cấu trúc (interface/**abstraction layer**). Không chứa **execution engine** để  
    thực thi bất kỳ thao tác GUI hay Automation vật lý nào.  
   
1.6. AI / LLM capability  
    Hỗ trợ **Agent** tự khám phá (discoverability): AI đọc **tool\_schema** (chứa  
    tên, mô tả, tham số) của các **Tools** để tự suy luận (reasoning) và  
    quyết định khi nào cần gọi tool nào, phục vụ luồng Agentic Workflow.  
    Trong một tác vụ phức tạp, LLM thường thực hiện một "tool-use loop"  
    nhiều lượt: gọi tool \-\> đọc kết quả \-\> suy luận tiếp \-\> gọi tool  
    khác (hoặc gọi lại tool cũ với tham số khác) \-\> ... cho tới khi hoàn  
    thành tác vụ hoặc trả lời trực tiếp cho người dùng \- đây chính là cơ  
    chế nền cho phép một Business MCP Tool cấp cao ẩn nhiều bước nhỏ bên  
    dưới. Ngoài chiều "AI gọi Server" (qua Tools), MCP còn hỗ trợ chiều  
    ngược lại qua "**sampling**": Server tự xin Client chạy hộ một lượt suy  
    luận LLM để phục vụ logic nội bộ của chính Server (ví dụ Server cần  
    tự đánh giá một trang web có liên quan hay không trước khi quyết  
    định bước tiếp theo) \- dù đề tài hiện không dùng tính năng này, nó  
    định bước tiếp theo) \- dù đề tài hiện không dùng tính năng này, nó  
    cho thấy **Model Context Protocol (MCP)** thiết kế cho cả 2 chiều tương tác AI \<-\> Server.  
1.7. **Model Context Protocol (MCP)** / Tool capability  
    Cung cấp JSON Schema tiêu chuẩn (**input\_schema**) để định nghĩa tham số.  
    Cho phép quy định rõ tham số bắt buộc/tùy chọn, kiểu dữ liệu, và mô tả  
    ngữ cảnh chi tiết (description) để ép LLM truyền đúng định dạng yêu cầu.  
   
**Model Context Protocol (MCP)** khác gì so với một API thông thường (REST API)?  
    

| Khía cạnh | API thông thường (REST) | Model Context Protocol (MCP) |
| :---- | :---- | :---- |
| **Cách tích hợp** | Mỗi client tự đọc tài liệu, tự viết code gọi riêng cho từng API. | Một chuẩn chung; client hỗ trợ **Model Context Protocol (MCP)** là dùng được mọi **Model Context Protocol (MCP)** Server. |
| **Khả năng tự khám phá** | Không có cơ chế chuẩn để "liệt kê" endpoint cho AI đọc hiểu. | Có **tools/list** trả về schema để LLM tự suy luận. |
| **Đối tượng gọi** | Thiết kế cho code gọi code (logic cố định). | Thiết kế cho MODEL tự quyết định khi nào/gọi tool nào. |
| **Ngữ cảnh mô tả** | Tài liệu tách riêng (Swagger/OpenAPI, đọc bởi người). | Description nằm ngay trong schema, LLM đọc trực tiếp. |
| **Chuẩn lỗi** | Mỗi API tự định nghĩa format lỗi riêng. | Chuẩn hóa để LLM tự ***Self-correction***. |

   
    \=\> Nói gọn: REST API là giao diện cho CODE gọi CODE; **Model Context Protocol (MCP)** là lớp giao  
    tiếp thiết kế riêng cho MODEL gọi TOOL một cách có ngữ cảnh và tự suy  
    tiếp thiết kế riêng cho MODEL gọi TOOL một cách có ngữ cảnh và tự suy  
   
1.8. Demonstration / Trajectory  
    N/A. **Model Context Protocol (MCP)** là một giao thức giao tiếp, không tự sinh ra hay lưu trữ quỹ  
    đạo (trajectory) thao tác \- trajectory (nếu có) thuộc về tầng **Agent**  
    hoặc execution engine phía sau Server, không phải bản thân protocol.  
   
1.9. Evaluation  
    Đánh giá độ hiệu quả dựa trên khả năng xử lý lỗi (Error Handling).  
    Nếu AI truyền sai schema hoặc thiếu tham số, giao thức cho phép trả  
    về lỗi chi tiết để AI thực hiện tự sửa sai (**Self-correction**) ngay  
    trong chu kỳ tiếp theo.  
   
1.10. Điểm mạnh  
    \- Độc lập với mô hình (**Model-agnostic**): tương thích Claude, GPT-4,  
      và các local LLMs.  
    \- Tách bạch hoàn toàn logic nghiệp vụ (Business Tools) khỏi logic  
      suy luận của **Agent**.  
    \- **Bảo mật** tốt ở tầng thực thi: Server kiểm soát quyền truy cập thực  
      thi thay vì cấp cho AI API key toàn quyền.  
    \- Có cơ chế **thương lượng** khả năng (**Capability Negotiation**) rõ ràng  
      ngay từ **bước bắt tay**, giúp Client/Server không cần đoán mò server  
      hỗ trợ những gì.  
   
1.11. Hạn chế  
    \- Hệ sinh thái còn mới, việc thiết kế **tool\_schema** tối ưu vẫn phụ  
      thuộc nhiều vào kỹ năng prompt engineering để tránh LLM bị "ảo  
      giác" (hallucination) khi gọi tool.  
    \- Không thể tự thực thi (phải tích hợp với **execution engine** đi kèm).  
    \- Rủi ro **bảo mật** ở tầng mô tả tool: vì description trong **input\_schema**  
      do bên viết Server tự do đặt ra và được LLM tin tưởng đọc trực  
      tiếp để suy luận, một Server không đáng tin (hoặc bị chèn nội  
      dung độc hại) có thể lợi dụng description để "chỉ đạo ngầm" hành  
      vi của **Agent** (dạng tấn công thường được gọi là tool  
      description/prompt injection) \- đây là lý do tài liệu chính thức  
      liên tục cập nhật phần đặc tả **bảo mật**/xác thực (Auth Spec) qua  
      từng phiên bản.  
   
1.12. Liên quan tới đề tài  
    \- Giống: Cung cấp lớp trừu tượng (**abstraction layer**) để **Agent** giao  
      tiếp với môi trường hệ thống.  
    \- Khác: Đề tài không viết lại hoặc chỉnh sửa giao thức **Model Context Protocol (MCP)**, cũng  
      không dùng **Model Context Protocol (MCP)** trực tiếp làm engine tương tác giao diện.  
    \- Có thể học hỏi: Sử dụng cấu trúc **input\_schema** của **Model Context Protocol (MCP)** để định  
      nghĩa các tham số nghiệp vụ, giúp LLM hiểu rõ ngữ cảnh trước khi  
      gọi hành động.  
   
1.13. Nguồn  
    \- Official documentation: https://modelcontextprotocol.io/introduction  
    \- Paper / GitHub: https://github.com/modelcontextprotocol

**2\. PLAYWRIGHT MCP SERVER**

   
2.1. Tổng quan  
    \- Tên: **Playwright MCP**  
    \- Loại: **Web Automation MCP Server**  
    \- Nhà phát triển / tác giả: Microsoft / Cộng đồng Open Source  
    \- Link chính thức: https://github.com/microsoft/playwright-mcp  
      (npm package: @playwright/mcp)  
   
2.2. Mục tiêu  
    Đóng gói (wrap) **Playwright** automation engine thành một **MCP Server**,  
    cho phép các LLM tương tác và điều khiển trình duyệt web thông qua  
    dữ liệu cấu trúc (**accessibility tree**) mà không nhất thiết phải dùng  
    đến vision models đắt đỏ. Server hoạt động độc lập với client, tương  
    thích với nhiều host khác nhau: VS Code, Cursor, Windsurf, Claude  
    Desktop, Claude Code, và bất kỳ MCP client nào khác.  
   
2.3. Input  
    Yêu cầu gọi tool (Tool calls) từ Agent, tham số tùy theo chế độ:  
    \- **Snapshot Mode** (mặc định): dùng "ref" \- một mã tham chiếu phần tử  
      (element reference, ví dụ ref=e5) được sinh ra từ **accessibility**  
**tree** snapshot của lần gọi trước, cùng với mô tả phần tử bằng ngôn ngữ  
      tự nhiên (element description) để xin phép tương tác.  
    \- **Vision Mode** (bật bằng cờ \--vision, dành cho các mô hình kiểu  
      computer-use): dùng tọa độ điểm ảnh x, y trực tiếp trên ảnh chụp  
      màn hình.  
    Các tham số khác tùy tool: url (điều hướng), text (nhập liệu), key  
    (phím bấm)...  
   
2.4. Cơ chế hoạt động  
    (1) **MCP Server** nhận tools/call từ Agent qua giao thức MCP.  
    (2) Dịch request thành lệnh nội bộ của **Playwright** (Node.js).  
    (3) **Playwright** thực thi vật lý trên browser (Chromium/Firefox/WebKit)  
        qua giao thức **CDP**.  
    (4) Trả về kết quả cho Agent (**accessibility tree** snapshot ở **Snapshot**  
        Mode, hoặc ảnh chụp màn hình ở **Vision Mode**; kèm error log nếu có).  
   
    Vòng lặp làm việc điển hình (theo tài liệu chính thức) gồm 4 bước  
    lặp lại liên tục:  
        Navigate  \-\> browser\_navigate mở một URL  
        Snapshot  \-\> tool trả về **accessibility tree** kèm "ref" cho từng  
                     phần tử (ví dụ: textbox "What needs to be done?"  
                     \[ref=e5\])  
        Interact  \-\> LLM dùng ref đó để gọi browser\_click, browser\_type...  
        Re-snapshot \-\> mỗi hành động trả về trạng thái mới của trang để  
                     LLM tiếp tục suy luận bước kế tiếp  
    Cơ chế dùng "ref" thay vì CSS selector giúp LLM không cần tự đoán  
    selector, giảm đáng kể tình trạng chọn nhầm phần tử.  
   
2.5. GUI / Automation capability  
    Cung cấp một bộ tool khá đầy đủ, có thể nhóm theo chức năng:  
    \- Điều hướng: browser\_navigate, browser\_go\_back, browser\_go\_forward  
    \- Quan sát trang: browser\_snapshot (chụp accessibility tree \- ưu  
      tiên hơn screenshot), browser\_take\_screenshot / browser\_screenshot  
    \- Tương tác: browser\_click, browser\_type, browser\_drag, browser\_hover,  
      browser\_select\_option, browser\_press\_key  
    \- Thao tác nâng cao: browser\_file\_upload (upload file), browser\_evaluate  
      (chạy JavaScript tùy ý), browser\_wait\_for (chờ điều kiện), browser\_tabs  
      (quản lý nhiều tab)  
    \- Gỡ lỗi/kiểm thử: browser\_network\_requests, browser\_console\_messages  
    (Tên tool cụ thể có thể thay đổi nhẹ theo phiên bản, nhưng nhóm chức  
    năng trên là ổn định.)  
   
2.6. AI / LLM capability  
    AI đọc **Accessibility Tree** Snapshot dạng text (tương tự cách một  
    trình đọc màn hình cho người khiếm thị "đọc" trang web: vai trò  
    (role), nhãn (label), tên (name) của từng phần tử) để "nhìn" thấy  
    cấu trúc trang, từ đó tự đưa ra kế hoạch (planning) cho thao tác  
    tiếp theo hoàn toàn bằng suy luận trên text, không cần xử lý ảnh.  
    Vì mỗi phần tử có "ref" ổn định trong một snapshot, LLM chỉ cần  
    trích dẫn đúng ref thay vì tự viết CSS/XPath selector \- giảm rủi ro  
    "ảo giác" selector sai.  
   
2.7. MCP / Tool capability  
    Expose trực tiếp các hành động nguyên thủy (primitive actions) của  
    trình duyệt thành các MCP Tools riêng biệt, mỗi tool có input\_schema  
    rõ ràng (ví dụ browser\_click chỉ nhận "element" mô tả bằng ngôn ngữ  
    tự nhiên và "ref"). Server hỗ trợ 2 mode (**Snapshot**/**Vision**) như một  
    dạng cấu hình khả năng (capability), cho phép cùng một kiến trúc  
    MCP phục vụ cả LLM thuần văn bản lẫn LLM đa phương thức.  
   
2.8. Demonstration / Trajectory  
    Hoạt động theo cơ chế **ReAct** (Reasoning and Acting) khám phá  
    (exploratory automation): Navigate \-\> Snapshot \-\> Interact \-\>  
    Re-snapshot lặp lại liên tục. Agent vừa đọc cấu trúc trang, vừa thử  
    gọi tool, tự động thử lại (self-healing ở mức cơ bản) nếu không tìm  
    thấy phần tử tương ứng với ref (bị timeout hoặc trang đã đổi trạng  
    thái).  
   
2.9. Evaluation  
    Đánh giá độ thành công thông qua HTTP status code, console logs của  
    browser (browser\_console\_messages), network requests  
    (browser\_network\_requests), và cơ chế bắt lỗi timeout/element not  
    found tích hợp sẵn của Playwright.  
   
2.10. Điểm mạnh  
    \- Nhanh, nhẹ, tiết kiệm token vì sử dụng structured text (**accessibility**  
**tree**) thay vì xử lý ảnh liên tục ở mỗi bước.  
    \- Hạn chế sự mơ hồ (ambiguity) thường gặp ở các tool thao tác qua  
      tọa độ màn hình, nhờ cơ chế "ref" gắn trực tiếp với phần tử DOM  
      thay vì đoán tọa độ pixel.  
    \- Không phụ thuộc vào một mô hình cụ thể: hoạt động tốt với LLM  
      thuần văn bản (**Snapshot Mode**) lẫn LLM đa phương thức (**Vision Mode**),  
      và tương thích với hầu hết MCP client phổ biến hiện nay.  
    \- Hệ sinh thái tool đã khá đầy đủ cho automation thực tế: có cả  
      upload file, chạy JavaScript tùy ý, đọc network/console log \- vượt  
      xa nhóm thao tác click/type cơ bản.  
   
2.11. Hạn chế  
    \- Phụ thuộc mạnh vào HTML DOM/**Accessibility Tree** (Rất dễ vỡ \- flaky  
      nếu UI thay đổi cấu trúc, vì "ref" chỉ có hiệu lực trong phạm vi  
      một snapshot, đổi trang là phải snapshot lại).  
    \- Mức độ trừu tượng quá thấp: Agent phải loay hoay tự click từng  
      phần tử một (browser\_click, browser\_type từng ô) thay vì thực thi  
      một kịch bản nghiệp vụ hoàn chỉnh như "đăng nhập" hay "đặt hàng".  
    \- Vòng lặp Navigate \-\> Snapshot \-\> Interact \-\> Re-snapshot khiến số  
      lượt gọi tool (và do đó chi phí token/latency) tăng tuyến tính  
      theo độ phức tạp của luồng thao tác, vì mỗi hành động đơn lẻ đều  
      cần một lượt gọi riêng.  
   
2.12. Liên quan tới đề tài  
    \- Giống: Dùng MCP bọc execution engine để làm **Web Automation**, và  
      cùng hướng tới việc giảm sự mơ hồ khi Agent định vị phần tử giao  
      diện.  
    \- Khác: **Playwright MCP** bọc lệnh ở cấp độ DOM/phần tử đơn lẻ  
      (Primitive Actions \- mỗi tool \= một hành động vật lý), còn đề tài  
      bọc lệnh ở cấp độ Business Logic (một Business MCP Tool \= một  
      luồng nghiệp vụ hoàn chỉnh, ví dụ "Đăng nhập" gồm nhiều bước click/  
    dưới. Ngoài chiều "AI gọi Server" (qua **Tools**), **Model Context Protocol (MCP)** còn hỗ trợ chiều  
    \- Có thể học hỏi: (1) Cơ chế trích xuất UI thành **Accessibility Tree**  
      kèm "ref" trả về cho Agent qua giao thức MCP để hỗ trợ định vị  
      phần tử chính xác, ổn định hơn CSS selector; (2) ý tưởng cung cấp  
      2 chế độ (**Snapshot**/**Vision**) trong cùng một server có thể tham khảo  
      khi thiết kế Business MCP Tool cần hỗ trợ cả agent thuần text lẫn  
      agent có khả năng nhìn ảnh.  
   
2.13. Nguồn  
    \- Official documentation: https://github.com/microsoft/playwright-mcp  
    \- Paper / GitHub: https://github.com/microsoft/playwright-mcp

3\. **KATALON MCP** SERVER

3.1. Tổng quan  
    \- Tên: **Katalon** True Platform **MCP Server**  
    \- Loại: Enterprise AI **Testing Integration** (Remote **MCP Server**)  
    \- Nhà phát triển / tác giả: Katalon  
    \- Link chính thức: https://docs.katalon.com/katalon-platform/testops-mcp-server  
    \- Endpoint chính thức: https://platform.katalon.io/mcp  
   
    Lưu ý: Katalon thực chất cung cấp 2 MCP server liên quan nhưng khác  
    phạm vi:  
    (1) **Katalon** True Platform **MCP Server** (remote, đối tượng khảo sát  
        chính của báo cáo này) \- phục vụ quản lý dữ liệu dự án, test  
        asset và insight ở cấp độ nền tảng (platform-level).  
    (2) **Katalon** Studio built-in **MCP Server** (local, chạy kèm **Katalon**  
        Studio) \- phục vụ tạo/cập nhật/truy xuất tài nguyên project  
        ngay trong IDE (test suite, custom keyword, BDD file, test  
        data, WebUI/WebService object) thông qua tính năng StudioAssist.  
    Báo cáo tập trung vào (1) vì đây là **MCP server** ở cấp độ nghiệp vụ/  
    orchestration \- gần với hướng tiếp cận "Business MCP Tool" của đề  
    tài hơn.  
   
3.2. Mục tiêu  
    Cầu nối giữa nền tảng kiểm thử thương mại (**Katalon** True Platform,  
    trước đây gọi là **Katalon** TestOps) và các AI Agent. Cho phép LLM tạo,  
    cập nhật, di chuyển (move), nhân bản (duplicate), xóa và tìm kiếm  
    các test asset (test case, test suite, requirement...), đồng thời  
    truy vấn cấu hình và các chỉ số chất lượng (quality insights) \- tất  
    cả thực hiện trực tiếp từ trong công cụ AI, không cần vào giao diện  
    web của **Katalon**.  
   
**Katalon** còn cung cấp thêm bộ "skills" mã nguồn mở  
    (katalon-labs/true-skills) đóng vai trò playbook: biến một yêu cầu  
    ở dạng ngôn ngữ tự nhiên như "cover this requirement" hay "ship my  
    Playwright results" thành một chuỗi thao tác hoàn chỉnh, có thể  
    truy vết (traceable), chạy trên nền các MCP tool bên dưới.  
   
3.3. Input  
    Yêu cầu truy xuất hoặc thao tác dữ liệu dưới dạng tham số JSON  
    (vd: project\_id, requirement\_id, test\_suite\_name, sprint/release id)  
    truyền qua giao thức MCP tới endpoint remote. **Katalon MCP** hỗ trợ kết  
    nối từ nhiều AI agent phổ biến: Claude Code, Claude Desktop, ChatGPT,  
    OpenAI Codex, GitHub Copilot, Cursor, Kiro, Windsurf, Cline, Continue.  
   
3.4. Cơ chế hoạt động  
    Vì là remote **MCP Server**, Client kết nối trực tiếp tới endpoint  
    https://platform.katalon.io/mcp (không cần cài đặt local như  
**Playwright MCP**), có xác thực (Authentication) trước khi được cấp  
    quyền gọi tool. Với các client chưa hỗ trợ remote **MCP server** gốc,  
**Katalon** khuyến nghị cài thêm tiện ích trung gian (ví dụ npx).  
   
    Sau khi xác thực, Server giao tiếp với **Katalon** True Platform thông  
    qua API nội bộ để: (a) đọc/ghi asset (CRUD), (b) truy vấn insight  
    (defect, coverage, test case), hoặc (c) kích hoạt **Katalon Runtime**  
    Engine để chạy test suite trên Cloud/Local. Lưu ý chính thức: nhóm  
    "execution tools" (chạy test) KHÔNG khả dụng khi server chạy ở chế  
    độ "standalone" \- đây là một giới hạn cấu hình quan trọng cần nêu.  
   
3.5. GUI / Automation capability  
    N/A đối với True Platform **MCP Server** \- bản thân nó không tự tương  
    tác GUI, chỉ đóng vai trò "người ra lệnh" (orchestrator) gọi **Katalon**  
    Runtime Engine chạy các test case đã định nghĩa sẵn. (Ở chiều  
    ngược lại, **Katalon Studio MCP Server** \- bản local \- có nhóm "WebUI  
    tools" hỗ trợ sinh locator/test object cho web app, nhưng đây vẫn  
    là sinh định nghĩa đối tượng, không phải tự thực thi click/type  
    trực tiếp trên màn hình.)  
   
3.6. AI / LLM capability  
    Sử dụng LLM làm Test Manager / Quality Analyst: phân tích cấu trúc  
    project, quản lý Object Repository, đưa ra gợi ý tự sửa lỗi (Smart  
    Healing), và tổng hợp Test Report. Ở phía True Platform, **Katalon** đã  
    bổ sung 4 tool phân tích chuyên biệt: Defect Insights (xu hướng lỗi  
    theo mức độ nghiêm trọng/ưu tiên theo sprint/release), Requirement  
    Coverage Insights (tỷ lệ và chi tiết độ phủ requirement), Test Case  
    Insights (thống kê thực thi ở mức test case), và một tool tổng hợp  
    chất lượng dự án. Ở phía **Katalon Studio**, có thêm tool "Troubleshoot  
    with AI" để LLM tự phân tích nguyên nhân khi một test thất bại  
    (AI Failure Troubleshoot).  
   
3.7. MCP / Tool capability  
    Cung cấp các tool cấp độ rất cao (High-level Business Tools), có  
    thể nhóm thành:  
    \- Asset management: create/update/move/duplicate/delete/search test  
      case, test suite, requirement...  
    \- Quality insights: truy vấn Defect/Coverage/Test Case Insights nêu  
      trên.  
    \- (Standalone/execution, nếu bật): execute\_test\_suite, fetch\_test\_results.  
    Ở phía **Katalon Studio**, riêng bản 11.x đã bổ sung 13 tool MCP mới để  
    tạo/cập nhật/truy xuất project asset (test suite, custom keyword,  
    BDD file, test data) và mở rộng hỗ trợ biến (variable) cùng nhiều  
    loại test object hơn \- cho thấy bộ tool đang được mở rộng khá nhanh  
    theo từng phiên bản.  
   
3.8. Demonstration / Trajectory  
    LLM không đi từng bước trên giao diện, mà vận hành ở cấp độ luồng  
    công việc (Workflow Trajectory), ví dụ theo mô hình "skill/playbook"  
    của **Katalon**: Đọc Requirement \-\> Chọn/soạn Test Suite \-\> (nếu được  
    phép) Kích hoạt chạy \-\> Phân tích Log lỗi/Insight \-\> Trả kết quả có  
    thể truy vết (traceable run).  
   
3.9. Evaluation  
    Dựa trên Test Report, Assertion status và Logs do **Katalon Engine**  
    trả về, cùng các chỉ số insight (coverage rate, defect trend, pass/  
    fail count theo test case). Trạng thái Pass/Fail và các insight này  
    được định dạng lại thành chuỗi JSON phản hồi qua MCP cho LLM.  
   
3.10. Điểm mạnh  
    \- Khả năng xử lý ngữ cảnh sâu (Reusable Context) và insight sẵn có  
      ở mức nền tảng (defect trend, requirement coverage...) mà một MCP  
      tự viết khó có ngay từ đầu.  
    \- Quản lý tập trung Object Repository với độ ổn định cao (dành cho  
      Enterprise), vận hành dưới dạng remote MCP nên không cần cài đặt/  
      bảo trì local server.  
    \- Hỗ trợ rất nhiều AI agent phổ biến sẵn (Claude Code, Copilot,  
      Cursor, Windsurf...), kèm bộ "skills" (playbook) mã nguồn mở giúp  
      chuẩn hóa cách AI dùng tool đúng quy trình QA thay vì tự suy diễn.  
   
3.11. Hạn chế  
    \- Tính đóng cao, phụ thuộc hoàn toàn vào hệ sinh thái, engine và  
      license của **Katalon** (đặc biệt bản True Platform, không tương  
      thích với TestOps Legacy nếu chưa nâng cấp).  
    \- Giới hạn chính thức: nhóm execution tools (chạy test) không khả  
      dụng ở chế độ standalone \- nghĩa là khả năng automation thực sự  
      phụ thuộc vào cách server được triển khai/cấu hình, không phải  
      lúc nào cũng có sẵn đầy đủ.  
    \- Có 2 **MCP server** tách biệt (Studio local vs True Platform remote)  
      với tập tool khác nhau, dễ gây nhầm lẫn khi tích hợp nếu không  
      đọc kỹ tài liệu.  
    \- Một số tool có giới hạn kỹ thuật cụ thể đã được **Katalon** công bố,  
      ví dụ: không hỗ trợ trình duyệt Safari ở một số tool, hoặc locator  
      sinh tự động trên trang động (dynamic page) có thể dùng giá trị  
      thuộc tính tuyệt đối và dễ gây lỗi khi trang thay đổi.  
   
3.12. Liên quan tới đề tài  
    \- Giống: Cả hai đều hướng đến việc dùng MCP cung cấp **Business Tools**  
      cấp cao cho Agent (ví dụ "cover this requirement"), giảm tải việc  
      Agent phải tự tìm selector/tọa độ hay tự lắp ráp từng bước nhỏ.  
    \- Khác: **Katalon** phụ thuộc vào engine đóng và hạ tầng remote của họ,  
      phạm vi tool nghiêng về quản lý test asset/insight (orchestration  
      cấp platform) hơn là tạo ra một business tool mới từ một  
      demonstration/trajectory GUI cụ thể; trong khi đề tài linh hoạt  
      tích hợp xuống custom open-source driver (Cua Driver) và tự sinh  
**Business MCP Tool** từ hành vi người dùng.  
    \- Có thể học hỏi: (1) Thiết kế Tool Schema ở mức Business-level, tập  
      trung vào nghiệp vụ kiểm thử thay vì chi tiết kỹ thuật DOM; (2) mô  
      hình tách "skills/playbook" (điều phối, biết khi nào gọi tool nào  
      theo đúng quy trình) ra khỏi các MCP tool nguyên thủy bên dưới \-  
      khá tương đồng với ý tưởng "Execution Mapping" của đề tài.  
   
3.13. Nguồn  
    \- Official documentation: https://docs.katalon.com/katalon-platform/testops-mcp-server  
    \- Paper / GitHub: https://docs.katalon.com/katalon-studio/studioassist/mcp-servers/katalons-built-in-mcp-servers  
      (tài liệu chính thức về **Katalon Studio built-in MCP Server**, dùng  
      đối chiếu/bổ sung; **Katalon** không có GitHub công khai cho phần  
      MCP vì đây là sản phẩm closed-source)

4\. **DESKTOP MCP SERVER** (COMPUTER-USE-MCP)

LƯU Ý: Có hai repo cùng tên computer-use-mcp nhưng khác phạm vi hoạt  
động. Báo cáo này chọn domdomegg/computer-use-mcp làm đại diện chính vì  
đây mới thực sự là **Desktop/OS-level automation** (điều khiển mọi phần  
mềm trên hệ điều hành). Repo supercorp-ai/computer-use-mcp được liệt kê  
tham khảo riêng vì thực chất là một virtual browser session chạy qua  
Puppeteer/Chromium (dùng Xvfb \+ ffmpeg \+ xdotool để stream màn hình  
ảo), gần với phạm vi trình duyệt hơn là desktop app nói chung \- không  
nên gộp chung mô tả với bản domdomegg.  
   
4.1. Tổng quan  
    \- Tên: **computer-use-mcp** (domdomegg)  
    \- Loại: **OS-level / Desktop Automation Server**  
    \- Nhà phát triển / tác giả: domdomegg (Cộng đồng Open Source)  
    \- Link chính thức: https://github.com/domdomegg/**computer-use-mcp**  
      (npm package: **computer-use-mcp**; \~72 stars, 10 forks \- dự án nhỏ,  
      cộng đồng, không phải sản phẩm chính thức của Anthropic hay  
      Microsoft)  
   
4.2. Mục tiêu  
    Trao quyền cho AI models điều khiển hệ điều hành (Windows, Linux,  
    macOS) y hệt con người thông qua việc mô phỏng thao tác vật lý của  
    chuột và bàn phím. Tác giả tự mô tả đây là bản triển khai gần như  
    giống hệt (near identical) đặc tả "computer use tool" chính thức  
    của Anthropic, nhưng dễ cài đặt và chạy local hơn, có thêm phần  
    "nudge" (gợi ý) mô hình ưu tiên dùng phím tắt (keyboard shortcuts)  
    thay vì click chuột khi có thể \- nhằm giảm bớt rủi ro sai tọa độ.  
   
4.3. Input  
    Cấu trúc JSON quy định tọa độ điểm ảnh (x, y), tên phím/tổ hợp phím  
    cần gõ, đoạn văn bản cần nhập, hoặc yêu cầu chụp ảnh màn hình  
    (screenshot) để AI "nhìn" trạng thái hiện tại trước khi quyết định  
    tọa độ cho hành động kế tiếp.  
   
4.4. Cơ chế hoạt động  
    Client (Claude Code, Claude Desktop, Cursor, Cline, VS Code...)  
    truyền lệnh thông qua chuẩn MCP. Server chạy ngay trên máy đích  
    (software-only, in-process) và sử dụng thư viện tự động hóa cấp  
    thấp nut.js (@nut-tree-fork/nut-js) để đẩy event trực tiếp vào tầng  
    hệ điều hành (mouse/keyboard native binding, hoạt động cross-platform  
    trên Windows/Linux/macOS). Vì chạy cùng phiên (session) và chia sẻ  
    focus với máy người dùng, Server không cô lập (sandbox) hành động  
    của AI khỏi môi trường thật \- đây là điểm khác biệt quan trọng so  
    với các giải pháp chạy trong máy ảo/container riêng.  
   
4.5. GUI / Automation capability  
    Kiểm soát toàn diện OS: Click, Double-click, Drag, Scroll, gõ phím  
    nóng (Keyboard Shortcuts), Quản lý cửa sổ (Window Management), gõ  
    văn bản trực tiếp. Do bản chất dùng nut.js mô phỏng input ở tầng hệ  
    điều hành, về lý thuyết bất kỳ ứng dụng desktop nào nhận được sự  
    kiện chuột/phím chuẩn của OS đều điều khiển được, không giới hạn ở  
    trình duyệt.  
   
4.6. AI / LLM capability  
    Phụ thuộc hoàn toàn vào Vision LLMs (tác giả khuyến nghị dùng các  
    model Claude mới nhất, vốn được huấn luyện tốt cho computer-use).  
    AI nhận file ảnh base64 trả về sau mỗi action, phân tích hình ảnh để  
    tìm tọa độ (x, y) của nút bấm, sau đó quyết định action tiếp theo.  
    Tài liệu chính thức khuyến nghị 2 kỹ thuật để tăng độ chính xác:  
    (1) dùng độ phân giải màn hình nhỏ, phổ biến như 720p thay vì màn  
    hình 4K để giảm sai số quy đổi tọa độ; (2) cài thêm tiện ích mở  
    rộng trình duyệt Rango để AI điều hướng trang web bằng phím tắt  
    (hint theo từng phần tử) thay vì phải đoán tọa độ click \- đáng tin  
    cậy hơn hẳn so với click tọa độ thuần túy.  
   
4.7. MCP / Tool capability  
    Expose các hành động nguyên thủy của OS (OS Primitives), tương ứng  
    khá sát với bộ computer-use tool chính thức của Anthropic: chụp màn  
    hình (screenshot), di chuyển chuột, click/double-click/drag theo  
    tọa độ, cuộn trang, gõ phím/tổ hợp phím, gõ văn bản. Mỗi hành động  
    là một MCP tool riêng biệt, tham số chủ yếu là số (x, y) hoặc chuỗi  
    (phím/text).  
   
4.8. Demonstration / Trajectory  
    Hoạt động theo quỹ đạo Trial-and-Error (thử và sai). Quỹ đạo: Chụp  
    ảnh màn hình \-\> Dự đoán tọa độ \-\> Thực hiện click \-\> Chụp ảnh kiểm  
    tra lại kết quả. Tốc độ thực thi chậm do độ trễ xử lý ảnh qua mạng,  
    và vì không có "ref" ổn định như Playwright MCP, mỗi bước đều phải  
    chụp lại toàn bộ màn hình để xác nhận trạng thái mới.  
   
4.9. Evaluation  
    AI tự so sánh trạng thái màn hình (Screenshot) trước và sau hành  
    động để tự đánh giá thao tác thành công hay thất bại. Không có cơ  
    chế đánh giá khách quan nào khác (không có assertion, không có DOM/  
    log để đối chiếu) \- độ tin cậy của evaluation phụ thuộc hoàn toàn  
    vào khả năng đọc hiểu ảnh của chính vision model đang thực thi, dễ  
    dẫn tới việc AI "tự tin nhầm" là đã thành công.  
   
4.10. Điểm mạnh  
    \- Cross-application: Vượt ra khỏi trình duyệt, điều khiển được mọi  
      phần mềm Desktop (Calc, Paint, Terminal, ứng dụng nội bộ không có  
      API...).  
    \- Mô phỏng hành vi giống hệt người dùng cuối (Black-box testing  
      tuyệt đối) \- không cần biết gì về cấu trúc bên trong ứng dụng.  
    \- Cài đặt đơn giản, tương thích sẵn với nhiều MCP client phổ biến  
      (Claude Code, Claude Desktop, Cursor, Cline, VS Code) chỉ với một  
      dòng lệnh cấu hình.  
   
4.11. Hạn chế  
    \- Rất dễ vỡ (Flaky): Phụ thuộc vào độ phân giải màn hình, sai lệch  
      1 pixel cũng làm hỏng thao tác \- đến mức tài liệu chính thức phải  
      khuyến nghị hạ độ phân giải xuống 720p và dùng thêm extension  
      Rango để né việc click tọa độ.  
    \- Tốn kém resource (Token vision cost) cực cao vì mỗi bước đều cần  
      gửi lại toàn bộ ảnh chụp màn hình.  
    \- Rủi ro bảo mật/an toàn được chính tác giả cảnh báo công khai:  
      model "thường xuyên mắc lỗi và dễ bị prompt injection"; vì Server  
      cho AI toàn quyền điều khiển máy, README khuyến cáo nên coi việc  
      này như "giao máy tính cho một đứa trẻ hiếu động", cần giám sát  
      chặt hoặc chỉ chạy trong tài khoản người dùng cách ly (sandbox).  
    \- Không cô lập (no sandbox mặc định): Server chạy in-process, chia  
      sẻ session/focus với máy thật, khác với các giải pháp có lớp cô  
      lập riêng (ví dụ chạy trong VM/container).  
   
4.12. Liên quan tới đề tài  
    \- Giống: Đều tương tác với giao diện GUI ở tầng thực thi cuối thông  
      qua một Agent, và đều minh chứng cho việc AI có thể điều khiển  
      giao diện "như người dùng thật" mà không cần API nội bộ của ứng  
      dụng.  
    \- Khác: **Desktop MCP** ép Agent phải xử lý tọa độ vật lý (quá chi tiết  
      và rủi ro cao, không có khái niệm "ref"/selector ổn định như  
**Playwright MCP**). Đề tài của nhóm bọc các tọa độ này sau một lớp  
      mapping để Agent không cần bận tâm đến tọa độ (x, y), đồng thời bổ  
      sung lớp kiểm soát/giám sát mà bản thân **Desktop MCP** hiện chưa có  
      (README tự thừa nhận thiếu an toàn khi giao toàn quyền cho model).  
    \- Có thể học hỏi: (1) Kỹ thuật trả về ảnh base64 chụp nhanh một phần  
      giao diện (Screen Segment) qua MCP để hỗ trợ AI ra quyết định khi  
      cần thiết; (2) chiến lược "nudge" model ưu tiên hành động ổn định  
      hơn (phím tắt) thay vì tọa độ \- đề tài có thể áp dụng ý tưởng  
      tương tự: ưu tiên gọi **Business MCP Tool**/Cua Primitive có cấu trúc  
      rõ ràng, chỉ rơi về điều khiển tọa độ như phương án cuối cùng.  
   
4.13. Nguồn  
    \- Official documentation: https://github.com/domdomegg/computer-use-mcp  
    \- Paper / GitHub: https://github.com/domdomegg/computer-use-mcp  
    \- Tham khảo thêm, khác phạm vi \- không dùng làm nguồn chính:  
      https://github.com/supercorp-ai/**computer-use-mcp**

5\. TỔNG KẾT & KIẾN TRÚC ĐỀ TÀI  
\-------------------------------------------------

5.1. Bảng so sánh mức độ trừu tượng của các **MCP Servers**

| Tiêu chí | Playwright MCP | Katalon MCP | Desktop MCP (domdomegg) |
| :---- | :---- | :---- | :---- |
| **Phạm vi hoạt động** | Giới hạn trong Web Browser | Nền tảng Test Ops & Execution | Toàn bộ OS (mọi phần mềm Desktop) |
| **Dữ liệu đầu vào AI** | DOM / **Accessibility Tree** text | Cấu trúc Test Project, Requirement | Screenshot (Base64 image) |
| **Mức độ trừu tượng** | Thấp: Agent tự click/fill từng phần tử DOM | Rất cao: Agent gọi nguyên 1 Test Suite | Cực thấp: Agent tự mò tọa độ vật lý (x, y) |
| **Độ ổn định (Flakiness)** | Trung bình \- Cao (dựa vào selector) | Rất cao (script định sẵn, có healing) | Thấp (Flaky, dễ đứt gãy nếu đổi độ phân giải) |
| **Nguồn xác nhận** | \[github.com/microsoft/playwright-mcp\](https://github.com/microsoft/playwright-mcp) | \[docs.katalon.com/.../testops-mcp-server\](https://docs.katalon.com/.../testops-mcp-server) | \[github.com/domdomegg/computer-use-mcp\](https://github.com/domdomegg/computer-use-mcp) |

5.2. Khẳng định vai trò của MCP trong đề tài  
    Điều quan trọng nhất rút ra từ khảo sát: MCP KHÔNG PHẢI là GUI  
    Execution Engine. MCP chỉ là lớp giao tiếp (interface/tool  
    abstraction) \- như đã phân tích ở mục 1.7 "MCP khác gì API thông  
    thường", điểm khác biệt cốt lõi của MCP so với API thường là nó  
    được thiết kế để MODEL tự khám phá và gọi tool có ngữ cảnh, chứ  
    không tự thực thi hành động vật lý nào.

    Nếu ép MCP bọc trực tiếp ở tầng tọa độ (như **Desktop MCP**) sẽ dẫn đến  
    hệ thống rất "giòn" (flaky). Nếu bọc quá cao (như **Katalon**) lại mất  
    đi tính linh hoạt tự động hóa.

5.3. Kiến trúc đề tài (Separation of Concerns)

    \[LLM / Agent\]  
         |  (Gọi qua chuẩn MCP Protocol)  
         v  
**Business MCP Tool**   (Lớp trừu tượng nghiệp vụ: "Đăng nhập", "Mua hàng")  
         |  
         v  
    Execution Mapping   (Ánh xạ: Biến nghiệp vụ thành danh sách thao tác  
         |                nguyên thủy)  
         v  
    Cua Primitive       (Định nghĩa hành động chuẩn: Click, Type, Hover)  
         |  
         v  
    Cua Driver          (GUI Execution Engine: Thực thi vật lý trên  
                          OS/Browser)

5.4. Kết luận  
    Trong phạm vi đề tài này, NHÓM SỬ DỤNG **MCP STANDARD**/SDK ĐỂ XÂY DỰNG  
    VÀ QUẢN LÝ **BUSINESS-LEVEL TOOLS**. Việc này giúp AI Agent chỉ cần suy  
    luận ở tầng nghiệp vụ cấp cao, ủy thác toàn bộ độ phức tạp của việc  
    tương tác vật lý với giao diện (tọa độ, DOM) xuống cho Cua Driver  
    xử lý thông qua quá trình Mapping.

# Commercial AI Testing Platform

 

 

 

**MARKET SURVEY  /  RELATED WORK**

**Nền tảng kiểm thử AI thương mại**

**mabl  •  Katalon  •  Tricentis  •  Autify**

| CÂU HỎI TRỌNG TÂM Các nền tảng thương mại đã làm được gì tương tự pipeline sinh business-level MCP tool từ GUI demonstration/trajectory, và khoảng trống nghiên cứu còn lại nằm ở đâu? |
| :---- |

 

| Phần phụ trách | Commercial AI Testing Platform |
| :---- | :---- |
| **Ngày hoàn thành** | 05/09/2026 |
| **Phạm vi nguồn** | Tài liệu chính thức công khai; ưu tiên documentation và product pages |

**ĐỀ TÀI ĐỐI CHIẾU**  
**GUI Demonstration / Trajectory → Generated Business MCP Tool → Execution Mapping → Cua Primitive → Cua Driver**

# **Tóm tắt điều hành**

|   | KẾT LUẬN CHÍNH Cả bốn nền tảng đã thương mại hóa nhiều mảnh ghép gần đề tài: ngôn ngữ tự nhiên tạo test, record-to-test, reusable workflow/component, agentic execution, self-healing, visual validation, MCP và human review. Khoảng trống hợp lý không nằm ở từng capability riêng lẻ, mà ở phép nối end-to-end từ một GUI trajectory bất kỳ thành business-level MCP tool mới có schema tham số, execution mapping xuống Cua primitives, rồi đánh giá định lượng tác động của lớp tool đó lên computer-use agent. |
| :---- | :---- |

   
Báo cáo khảo sát tài liệu chính thức của mabl, Katalon, Tricentis và Autify theo 13 tiêu chí thống nhất trong bảng phân công. Kết quả cho thấy không nên trình bày novelty theo hướng phủ nhận thị trường; từng nền tảng đã tiến khá gần bằng những con đường khác nhau.

| Nền tảng | Khả năng gần đề tài nhất | Đánh giá ngắn |
| :---- | :---- | :---- |
| **mabl** | Recorded steps → parameterized reusable Flow; MCP | Liền mạch, low-code; GUI recorder vẫn thiên về web. |
| **Katalon** | Recorder → executable test \+ Object Repository; local/remote MCP | Chuỗi requirement-to-plan-to-test rõ và phạm vi GUI rộng. |
| **Tricentis** | ARA business process → Tosca test; model-based module reuse | Gần ngữ nghĩa nghiệp vụ nhất; governance enterprise mạnh. |
| **Autify** | Nexus MCP extract\_shared\_group; Aximo selectorless GUI agent | Gần computer-use và tool reuse; capability tách giữa Nexus/Aximo. |

## **Kết quả trả lời câu hỏi quan trọng nhất**

* Đã có: Natural Language → Test; Record → Test; AI → Test Generation; AI → Self-Healing; MCP → Testing; Agent → GUI Testing.  
* Đã có một phần ở mức reusable internal asset: mabl Flow, Katalon Object Repository/test case, Tosca Module/business process và Nexus Shared Group.  
* Chưa thấy được chứng minh công khai theo dạng end-to-end: GUI trajectory → tự sinh business action có parameter → phát hành tool schema MCP mới → tự sinh execution mapping xuống primitive → đo cải thiện task success/chi phí của computer-use agent.  
* Do đó novelty cần được viết hẹp và đo được, đồng thời xem Cua Driver là execution layer có sẵn thay vì thành phần phải phát triển lại.

## **Phương pháp và giới hạn**

* Nguồn được ưu tiên theo thứ tự: official documentation → official product/learning page. Không dùng bài SEO hoặc thảo luận cộng đồng làm căn cứ chính.  
* Mốc khảo sát: tài liệu công khai được kiểm tra đến 05/09/2026. Tính năng có thể phụ thuộc edition, license, beta/experimental option hoặc module riêng.  
* Báo cáo đánh giá capability và kiến trúc công khai, không phải benchmark hands-on độc lập. Các tỷ lệ cải thiện do hãng nêu được ghi là vendor-reported.  
* Trạng thái “Một phần” nghĩa là có chức năng liên quan nhưng không đủ bằng chứng cho capability agentic đầy đủ; “Theo module” nghĩa là capability nằm ở sản phẩm/module cụ thể trong danh mục.

# **2\. mabl**

**Low-code testing với AI xuyên suốt vòng đời và MCP cho tác vụ kiểm thử**

## **1\. Tổng quan**

| Tên: mabl |
| :---- |
| **Loại:** Nền tảng kiểm thử phần mềm thông minh dạng SaaS; hỗ trợ kiểm thử web, mobile và API. |
| **Nhà phát triển:** mabl, Inc. |
| **Link chính thức:** https://www.mabl.com/ai-test-automation |

## **2\. Mục tiêu**

mabl hướng tới hợp nhất việc tạo, thực thi, bảo trì và phân tích kiểm thử trong một nền tảng. Thông điệp sản phẩm nhấn mạnh AI ở ba giai đoạn: xây dựng bài test, chạy bài test và phục hồi khi ứng dụng thay đổi \[M1\].

Đối tượng sử dụng chính là nhóm phát triển và QA muốn đưa kiểm thử liên tục vào CI/CD mà không phải duy trì một khối lượng lớn mã automation thủ công.

## **3\. Input**

* Yêu cầu hoặc mô tả bằng ngôn ngữ tự nhiên, gồm nội dung từ Jira khi kết hợp các MCP server \[M1\]\[M2\].  
* Thao tác trực tiếp của người dùng trong mabl Trainer: click, nhập văn bản, hover, kéo-thả, phím tắt, tải tệp, chuyển tab và các tương tác trình duyệt khác \[M3\].  
* Bài test, Flow, biến và dữ liệu đã có trong workspace; baseline ảnh cho visual test; cấu hình Plan để tổ chức các lượt chạy \[M4\]\[M5\]\[M6\].

## **4\. Cơ chế hoạt động**

Trainer ghi lại tương tác thành các step có thể phát lại. Người dùng có thể chỉnh sửa step, thêm assertion và trích chuỗi step dùng chung thành Flow \[M3\]\[M4\].

Flows đóng vai trò mô-đun tái sử dụng: hỗ trợ tham số, lặp, lồng nhau và cập nhật lan truyền tới các bài test sử dụng Flow đó \[M4\].

Ở lớp AI, mabl cung cấp tạo test từ mô tả, thực thi có tính agentic, phân tích lỗi và adaptive auto-healing. Khi healing thay đổi bài test, nền tảng có màn hình phê duyệt để con người kiểm soát \[M1\].

MCP server đưa các tác vụ như tìm/chạy test, truy vấn kết quả triển khai và gỡ lỗi thất bại ra cho trợ lý AI bên ngoài \[M2\].

## **5\. GUI / Automation capability**

Web UI là phạm vi recorder được mô tả rõ nhất. Trainer thao tác trên phần tử HTML và hỗ trợ replay các chuỗi tương tác phổ biến \[M3\].

Nền tảng còn hỗ trợ mobile và API ở cấp sản phẩm; Flow có thể được dùng cho browser, mobile và API test \[M1\]\[M4\].

Giới hạn của Trainer là không điều khiển cài đặt hệ điều hành hoặc cài đặt trình duyệt; vì vậy đây chưa phải một computer-use driver tổng quát cho toàn bộ desktop \[M3\].

## **6\. AI / LLM capability**

Sinh test từ ngôn ngữ tự nhiên và ngữ cảnh yêu cầu; hỗ trợ tạo test từ Jira trong quy trình kết hợp MCP \[M1\]\[M2\].

Agentic execution, phân tích nguyên nhân thất bại, đề xuất sửa và adaptive auto-healing \[M1\].

Phát hiện hồi quy trực quan và hiệu năng. Visual testing học baseline từ các lần chạy trước để nhận diện thay đổi đáng chú ý \[M1\]\[M5\].

Có human feedback ở các điểm quyết định, đặc biệt là phê duyệt thay đổi do healing tạo ra \[M1\].

## **7\. MCP / Tool capability**

mabl MCP Server cho phép AI client truy cập ngữ cảnh kiểm thử và gọi các hành động của mabl. Các ví dụ công khai gồm tìm/chạy test liên quan, điều tra lỗi, truy vấn thông tin pass/fail sau deployment và tạo test từ Jira khi phối hợp nhiều MCP server \[M2\].

MCP ở đây expose capability kiểm thử đã tồn tại trong nền tảng. Tài liệu công khai chưa mô tả việc Trainer tự động tổng quát hóa một trajectory bất kỳ thành định nghĩa business MCP tool mới với schema tham số riêng.

## **8\. Demonstration / Trajectory**

mabl có demonstration rõ ràng qua Trainer: thao tác của người dùng được biến thành chuỗi step có thể xem lại và replay \[M3\].

Khả năng gần nhất với reusable business action là Flow. Một nhóm step có thể được trích thành Flow, tham số hóa và gọi lại trong nhiều bài test \[M4\].

Tuy nhiên, Flow vẫn là test asset nội bộ do người dùng tổ chức trong mabl; nguồn công khai không cho thấy hệ thống tự suy diễn ranh giới nghiệp vụ, tự sinh tool schema và xuất Flow đó thành một MCP tool mới.

## **9\. Evaluation**

Ở cấp outcome, mabl dùng trạng thái pass/fail của assertion, kết quả visual regression và theo dõi hồi quy hiệu năng \[M1\]\[M5\].

Ở cấp vận hành, dashboard và Plan tổng hợp lượt chạy, lịch sử, kết quả theo deployment và thông tin hỗ trợ root-cause analysis \[M2\]\[M6\].

Các tuyên bố như giảm mạnh công sức bảo trì là số liệu do nhà cung cấp công bố. Không tìm thấy benchmark độc lập, chuẩn hóa giữa bốn nền tảng trong phạm vi nguồn chính thức đã khảo sát.

## **10\. Điểm mạnh**

* Luồng low-code liền mạch từ record, tái sử dụng Flow, chạy liên tục tới phân tích lỗi.  
* MCP đã được thương mại hóa, tạo cầu nối thực tế giữa coding assistant/AI client và dữ liệu kiểm thử.  
* Visual, performance, auto-healing và phê duyệt của con người được đặt trong cùng vòng đời kiểm thử.

## **11\. Hạn chế**

* Recorder được mô tả chủ yếu quanh web/HTML và không thay thế execution layer GUI tổng quát ở cấp hệ điều hành \[M3\].  
* Test planning chủ yếu là tổ chức và điều phối test bằng Plan; tài liệu được kiểm tra chưa chứng minh một planning agent độc lập phân tích yêu cầu và tối ưu chiến lược kiểm thử \[M6\].  
* Chi tiết mô hình, thuật toán healing và benchmark định lượng không được công khai đầy đủ vì đây là sản phẩm thương mại.

## **12\. Liên quan tới đề tài**

* Giống: Có record/replay, chuỗi hành động tái sử dụng, tham số hóa, AI test generation, self-healing, MCP và human-in-the-loop.  
* Khác: Flow là thành phần kiểm thử bên trong mabl; chưa có bằng chứng công khai về pipeline tự động trajectory → business-level MCP tool → execution mapping → Cua primitive.  
* Có thể học hỏi: Cơ chế trích Flow, tham số Flow, cập nhật lan truyền, approval cho healing và cách MCP expose tác vụ kiểm thử ở mức phù hợp với AI client.

## **13\. Nguồn**

* Official documentation/product pages: \[M1\]–\[M6\].  
* Paper / GitHub: Không dùng paper hoặc GitHub làm nguồn chính vì phạm vi khảo sát không tìm thấy công bố chính thức mô tả đầy đủ cơ chế nội bộ của sản phẩm. Kết luận được giới hạn theo tài liệu chính thức có thể kiểm tra.

# **3\. Katalon**

**Chuỗi requirement-to-plan-to-test rõ, recorder sinh test thực thi và MCP ở cả local lẫn cloud**

## **1\. Tổng quan**

| Tên: Katalon Platform / Katalon Studio |
| :---- |
| **Loại:** Nền tảng quality management và test automation cho web, mobile, desktop và API. |
| **Nhà phát triển:** Katalon, Inc. |
| **Link chính thức:** https://katalon.com/ai-powered-testing-platform |

## **2\. Mục tiêu**

Katalon hướng tới hỗ trợ toàn bộ quy trình từ phân tích yêu cầu, thiết kế test, tự động hóa, thực thi đến phân tích lỗi và báo cáo \[K1\].

Nền tảng nhấn mạnh khả năng để AI Assistant chuyển ý định của người dùng thành workflow nhưng vẫn duy trì truy vết, quản trị và quyền review của con người \[K1\].

## **3\. Input**

* Requirement, user story, ticket Jira, thiết kế Figma, đặc tả hoặc test case thủ công bằng ngôn ngữ tự nhiên \[K1\]\[K2\].  
* Tương tác của người dùng được Web Recorder ghi lại; các UI object được thu vào Object Repository để tái sử dụng \[K3\].  
* Bài test hiện có, object locator, dữ liệu test và yêu cầu tạo biến thể tham số hóa qua MCP \[K2\].

## **4\. Cơ chế hoạt động**

Requirement Analyzer nhận diện điểm mơ hồ và đề xuất test plan; Test Case Generator tạo tập test tối thiểu và gợi ý edge/negative case; Autonomous Test Runner chạy test case ngôn ngữ tự nhiên \[K1\].

Record and Playback chuyển thao tác đã ghi thành mã thực thi ở backend và lưu object dùng lại trong Object Repository \[K3\].

AI Self Healing thử locator thay thế khi locator chính thất bại; Root Cause Analyzer và Bug Reporter hỗ trợ chẩn đoán, tổng hợp bằng chứng và tạo báo cáo lỗi \[K1\]\[K5\].

Katalon MCP có hai hướng: TrueTest remote MCP cho nền tảng và Studio local MCP cho môi trường cục bộ \[K2\].

## **5\. GUI / Automation capability**

Phạm vi sản phẩm bao gồm web, mobile, desktop và API. Studio cung cấp record/spy, keyword-driven và scripted automation \[K1\]\[K3\].

Web Recorder ghi thao tác và tạo executable test; Object Repository tách nhận diện phần tử khỏi logic test để tăng khả năng tái sử dụng \[K3\].

Tài liệu recorder nêu các trường hợp khó như bảng, nhiều frame/cửa sổ, CAPTCHA, image recognition và video playback \[K3\].

## **6\. AI / LLM capability**

Phân tích requirement và lập kế hoạch kiểm thử; sinh test case theo coverage tối thiểu và mở rộng negative/edge case \[K1\].

Chuyển test case ngôn ngữ tự nhiên thành thực thi tự động, tạo/điều chỉnh test, phân tích nguyên nhân lỗi, tạo bug report và self-healing \[K1\].

Visual Tester so sánh giao diện theo baseline; kết quả có thể được review trong quy trình phân tích \[K1\]\[K4\].

Quản trị và human-in-the-loop được nhấn mạnh qua khả năng review, tinh chỉnh, truy vết và accountability \[K1\].

## **7\. MCP / Tool capability**

Katalon MCP cho phép AI agent tạo hoặc cập nhật test, tạo biến thể có tham số, chạy test, triage failure và thiết kế test từ Jira, Figma hoặc đặc tả \[K2\].

Studio local MCP phù hợp với tác vụ trên project cục bộ; TrueTest remote MCP expose dịch vụ của nền tảng. Đây là ví dụ rõ về MCP như interface cho testing capability, không phải chính GUI execution engine.

Nguồn công khai chưa cho thấy record/playback tự động phát hành một business MCP tool mới từ trajectory. Recorder sinh test code và object repository; MCP thao tác trên các asset/capability đó.

## **8\. Demonstration / Trajectory**

Web Recorder thu demonstration của người dùng và chuyển chuỗi hành động thành test case có thể thực thi \[K3\].

UI object được nhận diện và lưu riêng trong Object Repository, tạo một dạng abstraction và reuse tốt hơn so với replay tọa độ thô \[K3\].

Điểm gần đề tài là demonstration → executable automation và tái sử dụng object. Điểm còn thiếu trong bằng chứng công khai là tự động suy diễn action nghiệp vụ có tham số rồi expose action đó như MCP tool schema mới.

## **9\. Evaluation**

Katalon đánh giá qua pass/fail của test, coverage/traceability từ requirement tới test, kết quả visual comparison và báo cáo trên nền tảng \[K1\]\[K4\].

Root Cause Analyzer, log, screenshot và thông tin thực thi hỗ trợ phân loại failure; human review giúp xác nhận test do AI sinh và kết quả sửa \[K1\].

Tài liệu chính thức mô tả capability rộng nhưng không cung cấp một benchmark công khai, độc lập để so sánh trực tiếp độ chính xác hoặc chi phí với ba sản phẩm còn lại.

## **10\. Điểm mạnh**

* Chuỗi requirement → plan → test case → execution được mô tả rõ nhất trong bốn nền tảng khảo sát.  
* Bao phủ web, mobile, desktop và API; hỗ trợ cả no-code/low-code lẫn mã kiểm thử.  
* MCP có cả local và remote, thuận lợi cho tích hợp agent trong IDE và workflow doanh nghiệp.

## **11\. Hạn chế**

* Record/playback trên web có các tình huống khó đã được chính tài liệu liệt kê, và các ứng dụng phức tạp vẫn cần spy/chỉnh sửa thủ công \[K3\].  
* Các thành phần AI và MCP nằm trong hệ sinh thái Katalon; khả năng mang asset sang execution layer độc lập phụ thuộc định dạng và integration được hỗ trợ.  
* Cơ chế nội bộ và số liệu đánh giá mô hình không công khai ở mức đủ để tái lập nghiên cứu.

## **12\. Liên quan tới đề tài**

* Giống: Demonstration được chuyển thành executable automation; object được tái sử dụng; có NL test generation, planning, self-healing, MCP và human governance.  
* Khác: Đầu ra recorder là test case/code và Object Repository trong Katalon, chưa phải business-level MCP tool được tự sinh và ánh xạ xuống Cua primitives.  
* Có thể học hỏi: Tách object model khỏi workflow, quy trình requirement analysis trước generation, tạo biến thể tham số hóa và mô hình local/remote MCP.

## **13\. Nguồn**

* Official documentation/product pages: \[K1\]–\[K5\].  
* Paper / GitHub: Không dùng một repository mẫu như bằng chứng cho cơ chế AI lõi. Các kết luận về AI, recorder và MCP dựa trên tài liệu chính thức của Katalon.

# **4\. Tricentis**

**Danh mục enterprise rộng, recorder theo quy trình nghiệp vụ, model-based reuse và governance mạnh**

## **1\. Tổng quan**

| Tên: Tricentis Quality Engineering Platform; trọng tâm liên quan gồm Tosca, qTest, NeoLoad và MCP integration. |
| :---- |
| **Loại:** Nền tảng quality engineering và test automation cấp doanh nghiệp. |
| **Nhà phát triển:** Tricentis. |
| **Link chính thức:** https://www.tricentis.com/products/automate-continuous-testing-tosca |

## **2\. Mục tiêu**

Tricentis xây dựng nền tảng quality engineering hợp nhất từ test planning, test management, automation đến performance và quality intelligence \[T1\]\[T8\].

Hướng agentic mới nhắm tới việc tạo test hoàn chỉnh từ ngôn ngữ tự nhiên, tái sử dụng asset có sẵn và đặt governance, phê duyệt, auditability trong AI Workspace \[T1\]\[T2\].

## **3\. Input**

* Prompt ngôn ngữ tự nhiên, requirement và test case trong qTest/AI Workspace \[T1\]\[T2\].  
* Hoạt động của business user được Tosca Automation Recording Assistant (ARA) ghi lại thành business process \[T3\].  
* Tosca Modules và workspace asset đã có; UI interaction được Capture thu thập; bộ test, dữ liệu và cấu hình performance/quality trong danh mục Tricentis \[T2\]\[T7\].

## **4\. Cơ chế hoạt động**

Tosca dùng cách tiếp cận model-based: module biểu diễn interface của hệ thống, còn test case mô tả hành vi và dữ liệu. Agentic automation tạo executable end-to-end tests từ prompt rồi hợp nhất module mới với asset hiện có để tăng reuse \[T2\].

ARA quan sát thao tác thông thường của business user, chuyển quy trình đã ghi thành automated test case, sau đó cho phép chỉnh sửa, chạy, chia sẻ và export vào Tosca \[T3\].

Self-healing dùng fingerprint của phần tử, phát hiện thất bại, tìm phần tử thay thế và cập nhật locator; các bước đã heal được đánh dấu để review \[T5\].

MCP expose action của Tosca, qTest, NeoLoad và SeaLights bằng schema input/output để agent bên ngoài gọi \[T4\].

## **5\. GUI / Automation capability**

Tosca hỗ trợ tự động hóa end-to-end trên nhiều công nghệ doanh nghiệp. Tài liệu agentic nêu SAP GUI, SAP Fiori và generic web application \[T2\].

ARA và Capture hỗ trợ thu tương tác UI thành quy trình/test; Vision AI nhận diện giao diện bằng thị giác máy tính để tự động hóa khi locator truyền thống không đủ \[T3\]\[T6\]\[T7\].

Khả năng GUI rất rộng nhưng phân tán theo sản phẩm/module; cần phân biệt Tosca core, Vision AI, qTest, Testim và các tích hợp trong danh mục.

## **6\. AI / LLM capability**

AI Workspace và các agent hỗ trợ test planning, test creation, automation và performance; qTest Agentic Test Creation sinh test case tái sử dụng từ ngôn ngữ tự nhiên \[T1\].

Tosca agentic automation tạo executable E2E test, thực hiện intelligent reuse bằng cách ghép module sinh mới với module sẵn có \[T2\].

Self-healing, Vision AI và quality analytics xử lý các lớp nhận diện, bảo trì và phân tích khác nhau \[T5\]\[T6\].

Governance được mô tả rõ qua approval, auditability và human oversight \[T1\]\[T5\].

## **7\. MCP / Tool capability**

Tricentis công bố MCP support cho Tosca, qTest, NeoLoad và SeaLights. Các ví dụ gồm chạy test suite, tạo nháp qTest test case còn thiếu để con người review và kích hoạt performance workflow \[T4\].

Tài liệu nhấn mạnh action có input/output schema, phù hợp vai trò MCP như lớp công cụ có cấu trúc cho agent \[T4\].

ARA-to-test và MCP hiện diện trong cùng danh mục, nhưng tài liệu công khai chưa nối hai khả năng thành quy trình tự động biến một trajectory mới thành business MCP tool definition mới.

## **8\. Demonstration / Trajectory**

ARA là bằng chứng mạnh về human demonstration → automation: business user làm công việc bình thường, hệ thống ghi business process rồi chuyển thành test case có thể sửa/chạy/chia sẻ \[T3\].

Capture thu interaction vào các cấu trúc Tosca; module-based reuse giúp test không phụ thuộc hoàn toàn vào chuỗi thao tác thô \[T7\].

Điểm gần đề tài là recorder theo ngữ nghĩa nghiệp vụ và reusable modules. Điểm khác là asset được tạo để sử dụng trong Tosca, không được mô tả như một MCP server tự mở rộng tool catalog sau mỗi trajectory.

## **9\. Evaluation**

Outcome được đánh giá bằng test result, requirement coverage/traceability trong qTest, báo cáo automation và performance theo sản phẩm \[T1\]\[T8\].

Self-healing đánh dấu bước được sửa để reviewer xác nhận; AI Workspace cung cấp auditability và giám sát của con người \[T1\]\[T5\].

Tricentis nêu mức giảm tới 85% công sức thủ công cho một số quy trình agentic \[T2\]; đây là tuyên bố của nhà cung cấp, không phải kết quả benchmark độc lập giữa các nền tảng.

## **10\. Điểm mạnh**

* Phạm vi enterprise rộng, đặc biệt với hệ thống nghiệp vụ phức tạp và SAP.  
* ARA ghi quy trình của business user; model-based automation và intelligent reuse gần với hướng trừu tượng hóa hành động nghiệp vụ.  
* Governance, audit, approval và quản lý kiểm thử tập trung là điểm mạnh rõ rệt.

## **11\. Hạn chế**

* Capability được phân bổ trên nhiều sản phẩm/module, làm cho phạm vi license, tích hợp và kiến trúc triển khai phức tạp hơn.  
* Visual capability nên được hiểu theo module: Vision AI tập trung vào nhận diện/tự động hóa trực quan; các hình thức visual validation có thể đi qua module hoặc tích hợp khác, không phải một tính năng đồng nhất ở mọi cấu hình \[T6\].  
* Các bài viết agentic/MCP là công bố sản phẩm mới trong năm 2026; dữ liệu thực nghiệm công khai và khả năng tái lập còn hạn chế.

## **12\. Liên quan tới đề tài**

* Giống: ARA tạo test từ demonstration; module được tái sử dụng; agent sinh test từ NL; MCP expose action có schema; có human approval.  
* Khác: Public architecture chưa cho thấy tự động tạo một business MCP tool độc lập từ trajectory và ánh xạ tool đó xuống Cua Driver để đo tác động lên computer-use agent.  
* Có thể học hỏi: Model-based separation giữa interface và test data, intelligent module reuse, governance/audit trail, bước review cho healing và khái niệm recorder dành cho business user.

## **13\. Nguồn**

* Official documentation/product/learning pages: \[T1\]–\[T8\].  
* Paper / GitHub: Không tìm thấy công bố học thuật hoặc mã nguồn chính thức đủ để tái lập agentic pipeline; vì vậy các con số hiệu quả được ghi rõ là vendor-reported.

# **5\. Autify**

**Nexus kết hợp Playwright, AI agent và MCP; Aximo mở rộng tới selectorless computer-use đa nền tảng**

## **1\. Tổng quan**

| Tên: Autify Nexus và Autify Aximo |
| :---- |
| **Loại:** Nền tảng test automation có AI; Nexus dựa trên Playwright, Aximo là autonomous testing agent. |
| **Nhà phát triển:** Autify, Inc. |
| **Link chính thức:** https://autify.com/products/autify-nexus và https://autify.com/products/aximo |

## **2\. Mục tiêu**

Autify Nexus nhằm giúp nhóm tạo, chỉnh sửa, chạy và bảo trì test trên nền Playwright bằng giao diện có cấu trúc, recorder ngôn ngữ tự nhiên và generative AI \[A2\].

Aximo hướng tới autonomous testing theo hành vi người dùng thật trên web, mobile và desktop, sử dụng ngôn ngữ tự nhiên và visual recognition thay cho phụ thuộc vào selector/script \[A1\].

## **3\. Input**

* Đặc tả, ticket, tệp và hướng dẫn ngôn ngữ tự nhiên để Nexus AI Agent sinh test case hoặc scenario \[A3\].  
* Scenario steps, test plan, execution result, screenshot và DOM snapshot được truy cập qua Nexus MCP \[A4\].  
* Tương tác/luồng kiểm thử do người dùng mô tả hoặc record trong Nexus; mục tiêu tác vụ ở mức người dùng cho Aximo \[A1\]\[A2\].

## **4\. Cơ chế hoạt động**

Nexus dùng test có cấu trúc trên nền Playwright. AI Agent sinh test case từ tài liệu, lưu CSV để người dùng xác minh, tạo scenario từ test case hoặc hướng dẫn tự nhiên, rồi phân tích và đề xuất sửa failure \[A2\]\[A3\].

Người dùng áp dụng bản sửa và chạy lại để xác nhận. Cơ chế này tạo vòng lặp AI đề xuất → người dùng kiểm tra → tái thực thi \[A3\].

Aximo dùng visual recognition và thực thi selectorless/scriptless, có thể thao tác ở cấp hệ điều hành trên web, mobile và desktop \[A1\].

Nexus MCP expose tool để tạo/chỉnh scenario, tạo/chạy test plan và đọc artefact thực thi \[A4\].

## **5\. GUI / Automation capability**

Nexus tập trung vào web automation dựa trên Playwright với recorder và scenario có thể chỉnh sửa \[A2\].

Aximo mở rộng phạm vi tới web, mobile, desktop và OS-level interaction, gần hơn với computer-use agent tổng quát \[A1\].

Visual assertions của Nexus so sánh screenshot giữa các lần chạy để phát hiện hồi quy giao diện \[A5\].

## **6\. AI / LLM capability**

Nexus AI Agent sinh test case từ spec/ticket/file, tạo scenario từ ngôn ngữ tự nhiên, phân tích failure và đề xuất/apply fix \[A3\].

Aximo kết hợp ngôn ngữ tự nhiên, visual recognition và autonomous execution; kiến trúc selectorless giảm phụ thuộc locator theo tuyên bố sản phẩm \[A1\].

Human-in-the-loop hiện diện rõ: test case CSV phải được xác minh; sau repair, người dùng chạy lại để xác nhận \[A3\].

Một số tính năng Nexus AI Agent được tài liệu ghi là experimental và yêu cầu option riêng, cần phản ánh khi đánh giá mức trưởng thành \[A3\].

## **7\. MCP / Tool capability**

Nexus MCP Server cho phép client như Claude/Cursor thao tác với Nexus. Tool công khai gồm create\_scenarios, edit\_scenario\_steps, extract\_shared\_group, create\_test\_plan, execute\_test\_plan, read\_step\_result\_dom\_snapshot và convert\_natural\_language\_steps \[A4\].

extract\_shared\_group là điểm gần đề tài nhất: công cụ trích các step thường thành nhóm dùng chung trong Nexus \[A4\].

Dù vậy, đây là tool MCP có sẵn để thao tác trên test asset. Tài liệu không cho thấy hệ thống tự sinh một tool MCP mới, đặt tên/khai báo schema nghiệp vụ và mapping nó xuống GUI primitives từ trajectory thô.

## **8\. Demonstration / Trajectory**

Nexus có recorder và test steps có cấu trúc; người dùng có thể chuyển mô tả tự nhiên thành steps và tái sử dụng nhóm step \[A2\]\[A4\].

Aximo thực thi theo mục tiêu bằng quan sát trực quan, nhưng chi tiết lưu trajectory, định dạng replay và cơ chế trích parameter không được công khai đầy đủ \[A1\].

extract\_shared\_group chứng minh reuse ở cấp workflow nội bộ. Nó chưa tương đương một trajectory compiler tạo business MCP tool mới dùng được bởi computer-use agent bên ngoài.

## **9\. Evaluation**

Nexus cung cấp kết quả thực thi, screenshot và DOM snapshot ở cấp step; visual assertion so sánh ảnh giữa các run \[A4\]\[A5\].

AI repair được kiểm chứng bằng việc người dùng chạy lại scenario. Regression testing dựa trên lịch chạy và so sánh kết quả theo thời gian \[A3\]\[A6\].

Nguồn công khai chủ yếu mô tả capability, chưa cung cấp benchmark chuẩn hóa về task success, số primitive action, token, latency hoặc mức tổng quát hóa của Aximo/Nexus.

## **10\. Điểm mạnh**

* Sự kết hợp giữa Playwright-native workflow, AI Agent và MCP tạo khả năng tích hợp tốt với công cụ phát triển hiện đại.  
* MCP tool catalog công khai khá cụ thể, gồm cả đọc DOM snapshot và trích shared group.  
* Aximo đưa agentic GUI testing tới web, mobile, desktop và OS-level interaction, gần với computer-use hơn các recorder web truyền thống.

## **11\. Hạn chế**

* Nexus và Aximo là hai dòng capability khác nhau; không nên suy luận mọi tính năng của Aximo đều có sẵn trong Nexus hoặc ngược lại.  
* Một số chức năng Nexus AI Agent ở trạng thái experimental và cần option riêng \[A3\].  
* Chi tiết trajectory, model, repair accuracy và benchmark của Aximo không được công khai đủ để tái lập.

## **12\. Liên quan tới đề tài**

* Giống: NL → test, agentic GUI execution, visual recognition, repair, MCP, scenario/group reuse và human verification.  
* Khác: extract\_shared\_group tạo asset nội bộ từ các scenario step; chưa có bằng chứng công khai về tự động trajectory → parameterized business MCP tool → execution mapping → Cua primitives.  
* Có thể học hỏi: Tool granularity trong Nexus MCP, khả năng đọc DOM/screenshot để debug, workflow repair có xác nhận, và cách Aximo dùng visual execution khi selector không ổn định.

## **13\. Nguồn**

* Official documentation/product pages: \[A1\]–\[A6\].  
* Paper / GitHub: Không dùng repository công khai làm bằng chứng cho kiến trúc agent nội bộ. Phần đánh giá dựa trên tài liệu sản phẩm và help center chính thức.

# **6\. Ma trận so sánh tính năng**

Ma trận dưới đây chỉ đánh dấu khi có căn cứ trong nguồn chính thức. “Có” không hàm ý mức độ trưởng thành hoặc phạm vi nền tảng giống nhau; xem phần phân tích từng sản phẩm để biết giới hạn.

|   | CHÚ GIẢI Có \= capability được mô tả trực tiếp.  Một phần \= có chức năng liên quan nhưng phạm vi hẹp hoặc chưa thể hiện một agent/planning loop đầy đủ.  Theo module \= capability nằm ở một module/sản phẩm cụ thể trong danh mục. |
| :---- | :---- |

 

| Feature | mabl | Katalon | Tricentis | Autify |
| :---- | :---: | :---: | :---: | :---: |
| **AI test generation** | **Có \[M1\]** | **Có \[K1\]** | **Có \[T1\]\[T2\]** | **Có \[A3\]** |
| **Test planning** | Một phần \[M6\] | **Có \[K1\]** | **Có \[T1\]** | Một phần \[A4\] |
| **Record / Replay** | **Có \[M3\]** | **Có \[K3\]** | **Có \[T3\]\[T7\]** | **Có \[A2\]** |
| **Natural-language testing** | **Có \[M1\]** | **Có \[K1\]** | **Có \[T1\]\[T2\]** | **Có \[A1\]\[A3\]** |
| **Agentic testing** | **Có \[M1\]** | **Có \[K1\]** | **Có \[T1\]\[T2\]** | **Có \[A1\]\[A3\]** |
| **GUI automation** | **Có \[M3\]** | **Có \[K1\]\[K3\]** | **Có \[T2\]\[T6\]** | **Có \[A1\]\[A2\]** |
| **Self-healing / repair** | **Có \[M1\]** | **Có \[K1\]\[K5\]** | **Có \[T5\]** | **Có \[A1\]\[A3\]** |
| **Visual testing** | **Có \[M5\]** | **Có \[K4\]** | Theo module \[T6\] | **Có \[A5\]** |
| **Test maintenance** | **Có \[M1\]\[M4\]** | **Có \[K1\]\[K5\]** | **Có \[T2\]\[T5\]** | **Có \[A1\]\[A3\]** |
| **MCP integration** | **Có \[M2\]** | **Có \[K2\]** | **Có \[T4\]** | **Có \[A4\]** |
| **Human-in-the-loop** | **Có \[M1\]** | **Có \[K1\]** | **Có \[T1\]\[T5\]** | **Có \[A3\]** |
| **Platform / dashboard** | **Có \[M6\]** | **Có \[K1\]** | **Có \[T8\]** | **Có \[A2\]\[A6\]** |

*Nguồn trong ngoặc vuông trỏ tới danh mục tài liệu ở cuối báo cáo.*

# **7\. Những gì thị trường đã làm tương tự đề tài**

Cách đối chiếu phù hợp là tách pipeline thành các chuyển đổi cụ thể. Sáu chuyển đổi đầu đã xuất hiện rộng rãi; chuyển đổi cuối là khoảng trống hẹp cần kiểm chứng bằng prototype và thực nghiệm.

| Chuyển đổi / capability | Tình trạng thị trường | Bằng chứng và diễn giải |
| :---- | :---- | :---- |
| **Natural Language → Test** | Đã có ở cả bốn | Sinh test/test case/scenario từ prompt, requirement, ticket hoặc đặc tả. |
| **Record → Test** | Đã có ở cả bốn | mabl Trainer, Katalon Recorder, Tricentis ARA/Capture và recorder của Nexus đều chuyển tương tác thành test asset. |
| **AI → Test Generation** | Đã có ở cả bốn | Mức độ khác nhau từ sinh step/scenario đến tạo E2E test và tái sử dụng asset. |
| **AI → Self-Healing / Repair** | Đã có ở cả bốn | Locator recovery, adaptive healing, failure analysis hoặc AI-suggested repair; nhiều hệ thống giữ bước review. |
| **MCP → Testing** | Đã có ở cả bốn | Các MCP server expose thao tác tạo/chạy/đọc kết quả test và triage. |
| **Agent → GUI Testing** | Đã có | Phạm vi từ agentic test execution trong nền tảng đến Aximo thao tác web/mobile/desktop bằng thị giác. |
| **Demonstration → Reusable asset** | Đã có, ở mức nội bộ | Flows, Object Repository/test case, Tosca Modules/business process và Nexus Shared Groups. |
| **Trajectory → Generated business MCP tool** | **Chưa thấy bằng chứng công khai end-to-end** | Khoảng trống hẹp: tự suy diễn action nghiệp vụ và parameter, sinh tool schema mới, ánh xạ xuống GUI primitives và đo tác động lên computer-use agent. |

## **Research gap từ góc nhìn thị trường**

|   | PHÁT BIỂU KHOẢNG TRỐNG KHUYẾN NGHỊ Tài liệu công khai được kiểm tra đến 05/09/2026 cho thấy các nền tảng thương mại đã cung cấp nhiều thành phần riêng lẻ và một số chuỗi tích hợp gần đề tài. Tuy nhiên, chưa thấy mô tả end-to-end về hệ thống tự động trừu tượng hóa một GUI demonstration/trajectory tùy ý thành business-level MCP tool có tên, mô tả và parameter schema; tự sinh execution mapping của tool xuống GUI primitives; sau đó định lượng tác động của lớp tool mới lên hiệu quả của computer-use agent. |
| :---- | :---- |

 

* Khoảng trống về abstraction: recorder hiện chủ yếu tạo test step, test code, Flow/Module/Shared Group hoặc reusable object. Đề tài cần sinh action ở mức ý định nghiệp vụ, ví dụ “tạo đơn hàng” thay vì chỉ lưu chuỗi click/type.  
* Khoảng trống về schema induction: hệ thống cần suy diễn tham số, kiểu dữ liệu, ràng buộc, precondition và success condition từ demonstration cùng ngữ cảnh giao diện.  
* Khoảng trống về tool publication: output phải trở thành tool MCP mới mà agent có thể discover và gọi, thay vì chỉ là asset nội bộ được một MCP tool có sẵn chỉnh sửa.  
* Khoảng trống về execution mapping: lời gọi tool cần được biên dịch về Cua primitives/Cua Driver, có quan sát, kiểm tra trạng thái và cơ chế phục hồi.  
* Khoảng trống về evaluation: phải so sánh direct primitive use với generated business tool trên task success, số primitive/tool call, latency, token/cost, lỗi tham số và khả năng tổng quát hóa sang input mới.

## **Pipeline đề xuất và ranh giới đóng góp**

| GUI Demonstration / Trajectory | Generated Business MCP Tool | Execution Mapping | Cua Primitive | Cua Driver |
| :---: | :---: | :---: | :---: | :---: |

*Đóng góp cần tập trung vào hai khối đầu và phép nối sang execution mapping. Cua Primitive và Cua Driver là nền tảng thực thi dùng lại.*

## **Baseline và chỉ số đánh giá nên dùng**

| Lớp | Baseline / treatment | Chỉ số |
| :---- | :---- | :---- |
| **Agent** | Cùng một computer-use agent; thay đổi toolset | Task success rate, LLM calls, token, lỗi chọn tool/argument |
| **Execution** | Baseline: gọi Cua primitives trực tiếp; Treatment: gọi generated business tool | Số tool call, primitive action, latency, recovery count |
| **Outcome** | Cùng task và oracle | PASS/FAIL, state correctness, thời gian hoàn thành, chi phí |
| **Generalization** | Input mới, UI state mới, biến thể cùng nghiệp vụ | Tỷ lệ chạy đúng không sửa tool; độ chính xác parameter binding |

# **8\. Kết luận**

Bốn nền tảng thương mại cho thấy thị trường đã vượt xa automation recorder truyền thống. Test generation bằng ngôn ngữ tự nhiên, agentic execution, self-healing, visual testing, MCP và human governance đều đã xuất hiện ở mức sản phẩm. Vì vậy, phát biểu đóng góp của đề tài phải thừa nhận các tiền lệ này và tập trung vào phần chưa được chứng minh công khai theo một pipeline thống nhất.

mabl cho thấy cách biến recorded steps thành Flow có tham số; Katalon cho thấy recorder-to-code kết hợp Object Repository và requirement-to-plan-to-test; Tricentis cho thấy business-process recording, model-based reuse và governance; Autify cho thấy MCP tool catalog cụ thể, shared-group extraction và selectorless agentic GUI testing. Đây là các baseline khái niệm trực tiếp cho thiết kế hệ thống.

|   | KẾT LUẬN DÙNG TRONG RELATED WORK Các giải pháp hiện tại đã cung cấp GUI automation, record-to-automation, reusable test asset, AI test generation, agentic testing và MCP-based tooling. Đề tài tập trung vào việc tự động sinh high-level business MCP tool từ GUI demonstration/trajectory, ánh xạ tool xuống Cua execution layer và đánh giá định lượng tác động của lớp tool này đối với computer-use agent. |
| :---- | :---- |

 

# **9\. Danh mục nguồn chính thức**

Tất cả nguồn dưới đây được truy cập trong đợt khảo sát kết thúc ngày 05/09/2026. Tên và phạm vi tính năng có thể được nhà cung cấp cập nhật sau thời điểm này.

| Mã | Nền tảng | Tài liệu | Liên kết |
| :---- | :---- | :---- | :---- |
| **M1** | **mabl** | AI Test Automation *Official product page* | [https://www.mabl.com/ai-test-automation](https://www.mabl.com/ai-test-automation) |
| **M2** | **mabl** | mabl MCP Server *Official product page* | [https://www.mabl.com/mabl-mcp-server](https://www.mabl.com/mabl-mcp-server) |
| **M3** | **mabl** | Interacting with your web app in the mabl Trainer *Official documentation* | [https://help.mabl.com/hc/en-us/articles/19078186552980-Interacting-with-your-web-app-in-the-mabl-Trainer](https://help.mabl.com/hc/en-us/articles/19078186552980-Interacting-with-your-web-app-in-the-mabl-Trainer) |
| **M4** | **mabl** | Flows *Official documentation* | [https://help.mabl.com/hc/en-us/articles/19078188344980-Flows](https://help.mabl.com/hc/en-us/articles/19078188344980-Flows) |
| **M5** | **mabl** | Visual tests *Official documentation* | [https://help.mabl.com/hc/en-us/articles/19078310161172-Visual-tests](https://help.mabl.com/hc/en-us/articles/19078310161172-Visual-tests) |
| **M6** | **mabl** | Plans *Official documentation* | [https://help.mabl.com/hc/en-us/articles/17780887930516-Plans](https://help.mabl.com/hc/en-us/articles/17780887930516-Plans) |
| **K1** | **Katalon** | AI-powered testing platform *Official product page* | [https://katalon.com/ai-powered-testing-platform](https://katalon.com/ai-powered-testing-platform) |
| **K2** | **Katalon** | Katalon MCP *Official product page* | [https://katalon.com/katalon-mcp](https://katalon.com/katalon-mcp) |
| **K3** | **Katalon** | Create test cases with record and playback in Katalon Studio *Official documentation* | [https://docs.katalon.com/katalon-studio/record-and-spy/webui-record-and-spy-utilities/create-test-cases-with-record-and-playback-in-katalon-studio](https://docs.katalon.com/katalon-studio/record-and-spy/webui-record-and-spy-utilities/create-test-cases-with-record-and-playback-in-katalon-studio) |
| **K4** | **Katalon** | Visual Testing overview *Official documentation* | [https://docs.katalon.com/katalon-platform/analyze/visual-testing/visual-testing-overview](https://docs.katalon.com/katalon-platform/analyze/visual-testing/visual-testing-overview) |
| **K5** | **Katalon** | Self-healing object locator *Official technical article* | [https://katalon.com/resources-center/blog/self-healing-object-locator](https://katalon.com/resources-center/blog/self-healing-object-locator) |
| **T1** | **Tricentis** | Enterprise agentic AI quality platform *Official technical article* | [https://www.tricentis.com/blog/enterprise-agentic-ai-quality-platform](https://www.tricentis.com/blog/enterprise-agentic-ai-quality-platform) |
| **T2** | **Tricentis** | Agentic test automation *Official technical article* | [https://www.tricentis.com/blog/agentic-test-automation](https://www.tricentis.com/blog/agentic-test-automation) |
| **T3** | **Tricentis** | Tosca Automation Recording Assistant *Official product page* | [https://www.tricentis.com/products/automate-continuous-testing-tosca/test-automation-recorder](https://www.tricentis.com/products/automate-continuous-testing-tosca/test-automation-recorder) |
| **T4** | **Tricentis** | MCP server for test automation *Official learning page* | [https://www.tricentis.com/learn/mcp-server-for-test-automation](https://www.tricentis.com/learn/mcp-server-for-test-automation) |
| **T5** | **Tricentis** | Self-healing test automation *Official learning page* | [https://www.tricentis.com/learn/self-healing-test-automation](https://www.tricentis.com/learn/self-healing-test-automation) |
| **T6** | **Tricentis** | Tosca Vision AI *Official product page* | [https://www.tricentis.com/products/automate-continuous-testing-tosca/vision-ai](https://www.tricentis.com/products/automate-continuous-testing-tosca/vision-ai) |
| **T7** | **Tricentis** | Capture interactions *Official documentation* | [https://docs.tricentis.com/tosca-2026.1/en-us/content/tosca\_commander/capture\_interactions.htm](https://docs.tricentis.com/tosca-2026.1/en-us/content/tosca_commander/capture_interactions.htm) |
| **T8** | **Tricentis** | qTest unified test management *Official product page* | [https://www.tricentis.com/products/unified-test-management-qtest](https://www.tricentis.com/products/unified-test-management-qtest) |
| **A1** | **Autify** | Autify Aximo *Official product page* | [https://autify.com/products/aximo](https://autify.com/products/aximo) |
| **A2** | **Autify** | Autify Nexus *Official product page* | [https://autify.com/products/autify-nexus](https://autify.com/products/autify-nexus) |
| **A3** | **Autify** | Nexus AI Agent *Official documentation* | [https://helpcenter.autify.com/docs/nexus-ai-agent](https://helpcenter.autify.com/docs/nexus-ai-agent) |
| **A4** | **Autify** | Nexus MCP Server *Official documentation* | [https://helpcenter.autify.com/docs/nexus-mcp-server](https://helpcenter.autify.com/docs/nexus-mcp-server) |
| **A5** | **Autify** | Test visual assertions *Official documentation* | [https://helpcenter.autify.com/docs/test-visual-assertions](https://helpcenter.autify.com/docs/test-visual-assertions) |
| **A6** | **Autify** | Automated regression testing *Official product page* | [https://autify.com/solutions/automated-regression-testing](https://autify.com/solutions/automated-regression-testing) |

# Test Oracle / Evaluation

## **I. Applitools Eyes**

### **1\. Tổng quan**

**Tên:** Applitools Eyes  
 **Loại:** Visual Testing / Visual Test Oracle  
 **Nhà phát triển:** Applitools.

**Link chính thức:** [https://applitools.com/docs/eyes/getting-started/what-i s-applitools](https://applitools.com/docs/eyes/getting-started/what-i)  

##### Eyes tích hợp Visual AI vào framework kiểm thử hiện có để kiểm tra website, ứng dụng và tài liệu. Ý tưởng chính là lấy một **visual checkpoint** của giao diện rồi so sánh với **baseline**, thay vì phải viết hàng loạt DOM assertion thủ công.   [\[1\]](#bookmark=id.a9tqv2hn0u1o)

### **2\. Mục tiêu**

Phát hiện visual regression và xác minh rằng UI người dùng thực sự nhìn thấy vẫn đúng sau khi ứng dụng thay đổi.

### **3\. Input**

Input chính gồm trạng thái giao diện/screenshot tại checkpoint và baseline đã được thiết lập trước đó.

### **4\. Cơ chế hoạt động**

##### Ở lần chạy đầu tiên có thể thiết lập baseline. Những lần chạy sau, checkpoint hiện tại được so sánh với baseline. Nếu có khác biệt, hệ thống đánh dấu kết quả để người kiểm thử xem xét và quyết định chấp nhận hay từ chối thay đổi. [\[2\]](#bookmark=id.cl8raz3etjhq)

### **5\. GUI / Automation capability**

##### Eyes không phải GUI Agent điều khiển máy tính như Cua. Nó nằm chủ yếu ở **validation layer**, bổ sung visual checkpoint cho Selenium, Cypress, Playwright, Appium và nhiều  framework khác.  [\[3\]](#bookmark=id.5zy9l9xkzutu)

### **6\. AI / LLM capability**

Eyes sử dụng Visual AI để tìm khác biệt có ý nghĩa về mặt thị giác thay vì chỉ pixel-by-pixel. Applitools mô tả cơ chế này nhằm bỏ qua rendering noise nhưng phát hiện regression mà functional assertion có thể bỏ sót.

### **7\. MCP / Tool capability**

MCP không phải chức năng cốt lõi của **Eyes Visual Oracle**.

**8\. Demonstration / Trajectory**

Eyes không giải quyết bài toán **GUI trajectory → Business MCP Tool**. Đơn vị chính của nó là checkpoint/baseline phục vụ visual validation.

### **9\. Evaluation**

##### Các mức so sánh của Eyes cho phép kiểm tra các khía cạnh khác nhau của UI; ví dụ Strict chú ý khác biệt trực quan, Content tập trung nội dung và Layout tập trung bố cục. [\[4\]](#bookmark=id.ob8bjvicxlqc)

### **10\. Điểm mạnh**

Rất phù hợp với **visual oracle**, nhất là những lỗi UI mà DOM assertion đơn giản khó biểu diễn.

### **11\. Hạn chế đối với đề tài**

Eyes giải quyết **“UI có hiển thị đúng không?”**, nhưng không trực tiếp trả lời **“Agent đã chọn đúng tool chưa?”, “argument có đúng không?”, “agent có sử dụng ít action/token hơn không?”**.

### **12\. Liên quan tới đề tài**

**Giống:** cùng nằm ở Evaluation/Test Oracle layer.

**Khác:** đề tài cần cả deterministic functional assertion và evaluation của Agent/Tool; Eyes chủ yếu cung cấp mô hình visual validation.

**Có thể học hỏi:** mô hình Baseline → Current State → Compare → PASS/FAIL/Review.

### **13\. Nguồn** 

Official documentation / product documentation: [\[1, 2, 3\].](#bookmark=id.a9tqv2hn0u1o)

 • Technical article về visual validation: [\[4\]](#bookmark=id.ob8bjvicxlqc)

---

# **II. DeepEval**

### **1\. Tổng quan**

**Tên:** DeepEval  
 **Loại:** Open-source LLM/Agent evaluation framework  
 **Nhà phát triển:** Confident AI. 

**Link chính thức**: [https://deepeval.com/](https://deepeval.com/) 

Repository chính thức giới thiệu DeepEval là framework phục vụ đánh giá LLM application và agent  [\[5\]](#bookmark=id.6ihrmkrk80xx)

### **2\. Mục tiêu**

Đánh giá LLM application và agent ở nhiều cấp: kết quả cuối, trajectory đầy đủ và từng quyết định/tool call.

### **3\. Input**

##### Đối với Tool Correctness, DeepEval dùng các trường như tools\_called, expected\_tools; có thể bổ sung input parameters/output và danh sách available tools tùy mức chặt mong muốn. [\[6\]](#bookmark=id.r3pbx2xbwwr7)

### **4\. Cơ chế hoạt động**

DeepEval hiện phân evaluation cho agent thành hai nhóm đáng chú ý:

**Trajectory metrics:** Task Completion, Step Efficiency, Plan Adherence, Plan Quality.

##### **Component/action metrics:** Tool Correctness và Argument Correctness.  [\[7\]](#bookmark=id.6mnjo2mqrk4l)

### **5\. GUI / Automation capability**

DeepEval không phải GUI executor. Nó đánh giá agent/application.

### **6\. AI / LLM capability**

Nhiều metric sử dụng **LLM-as-a-judge**; ngoài ra một số metric có thành phần deterministic.

### **7\. MCP / Tool capability**

Đây là phần đặc biệt phù hợp với đồ án: DeepEval có evaluation chuyên cho **tool-calling agents**.

ToolCorrectnessMetric kiểm tra tool nào được gọi và có thể yêu cầu matching cả input/output/order. ArgumentCorrectnessMetric chuyên đánh giá argument mà agent truyền cho tool.

### **8\. Demonstration / Trajectory**

Có trajectory-level evaluation thông qua tracing toàn bộ execution của agent. Đây là **agent trajectory**, không phải human GUI demonstration dùng để sinh tool.

### **9\. Evaluation**

DeepEval rất phù hợp cho ba câu hỏi phụ của đồ án:

* Agent có hoàn thành goal không?  
* Agent có gọi **đúng Business MCP Tool** không?  
* Agent có truyền **đúng arguments** vào MCP Tool không?

### **10\. Điểm mạnh**

Evaluation khá sát kiến trúc tool-using agent của đồ án, đặc biệt là Tool Correctness, Argument Correctness và Step Efficiency.

### **11\. Hạn chế**

Các metric LLM-as-a-judge có thêm model call, cost và nondeterminism; vì vậy không nên thay thế deterministic assertion khi trạng thái GUI có thể kiểm tra chính xác bằng DOM/text/state.

### **12\. Liên quan tới đề tài**

**Giống:** có tool-call evaluation và trajectory evaluation.

**Khác:** DeepEval không cung cấp GUI execution engine và không sinh Business MCP Tool từ demonstration.

**Có thể học hỏi:** phân tách **reasoning/action/execution evaluation**, gần như khớp trực tiếp với cách đề tài cần phân loại metric.

### **13\. Nguồn** 

Official GitHub: [\[5\]](#bookmark=id.6ihrmkrk80xx). 

Official documentation: [\[6, 7\]](#bookmark=id.r3pbx2xbwwr7). 

# **III. Ragas**

### **1\. Tổng quan**

##### **Tên:** Ragas  **Loại:** Open-source evaluation framework cho LLM applications  **Nhà phát triển/maintainer hiện tại:** VibrantLabs. 

**Link chính thức**: [https://docs.ragas.io/](https://docs.ragas.io/) 

##### Repository chính thức mô tả Ragas là framework cho systematic evaluation của LLM applications và dùng Apache-2.0. [\[8\]](#bookmark=id.ch2c19z22lvh)

### **2\. Mục tiêu**

Cung cấp metric và evaluation workflow có hệ thống cho LLM application, bao gồm cả **agent/tool use cases**.

### **3\. Input**

Tùy metric, input có thể gồm multi-turn conversation, tool calls, reference tool calls hoặc reference outcome.

### **4\. Cơ chế hoạt động**

##### Nhóm metric cho Agent/Tool hiện gồm Topic Adherence, Tool Call Accuracy, Tool Call F1 và Agent Goal Accuracy. [\[9\]](#bookmark=id.uta9mhgc7s0c)

### **5\. GUI / Automation capability**

Không phải GUI execution system.

### **6\. AI / LLM capability**

##### Ragas hỗ trợ cả LLM-based và traditional metrics; metric có thể được điều chỉnh theo application. [\[9\]](#bookmark=id.uta9mhgc7s0c)

### **7\. MCP / Tool capability**

Không phải MCP Server. Điểm liên quan là **đánh giá tool-calling workflow**.

### **8\. Demonstration / Trajectory**

Có thể đánh giá chuỗi tool calls trong multi-turn workflow, nhưng đó không phải GUI demonstration-to-tool generation.

### **9\. Evaluation**

##### ToolCallAccuracy so tool calls thực tế với reference tool calls, có xét sequence và argument accuracy. AgentGoalAccuracy tập trung vào việc cuối cùng Agent có đạt mục tiêu hay không, bất kể nó đi qua tool nào. [\[10\]](#bookmark=id.3bbsw0iv9pl1)

### **10\. Điểm mạnh**

Rất hữu ích để minh họa hai góc nhìn khác nhau:

**Process correctness:** agent gọi tool có đúng không.

**Outcome correctness:** cuối cùng agent có đạt goal không.

### **11\. Hạn chế**

Không trực tiếp đánh giá trạng thái GUI bằng visual/DOM oracle và không phải benchmark môi trường máy tính.

### **12\. Liên quan tới đề tài**

**Giống:** proposed agent gọi Business MCP Tool; vì vậy Tool Call Accuracy và Agent Goal Accuracy liên quan trực tiếp.

**Khác:** Ragas không xử lý Cua primitives hoặc GUI environment.

**Có thể học hỏi:** nên tách **tool-call accuracy khỏi task success**.

### **13\. Nguồn** 

Official GitHub: [\[8\]](#bookmark=id.ch2c19z22lvh). 

 Official documentation: [\[9, 10\]](#bookmark=id.uta9mhgc7s0c). 

---

# **IV. OSWorld**

### **1\. Tổng quan**

**Tên:** OSWorld  
 **Loại:** Benchmark/environment cho multimodal computer-use agents.

**Tác giả:** T. Xie et al. 

 **Link chính thức**: [https://os-world.github.io/](https://os-world.github.io/) 

##### Paper gốc xây dựng **369 real-computer tasks** trên web và desktop application. Mỗi task có initial-state configuration và **custom execution-based evaluation script**. [\[11\]](#bookmark=id.8pv9ockapgj)

### **2\. Mục tiêu**

Benchmark agent trong môi trường máy tính thực, thay vì chỉ benchmark web hoặc môi trường giả lập đơn giản.

### **3\. Input**

Natural-language task \+ trạng thái môi trường được setup trước.

### **4\. Cơ chế hoạt động**

Agent tương tác với environment; evaluator kiểm tra **trạng thái cuối cùng thực tế** của hệ thống để xác định task completion.

### **5\. GUI / Automation capability**

Có. Đây là benchmark trực tiếp cho computer-use / GUI agents.

### **6\. AI / LLM capability**

OSWorld không ép buộc một model cụ thể; nó cung cấp environment/benchmark để các agent/model khác nhau được đánh giá.

### **7\. MCP / Tool capability**

MCP không phải contribution chính của OSWorld.

### **8\. Demonstration / Trajectory**

##### OSWorld có thể lưu và kiểm tra execution/monitoring trajectories phục vụ evaluation, nhưng không giải quyết human demonstration → MCP tool. Repository hiện cũng cung cấp công cụ manual examination kèm screenshots/videos để kiểm tra task và evaluator.  [\[12\]](#bookmark=id.ovpstafh9oqg)

### **9\. Evaluation**

##### Kết quả aggregate chính là **success rate**, với kết quả theo từng task/domain. Repository tính success rate từ các result của từng task. [\[12\]](#bookmark=id.ovpstafh9oqg)

### **10\. Điểm mạnh**

Execution-based evaluator giúp tránh chỉ dựa vào việc Agent “nói rằng nó đã xong”.

### **11\. Hạn chế**

OSWorld là benchmark general computer use, không phải benchmark cho business MCP tool được sinh tự động.

### **12\. Liên quan tới đề tài**

**Giống:** GUI agent, task completion, real application, end-state evaluation.

**Khác:** đề tài không xây benchmark general-purpose; nhóm chỉ thử trên 2–3 app/task đại diện theo proposal.

**Có thể học hỏi:** mỗi test case nên có initial state \+ task instruction \+ expected end state \+ evaluator.

### **13\. Nguồn** 

Paper: [\[11\]](#bookmark=id.8pv9ockapgj). 

Official GitHub: [\[12\].](#bookmark=id.ovpstafh9oqg) 

---

# **V. Windows Agent Arena**

### **1\. Tổng quan**

**Tên:** Windows Agent Arena (WAA)  
 **Loại:** Reproducible Windows environment \+ benchmark cho multimodal OS agents  
 **Nhà phát triển:** Microsoft.

**Link chính thức:** [https://microsoft.github.io/WindowsAgentArena/](https://microsoft.github.io/WindowsAgentArena/) 

##### WAA kế thừa hướng tiếp cận của OSWorld và xây hơn 150 Windows tasks trên nhiều ứng dụng/domain. [\[14\]](#bookmark=id.mlzezeljlp0v)

### **2\. Mục tiêu**

Benchmark computer-use agents trong Windows thật và hỗ trợ chạy benchmark song song ở quy mô lớn.

### **3\. Input**

Natural-language instruction cùng task configuration.

### **4\. Cơ chế hoạt động**

Điểm đặc biệt đáng học hỏi là cấu trúc task của WAA. Một task JSON có:

id → instruction → config → evaluator → expected → result.

##### Evaluator đọc trạng thái thực tế của application rồi so với expected outcome. [\[13\]](#bookmark=id.anoeg2cjctxb)

### **5\. GUI / Automation capability**

Có, tập trung desktop Windows và các ứng dụng thật.

### **6\. AI / LLM capability**

##### Benchmark hỗ trợ multimodal agents; paper giới thiệu Navi như một agent baseline, nhưng benchmark không bị khóa vào riêng Navi. [\[14\]](#bookmark=id.mlzezeljlp0v)

### **7\. MCP / Tool capability**

Không phải MCP framework.

### **8\. Demonstration / Trajectory**

Có execution logs/results cho benchmark, nhưng không có contribution chính về trajectory → reusable business tool.

### **9\. Evaluation**

##### WAA đánh giá task thông qua end-state evaluator. Human evaluation trong paper cũng ghi nhận success rate, số step và difficulty.  [\[15\]](#bookmark=id.jz6aagg7n2pr)

### **10\. Điểm mạnh**

Task configuration và evaluator rất gần thứ mà nhóm có thể học theo cho Test Oracle.

### **11\. Hạn chế**

Benchmark general Windows agent; mục tiêu không phải đánh giá generated MCP abstraction.

### **12\. Liên quan tới đề tài**

**Giống:** task-driven GUI execution và kiểm tra end-state.

**Khác:** proposed project so sánh hai action abstraction trên cùng task: primitive và business MCP tool.

**Có thể học hỏi:** định nghĩa test task và oracle tách khỏi agent.

### **13\. Nguồn** 

Official GitHub / task docs: [\[13](#bookmark=id.anoeg2cjctxb)\].

Paper/arXiv: [\[14, 15\].](#bookmark=id.mlzezeljlp0v) 

**VI. Phân loại Evaluation Metrics cho đề tài**

Để tránh trộn lẫn hiệu quả suy luận của Agent, chi phí thực thi và kết quả cuối của task, các chỉ số đánh giá được chia thành ba tầng: Agent-level, Execution-level và Outcome-level.

| Level | Metrics | Ý nghĩa |
| ----- | ----- | ----- |
| Agent-level metrics | LLM calls; input/output/total tokens; estimated cost; tool selection correctness; tool argument correctness | Đo overhead của Agent/LLM và chất lượng quyết định khi chọn tool, truyền tham số. |
| Execution-level metrics | Tool calls; primitive actions; latency | Đo lượng thao tác thực sự cần để thực thi workflow trên GUI và thời gian xử lý. |
| Outcome-level metrics | Task success rate; PASS/FAIL; UI state / visual correctness | Đo task có thực sự đạt expected state hay không; đây là tầng kết quả cuối. |

Trong thực nghiệm của đề tài, PASS/FAIL và Task Success Rate là outcome metrics chính. Primitive Action Count và Latency phản ánh execution overhead; LLM Calls, Token Usage và Cost phản ánh Agent/LLM overhead. Tool Selection Correctness và Argument Correctness nên được dùng như diagnostic metrics để giải thích nguyên nhân thành công hoặc thất bại, không thay thế cho Test Oracle.

**VII. Chuẩn hóa Terminology toàn nhóm**

| Thuật ngữ | Dùng thống nhất | Lưu ý |
| ----- | ----- | ----- |
| GUI Agent | Agent có khả năng quan sát và tương tác trực tiếp với GUI để hoàn thành task. | Không dùng thay cho execution driver. |
| Computer Use | Khả năng AI/Agent tương tác với máy tính thông qua screenshot/UI state và input actions. | Dùng như capability; không đồng nhất với một sản phẩm cụ thể. |
| Primitive Action | Thao tác GUI mức thấp như click, type/input, scroll, press key, screenshot/state read. | Nên dùng thay cho “lệnh nguyên thủy” trong phần tổng hợp. |
| Trajectory | Chuỗi action/state theo thời gian. | Luôn phân biệt Human Demonstration Trajectory và Agent Execution Trajectory. |
| Human Demonstration | Chuỗi thao tác mẫu do người dùng/chuyên gia thực hiện trên GUI. | Là input quan trọng cho Tool Generator của đề tài. |
| Tool Generator | Thành phần phân tích demonstration/trajectory, trích xuất tham số và sinh đặc tả tool. | Không đồng nhất với Test Planner. |
| Business MCP Tool | Tool mức nghiệp vụ có name/description/input schema và execution mapping xuống primitive actions. | Dùng thống nhất thay cho “công cụ cấp cao/công cụ cấp nghiệp vụ”. |
| MCP Server | Lớp interface/registry/tool-calling theo Model Context Protocol. | MCP ≠ GUI Execution Engine. |
| Cua Driver | Execution dependency thực thi GUI primitive actions. | Nhóm sử dụng lại; không phát triển lại Cua. |
| Test Oracle | Thành phần so sánh actual state với expected state/assertions để xác định PASS/FAIL. | Tách khỏi Agent để tránh self-report. |
| Test Plan | Kế hoạch kiểm thử có cấu trúc YAML/DSL, gồm steps/tools/params/assertions. | Phân biệt với test result và execution trace. |

**Các điểm cần chuẩn hóa trong 3 phần đồng đội đã có**

**•** UI Automation & AI Agents: nên thống nhất “tác tử” → “Agent”, “lệnh nguyên thủy” → “Primitive Action”, “Công cụ Cấp nghiệp vụ” → “Business MCP Tool” ở phần tổng hợp. OSWorld và WAA hiện không theo đủ format 13 mục như yêu cầu chung, nên cần chuẩn hóa lại trước bản cuối.

**•** MCP & Agent Tooling: giữ rõ nguyên tắc “MCP ≠ GUI Execution Engine”. Không nên định nghĩa N/A đơn giản là “không tồn tại”; trong bảng tổng hợp nên dùng N/A \= không áp dụng/không thuộc vai trò chính, để tránh claim quá mức khi nguồn chỉ không đề cập.

**•** Commercial AI Testing Platform: cách dùng trạng thái “Có / Một phần / Theo module” là phù hợp và nên được dùng làm mẫu cho full feature matrix.

**•** Test Oracle / Evaluation: format 13 mục và Evaluation Comparison đã đạt yêu cầu; phần còn thiếu trực tiếp từ task là bảng phân tầng Agent-level / Execution-level / Outcome-level ở mục VII.

**VIII. Technology Landscape**

| Nhóm | Đối tượng | Trạng thái | Trọng tâm |
| ----- | ----- | ----- | ----- |
| GUI Agent / Computer Use | Cua Driver; Anthropic Computer Use; OSWorld; Windows Agent Arena | Đã có – phần Tú | GUI execution, primitive actions, trajectory, benchmark. |
| Demonstration / Tool Generation | Playwright Codegen; Selenium IDE; LATM; AppAgent | CHƯA CÓ – chờ Toàn | Human demonstration, record/replay, parameter extraction, reusable automation/tool, tool generation. |
| MCP / Automation | Model Context Protocol; Playwright MCP; Katalon MCP; Desktop MCP | Đã có – phần Tường | MCP architecture, tool schema, tool calling, abstraction layer. |
| Commercial AI Testing | mabl; Katalon; Tricentis; Autify | Đã có – phần Anh | AI test generation, recorder, agentic testing, self-healing, MCP, human-in-the-loop. |
| Evaluation | Applitools Eyes; DeepEval; Ragas; OSWorld/WAA methodology | Đã có – phần Hòa | Oracle, PASS/FAIL, visual/UI validation, agent/tool evaluation, task success. |

OSWorld/WAA xuất hiện ở cả nhóm GUI Agent và Evaluation vì chúng vừa là benchmark cho computer-use agent vừa cung cấp methodology cho task/evaluator. Ở bản Feature Comparison cuối có thể chỉ giữ một lần để tránh trùng đối tượng.

**IX. Feature Comparison Matrix**

Ma trận dưới đây được thiết kế theo đúng các capability trong task. “Có” \= capability được mô tả trực tiếp trong phần hiện tại; “Một phần” \= có chức năng gần nhưng không tương đương hoàn toàn; “N/A” \= không áp dụng/không phải vai trò chính trong phạm vi khảo sát; 

| Hệ thống | GUI Agent | Demo → Automation | Tool Generation | MCP | Oracle | Evaluation |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Cua Driver | Có (GUI execution) | Một phần (record/replay) | N/A | Có | N/A | Một phần / external benchmark |
| Anthropic Computer Use | Có | N/A | N/A | N/A (tool\_use riêng) | N/A | Có (benchmark-based) |
| Playwright MCP | Một phần (web automation) | N/A | N/A | Có | Một phần | Một phần |
| Katalon MCP | N/A | N/A | N/A | Có | Một phần (qua Katalon result) | Có |
| Desktop MCP | Có (desktop execution) | N/A | N/A | Có | Một phần (screenshot/state) | Một phần |
| mabl | Một phần (agentic testing) | Có | Một phần (Flow reuse) | Có | Có | Có |
| Katalon Platform | Có (agentic runner) | Có | Một phần (test/asset generation) | Có | Có | Có |
| Tricentis | Có (agentic automation) | Có | Một phần (module reuse) | Có | Có | Có |
| Autify | Có (Aximo) | Có (Nexus) | Một phần (shared group/reuse) | Có (Nexus) | Có | Có |
| Applitools Eyes | N/A | N/A | N/A | N/A | Có (Visual Oracle) | Có |
| DeepEval | N/A | N/A | N/A | N/A | N/A (không phải GUI Oracle) | Có (Agent/Tool) |
| Ragas | N/A | N/A | N/A | N/A | N/A (không phải GUI Oracle) | Có (Agent/Workflow) |
| Playwright Codegen | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn |
| Selenium IDE | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn |
| LATM | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn |
| AppAgent | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn | Chờ Toàn |
| Proposed System | Có | Có | Có | Có | Có | Có |

**Căn cứ nguồn khi hoàn thiện ma trận**

**•** Cua Driver / Anthropic Computer Use: lấy nguồn từ phần UI Automation & AI Agents.

**•** Playwright MCP / Katalon MCP / Desktop MCP / MCP core: lấy nguồn từ phần MCP & Agent Tooling.

**•** mabl / Katalon / Tricentis / Autify: giữ mã nguồn \[M...\], \[K...\], \[T...\], \[A...\] đang có trong phần Commercial AI Testing Platform.

**•** Applitools / DeepEval / Ragas: giữ nguồn \[1\]–\[10\] trong phần Hòa; OSWorld/WAA methodology dùng \[11\]–\[15\].

**•** Playwright Codegen / Selenium IDE / LATM / AppAgent: chỉ điền sau khi nhận bài Toàn; không tự suy diễn từ tên hệ thống.

**X. Tài liệu tham khảo** 

| [\[1\]](#eyes-tích-hợp-visual-ai-vào-framework-kiểm-thử-hiện-có-để-kiểm-tra-website,-ứng-dụng-và-tài-liệu.-Ý-tưởng-chính-là-lấy-một-visual-checkpoint-của-giao-diện-rồi-so-sánh-với-baseline,-thay-vì-phải-viết-hàng-loạt-dom-assertion-thủ-công.-[1]) | “What Is Applitools Eyes? | Applitools Documentation,” Applitools.com. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://applitools.com/docs/eyes/getting-started/what-is-applitools](https://applitools.com/docs/eyes/getting-started/what-is-applitools)  |
| :---- | :---- |

| [\[2\]](#Ở-lần-chạy-đầu-tiên-có-thể-thiết-lập-baseline.-những-lần-chạy-sau,-checkpoint-hiện-tại-được-so-sánh-với-baseline.-nếu-có-khác-biệt,-hệ-thống-đánh-dấu-kết-quả-để-người-kiểm-thử-xem-xét-và-quyết-định-chấp-nhận-hay-từ-chối-thay-đổi.-[2]) | Yarden Naveh September 01, 2018 03:14 Updated, “Different Statuses of Tests and Steps,” Applitools. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://help.applitools.com/hc/en-us/articles/360007188251-Different-statuses-of-tests-and-steps](https://help.applitools.com/hc/en-us/articles/360007188251-Different-statuses-of-tests-and-steps)  |
| :---- | :---- |

| [\[3\]](#eyes-không-phải-gui-agent-điều-khiển-máy-tính-như-cua.-nó-nằm-chủ-yếu-ở-validation-layer,-bổ-sung-visual-checkpoint-cho-selenium,-cypress,-playwright,-appium-và-nhiều-framework-khác.-[3]) | “Flexible Test Creation With AI \- Deterministic AI End-to-End Testing | Applitools,” Deterministic AI End-to-End Testing | Applitools. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://applitools.com/platform/create/](https://applitools.com/platform/create/)  |
| :---- | :---- |

| [\[4\]](#các-mức-so-sánh-của-eyes-cho-phép-kiểm-tra-các-khía-cạnh-khác-nhau-của-ui;-ví-dụ-strict-chú-ý-khác-biệt-trực-quan,-content-tập-trung-nội-dung-và-layout-tập-trung-bố-cục.-[4]) | M. Battat, “Visual Validation With Dynamic Data,” Deterministic AI End-to-End Testing | Applitools. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://applitools.com/blog/visual-validation-dynamic-data/](https://applitools.com/blog/visual-validation-dynamic-data/)  |
| :---- | :---- |

| [\[5\]](#1.-tổng-quan) | confident-ai, “deepeval/README.Md at Main · Confident-Ai/Deepeval,” GitHub. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://github.com/confident-ai/deepeval/blob/main/README.md](https://github.com/confident-ai/deepeval/blob/main/README.md)  |
| :---- | :---- |

| [\[6\]](#Đối-với-tool-correctness,-deepeval-dùng-các-trường-như-tools_called,-expected_tools;-có-thể-bổ-sung-input-parameters/output-và-danh-sách-available-tools-tùy-mức-chặt-mong-muốn.-[6]) | “DeepEval \- the LLM Evaluation Framework,” deepeval. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://deepeval.com/docs/metrics-tool-correctness](https://deepeval.com/docs/metrics-tool-correctness)  |
| :---- | :---- |

| [\[7\]](#component/action-metrics:-tool-correctness-và-argument-correctness.-[7]) | “Introduction to LLM Metrics | DeepEval \- the Open-Source LLM Evaluation Framework,” Deepeval.com. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://deepeval.com/docs/metrics-introduction](https://deepeval.com/docs/metrics-introduction)  |
| :---- | :---- |

| [\[8\]](#tên:-ragas-loại:-open-source-evaluation-framework-cho-llm-applications-nhà-phát-triển/maintainer-hiện-tại:-vibrantlabs.) | vibrantlabsai, “ragas/README.Md at Main · Vibrantlabsai/Ragas,” GitHub. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://github.com/vibrantlabsai/ragas/blob/main/README.md](https://github.com/vibrantlabsai/ragas/blob/main/README.md)  |
| :---- | :---- |

| [\[9\]](#nhóm-metric-cho-agent/tool-hiện-gồm-topic-adherence,-tool-call-accuracy,-tool-call-f1-và-agent-goal-accuracy.-[9]) | “List of Available Metrics \- Ragas,” Ragas.io. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://docs.ragas.io/en/latest/concepts/metrics/available\_metrics/](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/)  |
| :---- | :---- |

| [\[10\]](#toolcallaccuracy-so-tool-calls-thực-tế-với-reference-tool-calls,-có-xét-sequence-và-argument-accuracy.-agentgoalaccuracy-tập-trung-vào-việc-cuối-cùng-agent-có-đạt-mục-tiêu-hay-không,-bất-kể-nó-đi-qua-tool-nào.-[10]) | “Metrics \- Ragas,” Ragas.io. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://docs.ragas.io/en/v0.3.8/references/metrics/](https://docs.ragas.io/en/v0.3.8/references/metrics/)  |
| :---- | :---- |

| [\[11\]](#paper-gốc-xây-dựng-369-real-computer-tasks-trên-web-và-desktop-application.-mỗi-task-có-initial-state-configuration-và-custom-execution-based-evaluation-script.-[11]) | T. Xie *et al.*, “OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments,” arXiv.org. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://arxiv.org/abs/2404.07972](https://arxiv.org/abs/2404.07972)  |
| :---- | :---- |

| [\[12\]](#osworld-có-thể-lưu-và-kiểm-tra-execution/monitoring-trajectories-phục-vụ-evaluation,-nhưng-không-giải-quyết-human-demonstration-→-mcp-tool.-repository-hiện-cũng-cung-cấp-công-cụ-manual-examination-kèm-screenshots/videos-để-kiểm-tra-task-và-evaluator.-[12]) | xlang-ai, “OSWorld/README.Md at Main · xlang-ai/OSWorld,” GitHub. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://github.com/xlang-ai/OSWorld/blob/main/README.md](https://github.com/xlang-ai/OSWorld/blob/main/README.md)  |
| :---- | :---- |

| [\[13\]](#evaluator-đọc-trạng-thái-thực-tế-của-application-rồi-so-với-expected-outcome.-[13]) | microsoft, “WindowsAgentArena/docs/Develop-Tasks.Md at Main · microsoft/WindowsAgentArena,” GitHub. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://github.com/microsoft/WindowsAgentArena/blob/main/docs/Develop-Tasks.md](https://github.com/microsoft/WindowsAgentArena/blob/main/docs/Develop-Tasks.md)  |
| :---- | :---- |

| [\[14\]](#waa-kế-thừa-hướng-tiếp-cận-của-osworld-và-xây-hơn-150-windows-tasks-trên-nhiều-ứng-dụng/domain.-[14]) | R. Bonatti *et al.*, “Windows Agent Arena: Evaluating Multi-Modal OS Agents at Scale,” arXiv.org. Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://arxiv.org/abs/2409.08264?utm\_source=chatgpt.com](https://arxiv.org/abs/2409.08264?utm_source=chatgpt.com)  |
| :---- | :---- |

| [\[15\]](#waa-đánh-giá-task-thông-qua-end-state-evaluator.-human-evaluation-trong-paper-cũng-ghi-nhận-success-rate,-số-step-và-difficulty.-[15]) | R. Bonatti *et al.*, “WINDOWSAGENTARENA: EVALUATING MULTI-MODAL OS AGENTS at SCALE.” Accessed: Sep. 06, 2026\. \[Online\]. Available: [https://microsoft.github.io/WindowsAgentArena/static/files/windows\_agent\_arena.pdf](https://microsoft.github.io/WindowsAgentArena/static/files/windows_agent_arena.pdf)  |
| :---- | :---- |

# Demonstration \-\> Automation / Tool Generation

**MARKET SURVEY / RELATED WORK**

**Nhóm khảo sát: Demonstration → Automation / Tool Generation**

# **0\. Phạm vi khảo sát và cách tiếp cận**

Phần khảo sát này trả lời một câu hỏi trục duy nhất: **từ thao tác của con người hoặc từ interaction trajectory, hệ thống có thể tạo ra một reusable automation hoặc reusable tool hay không, và tạo ra ở mức nào?**

Bốn đối tượng được chọn nằm ở bốn vị trí khác nhau trên trục đó. Playwright Codegen và Selenium IDE đại diện cho hướng record-to-code truyền thống trong kiểm thử web. LATM đại diện cho hướng để mô hình ngôn ngữ tự sinh tool tái sử dụng. AppAgent đại diện cho hướng agent học cách dùng ứng dụng GUI từ demonstration. Mỗi đối tượng được mô tả theo đúng format 13 mục mà nhóm đã thống nhất, sau đó tổng hợp thành bảng so sánh và phân tích sâu hai trường hợp quan trọng nhất.

Nguyên tắc khi viết: mọi phát biểu về tính năng đều dựa trên tài liệu chính thức, paper gốc hoặc repository chính thức. Những điểm chưa kiểm chứng được ghi rõ ở mục cuối thay vì suy diễn.

# **1\. Playwright Codegen**

## **1.1. Tổng quan**

**Tên:** Playwright Codegen (còn gọi là Test Generator)

**Loại:** Công cụ record-to-code, tích hợp sẵn trong framework kiểm thử web Playwright

**Nhà phát triển:** Microsoft

**Link chính thức:** playwright.dev/docs/codegen và playwright.dev/docs/codegen-intro

## **1.2. Mục tiêu**

Sinh test tự động để người dùng bắt đầu viết kiểm thử nhanh hơn, thay vì phải tự viết locator bằng tay.

## **1.3. Input**

Một URL tuỳ chọn, cộng với thao tác thực tế của người dùng trong cửa sổ trình duyệt do công cụ mở ra.

## **1.4. Cơ chế hoạt động**

Người dùng chạy lệnh codegen kèm URL của trang cần kiểm thử. URL là tuỳ chọn và có thể nhập trực tiếp trong cửa sổ trình duyệt nếu bỏ qua. Công cụ mở hai cửa sổ: một cửa sổ trình duyệt để người dùng tương tác, và cửa sổ Playwright Inspector để ghi, sao chép và quản lý test được sinh ra.

Điểm đáng chú ý nhất về mặt kỹ thuật nằm ở khâu chọn locator. Codegen phân tích trang đã render và đề xuất locator tốt nhất, ưu tiên theo thứ tự role, text và test id. Nếu locator tìm thấy nhiều phần tử khớp, công cụ sẽ cải thiện locator cho tới khi định danh được duy nhất phần tử đích.

## **1.5. GUI / Automation capability**

Chỉ hỗ trợ web. Có các tuỳ chọn mô phỏng môi trường khi ghi, gồm viewport, color scheme, timezone, geolocation và ngôn ngữ. Có tuỳ chọn lưu và nạp lại trạng thái đăng nhập để ghi các luồng cần xác thực.

## **1.6. AI / LLM capability**

Không có. Codegen là công cụ tất định, không dùng mô hình ngôn ngữ ở bất kỳ khâu nào. Microsoft có tài liệu hướng dẫn kết hợp codegen với trợ lý AI để viết lại đoạn mã đã ghi theo quy ước của một thư viện, nhưng đó là quy trình thủ công bên ngoài, không phải tính năng của bản thân codegen.

## **1.7. MCP / Tool capability**

Không. Codegen không expose bất kỳ tool nào cho agent. Playwright MCP là một sản phẩm riêng và thuộc phạm vi khảo sát của Tường.

## **1.8. Demonstration / Trajectory**

Thao tác của người dùng được chuyển thẳng thành mã nguồn test. Công cụ không lưu một trajectory trung gian có schema để hệ thống khác đọc lại. Trong lúc ghi, người dùng có thể chèn assertion bằng cách bấm vào thanh công cụ rồi chọn phần tử: assert visibility, assert text và assert value.

## **1.9. Evaluation**

Không có cơ chế đánh giá. Việc test đúng hay sai phụ thuộc hoàn toàn vào assertion do người dùng tự chèn.

## **1.10. Điểm mạnh**

* Chiến lược sinh locator mạnh và tự cải thiện khi gặp nhập nhằng, đây là phần giá trị nhất để nhóm học hỏi.

* Sinh mã ra nhiều ngôn ngữ, gồm TypeScript, JavaScript, Python, Java và .NET.

* Không cần cấu hình gì thêm, chạy được ngay bằng một dòng lệnh.

## **1.11. Hạn chế**

* Đầu ra là script tuyến tính với mọi giá trị bị hằng số hoá. Không có bước trích xuất tham số.

* Không có khái niệm đơn vị tái sử dụng. Muốn dùng lại một luồng nghiệp vụ, người dùng phải tự tách hàm.

* Không có mô tả cho máy đọc, nên agent không có căn cứ để chọn dùng đoạn mã nào.

* Chỉ hoạt động trên môi trường web.

## **1.12. Liên quan tới đề tài**

**Giống:** Cùng xuất phát từ human demonstration; cùng phải giải bài toán xác định phần tử giao diện một cách bền vững.

**Khác:** Đầu ra là test script cho con người đọc và sửa, không phải tool có schema cho agent gọi. Không tham số hoá, không đăng ký vào registry.

**Có thể học hỏi:** Thứ tự ưu tiên locator theo role, text, test id và cơ chế tự làm chặt locator khi khớp nhiều phần tử. Nên áp dụng trực tiếp cho module M2 (Cua Driver Adapter và Trajectory Recorder) khi ghi trường target trong TrajectoryRecording schema.

## **1.13. Nguồn**

* Tài liệu chính thức: playwright.dev/docs/codegen, playwright.dev/docs/codegen-intro

* Mã nguồn tài liệu: github.com/microsoft/playwright, thư mục docs/src

# **2\. Selenium IDE**

## **2.1. Tổng quan**

**Tên:** Selenium IDE

**Loại:** Môi trường phát triển tích hợp cho kiểm thử web theo cơ chế record and playback

**Nhà phát triển:** SeleniumHQ, thuộc Software Freedom Conservancy

**Link chính thức:** selenium.dev/selenium-ide và github.com/SeleniumHQ/selenium-ide

## **2.2. Mục tiêu**

Cho phép người kiểm thử tạo được kịch bản tự động mà không cần viết mã, đồng thời có thể xuất ra mã nguồn để đưa vào dự án Selenium WebDriver khi cần.

## **2.3. Input**

Thao tác của người dùng trên trình duyệt trong lúc bật chế độ ghi.

## **2.4. Cơ chế hoạt động**

Theo repository chính thức, Selenium IDE hiện là một ứng dụng Electron, cài được từ bản đóng gói sẵn trong phần release trên GitHub hoặc cài qua npm. Khi ghi, mọi hành động được chuyển thành một chuỗi lệnh theo bộ lệnh Selenese, mỗi lệnh gồm ba thành phần command, target và value. Khi playback, hệ thống chạy lại đúng chuỗi lệnh đó.

Cơ chế đáng chú ý nhất: Selenium IDE ghi lại **nhiều locator cho mỗi phần tử** mà nó tương tác. Nếu một locator thất bại trong lúc playback, các locator còn lại sẽ được thử lần lượt cho tới khi có một cái thành công. Đây có thể xem là một dạng self-healing sơ khai nhưng hoàn toàn tất định.

## **2.5. GUI / Automation capability**

Chỉ hỗ trợ web. Công cụ có sẵn cấu trúc điều khiển luồng khá đầy đủ với các lệnh như if, while và times. Lệnh run cho phép tái sử dụng một test case bên trong một test case khác, ví dụ dùng lại logic đăng nhập ở nhiều chỗ trong cùng một bộ kiểm thử. Ngoài ra công cụ có thể mở rộng bằng plugin, cho phép thêm lệnh mới hoặc tích hợp với dịch vụ bên thứ ba.

## **2.6. AI / LLM capability**

Không có.

## **2.7. MCP / Tool capability**

Không có MCP. Có API dành cho plugin, trong đó có nhóm API phục vụ việc ghi, cho phép plugin thêm lệnh vào test case đang được ghi.

## **2.8. Demonstration / Trajectory**

Có, và ở dạng gần với trajectory hơn Playwright Codegen. Kết quả ghi được lưu thành một project với danh sách lệnh có cấu trúc rõ ràng, không phải mã nguồn của một ngôn ngữ lập trình cụ thể. Cấu trúc command, target, value này khá gần với khái niệm primitive action trong đề tài.

## **2.9. Evaluation**

Có các lệnh assert và verify để kiểm tra thuộc tính của trang, nhưng do người dùng tự thêm. Không có oracle tự động.

## **2.10. Điểm mạnh**

* Cơ chế nhiều locator có dự phòng khi playback, đây là phần đáng học nhất.

* Lệnh run tạo ra một đơn vị tái sử dụng ở mức test case, gần nhất với khái niệm tool trong nhóm công cụ truyền thống.

* Dữ liệu ghi được lưu ở dạng có cấu trúc, dễ đọc lại bằng chương trình.

* Xuất được sang nhiều ngôn ngữ và framework.

## **2.11. Hạn chế**

* Việc tham số hoá phải do con người tự làm. Công cụ không tự nhận ra giá trị nào là biến và giá trị nào là hằng.

* Đơn vị tái sử dụng là test case chứ không phải tool có input schema, nên không có ràng buộc kiểu dữ liệu và không validate được đầu vào.

* Không có mô tả ngữ nghĩa cho máy đọc.

* Chỉ hoạt động trên môi trường web.

## **2.12. Liên quan tới đề tài**

**Giống:** Ghi demonstration thành dữ liệu có cấu trúc; đã có khái niệm đơn vị tái sử dụng.

**Khác:** Ranh giới của đơn vị tái sử dụng do người cắt thủ công, và tham số cũng do người tự đặt. Đề tài yêu cầu cả hai việc này được suy ra tự động từ trajectory.

**Có thể học hỏi:** Cơ chế nhiều locator có dự phòng nên được đưa vào trường executionMapping của MCPToolDefinition, thay vì chỉ lưu một selector duy nhất. Đây là cách rẻ nhất để tăng độ bền của tool sinh ra mà không cần làm self-healing đầy đủ, vốn đã được xếp ngoài phạm vi ở mục 4.1.2 của proposal.

## **2.13. Nguồn**

* Trang chính thức: selenium.dev/selenium-ide

* Repository chính thức: github.com/SeleniumHQ/selenium-ide

* Tài liệu Plugins Record API: selenium.dev/selenium-ide/docs/en/api/plugins/record

# **3\. LATM – Large Language Models as Tool Makers**

## **3.1. Tổng quan**

**Tên:** LLMs As Tool Makers, viết tắt LATM

**Loại:** Bài báo nghiên cứu kèm mã nguồn

**Tác giả:** Tianle Cai, Xuezhi Wang, Tengyu Ma, Xinyun Chen, Denny Zhou (Google DeepMind, cùng với Princeton University và Stanford University)

**Công bố:** arXiv:2305.17126, sau đó xuất hiện trong kỷ yếu ICLR 2024

**Mã nguồn:** github.com/ctlllll/LLM-ToolMaker

## **3.2. Mục tiêu**

Các nghiên cứu trước đó về việc bổ sung tool cho mô hình ngôn ngữ đều phụ thuộc vào việc tool đã tồn tại sẵn. LATM đặt mục tiêu gỡ bỏ sự phụ thuộc này bằng cách để chính mô hình tạo ra tool tái sử dụng cho mình. Mục tiêu thứ hai, quan trọng không kém, là giảm chi phí phục vụ.

## **3.3. Input**

Một vài demonstration của một loại bài toán. Trong thí nghiệm, nhóm tác giả dùng 3 mẫu huấn luyện cho khâu đề xuất tool và 3 mẫu kiểm định cho khâu xác minh tool.

## **3.4. Cơ chế hoạt động**

Khung làm việc chia thành hai pha, cộng thêm một thành phần thứ ba cho tình huống dòng yêu cầu liên tục.

### **Pha một: Tool Making, dùng mô hình mạnh**

* **Tool Proposing.** Mô hình viết một hàm Python tổng quát để giải các mẫu được cho. Bài báo gọi thẳng đây là paradigm programming by example. Nếu hàm không chạy được hoặc gặp lỗi, thông báo lỗi được nối vào lịch sử hội thoại và mô hình thử lại.

* **Tool Verification.** Mô hình sinh unit test từ các mẫu kiểm định rồi chạy các test đó trên hàm vừa viết. Nếu không đạt, mô hình sửa phần lời gọi hàm trong unit test. Khâu này có hai vai trò: vừa xác minh độ tin cậy của tool, vừa tạo ra các ví dụ minh hoạ cách chuyển câu hỏi ngôn ngữ tự nhiên thành lời gọi hàm.

* **Tool Wrapping.** Gói mã nguồn của hàm cùng với các ví dụ chuyển câu hỏi thành lời gọi hàm thu được từ khâu xác minh, tạo thành một wrapped tool sẵn sàng cho pha sau.

### **Pha hai: Tool Using, dùng mô hình nhẹ**

Mô hình nhẹ nhận wrapped tool làm prompt và sinh ra lời gọi hàm theo cơ chế in-context learning. Lời gọi hàm sau đó được thực thi để lấy kết quả.

### **Thành phần bổ sung: Dispatcher**

Trong tình huống các yêu cầu đến liên tục, nhóm tác giả bổ sung một mô hình thứ ba gọi là dispatcher. Dispatcher giữ một kho các tool đã tạo dưới dạng API. Với mỗi yêu cầu mới, nó tìm tool phù hợp trong kho; nếu có thì giao yêu cầu cùng tool đó cho tool user; nếu không có thì xác định đây là loại việc mới và kích hoạt tool maker. Cơ chế này được gọi là functional cache, khác với cache truyền thống ở chỗ nó lưu chức năng của một lớp yêu cầu thay vì lưu câu trả lời dạng văn bản.

## **3.5. GUI / Automation capability**

Không có. Tool trong LATM là hàm Python thuần tuý, không tương tác với giao diện, không có tác dụng phụ lên môi trường bên ngoài. Đây là khác biệt bản chất so với đề tài và sẽ được phân tích kỹ ở mục 6\.

## **3.6. AI / LLM capability**

Toàn bộ khung làm việc dựa trên phân vai theo năng lực và chi phí. Việc tạo tool đòi hỏi năng lực cao nên giao cho mô hình mạnh và đắt; việc dùng tool đơn giản hơn nên giao cho mô hình nhẹ và rẻ. Chi phí tạo tool chỉ phải trả một lần cho mỗi loại việc và được chia đều cho toàn bộ các lần dùng sau đó.

## **3.7. MCP / Tool capability**

Tool có dạng hàm Python kèm phần mô tả cách gọi. Không dùng MCP, vì bài báo ra đời trước khi chuẩn này xuất hiện. Kho tool của dispatcher đóng vai trò tương đương một registry.

## **3.8. Demonstration / Trajectory**

Demonstration ở đây là các cặp câu hỏi và đáp án dạng văn bản, không phải chuỗi thao tác trên giao diện. Không có khái niệm trajectory.

## **3.9. Evaluation**

Thí nghiệm trên sáu tập dữ liệu: Logical Deduction (5 đối tượng), Tracking Shuffled Objects (5 đối tượng), Dyck Language, Word Sorting, Chinese Remainder Theorem và Schedule Meeting. Năm tập đầu lấy từ BigBench, tập cuối do nhóm tác giả tự dựng. Mỗi tập chia thành 3 mẫu huấn luyện, 3 mẫu kiểm định và 240 mẫu kiểm tra.

Kết quả chính, với GPT-4 làm tool maker và so sánh giữa hai cách dùng của cùng một mô hình nhẹ GPT-3.5 Turbo:

| Tập dữ liệu | GPT-3.5 Turbo \+ CoT | GPT-3.5 Turbo \+ LATM |
| :---- | :---- | :---- |
| Logical Deduction (5) | 66,4 | 79,7 |
| Tracking Shuffled Objects (5) | 61,6 | 99,6 |
| Dyck Language | 20,4 | 92,2 |
| Word Sorting | 59,2 | 98,3 |
| Chinese Remainder Theorem | 0,0 | 100,0 |
| Schedule Meeting | 18,9 | 100,0 |

Về chi phí, xử lý n mẫu bằng mô hình mạnh tốn O(nC), còn bằng LATM tốn O(nc \+ C), trong đó C là chi phí một lần gọi mô hình mạnh và c là chi phí một lần gọi mô hình nhẹ. Tại thời điểm viết bài, C lớn hơn c trên 15 lần.

Về dispatcher, độ chính xác khi nhận đúng tool có sẵn đạt 95 phần trăm với sai số 2 phần trăm, và độ chính xác khi quyết định có cần tạo tool mới hay không đạt 96 phần trăm với sai số 3 phần trăm.

Một kết quả ablation rất đáng chú ý: khi dùng GPT-3.5 Turbo làm tool maker, mô hình thất bại toàn bộ 5 trên 5 lần thử ở hai tập khó là Logical Deduction và Tracking Shuffled Objects, trong khi GPT-4 đạt lần lượt 3 trên 5 và 4 trên 5\. Lý do thất bại chính là tool sinh ra không đủ tổng quát, chỉ chạy được trên đúng các mẫu huấn luyện.

## **3.10. Điểm mạnh**

* Cung cấp bằng chứng định lượng cho luận điểm trung tâm của đề tài: khi được trang bị tool ở mức trừu tượng cao hơn, một mô hình nhẹ có thể đạt hiệu quả ngang mô hình mạnh với chi phí thấp hơn nhiều.

* Kiến trúc phân vai maker, user, dispatcher gần như trùng khớp với kiến trúc phân tầng mà đề tài đã chọn.

* Khâu tool verification cho thấy việc xác minh tool ngay khi sinh là khả thi và cần thiết.

## **3.11. Hạn chế**

* Chỉ thử nghiệm trên các bài toán suy luận dạng văn bản.

* Tool là hàm thuần tuý, không có tác dụng phụ, nên việc xác minh chỉ cần chạy unit test là đủ.

* Bài báo tự nêu rằng việc đánh giá và xác minh tool do tool maker tạo ra trong môi trường thực tế vẫn là một thách thức chưa được giải quyết, và việc để tool maker tinh chỉnh, nâng cấp tool đã có là hướng nghiên cứu tương lai.

## **3.12. Liên quan tới đề tài**

**Giống:** Khung tool maker và tool user; việc tách chi phí giữa mô hình mạnh và mô hình nhẹ; functional cache tương ứng với MCP Tool Registry.

**Khác:** LATM sinh tool từ demonstration dạng văn bản để giải bài toán suy luận. Đề tài sinh tool từ GUI trajectory để điều khiển một ứng dụng có trạng thái.

**Có thể học hỏi:** Cấu trúc ba khâu đề xuất, xác minh, đóng gói nên được giữ nguyên trong module M3 (Tool Generator AI Service). Kết quả ablation về năng lực tool maker cũng là căn cứ để nhóm cân nhắc lại lựa chọn dùng mô hình nhỏ cho Tool Generator, xem mục 7\.

## **3.13. Nguồn**

* Paper: arxiv.org/abs/2305.17126

* Bản đầy đủ: ar5iv.labs.arxiv.org/html/2305.17126

* Mã nguồn: github.com/ctlllll/LLM-ToolMaker

# **4\. AppAgent**

## **4.1. Tổng quan**

**Tên:** AppAgent: Multimodal Agents as Smartphone Users

**Loại:** Bài báo nghiên cứu kèm mã nguồn mở

**Tác giả:** Chi Zhang, Zhao Yang, Jiaxuan Liu, Yucheng Han, Xin Chen, Zebiao Huang, Bin Fu, Gang Yu – Tencent

**Công bố:** arXiv:2312.13771, sau đó xuất hiện trong kỷ yếu CHI 2025

**Mã nguồn:** github.com/TencentQQGYLab/AppAgent, giấy phép MIT

## **4.2. Mục tiêu**

Xây dựng một agent đa phương thức điều khiển được bất kỳ ứng dụng nào trên điện thoại thông qua giao diện, thay vì gọi vào backend của hệ thống. Cách tiếp cận này giúp agent áp dụng được cho nhiều ứng dụng khác nhau mà không cần tích hợp sâu vào hệ điều hành.

## **4.3. Input**

Agent nhận hai đầu vào: ảnh chụp màn hình thời gian thực của giao diện ứng dụng, và một tệp XML mô tả các phần tử có thể tương tác. Mỗi phần tử được gán một định danh duy nhất, lấy từ resource ID trong tệp XML nếu có, hoặc dựng bằng cách ghép tên lớp, kích thước và nội dung của phần tử. Các định danh này được hiển thị chồng lên ảnh màn hình dưới dạng số bán trong suốt.

## **4.4. Cơ chế hoạt động**

Khung làm việc chia thành hai pha.

### **Pha khám phá**

Agent học chức năng của ứng dụng theo một trong hai cách. Cách thứ nhất là tự tương tác: agent được giao một nhiệm vụ, tự thao tác lên các phần tử giao diện, so sánh ảnh màn hình trước và sau mỗi hành động để suy ra tác dụng của phần tử đó, rồi ghi lại vào một tài liệu. Khi một phần tử bị tác động nhiều lần, agent cập nhật tài liệu dựa trên nội dung cũ và quan sát mới để cải thiện chất lượng.

Cách thứ hai là **quan sát người dùng thao tác mẫu**. Người dùng vận hành ứng dụng, agent chỉ ghi lại những phần tử và hành động mà người dùng thực sự dùng. Bài báo nhận xét cách này thu hẹp không gian khám phá và tránh cho agent lạc vào những trang không liên quan, nên hiệu quả hơn so với tự khám phá.

### **Pha triển khai**

Agent làm việc theo từng bước. Mỗi bước, agent nhận ảnh màn hình hiện tại cùng tài liệu mô tả chức năng của các phần tử, rồi lần lượt đưa ra quan sát, trình bày suy nghĩ, thực thi hành động và cuối cùng tóm tắt lại lịch sử tương tác. Phần tóm tắt được đưa vào prompt của bước kế tiếp và đóng vai trò bộ nhớ.

## **4.5. GUI / Automation capability**

Chỉ hỗ trợ Android. Không gian hành động gồm sáu hàm cơ bản: Tap nhận số hiệu phần tử; Long\_press nhận số hiệu phần tử; Swipe nhận số hiệu phần tử kèm hướng và khoảng cách; Text nhận chuỗi cần nhập; Back trở về trang trước; Exit kết thúc tiến trình khi hoàn thành nhiệm vụ.

Điểm thiết kế quan trọng: các hàm này **cố ý loại bỏ toạ độ x, y**. Nhóm tác giả quan sát thấy mô hình ngôn ngữ sinh toạ độ rất kém, nên việc tham chiếu theo số hiệu phần tử giúp agent thao tác chính xác hơn nhiều.

## **4.6. AI / LLM capability**

Sử dụng GPT-4 với khả năng xử lý xen kẽ ảnh và văn bản. Không huấn luyện lại hay tinh chỉnh mô hình.

## **4.7. MCP / Tool capability**

Không có. Đây là điểm phân biệt quan trọng nhất giữa AppAgent và đề tài. Sản phẩm của pha khám phá là **một tài liệu bằng ngôn ngữ tự nhiên** mô tả tác dụng của các phần tử, chứ không phải một tool có tên, có mô tả và có input schema mà agent gọi được như một hàm.

## **4.8. Demonstration / Trajectory**

Có, ở dạng quan sát người dùng thao tác mẫu như đã mô tả ở mục 4.4. Tuy nhiên nội dung được lưu lại là tri thức mô tả về phần tử giao diện, không phải chuỗi sự kiện có schema để hệ thống khác đọc lại và biên dịch.

## **4.9. Evaluation**

Nhóm tác giả dựng một bộ đánh giá gồm 50 nhiệm vụ trên 10 ứng dụng phổ biến: Google Maps, Twitter, Telegram, YouTube, Spotify, Yelp, Gmail, TEMU, Clock và Lightroom. Kết quả định lượng báo cáo trên 45 nhiệm vụ thuộc 9 ứng dụng, loại Lightroom ra vì việc xác định hoàn thành nhiệm vụ trong ứng dụng này có nhiều nhập nhằng. Giới hạn 40 bước cho pha khám phá và 10 bước cho pha kiểm tra.

Ba chỉ số được dùng: Success Rate là tỷ lệ hoàn thành nhiệm vụ, quá 10 bước chưa xong thì tính là thất bại; Reward chấm điểm theo mức độ tiệm cận mục tiêu để đo được cả những lần thất bại; và Average Steps là số bước trung bình.

Bảng kết quả dưới đây là phần có giá trị nhất của cả bài báo đối với đề tài của nhóm:

| Phương pháp | Tài liệu tham chiếu | Không gian hành động | Success Rate | Số bước TB |
| :---- | :---- | :---- | :---- | :---- |
| GPT-4 baseline | Không có | Nguyên thuỷ | 2,2 % | 4,0 |
| GPT-4 baseline | Không có | Của nhóm tác giả | 48,9 % | 6,9 |
| AppAgent | Tự khám phá | Của nhóm tác giả | 73,3 % | 4,4 |
| AppAgent | Xem người thao tác mẫu | Của nhóm tác giả | 84,4 % | 5,1 |
| AppAgent | Người viết tay | Của nhóm tác giả | 95,6 % | 5,5 |

Bài báo cũng có một nghiên cứu trường hợp riêng trên ứng dụng chỉnh ảnh Lightroom, dùng khảo sát người dùng để xếp hạng kết quả chỉnh ảnh. Agent có tài liệu tham chiếu cho kết quả tốt hơn baseline, và tài liệu sinh từ việc xem người thao tác mẫu cho kết quả ngang với tài liệu người viết tay.

## **4.10. Điểm mạnh**

* Cung cấp bằng chứng thực nghiệm trực tiếp cho giả thuyết của đề tài. Chỉ riêng việc nâng mức trừu tượng của không gian hành động, giữ nguyên mọi thứ khác, đã đưa tỷ lệ thành công từ 2,2 phần trăm lên 48,9 phần trăm.

* Cho thấy tri thức thu được từ thao tác mẫu của con người tốt hơn hẳn tự khám phá, 84,4 phần trăm so với 73,3 phần trăm, và tiệm cận mức tài liệu do người viết tay là 95,6 phần trăm. Đây là căn cứ để bảo vệ lựa chọn human-in-the-loop trong đề tài.

* Mã nguồn mở với giấy phép MIT nên có thể đọc và tham khảo cách cài đặt.

## **4.11. Hạn chế**

* Chỉ hoạt động trên Android.

* Bài báo tự nêu hạn chế: do dùng không gian hành động đơn giản hoá nên không hỗ trợ đa chạm và các cử chỉ bất quy tắc.

* Tri thức lưu ở dạng văn bản nên không thể kiểm tra bằng schema, không có ràng buộc kiểu dữ liệu, và không thể phát hiện lỗi trước khi thực thi.

* Không có test oracle. Bài toán của AppAgent là hoàn thành nhiệm vụ, không phải xác định kết quả đạt hay không đạt theo tiêu chí định trước.

## **4.12. Liên quan tới đề tài**

**Giống:** Học từ human demonstration; mục tiêu giảm gánh nặng suy luận cho agent bằng cách nâng mức trừu tượng.

**Khác:** Kết quả của việc học là tài liệu để agent đọc tham khảo. Đề tài yêu cầu kết quả là MCP tool có inputSchema và executionMapping, tức là một artifact máy kiểm tra được và gọi được trực tiếp.

**Có thể học hỏi:** Cách gán định danh duy nhất cho phần tử giao diện và chồng số lên ảnh màn hình rất đáng tham khảo cho module M2. Hai con số 2,2 lên 48,9 và 73,3 lên 84,4 nên được trích dẫn trong mục 2.2 của proposal làm căn cứ cho phát biểu bài toán.

## **4.13. Nguồn**

* Paper: arxiv.org/abs/2312.13771, bản đầy đủ tại arxiv.org/html/2312.13771v2

* Trang dự án: appagent-official.github.io

* Mã nguồn: github.com/TencentQQGYLab/AppAgent

# **5\. Bảng so sánh bốn đối tượng**

Cột cuối cùng mô tả định hướng của đề tài để tiện đối chiếu, không phải kết quả đã đạt được.

| Tiêu chí | Playwright Codegen | Selenium IDE | LATM | AppAgent | Đề tài |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Loại | Công cụ record to code | IDE record and playback | Paper và mã nguồn | Paper và mã nguồn | Hệ thống đề xuất |
| Nguồn tri thức đầu vào | Thao tác người dùng trên trình duyệt | Thao tác người dùng trên trình duyệt | Vài cặp câu hỏi và đáp án dạng văn bản | Tự khám phá hoặc xem người thao tác mẫu | Trajectory do Cua Driver ghi lại |
| Lưu trajectory có cấu trúc | Không, sinh thẳng ra mã | Có, dạng danh sách lệnh | Không áp dụng | Không, lưu dạng tài liệu văn bản | Có, theo schema đã định nghĩa |
| Tự trích xuất tham số | Không | Không, người tự đặt biến | Có | Không | Có, đây là phần lõi |
| Đơn vị tái sử dụng | Không có | Test case qua lệnh run | Hàm Python đã đóng gói | Tài liệu mô tả phần tử | MCP tool mức nghiệp vụ |
| Có schema mô tả cho máy đọc | Không | Không | Có ở mức ví dụ gọi hàm | Không | Có, JSON Schema |
| Tách tool maker và tool user | Không | Không | Có, thêm cả dispatcher | Không | Có |
| Điều khiển GUI | Có, chỉ web | Có, chỉ web | Không | Có, chỉ Android | Có, qua Cua Driver |
| Dùng LLM | Không | Không | Có | Có | Có |
| Chuẩn MCP | Không | Không | Không | Không | Có |
| Test oracle | Assertion do người thêm | Assertion do người thêm | Unit test tự sinh | Không có | Có, module riêng |
| Đo tác động lên hiệu quả agent | Không áp dụng | Không áp dụng | Có, so với CoT | Có, so với baseline | Có, so với Cua primitive |

# **6\. Phân tích sâu: LATM và ánh xạ sang kiến trúc đề tài**

LATM là đối tượng gần với đóng góp nghiên cứu của đề tài nhất, nên phần này đi vào chi tiết hơn.

## **6.1. Ánh xạ vai trò**

Kiến trúc mà nhóm mô tả ở mục 3.1.2 của proposal có thể đặt tương ứng gần như một đối một với LATM:

| Thành phần trong LATM | Thành phần tương ứng trong đề tài | Ghi chú |
| :---- | :---- | :---- |
| Tool maker (mô hình mạnh) | Tool Generator AI Service (M3) | Đề tài dự kiến dùng mô hình nhỏ, xem mục 7 |
| Tool user (mô hình nhẹ) | Test Planner AI Service (M5) | Đề tài tách riêng khâu lập kế hoạch và khâu thực thi |
| Wrapped tool | MCPToolDefinition | Đề tài chuẩn hoá bằng JSON Schema và MCP |
| Functional cache | MCP Server và Tool Registry (M4) | Đề tài bổ sung quản lý phiên bản tool |
| Dispatcher (mô hình nhẹ) | Plan Compiler (M6) | Khác biệt đáng kể, xem phân tích bên dưới |

Dòng cuối cùng đáng chú ý nhất. LATM dùng một mô hình ngôn ngữ nhẹ làm dispatcher, và độ chính xác đo được là 95 phần trăm khi chọn tool và 96 phần trăm khi quyết định có cần tạo tool mới. Con số này tốt nhưng vẫn là xác suất.

Đề tài thay dispatcher bằng một Plan Compiler tất định: parse YAML, kiểm tra tên tool có tồn tại trong registry, validate từng khối tham số với inputSchema của tool tương ứng. Đây là một lựa chọn thiết kế có thể biện luận rõ ràng trước hội đồng: **chuyển một quyết định xác suất thành một quyết định kiểm chứng được bằng schema**, và báo lỗi cú pháp hoặc lỗi ngữ nghĩa kèm số dòng trước khi bất kỳ thao tác nào chạm vào ứng dụng. Trong một hệ thống kiểm thử, việc phát hiện sai sót trước lúc thực thi có giá trị cao hơn hẳn.

## **6.2. Bốn khác biệt bản chất giữa LATM và đề tài**

### **Khác biệt thứ nhất: miền của tool**

Tool của LATM là hàm Python thuần tuý, không có tác dụng phụ. Gọi bao nhiêu lần cũng cho cùng kết quả và không làm thay đổi gì bên ngoài. Tool của đề tài thao tác lên một ứng dụng có trạng thái: gọi hàm tạo đơn hàng hai lần sẽ tạo ra hai đơn hàng.

### **Khác biệt thứ hai: dạng của demonstration**

Demonstration của LATM là cặp câu hỏi và đáp án dạng văn bản, tự nó đã mang đầy đủ ngữ nghĩa. Demonstration của đề tài là chuỗi sự kiện giao diện kèm ảnh màn hình, hoàn toàn không mang ngữ nghĩa nghiệp vụ. Việc suy ra rằng một chuỗi mười hai thao tác tương ứng với nghiệp vụ tạo đơn hàng là một bài toán mà LATM không phải giải.

### **Khác biệt thứ ba: cách xác minh tool**

Đây là khác biệt quan trọng nhất và cũng là chỗ nhóm phải tự đóng góp. LATM xác minh tool bằng cách chạy unit test trên các mẫu kiểm định, và vì hàm là thuần tuý nên cách này vừa rẻ vừa đủ. Đề tài không thể làm như vậy. Muốn xác minh một MCP tool sinh ra có đúng hay không thì phải thực thi thật trên giao diện, mà mỗi lần thực thi đều để lại tác dụng phụ và tốn hàng chục giây, nên còn phải giải thêm bài toán đưa môi trường về trạng thái sạch giữa các lần thử.

Bài báo LATM cũng thừa nhận điều này khi nêu rằng việc đánh giá và xác minh tool trong môi trường thực tế là một thách thức chưa được giải quyết. Nói cách khác, đây là khoảng trống được chính tác giả của công trình gần nhất chỉ ra.

### **Khác biệt thứ tư: chuẩn hoá giao diện**

LATM tự định nghĩa định dạng wrapped tool riêng. Đề tài dùng MCP, nên tool sinh ra có thể được bất kỳ MCP client nào tiêu thụ, không bị khoá vào một hệ thống duy nhất.

## **6.3. Một cảnh báo rút ra từ kết quả ablation**

Proposal hiện ghi Tool Generator AI dùng mô hình nhỏ hơn Test Planner nhằm giảm chi phí và độ trễ. Kết quả ablation của LATM cho thấy hướng ngược lại: ở hai tập dữ liệu khó, mô hình nhẹ thất bại toàn bộ 5 trên 5 lần khi đóng vai tool maker, còn mô hình mạnh đạt 3 trên 5 và 4 trên 5\. Lý do là tool do mô hình nhẹ sinh ra không đủ tổng quát, chỉ chạy đúng trên các mẫu huấn luyện.

Điều này khớp với logic chi phí trong chính LATM: khâu tạo tool chỉ chạy một lần cho mỗi nghiệp vụ, còn khâu dùng tool chạy rất nhiều lần. Vì vậy tiết kiệm ở khâu tạo tool gần như không đem lại lợi ích, trong khi rủi ro sinh ra tool kém tổng quát là rất thực. Nhóm nên cân nhắc đảo lại: dùng mô hình mạnh cho Tool Generator và mô hình nhẹ hơn cho các khâu chạy lặp. Đây là một điểm nhóm nên đưa ra thảo luận trước khi chốt mục 4.2.1 của proposal.

# **7\. Phân tích sâu: Playwright Codegen và Selenium IDE**

Hai công cụ này đã giải xong bài toán chuyển demonstration thành một artifact chạy lại được. Câu hỏi cần trả lời là vì sao artifact đó vẫn chưa phải là tool theo nghĩa đề tài dùng.

## **7.1. Ba thứ còn thiếu**

### **Thiếu thứ nhất: tham số hoá**

Cả hai công cụ đều hằng số hoá mọi giá trị trong lúc ghi. Người dùng gõ một địa chỉ email cụ thể thì địa chỉ đó nằm cứng trong script. Selenium IDE có biến nhưng việc quyết định giá trị nào nên thành biến hoàn toàn do con người. Đề tài đặt yêu cầu ngược lại: hệ thống phải tự nhận ra giá trị nào là tham số, suy ra kiểu dữ liệu và ràng buộc, rồi sinh inputSchema tương ứng.

### **Thiếu thứ hai: ranh giới nghiệp vụ**

Một script được ghi ra là chuỗi thao tác tuyến tính, không mang thông tin về việc đoạn nào tương ứng với một nghiệp vụ. Lệnh run của Selenium IDE có cho phép cắt và tái sử dụng, nhưng việc cắt ở đâu là do người làm. Đề tài cần xác định được ranh giới nghiệp vụ để tool sinh ra có ngữ nghĩa rõ ràng.

### **Thiếu thứ ba: mô tả cho máy đọc**

Không công cụ nào sinh ra phần mô tả để một agent có thể đọc và quyết định nên dùng đoạn tự động hoá nào. Trong khi đó, với MCP, chính phần name và description là căn cứ để agent chọn tool. Một tool đúng nhưng mô tả kém thì agent sẽ không bao giờ chọn nó.

## **7.2. Thang bốn nấc của trục demonstration**

Có thể đặt cả bốn đối tượng lên cùng một thang để thấy vị trí của đề tài:

| Nấc | Đặc trưng | Đại diện |
| :---- | :---- | :---- |
| Nấc 1 – Phát lại nguyên văn | Ghi và chạy lại đúng chuỗi thao tác cũ, không sửa được | Các công cụ macro nói chung |
| Nấc 2 – Script sửa được | Sinh ra mã hoặc danh sách lệnh, người đọc và sửa được, giá trị vẫn hằng số hoá | Playwright Codegen, Selenium IDE |
| Nấc 3 – Tri thức cho agent tham khảo | Sinh ra tài liệu mô tả, agent đọc để tự quyết định hành động | AppAgent |
| Nấc 4 – Tool tham số hoá gọi được | Có tên, mô tả, input schema, validate được, agent gọi trực tiếp | LATM cho hàm thuần tuý; đề tài cho GUI |

Nhìn theo thang này, đóng góp mà đề tài nhắm tới có thể phát biểu gọn: **đưa hướng demonstration trên GUI từ nấc 2 và nấc 3 lên nấc 4**, phần mà hiện chưa có công trình nào trong bốn đối tượng khảo sát đã làm.

# **8\. Kết luận và khoảng trống nghiên cứu**

Bốn đối tượng khảo sát đã giải quyết được từng mảnh riêng lẻ của bài toán mà đề tài đặt ra.

* Playwright Codegen và Selenium IDE đã giải xong khâu ghi thao tác người dùng thành một artifact chạy lại được, và đã có những giải pháp tốt cho bài toán xác định phần tử giao diện bền vững, đặc biệt là cơ chế nhiều locator có dự phòng của Selenium IDE và chiến lược ưu tiên locator của Playwright. Nhưng cả hai dừng lại ở script tuyến tính hằng số hoá, không tham số hoá tự động, không có schema và không dành cho agent tiêu thụ.

* LATM đã chứng minh bằng số liệu rằng việc để mô hình tự sinh tool tái sử dụng, kèm phân vai giữa mô hình mạnh và mô hình nhẹ, giúp giảm chi phí mà không giảm chất lượng. Nhưng tool trong LATM là hàm Python thuần tuý giải bài toán suy luận, sinh từ demonstration dạng văn bản, và được xác minh bằng unit test – một cách xác minh không áp dụng được cho môi trường GUI có trạng thái.

* AppAgent đã chứng minh bằng số liệu rằng nâng mức trừu tượng của không gian hành động cải thiện mạnh tỷ lệ hoàn thành nhiệm vụ, và tri thức học từ thao tác mẫu của con người tốt hơn tự khám phá. Nhưng kết quả học của AppAgent là tài liệu ngôn ngữ tự nhiên, không phải tool có schema kiểm chứng được và gọi được.

Từ đó, khoảng trống có thể phát biểu như sau:

Các công trình hiện có đã cung cấp riêng lẻ các thành phần: ghi demonstration thành automation, sinh tool tái sử dụng bằng mô hình ngôn ngữ, và agent điều khiển GUI học từ thao tác mẫu. Tuy nhiên chưa có công trình nào **sinh tự động high-level business MCP tool từ GUI demonstration hoặc trajectory**, kèm theo cơ chế xác minh tool trong môi trường có trạng thái, và **đo định lượng tác động của lớp tool này lên hiệu quả của computer-use agent**, trong khi vẫn giữ Cua Driver làm execution layer. Đây chính là vị trí mà đề tài đặt đóng góp của mình.

# **9\. Ghi chú về nguồn và những điểm cần kiểm chứng thêm**

* Toàn bộ số liệu của LATM và AppAgent trong tài liệu này lấy từ bản đầy đủ của paper gốc trên arXiv, không lấy qua bài viết trung gian.

* Các phát biểu về tính năng của Playwright Codegen và Selenium IDE lấy từ tài liệu chính thức tại playwright.dev và selenium.dev cùng repository chính thức trên GitHub.

* Có nguồn cộng đồng đề cập việc bản extension của Selenium IDE trên Chrome Web Store không còn khả dụng. Thông tin này chưa xác nhận được từ tài liệu chính thức nên chưa đưa vào phần mô tả tính năng. Nếu nhóm cần dùng, cần kiểm chứng lại trực tiếp.

* Phiên bản Playwright được tham chiếu là tài liệu trên nhánh chính tại thời điểm khảo sát. Nếu nhóm trích số hiệu phiên bản cụ thể vào báo cáo thì cần ghi lại ngày truy cập.

* AppAgent có phiên bản kế tiếp là AppAgent v2 với kiến trúc bổ sung cơ chế truy hồi tri thức. Bản này chưa được khảo sát trong tài liệu và có thể bổ sung nếu nhóm thấy cần.

[image1]: <data:image/png;base64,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>