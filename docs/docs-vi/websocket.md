# Tài liệu giao thức WebSocket

Dưới đây là tài liệu giao thức giao tiếp WebSocket dựa trên việc tổng hợp từ code thực tế, mô tả cách thiết bị và server tương tác thông qua WebSocket.

Tài liệu này chỉ dựa trên suy luận từ code được cung cấp, khi triển khai thực tế có thể cần kết hợp với implementation phía server để xác nhận hoặc bổ sung thêm.

---

## 1. Tổng quan quy trình

1. **Khởi tạo thiết bị**  
   - Thiết bị khởi động, khởi tạo `Application`:  
     - Khởi tạo audio codec, màn hình, LED, v.v.  
     - Kết nối mạng  
     - Tạo và khởi tạo instance WebSocket protocol (`WebsocketProtocol`) thực hiện interface `Protocol`  
   - Vào vòng lặp chính chờ sự kiện (audio input, audio output, scheduled tasks, v.v.).

2. **Thiết lập kết nối WebSocket**  
   - Khi thiết bị cần bắt đầu phiên thoại (ví dụ: người dùng đánh thức, nhấn nút thủ công, v.v.), gọi `OpenAudioChannel()`:  
     - Lấy WebSocket URL từ cấu hình
     - Thiết lập một số request headers (`Authorization`, `Protocol-Version`, `Device-Id`, `Client-Id`)  
     - Gọi `Connect()` để thiết lập kết nối WebSocket với server  

3. **Thiết bị gửi tin nhắn "hello"**  
   - Sau khi kết nối thành công, thiết bị sẽ gửi một tin nhắn JSON, cấu trúc ví dụ như sau:  
   ```json
   {
     "type": "hello",
     "version": 1,
     "features": {
       "mcp": true
     },
     "transport": "websocket",
     "audio_params": {
       "format": "opus",
       "sample_rate": 16000,
       "channels": 1,
       "frame_duration": 60
     }
   }
   ```
   - Trong đó trường `features` là tùy chọn, nội dung được tự động tạo dựa trên cấu hình compile của thiết bị. Ví dụ: `"mcp": true` có nghĩa là hỗ trợ giao thức MCP.
   - Giá trị `frame_duration` tương ứng với `OPUS_FRAME_DURATION_MS` (ví dụ 60ms).

4. **Server phản hồi "hello"**  
   - Thiết bị chờ server trả về tin nhắn JSON chứa `"type": "hello"` và kiểm tra xem `"transport": "websocket"` có khớp không.  
   - Server có thể tùy chọn gửi xuống trường `session_id`, thiết bị sẽ tự động ghi lại sau khi nhận được.  
   - Ví dụ:
   ```json
   {
     "type": "hello",
     "transport": "websocket",
     "session_id": "xxx",
     "audio_params": {
       "format": "opus",
       "sample_rate": 24000,
       "channels": 1,
       "frame_duration": 60
     }
   }
   ```
   - Nếu khớp, thì coi như server đã sẵn sàng, đánh dấu audio channel mở thành công.  
   - Nếu không nhận được phản hồi đúng trong thời gian timeout (mặc định 10 giây), coi như kết nối thất bại và kích hoạt network error callback.

5. **Tương tác tin nhắn tiếp theo**  
   - Giữa thiết bị và server có thể gửi hai loại dữ liệu chính:  
     1. **Dữ liệu audio nhị phân** (Opus encoding)  
     2. **Tin nhắn JSON văn bản** (dùng để truyền trạng thái chat, sự kiện TTS/STT, tin nhắn giao thức MCP, v.v.)  

   - Trong code, callback nhận chủ yếu được chia thành:  
     - `OnData(...)`:  
       - Khi `binary` là `true`, coi là audio frame; thiết bị sẽ decode nó như dữ liệu Opus.  
       - Khi `binary` là `false`, coi là JSON text, cần parse bằng cJSON ở phía thiết bị và xử lý logic nghiệp vụ tương ứng (như chat, TTS, tin nhắn giao thức MCP, v.v.).  

   - Khi server hoặc mạng bị ngắt kết nối, callback `OnDisconnected()` được kích hoạt:  
     - Thiết bị sẽ gọi `on_audio_channel_closed_()` và cuối cùng quay về trạng thái idle.

6. **Đóng kết nối WebSocket**  
   - Khi thiết bị cần kết thúc phiên thoại, sẽ gọi `CloseAudioChannel()` để chủ động ngắt kết nối và quay về trạng thái idle.  
   - Hoặc nếu server chủ động ngắt kết nối, cũng sẽ kích hoạt cùng một quy trình callback.

---

## 2. Request headers chung

Khi thiết lập kết nối WebSocket, code ví dụ đã thiết lập các request headers sau:

- `Authorization`: Dùng để lưu access token, dạng `"Bearer <token>"`  
- `Protocol-Version`: Số phiên bản giao thức, giữ nhất quán với trường `version` trong message body hello  
- `Device-Id`: Địa chỉ MAC của card mạng vật lý thiết bị
- `Client-Id`: UUID được tạo bởi phần mềm (sẽ reset khi xóa NVS hoặc flash lại firmware hoàn chỉnh)

Các headers này sẽ được gửi cùng với WebSocket handshake đến server, server có thể kiểm tra, xác thực theo nhu cầu.

---

## 3. Phiên bản giao thức nhị phân

Thiết bị hỗ trợ nhiều phiên bản giao thức nhị phân, được chỉ định thông qua trường `version` trong cấu hình:

### 3.1 Phiên bản 1 (mặc định)
Gửi trực tiếp dữ liệu audio Opus, không có metadata bổ sung. Giao thức WebSocket sẽ phân biệt text và binary.

### 3.2 Phiên bản 2
Sử dụng cấu trúc `BinaryProtocol2`:
```c
struct BinaryProtocol2 {
    uint16_t version;        // Phiên bản giao thức
    uint16_t type;           // Loại tin nhắn (0: OPUS, 1: JSON)
    uint32_t reserved;       // Trường dự phòng
    uint32_t timestamp;      // Timestamp (millisecond, dùng cho AEC phía server)
    uint32_t payload_size;   // Kích thước payload (byte)
    uint8_t payload[];       // Dữ liệu payload
} __attribute__((packed));
```

### 3.3 Phiên bản 3
Sử dụng cấu trúc `BinaryProtocol3`:
```c
struct BinaryProtocol3 {
    uint8_t type;            // Loại tin nhắn
    uint8_t reserved;        // Trường dự phòng
    uint16_t payload_size;   // Kích thước payload
    uint8_t payload[];       // Dữ liệu payload
} __attribute__((packed));
```

---

## 4. Cấu trúc tin nhắn JSON

WebSocket text frame truyền theo định dạng JSON, dưới đây là các trường `"type"` phổ biến và logic nghiệp vụ tương ứng. Nếu tin nhắn chứa các trường chưa được liệt kê, có thể là tùy chọn hoặc chi tiết implementation cụ thể.

### 4.1 Thiết bị → Server

1. **Hello**  
   - Sau khi kết nối thành công, được gửi bởi thiết bị, thông báo các tham số cơ bản cho server.  
   - Ví dụ:
     ```json
     {
       "type": "hello",
       "version": 1,
       "features": {
         "mcp": true
       },
       "transport": "websocket",
       "audio_params": {
         "format": "opus",
         "sample_rate": 16000,
         "channels": 1,
         "frame_duration": 60
       }
     }
     ```

2. **Listen**  
   - Biểu thị thiết bị bắt đầu hoặc dừng ghi âm.  
   - Các trường phổ biến:  
     - `"session_id"`: Session identifier  
     - `"type": "listen"`  
     - `"state"`: `"start"`, `"stop"`, `"detect"` (wake word detection đã được kích hoạt)  
     - `"mode"`: `"auto"`, `"manual"` hoặc `"realtime"`, biểu thị chế độ nhận dạng.  
   - Ví dụ: Bắt đầu listen  
     ```json
     {
       "session_id": "xxx",
       "type": "listen",
       "state": "start",
       "mode": "manual"
     }
     ```

3. **Abort**  
   - Chấm dứt việc nói hiện tại (TTS playback) hoặc audio channel.  
   - Ví dụ:
     ```json
     {
       "session_id": "xxx",
       "type": "abort",
       "reason": "wake_word_detected"
     }
     ```
   - Giá trị `reason` có thể là `"wake_word_detected"` hoặc khác.

4. **Wake Word Detected**  
   - Dùng để thiết bị thông báo cho server rằng đã phát hiện wake word.
   - Trước khi gửi tin nhắn này, có thể gửi trước dữ liệu audio Opus của wake word để server thực hiện voiceprint detection.  
   - Ví dụ:
     ```json
     {
       "session_id": "xxx",
       "type": "listen",
       "state": "detect",
       "text": "你好小明"
     }
     ```

5. **MCP**
   - Giao thức thế hệ mới được khuyến nghị cho IoT control. Tất cả device capability discovery, tool calling, v.v. đều thông qua tin nhắn type: "mcp", payload bên trong là JSON-RPC 2.0 chuẩn (chi tiết xem [MCP Protocol Documentation](./mcp-protocol.md)).
   
   - **Ví dụ thiết bị gửi result đến server:**
     ```json
     {
       "session_id": "xxx",
       "type": "mcp",
       "payload": {
         "jsonrpc": "2.0",
         "id": 1,
         "result": {
           "content": [
             { "type": "text", "text": "true" }
           ],
           "isError": false
         }
       }
     }
     ```

---

### 4.2 Server → Thiết bị

1. **Hello**  
   - Tin nhắn xác nhận handshake từ phía server.  
   - Phải chứa `"type": "hello"` và `"transport": "websocket"`.  
   - Có thể mang theo `audio_params`, biểu thị tham số audio mà server mong đợi, hoặc cấu hình đồng bộ với thiết bị.   
   - Server có thể tùy chọn gửi xuống trường `session_id`, thiết bị sẽ tự động ghi lại sau khi nhận được.  
   - Sau khi nhận thành công, thiết bị sẽ set event flag, biểu thị WebSocket channel đã sẵn sàng.

2. **STT**  
   - `{"session_id": "xxx", "type": "stt", "text": "..."}`
   - Biểu thị server đã nhận dạng được giọng nói của người dùng. (Ví dụ: kết quả speech-to-text)  
   - Thiết bị có thể hiển thị text này lên màn hình, sau đó vào quy trình trả lời.

3. **LLM**  
   - `{"session_id": "xxx", "type": "llm", "emotion": "happy", "text": "😀"}`
   - Server chỉ thị thiết bị điều chỉnh animation biểu cảm / UI expression.  

4. **TTS**  
   - `{"session_id": "xxx", "type": "tts", "state": "start"}`: Server chuẩn bị gửi xuống audio TTS, thiết bị vào trạng thái "speaking" playback.  
   - `{"session_id": "xxx", "type": "tts", "state": "stop"}`: Biểu thị TTS lần này kết thúc.  
   - `{"session_id": "xxx", "type": "tts", "state": "sentence_start", "text": "..."}`
     - Để thiết bị hiển thị text fragment hiện tại cần playback hoặc đọc trên giao diện (ví dụ dùng để hiển thị cho người dùng).  

5. **MCP**
   - Server gửi xuống các lệnh điều khiển IoT hoặc trả về kết quả gọi thông qua tin nhắn type: "mcp", cấu trúc payload như trên.
   
   - **Ví dụ server gửi tools/call đến thiết bị:**
     ```json
     {
       "session_id": "xxx",
       "type": "mcp",
       "payload": {
         "jsonrpc": "2.0",
         "method": "tools/call",
         "params": {
           "name": "self.light.set_rgb",
           "arguments": { "r": 255, "g": 0, "b": 0 }
         },
         "id": 1
       }
     }
     ```

6. **System**
   - Lệnh điều khiển hệ thống, thường dùng cho remote upgrade update.
   - Ví dụ:
     ```json
     {
       "session_id": "xxx",
       "type": "system",
       "command": "reboot"
     }
     ```
   - Các lệnh được hỗ trợ:
     - `"reboot"`: Khởi động lại thiết bị

7. **Custom** (tùy chọn)
   - Tin nhắn tùy chỉnh, được hỗ trợ khi `CONFIG_RECEIVE_CUSTOM_MESSAGE` được bật.
   - Ví dụ:
     ```json
     {
       "session_id": "xxx",
       "type": "custom",
       "payload": {
         "message": "自定义内容"
       }
     }
     ```

8. **Audio data: Binary frame**  
   - Khi server gửi audio binary frame (Opus encoding), thiết bị decode và playback.  
   - Nếu thiết bị đang ở trạng thái "listening" (recording), các audio frame nhận được sẽ bị bỏ qua hoặc clear để tránh xung đột.

---

## 5. Audio codec

1. **Thiết bị gửi dữ liệu recording**  
   - Audio input sau khi có thể được echo cancellation, noise reduction hoặc volume gain, được đóng gói thành binary frame bằng Opus encoding và gửi đến server.  
   - Tùy theo phiên bản giao thức, có thể gửi trực tiếp dữ liệu Opus (phiên bản 1) hoặc sử dụng binary protocol có metadata (phiên bản 2/3).

2. **Thiết bị playback audio nhận được**  
   - Khi nhận được binary frame từ server, cũng coi là dữ liệu Opus.  
   - Thiết bị sẽ decode, sau đó giao cho audio output interface để playback.  
   - Nếu sample rate của server audio không khớp với thiết bị, sẽ thực hiện resampling sau khi decode.

---

## 6. Quy trình chuyển trạng thái phổ biến

Dưới đây là quy trình chuyển trạng thái quan trọng phổ biến của thiết bị, tương ứng với WebSocket messages:

1. **Idle** → **Connecting**  
   - Sau khi user trigger hoặc wake up, thiết bị gọi `OpenAudioChannel()` → thiết lập WebSocket connection → gửi `"type":"hello"`.  

2. **Connecting** → **Listening**  
   - Sau khi kết nối thành công, nếu tiếp tục thực hiện `SendStartListening(...)`, thì vào trạng thái recording. Lúc này thiết bị sẽ liên tục encode microphone data và gửi đến server.  

3. **Listening** → **Speaking**  
   - Nhận được server TTS Start message (`{"type":"tts","state":"start"}`) → dừng recording và playback audio nhận được.  

4. **Speaking** → **Idle**  
   - Server TTS Stop (`{"type":"tts","state":"stop"}`) → audio playback kết thúc. Nếu không tiếp tục vào auto listening, thì quay về Idle; nếu đã cấu hình auto loop, thì lại vào Listening.  

5. **Listening** / **Speaking** → **Idle** (gặp exception hoặc chủ động interrupt)  
   - Gọi `SendAbortSpeaking(...)` hoặc `CloseAudioChannel()` → interrupt session → đóng WebSocket → trạng thái quay về Idle.  

### Sơ đồ chuyển trạng thái chế độ tự động

```mermaid
stateDiagram
  direction TB
  [*] --> kDeviceStateUnknown
  kDeviceStateUnknown --> kDeviceStateStarting:初始化
  kDeviceStateStarting --> kDeviceStateWifiConfiguring:配置WiFi
  kDeviceStateStarting --> kDeviceStateActivating:激活设备
  kDeviceStateActivating --> kDeviceStateUpgrading:检测到新版本
  kDeviceStateActivating --> kDeviceStateIdle:激活完成
  kDeviceStateIdle --> kDeviceStateConnecting:开始连接
  kDeviceStateConnecting --> kDeviceStateIdle:连接失败
  kDeviceStateConnecting --> kDeviceStateListening:连接成功
  kDeviceStateListening --> kDeviceStateSpeaking:开始说话
  kDeviceStateSpeaking --> kDeviceStateListening:结束说话
  kDeviceStateListening --> kDeviceStateIdle:手动终止
  kDeviceStateSpeaking --> kDeviceStateIdle:自动终止
```

### Sơ đồ chuyển trạng thái chế độ thủ công

```mermaid
stateDiagram
  direction TB
  [*] --> kDeviceStateUnknown
  kDeviceStateUnknown --> kDeviceStateStarting:初始化
  kDeviceStateStarting --> kDeviceStateWifiConfiguring:配置WiFi
  kDeviceStateStarting --> kDeviceStateActivating:激活设备
  kDeviceStateActivating --> kDeviceStateUpgrading:检测到新版本
  kDeviceStateActivating --> kDeviceStateIdle:激活完成
  kDeviceStateIdle --> kDeviceStateConnecting:开始连接
  kDeviceStateConnecting --> kDeviceStateIdle:连接失败
  kDeviceStateConnecting --> kDeviceStateListening:连接成功
  kDeviceStateIdle --> kDeviceStateListening:开始监听
  kDeviceStateListening --> kDeviceStateIdle:停止监听
  kDeviceStateIdle --> kDeviceStateSpeaking:开始说话
  kDeviceStateSpeaking --> kDeviceStateIdle:结束说话
```

---

## 7. Xử lý lỗi

1. **Kết nối thất bại**  
   - Nếu `Connect(url)` trả về thất bại hoặc timeout khi chờ server "hello" message, kích hoạt `on_network_error_()` callback. Thiết bị sẽ hiển thị "không thể kết nối đến service" hoặc thông báo lỗi tương tự.

2. **Server ngắt kết nối**  
   - Nếu WebSocket bị ngắt kết nối bất thường, callback `OnDisconnected()`:  
     - Thiết bị callback `on_audio_channel_closed_()`  
     - Chuyển sang Idle hoặc logic retry khác.

---

## 8. Các lưu ý khác

1. **Authentication**  
   - Thiết bị cung cấp authentication thông qua thiết lập `Authorization: Bearer <token>`, server cần verify xem có hợp lệ không.  
   - Nếu token hết hạn hoặc không hợp lệ, server có thể từ chối handshake hoặc ngắt kết nối sau đó.

2. **Session control**  
   - Một số tin nhắn trong code chứa `session_id`, dùng để phân biệt các cuộc trò chuyện hoặc thao tác độc lập. Server có thể xử lý tách biệt các session khác nhau theo nhu cầu.

3. **Audio payload**  
   - Code mặc định sử dụng định dạng Opus, và thiết lập `sample_rate = 16000`, mono channel. Frame duration được điều khiển bởi `OPUS_FRAME_DURATION_MS`, thường là 60ms. Có thể điều chỉnh phù hợp theo bandwidth hoặc performance. Để có hiệu quả music playback tốt hơn, server downlink audio có thể sử dụng sample rate 24000.

4. **Cấu hình phiên bản giao thức**  
   - Cấu hình phiên bản binary protocol (1, 2 hoặc 3) thông qua trường `version` trong settings
   - Phiên bản 1: Gửi trực tiếp dữ liệu Opus
   - Phiên bản 2: Sử dụng binary protocol có timestamp, phù hợp cho server AEC
   - Phiên bản 3: Sử dụng binary protocol đơn giản

5. **Khuyến nghị sử dụng MCP protocol cho IoT control**  
   - Device capability discovery, state sync, control commands giữa thiết bị và server, khuyến nghị tất cả đều thực hiện thông qua MCP protocol (type: "mcp"). Phương án type: "iot" cũ đã bị deprecated.
   - MCP protocol có thể truyền trên WebSocket, MQTT và nhiều underlying protocol khác, có khả năng mở rộng và chuẩn hóa tốt hơn.
   - Chi tiết cách sử dụng xem [MCP Protocol Documentation](./mcp-protocol.md) và [MCP IoT Control Usage](./mcp-usage.md).

6. **JSON lỗi hoặc exception**  
   - Khi JSON thiếu các trường cần thiết, ví dụ `{"type": ...}`, thiết bị sẽ ghi error log (`ESP_LOGE(TAG, "Missing message type, data: %s", data);`), không thực hiện bất kỳ business logic nào.

---

## 9. Ví dụ tin nhắn

Dưới đây là ví dụ tin nhắn hai chiều điển hình (quy trình đơn giản hóa):

1. **Thiết bị → Server** (handshake)
   ```json
   {
     "type": "hello",
     "version": 1,
     "features": {
       "mcp": true
     },
     "transport": "websocket",
     "audio_params": {
       "format": "opus",
       "sample_rate": 16000,
       "channels": 1,
       "frame_duration": 60
     }
   }
   ```

2. **Server → Thiết bị** (handshake response)
   ```json
   {
     "type": "hello",
     "transport": "websocket",
     "session_id": "xxx",
     "audio_params": {
       "format": "opus",
       "sample_rate": 16000
     }
   }
   ```

3. **Thiết bị → Server** (bắt đầu listen)
   ```json
   {
     "session_id": "xxx",
     "type": "listen",
     "state": "start",
     "mode": "auto"
   }
   ```
   Đồng thời thiết bị bắt đầu gửi binary frame (Opus data).

4. **Server → Thiết bị** (kết quả ASR)
   ```json
   {
     "session_id": "xxx",
     "type": "stt",
     "text": "用户说的话"
   }
   ```

5. **Server → Thiết bị** (TTS bắt đầu)
   ```json
   {
     "session_id": "xxx",
     "type": "tts",
     "state": "start"
   }
   ```
   Sau đó server gửi binary audio frame cho thiết bị playback.

6. **Server → Thiết bị** (TTS kết thúc)
   ```json
   {
     "session_id": "xxx",
     "type": "tts",
     "state": "stop"
   }
   ```
   Thiết bị dừng playback audio, nếu không có lệnh thêm, thì quay về trạng thái idle.

---

## 10. Tổng kết

Giao thức này thông qua việc truyền JSON text và binary audio frame ở lớp trên WebSocket, hoàn thành các chức năng bao gồm audio stream upload, TTS audio playback, speech recognition và state management, MCP command delivery, v.v. Các đặc điểm cốt lõi:

- **Giai đoạn handshake**: Gửi `"type":"hello"`, chờ server trả về.  
- **Audio channel**: Sử dụng binary frame Opus encoding để truyền audio stream hai chiều, hỗ trợ nhiều phiên bản giao thức.  
- **JSON message**: Sử dụng `"type"` làm trường cốt lõi để identify các business logic khác nhau, bao gồm TTS, STT, MCP, WakeWord, System, Custom, v.v.  
- **Khả năng mở rộng**: Có thể thêm trường vào JSON message theo nhu cầu thực tế, hoặc thực hiện authentication bổ sung trong headers.

Server và thiết bị cần thỏa thuận trước về ý nghĩa các trường của từng loại tin nhắn, logic thời gian và quy tắc xử lý lỗi, mới có thể đảm bảo giao tiếp suôn sẻ. Thông tin trên có thể dùng làm tài liệu cơ bản, thuận tiện cho việc integration, development hoặc mở rộng sau này.
