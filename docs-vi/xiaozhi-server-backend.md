# Xiaozhi Server Backend - Tài liệu kỹ thuật

## 1. Mục tiêu
Backend server xử lý AI cho hệ thống Xiaozhi, bao gồm xử lý audio, tương tác với LLM, và quản lý thiết bị IoT.

## 2. Cấu trúc chính

### 2.1. Các module chính
- **xiaozhi-server**: Core AI engine (Python)
- **manager-api**: API quản lý (Java Spring Boot)
- **manager-web**: Giao diện web (Vue.js)
- **manager-mobile**: Ứng dụng mobile (uni-app)

### 2.2. Các thư viện chính sử dụng
- **Python**: FastAPI, asyncio, websockets
- **Java**: Spring Boot, MyBatis Plus, Redis
- **Vue.js**: Vue 3, Element Plus, Axios
- **uni-app**: Vue 3, uni-ui

## 3. Cách hoạt động

### 3.1. Luồng xử lý chính (ESP32 → Server → ESP32)
```
ESP32 Audio → WebSocket → VAD → ASR → LLM → TTS → WebSocket → ESP32
```

### 3.2. Kiến trúc microservices
```
xiaozhi-server (Port 8000) ←→ manager-api (Port 8002)
         ↓                           ↓
manager-web (Port 8001)      manager-mobile
```

## 4. Các hàm/API quan trọng

### 4.1. ConnectionHandler (Python)
```python
class ConnectionHandler:
    async def handle_connection(self, ws):           # Xử lý kết nối WebSocket
    async def _route_message(self, message):        # Định tuyến message
    def chat(self, query, depth=0):                 # Xử lý chat với LLM
    async def _process_mqtt_audio_message(self, message):  # Xử lý audio từ MQTT
```

### 4.2. WebSocketServer (Python)
```python
class WebSocketServer:
    async def start(self):                          # Khởi động WebSocket server
    async def _handle_connection(self, websocket):  # Xử lý kết nối mới
    async def update_config(self):                  # Cập nhật cấu hình
```

### 4.3. DeviceController (Java)
```java
@RestController
@RequestMapping("/device")
public class DeviceController {
    @PostMapping("/bind/{agentId}/{deviceCode}")    // Bind thiết bị
    @GetMapping("/bind/{agentId}")                  // Lấy danh sách thiết bị
    @PostMapping("/commands/{deviceId}")            // Gửi lệnh đến thiết bị
    @PostMapping("/register")                       // Đăng ký thiết bị mới
}
```

## 5. Cấu hình và tùy chỉnh

### 5.1. Cấu hình AI providers
```python
# ASR (Automatic Speech Recognition)
"ASR": {
    "FunASR": {"type": "local", "model_path": "/path/to/model"},
    "AliyunASR": {"type": "api", "app_key": "xxx", "app_secret": "xxx"}
}

# LLM (Large Language Model)  
"LLM": {
    "ChatGLM": {"type": "api", "api_key": "xxx", "base_url": "xxx"},
    "Qwen": {"type": "api", "api_key": "xxx", "base_url": "xxx"}
}

# TTS (Text-to-Speech)
"TTS": {
    "EdgeTTS": {"type": "api", "voice": "zh-CN-XiaoxiaoNeural"},
    "AliyunTTS": {"type": "api", "app_key": "xxx", "app_secret": "xxx"}
}
```

### 5.2. Cấu hình database
```yaml
# application.yml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/xiaozhi
    username: root
    password: password
  redis:
    host: localhost
    port: 6379
```

### 5.3. Cấu hình WebSocket
```python
# websocket_server.py
server_config = {
    "ip": "0.0.0.0",
    "port": 8000,
    "max_connections": 1000
}
```

## 6. Ghi chú đặc biệt

### 6.1. Lỗi thường gặp
- **WebSocket connection failed**: Kiểm tra firewall và port
- **ASR timeout**: Tăng timeout hoặc kiểm tra model
- **LLM rate limit**: Giảm tần suất request hoặc upgrade plan
- **Database connection lost**: Kiểm tra MySQL connection pool

### 6.2. Cách khắc phục
- **Restart services**: Khởi động lại các service
- **Check logs**: Kiểm tra log để tìm nguyên nhân
- **Update dependencies**: Cập nhật các thư viện
- **Scale horizontally**: Thêm instance để tăng performance

### 6.3. Trick tối ưu
- **Use connection pooling**: Tối ưu database connection
- **Enable caching**: Sử dụng Redis cache
- **Async processing**: Xử lý bất đồng bộ
- **Load balancing**: Cân bằng tải cho multiple instances

## 7. Ví dụ sử dụng

### 7.1. Thêm AI provider mới
```python
# core/providers/asr/custom_asr.py
class CustomASRProvider(ASRProviderBase):
    def __init__(self, config):
        self.config = config
        
    async def receive_audio(self, conn, audio_data, have_voice):
        # Xử lý audio data
        if have_voice:
            text = await self.recognize(audio_data)
            if text:
                await self.send_text(conn, text)
```

### 7.2. Thêm API endpoint mới
```java
// DeviceController.java
@PostMapping("/custom-action/{deviceId}")
@Operation(summary = "Thực hiện hành động tùy chỉnh")
public Result<String> customAction(@PathVariable String deviceId, 
                                  @RequestBody CustomActionDTO dto) {
    // Xử lý logic tùy chỉnh
    String result = deviceService.executeCustomAction(deviceId, dto);
    return new Result<String>().ok(result);
}
```

### 7.3. Thêm Vue component mới
```vue
<!-- CustomDeviceControl.vue -->
<template>
  <div class="custom-control">
    <el-button @click="executeAction" :loading="loading">
      Thực hiện hành động
    </el-button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { deviceApi } from '@/api/device'

const loading = ref(false)

const executeAction = async () => {
  loading.value = true
  try {
    await deviceApi.customAction(deviceId.value, actionData.value)
    ElMessage.success('Thành công!')
  } catch (error) {
    ElMessage.error('Lỗi: ' + error.message)
  } finally {
    loading.value = false
  }
}
</script>
```

## 8. Monitoring và Debug

### 8.1. Log monitoring
```python
# config/logger.py
import structlog

logger = structlog.get_logger()
logger.info("Connection established", device_id=device_id, ip=client_ip)
```

### 8.2. Performance monitoring
```java
// Application.java
@RestController
public class HealthController {
    @GetMapping("/health")
    public ResponseEntity<Map<String, Object>> health() {
        Map<String, Object> status = new HashMap<>();
        status.put("status", "UP");
        status.put("timestamp", System.currentTimeMillis());
        return ResponseEntity.ok(status);
    }
}
```

## 9. Change Log
- [2025-01-15] Tạo tài liệu backend server
- [2025-01-15] Thêm ví dụ cấu hình AI providers
- [2025-01-15] Cập nhật monitoring và debug
