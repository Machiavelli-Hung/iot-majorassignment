# Tài liệu Xiaozhi ESP32 Voice Chat System

## 📚 Tổng quan tài liệu

Đây là bộ tài liệu tiếng Việt đầy đủ cho hệ thống Xiaozhi ESP32 Voice Chat, được tạo theo quy tắc đọc và ghi tài liệu trong `quytacdocvaghi.txt`.

## 🗂️ Cấu trúc tài liệu

### 1. [Tổng quan hệ thống](tong-quan-he-thong.md)
- **Mục tiêu**: Hiểu tổng quan về hệ thống Xiaozhi
- **Nội dung**: Kiến trúc, luồng xử lý, các module chính
- **Đối tượng**: Người mới bắt đầu, kiến trúc sư hệ thống

### 2. [Xiaozhi ESP32 Firmware](xiaozhi-esp32-firmware.md)
- **Mục tiêu**: Hiểu firmware ESP32 và cách hoạt động
- **Nội dung**: Cấu trúc code, API chính, cấu hình
- **Đối tượng**: Developer firmware, embedded engineer

### 3. [Xiaozhi Server Backend](xiaozhi-server-backend.md)
- **Mục tiêu**: Hiểu backend server và các service
- **Nội dung**: Python server, Java API, Vue.js web, mobile app
- **Đối tượng**: Backend developer, full-stack developer

### 4. [MCP Protocol - Điều khiển IoT](mcp-protocol-iot-control.md)
- **Mục tiêu**: Hiểu giao thức MCP và cách điều khiển IoT
- **Nội dung**: MCP protocol, tool registration, function calls
- **Đối tượng**: IoT developer, system integrator

### 5. [Audio Processing Pipeline](audio-processing-pipeline.md)
- **Mục tiêu**: Hiểu pipeline xử lý audio
- **Nội dung**: VAD, ASR, TTS, audio codec, wake word
- **Đối tượng**: Audio engineer, AI developer

### 6. [Hướng dẫn Triển khai](deployment-guide.md)
- **Mục tiêu**: Triển khai hệ thống từ A-Z
- **Nội dung**: Cài đặt, cấu hình, deployment, monitoring
- **Đối tượng**: DevOps engineer, system administrator

## 🎯 Cách sử dụng tài liệu

### Cho người mới bắt đầu
1. Đọc [Tổng quan hệ thống](tong-quan-he-thong.md) trước
2. Chọn module quan tâm (firmware hoặc backend)
3. Tham khảo [Hướng dẫn Triển khai](deployment-guide.md) để thực hành

### Cho developer
1. Đọc tài liệu module bạn đang phát triển
2. Tham khảo [Audio Processing Pipeline](audio-processing-pipeline.md) nếu làm việc với audio
3. Tham khảo [MCP Protocol](mcp-protocol-iot-control.md) nếu làm việc với IoT

### Cho system administrator
1. Đọc [Hướng dẫn Triển khai](deployment-guide.md)
2. Tham khảo [Tổng quan hệ thống](tong-quan-he-thong.md) để hiểu kiến trúc
3. Sử dụng monitoring và maintenance guide

## 📋 Quy tắc đọc tài liệu

Theo quy tắc trong `quytacdocvaghi.txt`:

### 🧭 Đọc theo lớp thông tin
- **Tổng quan** → Nắm mục đích và ngữ cảnh
- **Cấu trúc** → Hiểu thành phần chính  
- **Chi tiết** → Chỉ đọc phần liên quan đến việc bạn muốn làm

### 📎 Gạch đầu dòng ý chính
- **Mục đích**: Mô tả ngắn gọn
- **Input/Output chính**: Dữ liệu đầu vào/ra
- **Cấu trúc file/module**: Các file quan trọng
- **Các biến & hàm quan trọng**: API chính

### 🟡 Đánh dấu theo màu
- **🟡 Màu vàng** → Khái niệm/định nghĩa quan trọng
- **🟩 Màu xanh** → Phần bạn cần áp dụng
- **🟥 Màu đỏ** → Phần chưa hiểu/cần kiểm chứng

## 🔧 Công cụ hỗ trợ

### Code Examples
Mỗi tài liệu đều có ví dụ code thực tế:
```cpp
// Ví dụ ESP32
void InitializeTools() {
    auto& mcp_server = McpServer::GetInstance();
    // ... code here
}
```

```python
# Ví dụ Python
class ConnectionHandler:
    async def handle_connection(self, ws):
        # ... code here
```

### Configuration Examples
```yaml
# Docker Compose
version: '3.8'
services:
  xiaozhi-server:
    build: ./main/xiaozhi-server
    ports:
      - "8000:8000"
```

## 📝 Ghi chú đặc biệt

### ⚠️ Lỗi thường gặp
- **Audio buffer overflow**: Tăng kích thước buffer
- **WebSocket disconnect**: Kiểm tra kết nối mạng
- **Database connection lost**: Kiểm tra MySQL connection pool

### 🛠️ Cách khắc phục
- **Restart services**: Khởi động lại các service
- **Check logs**: Kiểm tra log để tìm nguyên nhân
- **Update dependencies**: Cập nhật các thư viện

### 💡 Trick tối ưu
- **Use Docker**: Sử dụng Docker để dễ quản lý
- **Enable SSL**: Sử dụng HTTPS cho production
- **Setup monitoring**: Cài đặt monitoring system

## 📅 Change Log

- [2025-01-15] Tạo bộ tài liệu tiếng Việt đầy đủ
- [2025-01-15] Phân tích toàn bộ codebase theo quy tắc
- [2025-01-15] Tạo 6 tài liệu chính với ví dụ thực tế
- [2025-01-15] Cập nhật cấu trúc và hướng dẫn sử dụng

## 🤝 Đóng góp

Nếu bạn muốn đóng góp vào tài liệu:
1. Đọc quy tắc trong `quytacdocvaghi.txt`
2. Tạo tài liệu theo cấu trúc đã định
3. Thêm ví dụ code thực tế
4. Cập nhật Change Log

## 📞 Liên hệ

- **GitHub**: [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
- **Server**: [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
- **Documentation**: [docs-vi/](docs-vi/)
