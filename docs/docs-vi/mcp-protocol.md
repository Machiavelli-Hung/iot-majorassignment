# Quy trình tương tác MCP (Model Context Protocol)

NOTICE: Được tạo bởi AI hỗ trợ, khi triển khai backend service, vui lòng tham khảo code để xác nhận chi tiết!!

Giao thức MCP trong dự án này được sử dụng để giao tiếp giữa backend API (MCP client) và thiết bị ESP32 (MCP server), để backend có thể phát hiện và gọi các chức năng (công cụ) mà thiết bị cung cấp.

## Định dạng giao thức

Theo code (`main/protocols/protocol.cc`, `main/mcp_server.cc`), tin nhắn MCP được đóng gói trong message body của giao thức giao tiếp cơ bản (như WebSocket hoặc MQTT). Cấu trúc bên trong tuân theo chuẩn [JSON-RPC 2.0](https://www.jsonrpc.org/specification).

Ví dụ cấu trúc tin nhắn tổng thể:

```json
{
  "session_id": "...", // Session ID
  "type": "mcp",       // Loại tin nhắn, cố định là "mcp"
  "payload": {         // JSON-RPC 2.0 payload
    "jsonrpc": "2.0",
    "method": "...",   // Tên phương thức (như "initialize", "tools/list", "tools/call")
    "params": { ... }, // Tham số phương thức (cho request)
    "id": ...,         // Request ID (cho request và response)
    "result": { ... }, // Kết quả thực hiện phương thức (cho success response)
    "error": { ... }   // Thông tin lỗi (cho error response)
  }
}
```

Trong đó, phần `payload` là tin nhắn JSON-RPC 2.0 chuẩn:

- `jsonrpc`: Chuỗi cố định "2.0".
- `method`: Tên phương thức cần gọi (cho Request).
- `params`: Tham số của phương thức, một giá trị có cấu trúc, thường là object (cho Request).
- `id`: Định danh request, client cung cấp khi gửi request, server trả về nguyên vẹn khi response. Dùng để khớp request và response.
- `result`: Kết quả khi phương thức thực hiện thành công (cho Success Response).
- `error`: Thông tin lỗi khi phương thức thực hiện thất bại (cho Error Response).

## Quy trình tương tác và thời điểm gửi

Tương tác MCP chủ yếu xoay quanh việc client (backend API) phát hiện và gọi các "công cụ" (Tool) trên thiết bị.

1.  **Thiết lập kết nối và thông báo khả năng**

    - **Thời điểm:** Sau khi thiết bị khởi động và kết nối thành công với backend API.
    - **Người gửi:** Thiết bị.
    - **Tin nhắn:** Thiết bị gửi tin nhắn "hello" của giao thức cơ bản cho backend API, tin nhắn chứa danh sách khả năng mà thiết bị hỗ trợ, ví dụ thông qua việc hỗ trợ giao thức MCP (`"mcp": true`).
    - **Ví dụ (không phải MCP payload, mà là tin nhắn giao thức cơ bản):**
      ```json
      {
        "type": "hello",
        "version": ...,
        "features": {
          "mcp": true,
          ...
        },
        "transport": "websocket", // hoặc "mqtt"
        "audio_params": { ... },
        "session_id": "..." // có thể được thiết lập sau khi thiết bị nhận hello từ server
      }
      ```

2.  **Khởi tạo session MCP**

    - **Thời điểm:** Sau khi backend API nhận tin nhắn "hello" từ thiết bị, xác nhận thiết bị hỗ trợ MCP, thường được gửi như request MCP đầu tiên.
    - **Người gửi:** Backend API (client).
    - **Phương thức:** `initialize`
    - **Tin nhắn (MCP payload):**

      ```json
      {
        "jsonrpc": "2.0",
        "method": "initialize",
        "params": {
          "capabilities": {
            // Khả năng client, tùy chọn

            // Liên quan đến camera vision
            "vision": {
              "url": "...", //camera: địa chỉ xử lý hình ảnh (phải là địa chỉ http, không phải địa chỉ websocket)
              "token": "..." // url token
            }

            // ... các khả năng client khác
          }
        },
        "id": 1 // Request ID
      }
      ```

    - **Thời điểm response từ thiết bị:** Sau khi thiết bị nhận và xử lý request `initialize`.
    - **Tin nhắn response từ thiết bị (MCP payload):**
      ```json
      {
        "jsonrpc": "2.0",
        "id": 1, // Khớp request ID
        "result": {
          "protocolVersion": "2024-11-05",
          "capabilities": {
            "tools": {} // tools ở đây dường như không liệt kê thông tin chi tiết, cần tools/list
          },
          "serverInfo": {
            "name": "...", // Tên thiết bị (BOARD_NAME)
            "version": "..." // Phiên bản firmware thiết bị
          }
        }
      }
      ```

3.  **Phát hiện danh sách công cụ thiết bị**

    - **Thời điểm:** Khi backend API cần lấy danh sách chức năng cụ thể (công cụ) mà thiết bị hiện tại hỗ trợ và cách gọi.
    - **Người gửi:** Backend API (client).
    - **Phương thức:** `tools/list`
    - **Tin nhắn (MCP payload):**
      ```json
      {
        "jsonrpc": "2.0",
        "method": "tools/list",
        "params": {
          "cursor": "" // Dùng cho phân trang, request đầu tiên là chuỗi rỗng
        },
        "id": 2 // Request ID
      }
      ```
    - **Thời điểm response từ thiết bị:** Sau khi thiết bị nhận request `tools/list` và tạo danh sách công cụ.
    - **Tin nhắn response từ thiết bị (MCP payload):**
      ```json
      {
        "jsonrpc": "2.0",
        "id": 2, // Khớp request ID
        "result": {
          "tools": [ // Danh sách object công cụ
            {
              "name": "self.get_device_status",
              "description": "...",
              "inputSchema": { ... } // Schema tham số
            },
            {
              "name": "self.audio_speaker.set_volume",
              "description": "...",
              "inputSchema": { ... } // Schema tham số
            }
            // ... nhiều công cụ hơn
          ],
          "nextCursor": "..." // Nếu danh sách lớn cần phân trang, ở đây sẽ chứa giá trị cursor cho request tiếp theo
        }
      }
      ```
    - **Xử lý phân trang:** Nếu trường `nextCursor` không rỗng, client cần gửi lại request `tools/list`, và mang theo giá trị `cursor` này trong `params` để lấy trang công cụ tiếp theo.

4.  **Gọi công cụ thiết bị**

    - **Thời điểm:** Khi backend API cần thực hiện một chức năng cụ thể trên thiết bị.
    - **Người gửi:** Backend API (client).
    - **Phương thức:** `tools/call`
    - **Tin nhắn (MCP payload):**
      ```json
      {
        "jsonrpc": "2.0",
        "method": "tools/call",
        "params": {
          "name": "self.audio_speaker.set_volume", // Tên công cụ cần gọi
          "arguments": {
            // Tham số công cụ, định dạng object
            "volume": 50 // Tên tham số và giá trị của nó
          }
        },
        "id": 3 // Request ID
      }
      ```
    - **Thời điểm response từ thiết bị:** Sau khi thiết bị nhận request `tools/call`, thực hiện hàm công cụ tương ứng.
    - **Tin nhắn response thành công từ thiết bị (MCP payload):**
      ```json
      {
        "jsonrpc": "2.0",
        "id": 3, // Khớp request ID
        "result": {
          "content": [
            // Nội dung kết quả thực hiện công cụ
            { "type": "text", "text": "true" } // Ví dụ: set_volume trả về bool
          ],
          "isError": false // Biểu thị thành công
        }
      }
      ```
    - **Tin nhắn response thất bại từ thiết bị (MCP payload):**
      ```json
      {
        "jsonrpc": "2.0",
        "id": 3, // Khớp request ID
        "error": {
          "code": -32601, // Mã lỗi JSON-RPC, ví dụ Method not found (-32601)
          "message": "Unknown tool: self.non_existent_tool" // Mô tả lỗi
        }
      }
      ```

5.  **Thiết bị chủ động gửi tin nhắn (Notifications)**
    - **Thời điểm:** Khi có sự kiện cần thông báo cho backend API xảy ra trong thiết bị (ví dụ, thay đổi trạng thái, mặc dù trong code ví dụ không có công cụ nào gửi loại tin nhắn này rõ ràng, nhưng sự tồn tại của `Application::SendMcpMessage` ngụ ý thiết bị có thể chủ động gửi tin nhắn MCP).
    - **Người gửi:** Thiết bị (server).
    - **Phương thức:** Có thể là tên phương thức bắt đầu bằng `notifications/`, hoặc các phương thức tùy chỉnh khác.
    - **Tin nhắn (MCP payload):** Tuân theo định dạng JSON-RPC Notification, không có trường `id`.
      ```json
      {
        "jsonrpc": "2.0",
        "method": "notifications/state_changed", // Ví dụ tên phương thức
        "params": {
          "newState": "idle",
          "oldState": "connecting"
        }
        // Không có trường id
      }
      ```
    - **Xử lý backend API:** Sau khi nhận Notification, backend API thực hiện xử lý tương ứng, nhưng không phản hồi.

## Sơ đồ tương tác

Dưới đây là sơ đồ sequence đơn giản, thể hiện quy trình tin nhắn MCP chính:

```mermaid
sequenceDiagram
    participant Device as ESP32 Device
    participant BackendAPI as 后台 API (Client)

    Note over Device, BackendAPI: 建立 WebSocket / MQTT 连接

    Device->>BackendAPI: Hello Message (包含 "mcp": true)

    BackendAPI->>Device: MCP Initialize Request
    Note over BackendAPI: method: initialize
    Note over BackendAPI: params: { capabilities: ... }

    Device->>BackendAPI: MCP Initialize Response
    Note over Device: result: { protocolVersion: ..., serverInfo: ... }

    BackendAPI->>Device: MCP Get Tools List Request
    Note over BackendAPI: method: tools/list
    Note over BackendAPI: params: { cursor: "" }

    Device->>BackendAPI: MCP Get Tools List Response
    Note over Device: result: { tools: [...], nextCursor: ... }

    loop Optional Pagination
        BackendAPI->>Device: MCP Get Tools List Request
        Note over BackendAPI: method: tools/list
        Note over BackendAPI: params: { cursor: "..." }
        Device->>BackendAPI: MCP Get Tools List Response
        Note over Device: result: { tools: [...], nextCursor: "" }
    end

    BackendAPI->>Device: MCP Call Tool Request
    Note over BackendAPI: method: tools/call
    Note over BackendAPI: params: { name: "...", arguments: { ... } }

    alt Tool Call Successful
        Device->>BackendAPI: MCP Tool Call Success Response
        Note over Device: result: { content: [...], isError: false }
    else Tool Call Failed
        Device->>BackendAPI: MCP Tool Call Error Response
        Note over Device: error: { code: ..., message: ... }
    end

    opt Device Notification
        Device->>BackendAPI: MCP Notification
        Note over Device: method: notifications/...
        Note over Device: params: { ... }
    end
```

Tài liệu này tổng quan về quy trình tương tác chính của giao thức MCP trong dự án này. Chi tiết tham số và chức năng công cụ cụ thể cần tham khảo `main/mcp_server.cc` trong `McpServer::AddCommonTools` và implementation của các công cụ.
