# Kiến trúc và MVP ứng viên ưu tiên

Trạng thái: phương án Frontend Debugging theo mục 6.3.2 và 7.2.2 của báo cáo khảo sát, chưa phải scope được phê duyệt. Xem [định hướng cập nhật](<04_Định hướng cập nhật từ khảo sát hệ thống.md>).

## 1. Bài toán và người dùng

Lập trình viên frontend/full-stack dùng coding agent cần kiểm tra giao diện thực tế sau khi sửa mã. Compile, lint và unit test có thể thành công nhưng giao diện vẫn tràn chữ, modal bị che, tài nguyên lỗi hoặc handler phát sinh exception. Người dùng hiện phải thu ảnh và log để cung cấp lại cho agent.

Sản phẩm đề xuất gom bằng chứng trước/sau thay đổi mã và runtime thành các phát hiện có vị trí, nguyên nhân nghi ngờ và liên kết mã nguồn khi có thể. Coding agent đảm nhiệm sửa mã; plugin hỗ trợ quan sát và kiểm chứng. Tên làm việc: Visual-Runtime Debugging Plugin.

## 2. Luồng và phân rã module

```text
Lập trình viên + Coding Agent Host
    → MCP Plugin và hướng dẫn capture → edit → verify
    → Local Sidecar
        ├── Session / Origin Policy
        ├── Runtime Collector
        ├── Baseline Store
        ├── Cropped Visual Diff
        ├── DOM/CSS & Source Mapper
        └── Evidence Aggregator
    → Chrome/CDP + ứng dụng React/Vite localhost

Fixture + oracle độc lập → Evaluation Harness → Báo cáo đánh giá
```

| Module | Đầu vào/đầu ra và trách nhiệm |
|---|---|
| Plugin/MCP interface | Công bố tool, hướng dẫn chu trình debug, trả kết quả có cấu trúc cho host |
| Session/Policy | Profile riêng, origin được phép, vòng đời phiên và giới hạn thao tác |
| Runtime Collector | Thu exception, console, request lỗi; gộp lỗi trùng và liên kết thời điểm |
| Baseline Store | Lưu ảnh, geometry và trạng thái theo source revision, route, viewport, kịch bản tái hiện |
| Visual Diff | So trước/sau, gom vùng thay đổi, cắt ảnh và trả bằng chứng giới hạn kích thước |
| Source Mapper | Liên kết vùng ảnh với DOM/CSS; source map hoặc instrumentation giúp truy nguyên file khi có căn cứ |
| Evidence Aggregator | Gộp dấu hiệu thị giác/runtime; phân biệt lỗi xác định, thay đổi và nghi vấn |
| Evaluation Harness | Reset fixture, cài lỗi, chạy cấu hình và chấm bằng oracle không do plugin tự sửa |

Đây là module logic, không bắt buộc là nhiều process. Node.js sidecar là lựa chọn trong báo cáo; MCP server có thể gọi chung thư viện xử lý. Cua chỉ bổ sung khi có nhu cầu OS thật, không ép browser workflow đi qua tọa độ desktop.

## 3. Công cụ đề xuất

Tên dưới đây là thiết kế dự kiến, chưa phải API đã triển khai.

| Tool | Mục đích | Bằng chứng trả về |
|---|---|---|
| capture_baseline | Ghi trạng thái trước sửa | Baseline ID, source revision, route, viewport, kịch bản |
| verify_change | Tái hiện và đối chiếu với baseline | Findings, ảnh trước/sau/diff cắt vùng, DOM/CSS và nguồn nếu xác định được |
| get_runtime_errors | Đọc lỗi trong phiên/khoảng thời gian | Console, exception, request lỗi đã lọc/gộp |
| inspect_element | Kiểm tra phần tử liên quan | Geometry, style, selector và source mapping có độ tin cậy |
| explain_layout_shift | Phân tích dịch chuyển bố cục | Phần tử, bằng chứng theo thời gian, nguyên nhân nghi ngờ |

## 4. Phạm vi triển khai theo bước

Theo báo cáo, MVP hướng tới React + Vite dashboard và hỗ trợ Claude Code/Gemini CLI. Đề xuất triển khai tuần tự: xác minh một host trước, sau đó mới kiểm tra host thứ hai; không mặc định mọi host tương thích.

1. Dựng fixture form/bảng/modal, profile Chrome riêng và collector runtime.
2. Làm capture/verify cho một route, viewport và kịch bản dựng trạng thái cố định.
3. Bổ sung cropped diff, DOM/CSS evidence và mapping mã nguồn trong phạm vi React/Vite.
4. Hoàn thiện testbench, các tool kiểm tra bổ sung và đóng gói host thứ hai nếu khả thi.

Một plugin chứa bộ tool phối hợp; không sinh plugin theo mỗi click, lỗi hay component. Cập nhật plugin theo phiên bản phần mềm; baseline và debug session là dữ liệu dự án, không phải plugin mới.

## 5. Điều kiện kỹ thuật cần giữ

- Commit chưa đủ định danh mã đang chạy nếu working tree còn sửa: thêm dấu vết diff/content hash và build/session ID vào baseline. Đây là đề xuất cụ thể hóa thiết kế của báo cáo.
- Chụp trước/sau cùng viewport, DPR, dữ liệu, font, animation và bước dựng trạng thái; baseline thiếu hoặc không tương thích phải báo rõ.
- Pixel diff cho biết có thay đổi, không tự kết luận là bug. Vùng thay đổi chủ ý là ngữ cảnh phân tích; không tự miễn kiểm tra mọi lỗi bên trong vùng đó.
- Source map của stack trace và mapping DOM về component là hai việc khác nhau. Khi không đủ thông tin, trả về DOM/CSS hoặc unknown, không đoán file:dòng.
- Canvas có thể so ảnh nhưng không mặc định ánh xạ nội dung bên trong về DOM/component.
- Không để plugin tự duyệt baseline mới để làm mất lỗi; baseline chuẩn và oracle đánh giá phải được quản lý độc lập.
- Có log nguồn bằng chứng, timeout và phân biệt mismatch môi trường với lỗi ứng dụng.

## 6. Ngoài phạm vi ban đầu

Marketplace plugin; tự sinh plugin từ mọi trajectory; hỗ trợ mọi framework/browser/OS; game thời gian thực; huấn luyện model; tự sửa mọi lỗi frontend; tự chứng minh ý định thiết kế chỉ từ ảnh. Các hướng này không trở thành yêu cầu chỉ vì có mặt trong khảo sát.
