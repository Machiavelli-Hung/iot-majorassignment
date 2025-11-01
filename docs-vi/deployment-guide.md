# Hướng dẫn Triển khai Xiaozhi System

## 1. Mục tiêu
Hướng dẫn chi tiết cách triển khai hệ thống Xiaozhi từ firmware ESP32 đến backend server.

## 2. Cấu trúc chính

### 2.1. Các thành phần cần triển khai
- **ESP32 Firmware**: Firmware cho thiết bị ESP32
- **xiaozhi-server**: Core AI engine (Python)
- **manager-api**: API quản lý (Java Spring Boot)
- **manager-web**: Giao diện web (Vue.js)
- **manager-mobile**: Ứng dụng mobile (uni-app)

### 2.2. Yêu cầu hệ thống
- **ESP32**: ESP32-S3, ESP32-C3, ESP32-P4
- **Server**: Linux/Windows với Docker
- **Database**: MySQL 8.0+
- **Cache**: Redis 6.0+
- **Storage**: SSD 50GB+

## 3. Cách triển khai

### 3.1. Triển khai ESP32 Firmware

#### 3.1.1. Chuẩn bị môi trường
```bash
# Cài đặt ESP-IDF
git clone --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh
. ./export.sh

# Clone project
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
```

#### 3.1.2. Cấu hình firmware
```bash
# Cấu hình project
idf.py menuconfig

# Cấu hình WiFi
idf.py menuconfig
# → Component config → ESP32-specific → WiFi
# → Set WiFi SSID and Password

# Cấu hình server
# → Component config → Application Level Tracing
# → Set server URL and port
```

#### 3.1.3. Build và flash
```bash
# Build firmware
idf.py build

# Flash firmware
idf.py -p /dev/ttyUSB0 flash monitor
```

### 3.2. Triển khai Backend Server

#### 3.2.1. Triển khai với Docker (Khuyến nghị)
```bash
# Clone server project
git clone https://github.com/xinnan-tech/xiaozhi-esp32-server.git
cd xiaozhi-esp32-server

# Cấu hình environment
cp .env.example .env
# Chỉnh sửa .env với thông tin của bạn

# Chạy với Docker Compose
docker-compose up -d
```

#### 3.2.2. Triển khai thủ công
```bash
# 1. Cài đặt Python dependencies
cd main/xiaozhi-server
pip install -r requirements.txt

# 2. Cấu hình database
mysql -u root -p
CREATE DATABASE xiaozhi;
CREATE USER 'xiaozhi'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON xiaozhi.* TO 'xiaozhi'@'localhost';

# 3. Chạy migrations
cd main/manager-api
./mvnw flyway:migrate

# 4. Khởi động services
# Terminal 1: xiaozhi-server
cd main/xiaozhi-server
python app.py

# Terminal 2: manager-api
cd main/manager-api
./mvnw spring-boot:run

# Terminal 3: manager-web
cd main/manager-web
npm install
npm run dev
```

### 3.3. Cấu hình AI Providers

#### 3.3.1. Cấu hình ASR (Speech Recognition)
```python
# config/config.py
ASR_CONFIG = {
    "selected_module": "ASR_FunASR",
    "ASR_FunASR": {
        "type": "local",
        "model_path": "/path/to/funasr/model",
        "sample_rate": 16000
    },
    "ASR_AliyunASR": {
        "type": "api",
        "app_key": "your_app_key",
        "app_secret": "your_app_secret",
        "region": "cn-shanghai"
    }
}
```

#### 3.3.2. Cấu hình LLM (Large Language Model)
```python
# config/config.py
LLM_CONFIG = {
    "selected_module": "LLM_ChatGLM",
    "LLM_ChatGLM": {
        "type": "api",
        "api_key": "your_api_key",
        "base_url": "https://open.bigmodel.cn/api/paas/v4/",
        "model": "glm-4-flash"
    },
    "LLM_Qwen": {
        "type": "api", 
        "api_key": "your_api_key",
        "base_url": "https://dashscope.aliyuncs.com/api/v1/",
        "model": "qwen-turbo"
    }
}
```

#### 3.3.3. Cấu hình TTS (Text-to-Speech)
```python
# config/config.py
TTS_CONFIG = {
    "selected_module": "TTS_EdgeTTS",
    "TTS_EdgeTTS": {
        "type": "api",
        "voice": "zh-CN-XiaoxiaoNeural",
        "rate": "+0%",
        "pitch": "+0Hz"
    },
    "TTS_AliyunTTS": {
        "type": "api",
        "app_key": "your_app_key",
        "app_secret": "your_app_secret",
        "voice": "xiaoyun"
    }
}
```

## 4. Các bước triển khai chi tiết

### 4.1. Cài đặt Database
```sql
-- Tạo database
CREATE DATABASE xiaozhi CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Tạo user
CREATE USER 'xiaozhi'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON xiaozhi.* TO 'xiaozhi'@'localhost';
FLUSH PRIVILEGES;
```

### 4.2. Cấu hình Redis
```bash
# Cài đặt Redis
sudo apt-get install redis-server

# Cấu hình Redis
sudo nano /etc/redis/redis.conf
# Set: requirepass your_redis_password

# Khởi động Redis
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

### 4.3. Cấu hình Nginx (Optional)
```nginx
# /etc/nginx/sites-available/xiaozhi
server {
    listen 80;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://localhost:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    location /api/ {
        proxy_pass http://localhost:8002;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    location /ws/ {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 5. Ghi chú đặc biệt

### 5.1. Lỗi thường gặp khi triển khai
- **Database connection failed**: Kiểm tra MySQL service và credentials
- **Redis connection failed**: Kiểm tra Redis service và password
- **Port already in use**: Kiểm tra port đang được sử dụng
- **Permission denied**: Kiểm tra quyền truy cập file và directory

### 5.2. Cách khắc phục
- **Check service status**: `systemctl status mysql redis-server`
- **Check port usage**: `netstat -tlnp | grep :8000`
- **Check logs**: Xem log của từng service
- **Restart services**: Khởi động lại các service

### 5.3. Trick tối ưu
- **Use Docker**: Sử dụng Docker để dễ quản lý
- **Enable SSL**: Sử dụng HTTPS cho production
- **Setup monitoring**: Cài đặt monitoring system
- **Backup database**: Thiết lập backup database tự động

## 6. Ví dụ cấu hình

### 6.1. Docker Compose
```yaml
# docker-compose.yml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: xiaozhi
      MYSQL_USER: xiaozhi
      MYSQL_PASSWORD: xiaozhi_password
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"
  
  redis:
    image: redis:6.2
    command: redis-server --requirepass redis_password
    ports:
      - "6379:6379"
  
  xiaozhi-server:
    build: ./main/xiaozhi-server
    ports:
      - "8000:8000"
    environment:
      - MYSQL_HOST=mysql
      - REDIS_HOST=redis
    depends_on:
      - mysql
      - redis
  
  manager-api:
    build: ./main/manager-api
    ports:
      - "8002:8002"
    environment:
      - MYSQL_HOST=mysql
      - REDIS_HOST=redis
    depends_on:
      - mysql
      - redis
  
  manager-web:
    build: ./main/manager-web
    ports:
      - "8001:8001"
    depends_on:
      - manager-api

volumes:
  mysql_data:
```

### 6.2. Environment Variables
```bash
# .env
# Database
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=xiaozhi
MYSQL_USERNAME=xiaozhi
MYSQL_PASSWORD=xiaozhi_password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=redis_password

# Server
SERVER_HOST=0.0.0.0
SERVER_PORT=8000
API_PORT=8002
WEB_PORT=8001

# AI Providers
ASR_TYPE=FunASR
LLM_TYPE=ChatGLM
TTS_TYPE=EdgeTTS
```

## 7. Monitoring và Maintenance

### 7.1. Health Check
```bash
# Check services
curl http://localhost:8000/health
curl http://localhost:8002/health
curl http://localhost:8001/

# Check database
mysql -u xiaozhi -p -e "SELECT COUNT(*) FROM ai_device;"

# Check Redis
redis-cli -a redis_password ping
```

### 7.2. Log Monitoring
```bash
# View logs
docker-compose logs -f xiaozhi-server
docker-compose logs -f manager-api
docker-compose logs -f manager-web

# Or with systemd
journalctl -u xiaozhi-server -f
journalctl -u manager-api -f
```

## 8. Change Log
- [2025-01-15] Tạo hướng dẫn triển khai
- [2025-01-15] Thêm cấu hình AI providers
- [2025-01-15] Cập nhật Docker Compose
