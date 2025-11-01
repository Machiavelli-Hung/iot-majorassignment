# Hướng dẫn sử dụng giao thức MCP cho điều khiển IoT

> Tài liệu này giới thiệu cách thực hiện điều khiển IoT cho thiết bị ESP32 dựa trên giao thức MCP. Chi tiết quy trình giao thức xem [`mcp-protocol.md`](./mcp-protocol.md).

## Giới thiệu

MCP (Model Context Protocol) là giao thức thế hệ mới được khuyến nghị cho điều khiển IoT, thông qua định dạng JSON-RPC 2.0 chuẩn để phát hiện và gọi "công cụ" (Tool) giữa backend và thiết bị, thực hiện điều khiển thiết bị linh hoạt.

## Quy trình sử dụng điển hình

1. Sau khi thiết bị khởi động, thiết lập kết nối với backend thông qua giao thức cơ bản (như WebSocket/MQTT).
2. Backend khởi tạo session thông qua phương thức `initialize` của giao thức MCP.
3. Backend lấy tất cả các công cụ (chức năng) mà thiết bị hỗ trợ và mô tả tham số thông qua `tools/list`.
4. Backend gọi công cụ cụ thể thông qua `tools/call` để thực hiện điều khiển thiết bị.

Chi tiết định dạng giao thức và tương tác xem [`mcp-protocol.md`](./mcp-protocol.md).

## Mô tả phương thức đăng ký công cụ phía thiết bị

Thiết bị đăng ký các "công cụ" có thể được backend gọi thông qua phương thức `McpServer::AddTool`. Chữ ký hàm thường dùng như sau:

```cpp
void AddTool(
    const std::string& name,           // Tên công cụ, khuyến nghị duy nhất và có tính phân cấp, như self.dog.forward
    const std::string& description,    // Mô tả công cụ, giải thích chức năng ngắn gọn, thuận tiện cho AI hiểu
    const PropertyList& properties,    // Danh sách tham số đầu vào (có thể để trống), hỗ trợ kiểu: boolean, integer, string
    std::function<ReturnValue(const PropertyList&)> callback // Callback thực hiện khi công cụ được gọi
);
```
- name: Định danh duy nhất của công cụ, khuyến nghị đặt tên theo phong cách "module.function".
- description: Mô tả ngôn ngữ tự nhiên, thuận tiện cho AI/user hiểu.
- properties: Danh sách tham số, hỗ trợ kiểu boolean, integer, string, có thể chỉ định phạm vi và giá trị mặc định.
- callback: Logic thực hiện thực tế khi nhận được yêu cầu gọi, giá trị trả về có thể là bool/int/string.

## Ví dụ đăng ký điển hình (lấy ESP-Hi làm ví dụ)

```cpp
void InitializeTools() {
    auto& mcp_server = McpServer::GetInstance();
    // Ví dụ 1: Không tham số, điều khiển robot tiến về phía trước
    mcp_server.AddTool("self.dog.forward", "机器人向前移动", PropertyList(), [this](const PropertyList&) -> ReturnValue {
        servo_dog_ctrl_send(DOG_STATE_FORWARD, NULL);
        return true;
    });
    // Ví dụ 2: Có tham số, thiết lập màu RGB của đèn
    mcp_server.AddTool("self.light.set_rgb", "设置RGB颜色", PropertyList({
        Property("r", kPropertyTypeInteger, 0, 255),
        Property("g", kPropertyTypeInteger, 0, 255),
        Property("b", kPropertyTypeInteger, 0, 255)
    }), [this](const PropertyList& properties) -> ReturnValue {
        int r = properties["r"].value<int>();
        int g = properties["g"].value<int>();
        int b = properties["b"].value<int>();
        led_on_ = true;
        SetLedColor(r, g, b);
        return true;
    });
}
```

## Ví dụ JSON-RPC gọi công cụ phổ biến

### 1. Lấy danh sách công cụ
```json
{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "params": { "cursor": "" },
  "id": 1
}
```

### 2. Điều khiển chassis tiến về phía trước
```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "self.chassis.go_forward",
    "arguments": {}
  },
  "id": 2
}
```

### 3. Chuyển chế độ đèn
```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "self.chassis.switch_light_mode",
    "arguments": { "light_mode": 3 }
  },
  "id": 3
}
```

### 4. Lật camera
```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "self.camera.set_camera_flipped",
    "arguments": {}
  },
  "id": 4
}
```

## Ghi chú
- Tên công cụ, tham số và giá trị trả về lấy theo đăng ký `AddTool` phía thiết bị làm chuẩn.
- Khuyến nghị tất cả dự án mới thống nhất sử dụng giao thức MCP cho điều khiển IoT.
- Chi tiết giao thức và cách sử dụng nâng cao xem [`mcp-protocol.md`](./mcp-protocol.md).
