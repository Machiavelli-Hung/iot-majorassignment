# Tổng quan hệ thống Xiaozhi ESP32 Voice Chat

## 1. Mục tiêu
Hệ thống Xiaozhi là một nền tảng AI trò chuyện bằng giọng nói dựa trên ESP32, cho phép người dùng tương tác với AI thông qua giọng nói và điều khiển các thiết bị IoT thông qua giao thức MCP (Model Context Protocol).

## 2. Cấu trúc chính

### 2.1. Thành phần hệ thống
- **xiaozhi-esp32**: Firmware cho thiết bị ESP32 (client)
- **xiaozhi-esp32-server**: Backend server (Python + Java + Vue)

### 2.2. Kiến trúc tổng thể
```
ESP32 Device (Client) ←→ xiaozhi-server (Python) ←→ manager-api (Java)
                                    ↓
                            manager-web (Vue.js)
                                    ↓
                            manager-mobile (uni-app)
```

## 3. Cách hoạt động

### 3.1. Luồng xử lý chính
1. **Thu âm**: ESP32 thu âm từ microphone
2. **Gửi dữ liệu**: Audio được mã hóa Opus và gửi qua WebSocket
3. **Xử lý AI**: Server xử lý ASR → LLM → TTS
4. **Phát âm**: Audio phản hồi được gửi về ESP32
5. **Điều khiển**: Thông qua MCP protocol điều khiển thiết bị IoT

### 3.2. Các giao thức chính
- **WebSocket**: Giao tiếp real-time giữa ESP32 và server
- **MQTT + UDP**: Giao thức thay thế cho WebSocket
- **MCP**: Giao thức điều khiển thiết bị IoT
- **HTTP REST**: API quản lý và cấu hình

## 4. Các module quan trọng

### 4.1. ESP32 Firmware (xiaozhi-esp32)
- **AudioService**: Xử lý audio input/output
- **Application**: Logic chính của ứng dụng
- **Protocol**: Giao tiếp với server
- **MCP Server**: Điều khiển thiết bị IoT
- **Display**: Hiển thị thông tin

### 4.2. Backend Server (xiaozhi-esp32-server)
- **xiaozhi-server**: Core AI engine (Python)
- **manager-api**: Quản lý và cấu hình (Java Spring Boot)
- **manager-web**: Giao diện web (Vue.js)
- **manager-mobile**: Ứng dụng mobile (uni-app)

## 5. Tính năng chính

### 5.1. Tính năng đã triển khai
- ✅ Nhận diện giọng nói (ASR)
- ✅ Xử lý ngôn ngữ tự nhiên (LLM)
- ✅ Tổng hợp giọng nói (TTS)
- ✅ Phát hiện hoạt động giọng nói (VAD)
- ✅ Nhận diện người nói (Voiceprint)
- ✅ Điều khiển thiết bị IoT qua MCP
- ✅ Hiển thị OLED/LCD
- ✅ Quản lý thiết bị qua web interface

### 5.2. Tính năng đang phát triển
- 🚧 Cải thiện hiệu suất
- 🚧 Thêm nhiều model AI
- 🚧 Tối ưu hóa băng thông

## 6. Ghi chú đặc biệt

### 6.1. Yêu cầu phần cứng
- ESP32-S3 hoặc tương đương
- Microphone và speaker
- Màn hình OLED/LCD (tùy chọn)
- Kết nối WiFi

### 6.2. Yêu cầu phần mềm
- ESP-IDF 5.4+
- Python 3.8+
- Java 17+
- Node.js 16+

## 7. Change Log
- [2025-01-15] Tạo tài liệu tổng quan hệ thống
- [2025-01-15] Phân tích kiến trúc và luồng xử lý
