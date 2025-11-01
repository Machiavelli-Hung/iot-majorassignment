# Tài liệu giao thức giao tiếp MQTT + UDP hỗn hợp

Tài liệu giao thức giao tiếp MQTT + UDP hỗn hợp dựa trên việc tổng hợp từ code thực tế, mô tả cách thiết bị và server tương tác thông qua MQTT để truyền tin nhắn điều khiển, thông qua UDP để truyền dữ liệu audio.

---

## 1. Tổng quan giao thức

Giao thức này sử dụng phương thức truyền hỗn hợp:
- **MQTT**: Dùng cho tin nhắn điều khiển, đồng bộ trạng thái, trao đổi dữ liệu JSON
- **UDP**: Dùng cho truyền dữ liệu audio thời gian thực, hỗ trợ mã hóa

### 1.1 Đặc điểm giao thức

- **Thiết kế kênh kép**: Tách biệt điều khiển và dữ liệu, đảm bảo tính thời gian thực
- **Truyền mã hóa**: Dữ liệu audio UDP sử dụng mã hóa AES-CTR
- **Bảo vệ sequence number**: Ngăn chặn replay và thứ tự dữ liệu
- **Tự động kết nối lại**: Tự động kết nối lại khi MQTT bị ngắt kết nối

---

## 2. Tổng quan quy trình

```mermaid
sequenceDiagram
    participant Device as ESP32 设备
    participant MQTT as MQTT 服务器
    participant UDP as UDP 服务器

    Note over Device, UDP: 1. 建立 MQTT 连接
    Device->>MQTT: MQTT Connect
    MQTT->>Device: Connected

    Note over Device, UDP: 2. 请求音频通道
    Device->>MQTT: Hello Message (type: "hello", transport: "udp")
    MQTT->>Device: Hello Response (UDP 连接信息 + 加密密钥)

    Note over Device, UDP: 3. 建立 UDP 连接
    Device->>UDP: UDP Connect
    UDP->>Device: Connected

    Note over Device, UDP: 4. 音频数据传输
    loop 音频流传输
        Device->>UDP: 加密音频数据 (Opus)
        UDP->>Device: 加密音频数据 (Opus)
    end

    Note over Device, UDP: 5. 控制消息交换
    par 控制消息
        Device->>MQTT: Listen/TTS/MCP 消息
        MQTT->>Device: STT/TTS/MCP 响应
    end

    Note over Device, UDP: 6. 关闭连接
    Device->>MQTT: Goodbye Message
    Device->>UDP: Disconnect
```

---

## 3. Kênh điều khiển MQTT

### 3.1 Thiết lập kết nối

Thiết bị kết nối đến server thông qua MQTT, các tham số kết nối bao gồm:
- **Endpoint**: Địa chỉ và cổng MQTT server
- **Client ID**: Định danh duy nhất của thiết bị
- **Username/Password**: Thông tin xác thực
- **Keep Alive**: Khoảng cách heartbeat (mặc định 240 giây)

### 3.2 Trao đổi tin nhắn Hello

#### 3.2.1 Thiết bị gửi Hello

```json
{
  "type": "hello",
  "version": 3,
  "transport": "udp",
  "features": {
    "mcp": true
  },
  "audio_params": {
    "format": "opus",
    "sample_rate": 16000,
    "channels": 1,
    "frame_duration": 60
  }
}
```

#### 3.2.2 Server phản hồi Hello

```json
{
  "type": "hello",
  "transport": "udp",
  "session_id": "xxx",
  "audio_params": {
    "format": "opus",
    "sample_rate": 24000,
    "channels": 1,
    "frame_duration": 60
  },
  "udp": {
    "server": "192.168.1.100",
    "port": 8888,
    "key": "0123456789ABCDEF0123456789ABCDEF",
    "nonce": "0123456789ABCDEF0123456789ABCDEF"
  }
}
```

**Mô tả các trường:**
- `udp.server`: Địa chỉ UDP server
- `udp.port`: Cổng UDP server
- `udp.key`: Khóa mã hóa AES (chuỗi hex)
- `udp.nonce`: Số ngẫu nhiên mã hóa AES (chuỗi hex)

### 3.3 Các loại tin nhắn JSON

#### 3.3.1 Thiết bị → Server

1. **Tin nhắn Listen**
   ```json
   {
     "session_id": "xxx",
     "type": "listen",
     "state": "start",
     "mode": "manual"
   }
   ```

2. **Tin nhắn Abort**
   ```json
   {
     "session_id": "xxx",
     "type": "abort",
     "reason": "wake_word_detected"
   }
   ```

3. **Tin nhắn MCP**
   ```json
   {
     "session_id": "xxx",
     "type": "mcp",
     "payload": {
       "jsonrpc": "2.0",
       "id": 1,
       "result": {...}
     }
   }
   ```

4. **Tin nhắn Goodbye**
   ```json
   {
     "session_id": "xxx",
     "type": "goodbye"
   }
   ```

#### 3.3.2 Server → Thiết bị

Các loại tin nhắn được hỗ trợ nhất quán với giao thức WebSocket, bao gồm:
- **STT**: Kết quả nhận dạng giọng nói
- **TTS**: Điều khiển tổng hợp giọng nói
- **LLM**: Điều khiển biểu cảm cảm xúc
- **MCP**: Điều khiển IoT
- **System**: Điều khiển hệ thống
- **Custom**: Tin nhắn tùy chỉnh (tùy chọn)

---

## 4. Kênh audio UDP

### 4.1 Thiết lập kết nối

Sau khi thiết bị nhận được phản hồi MQTT Hello, sử dụng thông tin kết nối UDP trong đó để thiết lập kênh audio:
1. Parse địa chỉ và cổng UDP server
2. Parse khóa mã hóa và số ngẫu nhiên
3. Khởi tạo context mã hóa AES-CTR
4. Thiết lập kết nối UDP

### 4.2 Định dạng dữ liệu audio

#### 4.2.1 Cấu trúc gói audio mã hóa

```
|type 1byte|flags 1byte|payload_len 2bytes|ssrc 4bytes|timestamp 4bytes|sequence 4bytes|
|payload payload_len bytes|
```

**Mô tả các trường:**
- `type`: Loại gói dữ liệu, cố định là 0x01
- `flags`: Cờ hiệu, hiện tại chưa sử dụng
- `payload_len`: Độ dài payload (network byte order)
- `ssrc`: Định danh nguồn đồng bộ
- `timestamp`: Timestamp (network byte order)
- `sequence`: Số thứ tự (network byte order)
- `payload`: Dữ liệu audio Opus đã mã hóa

#### 4.2.2 Thuật toán mã hóa

Sử dụng mã hóa **AES-CTR**:
- **Khóa**: 128 bit, do server cung cấp
- **Số ngẫu nhiên**: 128 bit, do server cung cấp
- **Bộ đếm**: Chứa thông tin timestamp và sequence number

### 4.3 Quản lý sequence number

- **Phía gửi**: `local_sequence_` tăng đơn điệu
- **Phía nhận**: `remote_sequence_` kiểm tra tính liên tục
- **Chống replay**: Từ chối các gói dữ liệu có sequence number nhỏ hơn giá trị mong đợi
- **Xử lý lỗi**: Cho phép nhảy sequence number nhẹ, ghi lại cảnh báo

### 4.4 Xử lý lỗi

1. **Giải mã thất bại**: Ghi lỗi, loại bỏ gói dữ liệu
2. **Sequence number bất thường**: Ghi cảnh báo, nhưng vẫn xử lý gói dữ liệu
3. **Định dạng gói dữ liệu sai**: Ghi lỗi, loại bỏ gói dữ liệu

---

## 5. Quản lý trạng thái

### 5.1 Trạng thái kết nối

```mermaid
stateDiagram
    direction TB
    [*] --> Disconnected
    Disconnected --> MqttConnecting: StartMqttClient()
    MqttConnecting --> MqttConnected: MQTT Connected
    MqttConnecting --> Disconnected: Connect Failed
    MqttConnected --> RequestingChannel: OpenAudioChannel()
    RequestingChannel --> ChannelOpened: Hello Exchange Success
    RequestingChannel --> MqttConnected: Hello Timeout/Failed
    ChannelOpened --> UdpConnected: UDP Connect Success
    UdpConnected --> AudioStreaming: Start Audio Transfer
    AudioStreaming --> UdpConnected: Stop Audio Transfer
    UdpConnected --> ChannelOpened: UDP Disconnect
    ChannelOpened --> MqttConnected: CloseAudioChannel()
    MqttConnected --> Disconnected: MQTT Disconnect
```

### 5.2 Kiểm tra trạng thái

Thiết bị kiểm tra xem kênh audio có khả dụng không thông qua các điều kiện sau:
```cpp
bool IsAudioChannelOpened() const {
    return udp_ != nullptr && !error_occurred_ && !IsTimeout();
}
```

---

## 6. Tham số cấu hình

### 6.1 Cấu hình MQTT

Các mục cấu hình đọc từ settings:
- `endpoint`: Địa chỉ MQTT server
- `client_id`: Định danh client
- `username`: Tên người dùng
- `password`: Mật khẩu
- `keepalive`: Khoảng cách heartbeat (mặc định 240 giây)
- `publish_topic`: Chủ đề publish

### 6.2 Tham số audio

- **Định dạng**: Opus
- **Sample rate**: 16000 Hz (thiết bị) / 24000 Hz (server)
- **Số kênh**: 1 (mono)
- **Thời lượng frame**: 60ms

---

## 7. Xử lý lỗi và kết nối lại

### 7.1 Cơ chế kết nối lại MQTT

- Tự động thử lại khi kết nối thất bại
- Hỗ trợ báo cáo lỗi điều khiển
- Kích hoạt quy trình dọn dẹp khi ngắt kết nối

### 7.2 Quản lý kết nối UDP

- Không tự động thử lại khi kết nối thất bại
- Phụ thuộc vào kênh MQTT để thương lượng lại
- Hỗ trợ truy vấn trạng thái kết nối

### 7.3 Xử lý timeout

Lớp cơ sở `Protocol` cung cấp phát hiện timeout:
- Thời gian timeout mặc định: 120 giây
- Tính toán dựa trên thời gian nhận cuối cùng
- Tự động đánh dấu không khả dụng khi timeout

---

## 8. Cân nhắc bảo mật

### 8.1 Mã hóa truyền tải

- **MQTT**: Hỗ trợ mã hóa TLS/SSL (cổng 8883)
- **UDP**: Sử dụng mã hóa AES-CTR cho dữ liệu audio

### 8.2 Cơ chế xác thực

- **MQTT**: Xác thực username/password
- **UDP**: Phân phối khóa thông qua kênh MQTT

### 8.3 Chống tấn công replay

- Sequence number tăng đơn điệu
- Từ chối gói dữ liệu hết hạn
- Xác minh timestamp

---

## 9. Tối ưu hóa hiệu suất

### 9.1 Kiểm soát đồng thời

Sử dụng mutex để bảo vệ kết nối UDP:
```cpp
std::lock_guard<std::mutex> lock(channel_mutex_);
```

### 9.2 Quản lý bộ nhớ

- Tạo/hủy đối tượng mạng động
- Quản lý gói dữ liệu audio bằng smart pointer
- Giải phóng context mã hóa kịp thời

### 9.3 Tối ưu hóa mạng

- Tái sử dụng kết nối UDP
- Tối ưu hóa kích thước gói dữ liệu
- Kiểm tra tính liên tục sequence number

---

## 10. So sánh với giao thức WebSocket

| Tính năng | MQTT + UDP | WebSocket |
|------|------------|-----------|
| Kênh điều khiển | MQTT | WebSocket |
| Kênh audio | UDP (mã hóa) | WebSocket (nhị phân) |
| Tính thời gian thực | Cao (UDP) | Trung bình |
| Độ tin cậy | Trung bình | Cao |
| Độ phức tạp | Cao | Thấp |
| Mã hóa | AES-CTR | TLS |
| Thân thiện với firewall | Thấp | Cao |

---

## 11. Khuyến nghị triển khai

### 11.1 Môi trường mạng

- Đảm bảo cổng UDP có thể truy cập
- Cấu hình quy tắc firewall
- Cân nhắc NAT traversal

### 11.2 Cấu hình server

- Cấu hình MQTT Broker
- Triển khai UDP server
- Hệ thống quản lý khóa

### 11.3 Chỉ số giám sát

- Tỷ lệ thành công kết nối
- Độ trễ truyền audio
- Tỷ lệ mất gói dữ liệu
- Tỷ lệ thất bại giải mã

---

## 12. Tổng kết

Giao thức hỗn hợp MQTT + UDP thực hiện giao tiếp audio/video hiệu quả thông qua thiết kế sau:

- **Kiến trúc tách biệt**: Tách biệt kênh điều khiển và dữ liệu, mỗi kênh có chức năng riêng
- **Bảo vệ mã hóa**: AES-CTR đảm bảo truyền dữ liệu audio an toàn
- **Quản lý sequence**: Ngăn chặn tấn công replay và thứ tự dữ liệu
- **Tự động phục hồi**: Hỗ trợ kết nối lại tự động sau khi ngắt kết nối
- **Tối ưu hóa hiệu suất**: Truyền UDP đảm bảo tính thời gian thực của dữ liệu audio

Giao thức này phù hợp với các tình huống tương tác giọng nói có yêu cầu cao về tính thời gian thực, nhưng cần cân nhắc giữa độ phức tạp mạng và hiệu suất truyền tải.
