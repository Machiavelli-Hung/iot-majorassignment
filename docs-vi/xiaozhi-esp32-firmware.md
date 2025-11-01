# Xiaozhi ESP32 Firmware - Tài liệu kỹ thuật

## 1. Mục tiêu
Firmware ESP32 cho thiết bị Xiaozhi, xử lý audio, giao tiếp với server và điều khiển thiết bị IoT thông qua giao thức MCP.

## 2. Cấu trúc chính

### 2.1. Các file quan trọng
- `main/main.cc`: Entry point của ứng dụng
- `main/application.h/cc`: Logic chính của ứng dụng
- `main/audio/`: Xử lý audio (ASR, TTS, VAD)
- `main/protocols/`: Giao tiếp với server (WebSocket, MQTT)
- `main/mcp_server.h/cc`: Server MCP cho điều khiển IoT
- `main/display/`: Hiển thị thông tin
- `main/boards/`: Cấu hình cho các board khác nhau

### 2.2. Các thư viện chính sử dụng
- **ESP-IDF**: Framework chính
- **Opus**: Mã hóa/giải mã audio
- **LVGL**: Giao diện hiển thị
- **FreeRTOS**: Hệ điều hành real-time
- **cJSON**: Xử lý JSON

## 3. Cách hoạt động

### 3.1. Luồng xử lý audio (Input → Output)
```
Microphone → AudioCodec → AudioProcessor → OpusEncoder → WebSocket → Server
Server → WebSocket → OpusDecoder → AudioCodec → Speaker
```

### 3.2. Các task chính
1. **AudioInputTask**: Đọc audio từ microphone
2. **AudioOutputTask**: Phát audio ra speaker  
3. **OpusCodecTask**: Mã hóa/giải mã Opus
4. **MainEventLoop**: Xử lý sự kiện chính

## 4. Các hàm/API quan trọng

### 4.1. Application Class
```cpp
class Application {
    void Start();                    // Khởi động ứng dụng
    void MainEventLoop();           // Vòng lặp sự kiện chính
    void SetDeviceState(DeviceState state);  // Đặt trạng thái thiết bị
    void StartListening();          // Bắt đầu nghe
    void StopListening();           // Dừng nghe
    void SendMcpMessage(const std::string& payload);  // Gửi MCP message
};
```

### 4.2. AudioService Class
```cpp
class AudioService {
    void Initialize(AudioCodec* codec);     // Khởi tạo audio service
    void Start();                          // Bắt đầu xử lý audio
    void Stop();                           // Dừng xử lý audio
    bool PushPacketToDecodeQueue(...);     // Thêm packet vào decode queue
    std::unique_ptr<AudioStreamPacket> PopPacketFromSendQueue();  // Lấy packet để gửi
};
```

### 4.3. MCP Server
```cpp
class McpServer {
    void AddTool(const std::string& name, ...);  // Thêm tool MCP
    void ParseMessage(const cJSON* json);        // Xử lý MCP message
    void ReplyResult(int id, const std::string& result);  // Trả lời kết quả
};
```

## 5. Cấu hình và tùy chỉnh

### 5.1. Cấu hình audio
- **Sample Rate**: 16kHz (mặc định)
- **Frame Duration**: 60ms
- **Codec**: Opus
- **VAD**: SileroVAD hoặc ESP-SR

### 5.2. Cấu hình giao tiếp
- **WebSocket**: Giao thức chính
- **MQTT+UDP**: Giao thức thay thế
- **MCP**: Điều khiển thiết bị IoT

### 5.3. Cấu hình hiển thị
- **OLED**: SSD1306, SH1106
- **LCD**: ST7789, ILI9341
- **LVGL**: Giao diện đồ họa

## 6. Ghi chú đặc biệt

### 6.1. Lỗi thường gặp
- **Audio buffer overflow**: Tăng kích thước buffer
- **WebSocket disconnect**: Kiểm tra kết nối mạng
- **MCP tool not found**: Kiểm tra tool registration

### 6.2. Cách khắc phục
- **Restart device**: Khởi động lại thiết bị
- **Check network**: Kiểm tra kết nối WiFi
- **Update firmware**: Cập nhật firmware mới nhất

### 6.3. Trick tối ưu
- **Use Opus**: Giảm băng thông audio
- **Enable AEC**: Giảm tiếng vang
- **Optimize VAD**: Cải thiện phát hiện giọng nói

## 7. Ví dụ sử dụng

### 7.1. Thêm MCP tool mới
```cpp
void InitializeTools() {
    auto& mcp_server = McpServer::GetInstance();
    
    // Thêm tool điều khiển đèn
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
            return "Đã đặt màu đèn thành RGB(" + std::to_string(r) + "," + std::to_string(g) + "," + std::to_string(b) + ")";
        }
    );
}
```

### 7.2. Xử lý audio custom
```cpp
void CustomAudioProcessing() {
    // Lấy audio service
    auto& audio_service = Application::GetInstance().GetAudioService();
    
    // Đọc audio data
    std::vector<int16_t> audio_data;
    if (audio_service.ReadAudioData(audio_data, 16000, 960)) {
        // Xử lý audio data
        ProcessAudioData(audio_data);
    }
}
```

## 8. Change Log
- [2025-01-15] Tạo tài liệu firmware ESP32
- [2025-01-15] Thêm ví dụ MCP tool
- [2025-01-15] Cập nhật cấu hình audio
