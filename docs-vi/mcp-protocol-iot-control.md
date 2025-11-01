# MCP Protocol - Điều khiển IoT

## 1. Mục tiêu
Giao thức MCP (Model Context Protocol) cho phép điều khiển thiết bị IoT thông qua JSON-RPC 2.0, tạo ra một hệ thống điều khiển linh hoạt và mở rộng.

## 2. Cấu trúc chính

### 2.1. Các thành phần MCP
- **MCP Server**: Chạy trên ESP32, cung cấp các tool/function
- **MCP Client**: Chạy trên backend server, gọi các tool
- **Tool Registry**: Đăng ký và quản lý các tool có sẵn

### 2.2. Các file quan trọng
- `main/mcp_server.h/cc`: Server MCP trên ESP32
- `main/protocols/protocol.cc`: Xử lý message MCP
- `core/handle/functionHandler.py`: Xử lý function call trên server

## 3. Cách hoạt động

### 3.1. Luồng MCP Protocol
```
Backend Server → MCP Client → JSON-RPC → ESP32 MCP Server → Tool Execution → Response
```

### 3.2. Message format
```json
{
  "session_id": "xxx",
  "type": "mcp",
  "payload": {
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "self.light.set_rgb",
      "arguments": {"r": 255, "g": 0, "b": 0}
    },
    "id": 1
  }
}
```

## 4. Các hàm/API quan trọng

### 4.1. MCP Server (ESP32)
```cpp
class McpServer {
    void AddTool(const std::string& name,           // Tên tool
                 const std::string& description,    // Mô tả tool
                 const PropertyList& properties,    // Tham số đầu vào
                 std::function<ReturnValue(const PropertyList&)> callback);  // Callback function
    
    void ParseMessage(const cJSON* json);           // Xử lý MCP message
    void ReplyResult(int id, const std::string& result);  // Trả lời kết quả
    void ReplyError(int id, const std::string& message);  // Trả lời lỗi
};
```

### 4.2. Tool Registration
```cpp
// Đăng ký tool điều khiển đèn
mcp_server.AddTool(
    "self.light.set_rgb",
    "Điều khiển màu đèn RGB",
    PropertyList({
        Property("r", kPropertyTypeInteger, 0, 0, 255),
        Property("g", kPropertyTypeInteger, 0, 0, 255), 
        Property("b", kPropertyTypeInteger, 0, 0, 255)
    }),
    [](const PropertyList& props) -> ReturnValue {
        int r = props["r"].value<int>();
        int g = props["g"].value<int>();
        int b = props["b"].value<int>();
        // Thực hiện điều khiển đèn
        setRGBLight(r, g, b);
        return "Đã đặt màu đèn thành RGB(" + std::to_string(r) + "," + std::to_string(g) + "," + std::to_string(b) + ")";
    }
);
```

### 4.3. Function Handler (Server)
```python
class UnifiedToolHandler:
    async def handle_llm_function_call(self, conn, function_call_data):
        # Xử lý function call từ LLM
        tool_name = function_call_data["name"]
        arguments = function_call_data["arguments"]
        
        # Gửi MCP message đến ESP32
        mcp_message = {
            "type": "mcp",
            "payload": {
                "jsonrpc": "2.0",
                "method": "tools/call",
                "params": {
                    "name": tool_name,
                    "arguments": arguments
                },
                "id": generate_id()
            }
        }
        
        await conn.websocket.send(json.dumps(mcp_message))
```

## 5. Các tool MCP phổ biến

### 5.1. Điều khiển đèn
```cpp
// Tool: self.light.set_rgb
PropertyList({
    Property("r", kPropertyTypeInteger, 0, 0, 255),
    Property("g", kPropertyTypeInteger, 0, 0, 255),
    Property("b", kPropertyTypeInteger, 0, 0, 255)
})

// Tool: self.light.set_brightness  
PropertyList({
    Property("brightness", kPropertyTypeInteger, 50, 0, 100)
})
```

### 5.2. Điều khiển motor
```cpp
// Tool: self.motor.forward
PropertyList({
    Property("speed", kPropertyTypeInteger, 50, 0, 100),
    Property("duration", kPropertyTypeInteger, 1000, 0, 10000)
})

// Tool: self.motor.turn
PropertyList({
    Property("angle", kPropertyTypeInteger, 90, -180, 180),
    Property("speed", kPropertyTypeInteger, 50, 0, 100)
})
```

### 5.3. Đọc sensor
```cpp
// Tool: self.sensor.read_temperature
PropertyList()  // Không cần tham số

// Tool: self.sensor.read_humidity  
PropertyList()  // Không cần tham số
```

## 6. Ghi chú đặc biệt

### 6.1. Lỗi thường gặp
- **Tool not found**: Kiểm tra tool đã được đăng ký chưa
- **Invalid arguments**: Kiểm tra kiểu dữ liệu và range của tham số
- **Timeout**: Tăng timeout cho MCP response
- **Connection lost**: Kiểm tra WebSocket connection

### 6.2. Cách khắc phục
- **Check tool registration**: Đảm bảo tool được đăng ký đúng
- **Validate arguments**: Kiểm tra tham số trước khi gọi tool
- **Handle errors gracefully**: Xử lý lỗi một cách graceful
- **Add logging**: Thêm log để debug

### 6.3. Trick tối ưu
- **Use property validation**: Sử dụng Property class để validate
- **Implement error handling**: Xử lý lỗi một cách có hệ thống
- **Add tool descriptions**: Mô tả rõ ràng cho từng tool
- **Use async processing**: Xử lý bất đồng bộ khi có thể

## 7. Ví dụ sử dụng

### 7.1. Tạo tool điều khiển relay
```cpp
void InitializeRelayTools() {
    auto& mcp_server = McpServer::GetInstance();
    
    // Tool bật/tắt relay
    mcp_server.AddTool(
        "self.relay.set_state",
        "Bật hoặc tắt relay",
        PropertyList({
            Property("relay_id", kPropertyTypeInteger, 1, 1, 4),
            Property("state", kPropertyTypeBoolean, false)
        }),
        [](const PropertyList& props) -> ReturnValue {
            int relay_id = props["relay_id"].value<int>();
            bool state = props["state"].value<bool>();
            
            // Điều khiển relay
            setRelayState(relay_id, state);
            
            return "Relay " + std::to_string(relay_id) + " đã " + (state ? "bật" : "tắt");
        }
    );
}
```

### 7.2. Tạo tool đọc sensor
```cpp
void InitializeSensorTools() {
    auto& mcp_server = McpServer::GetInstance();
    
    // Tool đọc nhiệt độ
    mcp_server.AddTool(
        "self.sensor.temperature",
        "Đọc nhiệt độ từ sensor",
        PropertyList(),
        [](const PropertyList& props) -> ReturnValue {
            float temperature = readTemperature();
            return "Nhiệt độ hiện tại: " + std::to_string(temperature) + "°C";
        }
    );
}
```

### 7.3. Xử lý MCP response
```cpp
void McpServer::ParseMessage(const cJSON* json) {
    cJSON* method = cJSON_GetObjectItem(json, "method");
    cJSON* params = cJSON_GetObjectItem(json, "params");
    cJSON* id = cJSON_GetObjectItem(json, "id");
    
    if (strcmp(method->valuestring, "tools/call") == 0) {
        cJSON* tool_name = cJSON_GetObjectItem(params, "name");
        cJSON* arguments = cJSON_GetObjectItem(params, "arguments");
        
        // Tìm và thực thi tool
        for (auto& tool : tools_) {
            if (tool->name() == tool_name->valuestring) {
                PropertyList props = parseArguments(arguments);
                std::string result = tool->Call(props);
                ReplyResult(id->valueint, result);
                return;
            }
        }
        
        ReplyError(id->valueint, "Tool not found");
    }
}
```

## 8. Best Practices

### 8.1. Tool Design
- **Clear naming**: Đặt tên tool rõ ràng, có cấu trúc
- **Comprehensive descriptions**: Mô tả đầy đủ chức năng tool
- **Parameter validation**: Validate tham số đầu vào
- **Error handling**: Xử lý lỗi một cách graceful

### 8.2. Performance
- **Minimize blocking**: Tránh blocking operations
- **Use async when possible**: Sử dụng async processing
- **Cache results**: Cache kết quả khi có thể
- **Optimize JSON**: Tối ưu JSON message size

## 9. Change Log
- [2025-01-15] Tạo tài liệu MCP protocol
- [2025-01-15] Thêm ví dụ tool registration
- [2025-01-15] Cập nhật best practices
