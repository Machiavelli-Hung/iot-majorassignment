# Audio Processing Pipeline - Xử lý Audio

## 1. Mục tiêu
Pipeline xử lý audio từ microphone đến speaker, bao gồm VAD, ASR, LLM, TTS và các xử lý audio khác.

## 2. Cấu trúc chính

### 2.1. Các thành phần audio
- **AudioCodec**: Hardware abstraction layer cho audio chip
- **AudioProcessor**: Xử lý audio (AEC, VAD, noise suppression)
- **OpusEncoder/Decoder**: Mã hóa/giải mã Opus
- **WakeWord**: Phát hiện từ khóa kích hoạt
- **AudioService**: Orchestrator chính

### 2.2. Các file quan trọng
- `main/audio/audio_service.h/cc`: Audio service chính
- `main/audio/audio_codec.h/cc`: Hardware abstraction
- `main/audio/processors/`: Các audio processor
- `main/audio/wake_words/`: Wake word detection
- `core/handle/receiveAudioHandle.py`: Server-side audio handling

## 3. Cách hoạt động

### 3.1. Luồng xử lý audio (Input)
```
Microphone → AudioCodec → AudioProcessor → OpusEncoder → WebSocket → Server
```

### 3.2. Luồng xử lý audio (Output)
```
Server → WebSocket → OpusDecoder → AudioCodec → Speaker
```

### 3.3. Các task xử lý
1. **AudioInputTask**: Đọc audio từ microphone
2. **AudioOutputTask**: Phát audio ra speaker
3. **OpusCodecTask**: Mã hóa/giải mã Opus
4. **VAD Processing**: Phát hiện hoạt động giọng nói
5. **Wake Word Detection**: Phát hiện từ khóa

## 4. Các hàm/API quan trọng

### 4.1. AudioService Class
```cpp
class AudioService {
    void Initialize(AudioCodec* codec);                    // Khởi tạo audio service
    void Start();                                          // Bắt đầu xử lý audio
    void Stop();                                           // Dừng xử lý audio
    bool PushPacketToDecodeQueue(std::unique_ptr<AudioStreamPacket> packet);  // Thêm packet vào decode queue
    std::unique_ptr<AudioStreamPacket> PopPacketFromSendQueue();              // Lấy packet để gửi
    void EnableWakeWordDetection(bool enable);             // Bật/tắt wake word detection
    void EnableVoiceProcessing(bool enable);               // Bật/tắt voice processing
};
```

### 4.2. AudioProcessor Interface
```cpp
class AudioProcessor {
    virtual void Feed(std::vector<int16_t>&& data) = 0;    // Feed audio data
    virtual int GetFeedSize() = 0;                         // Lấy kích thước feed
    virtual void OnOutput(std::function<void(std::vector<int16_t>&&)> callback);  // Callback output
    virtual void OnVadStateChange(std::function<void(bool)> callback);           // Callback VAD state
};
```

### 4.3. Server-side Audio Handling
```python
async def handleAudioMessage(conn, audio):
    # Phát hiện hoạt động giọng nói
    have_voice = conn.vad.detect_voice(audio)
    
    # Gửi audio đến ASR nếu có giọng nói
    if have_voice:
        await conn.asr.receive_audio(conn, audio, have_voice)
```

## 5. Cấu hình và tùy chỉnh

### 5.1. Cấu hình audio
```cpp
// Audio parameters
#define OPUS_FRAME_DURATION_MS 60
#define MAX_ENCODE_TASKS_IN_QUEUE 2
#define MAX_PLAYBACK_TASKS_IN_QUEUE 2
#define AUDIO_POWER_TIMEOUT_MS 15000
```

### 5.2. Cấu hình VAD
```python
# VAD configuration
VAD_CONFIG = {
    "type": "SileroVAD",
    "threshold": 0.5,
    "min_speech_duration": 250,
    "max_speech_duration": 10000
}
```

### 5.3. Cấu hình ASR
```python
# ASR configuration
ASR_CONFIG = {
    "type": "FunASR",
    "model_path": "/path/to/model",
    "sample_rate": 16000,
    "chunk_size": 960
}
```

## 6. Ghi chú đặc biệt

### 6.1. Lỗi thường gặp
- **Audio buffer overflow**: Tăng kích thước buffer
- **VAD false positive**: Điều chỉnh threshold
- **Opus encoding error**: Kiểm tra audio format
- **Wake word not detected**: Kiểm tra model và threshold

### 6.2. Cách khắc phục
- **Adjust buffer size**: Điều chỉnh kích thước buffer
- **Tune VAD parameters**: Tinh chỉnh tham số VAD
- **Check audio format**: Kiểm tra format audio
- **Update wake word model**: Cập nhật model wake word

### 6.3. Trick tối ưu
- **Use hardware AEC**: Sử dụng AEC phần cứng
- **Optimize VAD threshold**: Tối ưu threshold VAD
- **Enable audio compression**: Bật nén audio
- **Use efficient codecs**: Sử dụng codec hiệu quả

## 7. Ví dụ sử dụng

### 7.1. Custom Audio Processor
```cpp
class CustomAudioProcessor : public AudioProcessor {
public:
    void Feed(std::vector<int16_t>&& data) override {
        // Xử lý audio data
        std::vector<int16_t> processed_data = processAudio(data);
        
        // Gọi callback output
        if (output_callback_) {
            output_callback_(std::move(processed_data));
        }
    }
    
    int GetFeedSize() override {
        return 960;  // 60ms at 16kHz
    }
    
private:
    std::vector<int16_t> processAudio(const std::vector<int16_t>& input) {
        // Implement custom audio processing
        std::vector<int16_t> output = input;
        // Apply noise reduction, gain control, etc.
        return output;
    }
};
```

### 7.2. Custom Wake Word
```cpp
class CustomWakeWord : public WakeWord {
public:
    void Feed(std::vector<int16_t>&& data) override {
        // Phát hiện wake word
        if (detectWakeWord(data)) {
            if (callback_) {
                callback_("custom_wake_word");
            }
        }
    }
    
    int GetFeedSize() override {
        return 1600;  // 100ms at 16kHz
    }
    
private:
    bool detectWakeWord(const std::vector<int16_t>& audio) {
        // Implement wake word detection
        // Return true if wake word detected
        return false;
    }
};
```

### 7.3. Server-side Audio Processing
```python
class CustomASRProvider(ASRProviderBase):
    async def receive_audio(self, conn, audio_data, have_voice):
        if have_voice:
            # Xử lý audio data
            text = await self.recognize_audio(audio_data)
            if text:
                # Gửi text đến LLM
                await self.send_to_llm(conn, text)
    
    async def recognize_audio(self, audio_data):
        # Implement ASR logic
        # Return recognized text
        return "recognized text"
```

## 8. Performance Optimization

### 8.1. Audio Buffer Management
```cpp
// Tối ưu buffer size
#define OPTIMAL_BUFFER_SIZE 960  // 60ms at 16kHz
#define MAX_BUFFER_SIZE 1920     // 120ms at 16kHz

// Sử dụng circular buffer
class CircularAudioBuffer {
    std::vector<int16_t> buffer_;
    size_t head_ = 0;
    size_t tail_ = 0;
    size_t size_ = 0;
    
public:
    void push(const std::vector<int16_t>& data) {
        // Implement circular buffer logic
    }
    
    std::vector<int16_t> pop(size_t samples) {
        // Implement pop logic
    }
};
```

### 8.2. Memory Management
```cpp
// Sử dụng memory pool
class AudioMemoryPool {
    std::vector<std::unique_ptr<AudioStreamPacket>> pool_;
    std::queue<AudioStreamPacket*> available_;
    
public:
    std::unique_ptr<AudioStreamPacket> acquire() {
        if (available_.empty()) {
            return std::make_unique<AudioStreamPacket>();
        }
        auto packet = std::unique_ptr<AudioStreamPacket>(available_.front());
        available_.pop();
        return packet;
    }
    
    void release(std::unique_ptr<AudioStreamPacket> packet) {
        available_.push(packet.release());
    }
};
```

## 9. Change Log
- [2025-01-15] Tạo tài liệu audio processing pipeline
- [2025-01-15] Thêm ví dụ custom audio processor
- [2025-01-15] Cập nhật performance optimization
