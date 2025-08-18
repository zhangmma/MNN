# 音频处理模块详细文档

## 1. 模块概述

音频处理模块是MNN-TaoAvatar项目的核心组件之一，负责处理应用中的各种音频相关功能，包括音频录制、音频播放、音频流处理、音频格式转换等。该模块为语音识别（ASR）和文本到语音（TTS）等功能提供基础支持，确保应用能够高质量地处理和传输音频数据。

## 2. 目录结构

```
src/main/java/com/taobao/meta/avatar/audio/
├── AudioRecorder.kt        # 音频录制器实现
├── AudioPlayer.kt          # 音频播放器实现
├── AudioStreamProcessor.kt # 音频流处理器实现
├── AudioConverter.kt       # 音频格式转换器实现
├── AudioUtils.kt           # 音频工具类
└── ...
```

## 3. 核心类与接口

### 3.1 AudioRecorder

音频录制器类，负责从设备麦克风录制音频数据。

**主要方法**：

```kotlin
// 构造函数
constructor(context: Context, callback: AudioRecordCallback)

// 初始化录音器
fun init(sampleRate: Int = DEFAULT_SAMPLE_RATE, 
         channels: Int = DEFAULT_CHANNELS, 
         encoding: Int = DEFAULT_ENCODING)

// 开始录音
fun startRecording()

// 停止录音
fun stopRecording()

// 暂停录音
fun pauseRecording()

// 恢复录音
fun resumeRecording()

// 释放资源
fun release()

// 获取录音状态
fun isRecording(): Boolean

// 获取录音音量
fun getRecordingVolume(): Float
```

**参数说明**：
- `context`: 上下文对象
- `callback`: 录音回调接口，用于获取录音数据
- `sampleRate`: 采样率，默认值为DEFAULT_SAMPLE_RATE
- `channels`: 声道数，默认值为DEFAULT_CHANNELS
- `encoding`: 编码格式，默认值为DEFAULT_ENCODING

### 3.2 AudioPlayer

音频播放器类，负责播放音频数据。

**主要方法**：

```kotlin
// 构造函数
constructor(context: Context, callback: AudioPlaybackCallback)

// 初始化播放器
fun init(sampleRate: Int = DEFAULT_SAMPLE_RATE, 
         channels: Int = DEFAULT_CHANNELS, 
         encoding: Int = DEFAULT_ENCODING)

// 播放音频数据
fun play(audioData: ByteArray)

// 播放音频文件
fun playFile(filePath: String)

// 停止播放
fun stop()

// 暂停播放
fun pause()

// 恢复播放
fun resume()

// 设置播放音量
fun setVolume(volume: Float) // 0.0f - 1.0f

// 获取播放状态
fun isPlaying(): Boolean

// 释放资源
fun release()
```

**参数说明**：
- `context`: 上下文对象
- `callback`: 播放回调接口，用于报告播放状态
- `audioData`: 要播放的音频数据
- `filePath`: 要播放的音频文件路径
- `volume`: 播放音量，范围从0.0f到1.0f

### 3.3 AudioStreamProcessor

音频流处理器类，负责处理实时音频流数据。

**主要方法**：

```kotlin
// 构造函数
constructor(sampleRate: Int, channels: Int)

// 处理音频流数据
fun processAudioData(audioData: ByteArray): ByteArray

// 设置音频处理参数
fun setProcessingParams(params: ProcessingParams)

// 获取处理后的音频数据
fun getProcessedAudio(): ByteArray

// 重置处理器
fun reset()

// 释放资源
fun release()
```

**参数说明**：
- `sampleRate`: 采样率
- `channels`: 声道数
- `audioData`: 要处理的音频数据
- `params`: 音频处理参数

### 3.4 AudioConverter

音频格式转换器类，负责不同音频格式之间的转换。

**主要方法**：

```kotlin
// 将PCM数据转换为WAV格式
fun pcmToWav(pcmData: ByteArray, sampleRate: Int, channels: Int, bitsPerSample: Int): ByteArray

// 将WAV文件转换为PCM数据
fun wavToPcm(wavFilePath: String): ByteArray

// 转换音频采样率
fun convertSampleRate(audioData: ByteArray, 
                     srcSampleRate: Int, 
                     dstSampleRate: Int, 
                     channels: Int): ByteArray

// 转换音频声道数
fun convertChannels(audioData: ByteArray, 
                   srcChannels: Int, 
                   dstChannels: Int, 
                   bitsPerSample: Int): ByteArray
```

**参数说明**：
- `pcmData`: PCM音频数据
- `wavFilePath`: WAV文件路径
- `audioData`: 要转换的音频数据
- `sampleRate/srcSampleRate/dstSampleRate`: 源采样率/目标采样率
- `channels/srcChannels/dstChannels`: 源声道数/目标声道数
- `bitsPerSample`: 每样本位数

### 3.5 AudioUtils

音频工具类，提供各种音频处理的辅助方法。

**主要方法**：

```kotlin
// 计算音频数据的分贝值
fun calculateDecibels(audioData: ByteArray): Float

// 计算音频数据的RMS值
fun calculateRMS(audioData: ByteArray): Float

// 对音频数据应用增益
fun applyGain(audioData: ByteArray, gain: Float): ByteArray

// 对音频数据进行静音检测
fun detectSilence(audioData: ByteArray, threshold: Float): Boolean

// 生成静音音频
fun generateSilence(durationMs: Int, sampleRate: Int, channels: Int): ByteArray

// 混合同步的多个音频流
fun mixAudioStreams(audioStreams: List<ByteArray>, sampleRate: Int, channels: Int): ByteArray
```

**参数说明**：
- `audioData`: 音频数据
- `gain`: 增益值
- `threshold`: 静音检测阈值
- `durationMs`: 静音持续时间（毫秒）
- `audioStreams`: 要混合的音频流列表

### 3.6 回调接口

#### 3.6.1 AudioRecordCallback

```kotlin
interface AudioRecordCallback {
    // 当有新的录音数据可用时调用
    fun onAudioDataAvailable(audioData: ByteArray)
    
    // 录音开始时调用
    fun onRecordingStart()
    
    // 录音停止时调用
    fun onRecordingStop()
    
    // 录音出错时调用
    fun onError(error: String)
}
```

#### 3.6.2 AudioPlaybackCallback

```kotlin
interface AudioPlaybackCallback {
    // 播放开始时调用
    fun onPlaybackStart()
    
    // 播放停止时调用
    fun onPlaybackStop()
    
    // 播放完成时调用
    fun onPlaybackComplete()
    
    // 播放出错时调用
    fun onError(error: String)
}
```

## 4. 常量与配置

```kotlin
// 默认音频参数
const val DEFAULT_SAMPLE_RATE = 16000
const val DEFAULT_CHANNELS = 1
const val DEFAULT_ENCODING = AudioFormat.ENCODING_PCM_16BIT
const val DEFAULT_BUFFER_SIZE = 2048

// 音频处理参数
class ProcessingParams {
    var enableNoiseReduction: Boolean = true
    var enableEchoCancellation: Boolean = true
    var enableAutomaticGainControl: Boolean = true
    var noiseReductionLevel: Float = 0.5f // 0.0f - 1.0f
    var gainControlTargetLevel: Int = -20 // dBFS
}
```

## 5. 工作流程

### 5.1 音频录制流程

```kotlin
// AudioRecorder类的核心录制流程
private fun startRecordingInternal() {
    try {
        // 创建AudioRecord实例
        audioRecord = AudioRecord(
            MediaRecorder.AudioSource.MIC,
            sampleRate,
            AudioFormat.CHANNEL_IN_MONO,
            encoding,
            bufferSize
        )
        
        // 开始录音
        audioRecord?.startRecording()
        isRecording = true
        
        // 通知回调录音已开始
        callback?.onRecordingStart()
        
        // 创建录音线程
        recordingThread = Thread {
            val buffer = ByteArray(bufferSize)
            
            while (isRecording) {
                // 读取录音数据
                val readSize = audioRecord?.read(buffer, 0, bufferSize) ?: 0
                
                if (readSize > 0 && !isPaused) {
                    // 处理录音数据
                    val audioData = ByteArray(readSize)
                    System.arraycopy(buffer, 0, audioData, 0, readSize)
                    
                    // 计算录音音量
                    val volume = AudioUtils.calculateRMS(audioData)
                    recordingVolume = volume
                    
                    // 通过回调返回录音数据
                    callback?.onAudioDataAvailable(audioData)
                }
                
                // 短暂休眠，避免CPU占用过高
                Thread.sleep(10)
            }
        }
        
        // 启动录音线程
        recordingThread?.start()
    } catch (e: Exception) {
        callback?.onError("Failed to start recording: ${e.message}")
        isRecording = false
    }
}
```

### 5.2 音频播放流程

```kotlin
// AudioPlayer类的核心播放流程
private fun playInternal(audioData: ByteArray) {
    try {
        // 创建AudioTrack实例
        audioTrack = AudioTrack(
            AudioManager.STREAM_MUSIC,
            sampleRate,
            AudioFormat.CHANNEL_OUT_MONO,
            encoding,
            audioData.size,
            AudioTrack.MODE_STATIC
        )
        
        // 写入音频数据
        audioTrack?.write(audioData, 0, audioData.size)
        
        // 设置播放音量
        audioTrack?.setVolume(currentVolume)
        
        // 开始播放
        audioTrack?.play()
        isPlaying = true
        
        // 通知回调播放已开始
        callback?.onPlaybackStart()
        
        // 创建播放完成检测线程
        playbackThread = Thread {
            // 等待播放完成
            while (audioTrack?.playState == AudioTrack.PLAYSTATE_PLAYING && isPlaying) {
                Thread.sleep(100)
            }
            
            if (isPlaying) {
                // 播放完成
                isPlaying = false
                callback?.onPlaybackComplete()
            }
        }
        
        // 启动播放完成检测线程
        playbackThread?.start()
    } catch (e: Exception) {
        callback?.onError("Failed to play audio: ${e.message}")
        isPlaying = false
    }
}
```

### 5.3 音频流处理流程

```kotlin
// AudioStreamProcessor类的核心处理流程
fun processAudioData(audioData: ByteArray): ByteArray {
    try {
        // 创建临时缓冲区
        var processedData = audioData.copyOf()
        
        // 应用噪声 reduction
        if (params.enableNoiseReduction) {
            processedData = applyNoiseReduction(processedData)
        }
        
        // 应用回声消除
        if (params.enableEchoCancellation) {
            processedData = applyEchoCancellation(processedData)
        }
        
        // 应用自动增益控制
        if (params.enableAutomaticGainControl) {
            processedData = applyAutomaticGainControl(processedData)
        }
        
        // 保存处理后的音频数据
        this.processedAudio = processedData
        
        return processedData
    } catch (e: Exception) {
        DebugModule.e("AudioStreamProcessor", "Failed to process audio data", e)
        return audioData // 出错时返回原始数据
    }
}

// 应用噪声 reduction的示例实现
private fun applyNoiseReduction(audioData: ByteArray): ByteArray {
    // 实现噪声 reduction算法
    // 这里使用简单的频域滤波作为示例
    val floatData = ShortArray(audioData.size / 2)
    
    // 将字节数组转换为短整型数组
    for (i in floatData.indices) {
        floatData[i] = ((audioData[2 * i].toInt() and 0xFF) or 
                        (audioData[2 * i + 1].toInt() shl 8)).toShort()
    }
    
    // 执行FFT变换
    val fft = FFT(floatData.size)
    val real = FloatArray(floatData.size)
    val imag = FloatArray(floatData.size)
    
    for (i in floatData.indices) {
        real[i] = floatData[i].toFloat()
        imag[i] = 0f
    }
    
    fft.fft(real, imag)
    
    // 应用噪声 reduction滤波器
    val threshold = 100f * params.noiseReductionLevel
    for (i in 0 until floatData.size / 2) {
        val magnitude = Math.sqrt((real[i] * real[i] + imag[i] * imag[i]).toDouble()).toFloat()
        if (magnitude < threshold) {
            real[i] = 0f
            imag[i] = 0f
            real[floatData.size - 1 - i] = 0f
            imag[floatData.size - 1 - i] = 0f
        }
    }
    
    // 执行IFFT变换
    fft.ifft(real, imag)
    
    // 将结果转换回字节数组
    val result = ByteArray(audioData.size)
    for (i in floatData.indices) {
        val sample = real[i].toShort()
        result[2 * i] = (sample.toInt() and 0xFF).toByte()
        result[2 * i + 1] = (sample.toInt() shr 8).toByte()
    }
    
    return result
}
```

## 6. 性能优化

### 6.1 音频缓冲区管理

为了减少内存分配和垃圾回收，音频处理模块实现了缓冲区池化机制：

```kotlin
// 音频缓冲区池
class AudioBufferPool(private val bufferSize: Int, private val poolSize: Int = 10) {
    private val buffers = LinkedList<ByteArray>()
    private val lock = ReentrantLock()
    
    // 从池中获取缓冲区
    fun acquire(): ByteArray {
        lock.lock()
        try {
            if (buffers.isNotEmpty()) {
                return buffers.removeFirst()
            }
            // 如果池中没有可用缓冲区，创建新的
            return ByteArray(bufferSize)
        } finally {
            lock.unlock()
        }
    }
    
    // 释放缓冲区回池中
    fun release(buffer: ByteArray) {
        if (buffer.size != bufferSize) {
            return // 忽略不匹配大小的缓冲区
        }
        
        lock.lock()
        try {
            if (buffers.size < poolSize) {
                // 清空缓冲区内容
                Arrays.fill(buffer, 0.toByte())
                buffers.addLast(buffer)
            }
        } finally {
            lock.unlock()
        }
    }
    
    // 清空缓冲区池
    fun clear() {
        lock.lock()
        try {
            buffers.clear()
        } finally {
            lock.unlock()
        }
    }
}

// 在AudioRecorder中使用缓冲区池
private val bufferPool = AudioBufferPool(DEFAULT_BUFFER_SIZE)

private fun startRecordingInternal() {
    // ... 其他代码 ...
    
    // 创建录音线程
    recordingThread = Thread {
        while (isRecording) {
            // 从池中获取缓冲区
            val buffer = bufferPool.acquire()
            
            // 读取录音数据
            val readSize = audioRecord?.read(buffer, 0, buffer.size) ?: 0
            
            if (readSize > 0 && !isPaused) {
                // 处理录音数据
                val audioData = ByteArray(readSize)
                System.arraycopy(buffer, 0, audioData, 0, readSize)
                
                // 通过回调返回录音数据
                callback?.onAudioDataAvailable(audioData)
            }
            
            // 释放缓冲区回池中
            bufferPool.release(buffer)
            
            // 短暂休眠，避免CPU占用过高
            Thread.sleep(10)
        }
    }
    
    // ... 其他代码 ...
}
```

### 6.2 音频处理的异步执行

为了不阻塞主线程，音频处理操作在后台线程中执行：

```kotlin
// 异步处理音频数据
fun processAudioDataAsync(audioData: ByteArray, 
                          callback: (ByteArray) -> Unit) {
    // 提交到线程池执行
    audioProcessingExecutor.submit {
        val processedData = processAudioData(audioData)
        
        // 在主线程中回调结果
        Handler(Looper.getMainLooper()).post {
            callback(processedData)
        }
    }
}

// 创建音频处理线程池
private val audioProcessingExecutor: ExecutorService = 
    Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors())
```

### 6.3 自适应音频采样率

为了在不同设备上获得最佳性能，实现了自适应音频采样率：

```kotlin
// 获取设备支持的最佳音频采样率
fun getBestSampleRate(context: Context): Int {
    val audioManager = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager
    val sampleRates = arrayOf(16000, 44100, 48000, 8000)
    
    for (sampleRate in sampleRates) {
        val result = AudioRecord.getMinBufferSize(
            sampleRate,
            AudioFormat.CHANNEL_IN_MONO,
            AudioFormat.ENCODING_PCM_16BIT
        )
        
        if (result != AudioRecord.ERROR_BAD_VALUE && result > 0) {
            // 尝试创建AudioRecord实例以验证支持性
            try {
                val audioRecord = AudioRecord(
                    MediaRecorder.AudioSource.MIC,
                    sampleRate,
                    AudioFormat.CHANNEL_IN_MONO,
                    AudioFormat.ENCODING_PCM_16BIT,
                    result
                )
                
                if (audioRecord.state == AudioRecord.STATE_INITIALIZED) {
                    audioRecord.release()
                    return sampleRate
                }
                audioRecord.release()
            } catch (e: Exception) {
                // 忽略异常，继续尝试下一个采样率
            }
        }
    }
    
    // 默认返回16kHz
    return DEFAULT_SAMPLE_RATE
}
```

## 7. 错误处理与恢复

### 7.1 音频录制错误处理

```kotlin
// AudioRecorder中的错误处理
private fun handleRecordingError(e: Exception) {
    when (e) {
        is SecurityException -> {
            // 处理麦克风权限被拒绝的情况
            callback?.onError("Microphone permission is required")
            // 可以在这里触发权限请求
        }
        is IllegalStateException -> {
            // 处理AudioRecord状态错误
            callback?.onError("Audio recorder is in invalid state")
        }
        is RuntimeException -> {
            // 处理其他运行时错误
            callback?.onError("Failed to record audio: ${e.message}")
        }
        else -> {
            // 处理未知错误
            callback?.onError("Unknown error during recording: ${e.message}")
        }
    }
    
    // 确保录音状态被正确设置
    isRecording = false
    isPaused = false
    
    // 释放资源
    release()
}
```

### 7.2 音频播放错误处理

```kotlin
// AudioPlayer中的错误处理
private fun handlePlaybackError(e: Exception) {
    when (e) {
        is IllegalStateException -> {
            // 处理AudioTrack状态错误
            callback?.onError("Audio player is in invalid state")
        }
        is IOException -> {
            // 处理文件读取错误
            callback?.onError("Failed to read audio file: ${e.message}")
        }
        is RuntimeException -> {
            // 处理其他运行时错误
            callback?.onError("Failed to play audio: ${e.message}")
        }
        else -> {
            // 处理未知错误
            callback?.onError("Unknown error during playback: ${e.message}")
        }
    }
    
    // 确保播放状态被正确设置
    isPlaying = false
    isPaused = false
    
    // 释放资源
    release()
}
```

### 7.3 音频处理恢复机制

实现了音频处理失败时的恢复机制：

```kotlin
// 带恢复机制的音频处理
fun processAudioWithRecovery(audioData: ByteArray): ByteArray {
    try {
        // 尝试处理音频数据
        return processAudioData(audioData)
    } catch (e: Exception) {
        DebugModule.e("AudioProcessor", "Failed to process audio data, using fallback", e)
        
        // 尝试使用备选处理方式
        try {
            return fallbackProcessAudioData(audioData)
        } catch (e: Exception) {
            DebugModule.e("AudioProcessor", "Fallback processing also failed", e)
            
            // 如果备选处理也失败，返回原始数据
            return audioData
        }
    }
}

// 备选音频处理方法
private fun fallbackProcessAudioData(audioData: ByteArray): ByteArray {
    // 使用更简单、更稳定的处理方法
    // 例如，只进行基本的增益调整
    return AudioUtils.applyGain(audioData, 1.0f) // 保持原始音量
}
```

## 8. 常见问题与解决方案

### 8.1 录音有噪音
- 启用噪声 reduction功能
- 确保设备麦克风没有被遮挡
- 尝试降低录音增益
- 在安静的环境中录音

### 8.2 播放音频有延迟
- 减小音频缓冲区大小
- 使用AudioTrack.MODE_STREAM模式
- 避免在主线程中处理音频数据
- 考虑使用OpenSL ES进行更低延迟的音频播放

### 8.3 音频处理导致CPU占用过高
- 降低采样率或声道数
- 减少启用的音频处理功能数量
- 调整处理参数以降低处理强度
- 确保音频处理在专用线程中执行

### 8.4 权限被拒绝
- 确保在AndroidManifest.xml中声明了必要的权限
- 实现运行时权限请求
- 在权限被拒绝时提供明确的错误信息和引导

## 9. 代码示例

### 9.1 录制音频

```kotlin
// 在Activity中录制音频
class RecordingActivity : AppCompatActivity(), AudioRecordCallback {
    private lateinit var audioRecorder: AudioRecorder
    private val recordedData = mutableListOf<ByteArray>()
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_recording)
        
        // 初始化录音器
        audioRecorder = AudioRecorder(this, this)
        audioRecorder.init(sampleRate = 16000)
        
        // 设置录制按钮点击事件
        btn_start_recording.setOnClickListener {
            // 检查麦克风权限
            if (ContextCompat.checkSelfPermission(
                    this, 
                    Manifest.permission.RECORD_AUDIO
                ) == PackageManager.PERMISSION_GRANTED
            ) {
                // 开始录音
                audioRecorder.startRecording()
                recordedData.clear()
                btn_start_recording.isEnabled = false
                btn_stop_recording.isEnabled = true
            } else {
                // 请求麦克风权限
                ActivityResultContracts.RequestPermission().launch(Manifest.permission.RECORD_AUDIO)
            }
        }
        
        // 设置停止按钮点击事件
        btn_stop_recording.setOnClickListener {
            // 停止录音
            audioRecorder.stopRecording()
            btn_start_recording.isEnabled = true
            btn_stop_recording.isEnabled = false
            
            // 处理录制的音频数据
            processRecordedAudio()
        }
    }
    
    // 实现AudioRecordCallback接口方法
    override fun onAudioDataAvailable(audioData: ByteArray) {
        // 保存录音数据
        recordedData.add(audioData)
        
        // 更新音量UI
        runOnUiThread {
            val volume = audioRecorder.getRecordingVolume()
            volume_level.progress = (volume * 100).toInt()
        }
    }
    
    override fun onRecordingStart() {
        // 录音开始时的处理
        runOnUiThread {
            status_text.text = getString(R.string.recording)
        }
    }
    
    override fun onRecordingStop() {
        // 录音停止时的处理
        runOnUiThread {
            status_text.text = getString(R.string.recording_stopped)
        }
    }
    
    override fun onError(error: String) {
        // 处理录音错误
        runOnUiThread {
            Toast.makeText(this, "Recording error: $error", Toast.LENGTH_SHORT).show()
        }
    }
    
    // 处理录制的音频数据
    private fun processRecordedAudio() {
        // 合并所有录制的音频数据
        val totalSize = recordedData.sumOf { it.size }
        val mergedData = ByteArray(totalSize)
        var offset = 0
        
        for (data in recordedData) {
            System.arraycopy(data, 0, mergedData, offset, data.size)
            offset += data.size
        }
        
        // 转换为WAV格式
        val wavData = AudioConverter.pcmToWav(
            mergedData,
            16000,
            1,
            16
        )
        
        // 保存为文件
        val outputFile = File(getExternalFilesDir(null), "recording.wav")
        try {
            FileOutputStream(outputFile).use {\ outputStream ->
                outputStream.write(wavData)
            }
            
            runOnUiThread {
                Toast.makeText(
                    this, 
                    "Recording saved to: ${outputFile.absolutePath}", 
                    Toast.LENGTH_SHORT
                ).show()
            }
        } catch (e: Exception) {
            runOnUiThread {
                Toast.makeText(
                    this, 
                    "Failed to save recording", 
                    Toast.LENGTH_SHORT
                ).show()
            }
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        // 释放录音器资源
        audioRecorder.release()
    }
}
```

### 9.2 播放音频

```kotlin
// 在Activity中播放音频
class PlaybackActivity : AppCompatActivity(), AudioPlaybackCallback {
    private lateinit var audioPlayer: AudioPlayer
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_playback)
        
        // 初始化播放器
        audioPlayer = AudioPlayer(this, this)
        audioPlayer.init(sampleRate = 16000)
        
        // 设置播放按钮点击事件
        btn_play.setOnClickListener {
            // 检查是否有音频文件可供播放
            val audioFile = File(getExternalFilesDir(null), "recording.wav")
            if (audioFile.exists()) {
                // 播放音频文件
                audioPlayer.playFile(audioFile.absolutePath)
                btn_play.isEnabled = false
                btn_stop.isEnabled = true
            } else {
                Toast.makeText(
                    this, 
                    "No recording found", 
                    Toast.LENGTH_SHORT
                ).show()
            }
        }
        
        // 设置停止按钮点击事件
        btn_stop.setOnClickListener {
            // 停止播放
            audioPlayer.stop()
            btn_play.isEnabled = true
            btn_stop.isEnabled = false
        }
        
        // 设置音量滑块
        volume_slider.addOnChangeListener {\ slider, value, fromUser ->
            if (fromUser) {
                // 设置播放音量
                audioPlayer.setVolume(value)
            }
        }
    }
    
    // 实现AudioPlaybackCallback接口方法
    override fun onPlaybackStart() {
        // 播放开始时的处理
        runOnUiThread {
            status_text.text = getString(R.string.playing)
        }
    }
    
    override fun onPlaybackStop() {
        // 播放停止时的处理
        runOnUiThread {
            status_text.text = getString(R.string.stopped)
            btn_play.isEnabled = true
            btn_stop.isEnabled = false
        }
    }
    
    override fun onPlaybackComplete() {
        // 播放完成时的处理
        runOnUiThread {
            status_text.text = getString(R.string.playback_complete)
            btn_play.isEnabled = true
            btn_stop.isEnabled = false
        }
    }
    
    override fun onError(error: String) {
        // 处理播放错误
        runOnUiThread {
            Toast.makeText(this, "Playback error: $error", Toast.LENGTH_SHORT).show()
            btn_play.isEnabled = true
            btn_stop.isEnabled = false
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        // 释放播放器资源
        audioPlayer.release()
    }
}
```

### 9.3 实时音频流处理

```kotlin
// 实时音频流处理示例
class RealTimeAudioProcessingActivity : AppCompatActivity(), AudioRecordCallback, AudioPlaybackCallback {
    private lateinit var audioRecorder: AudioRecorder
    private lateinit var audioPlayer: AudioPlayer
    private lateinit var audioProcessor: AudioStreamProcessor
    private val audioBufferPool = AudioBufferPool(4096)
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_real_time_processing)
        
        // 初始化音频处理器
        audioProcessor = AudioStreamProcessor(16000, 1)
        
        // 设置处理参数
        val processingParams = ProcessingParams()
        processingParams.enableNoiseReduction = true
        processingParams.enableEchoCancellation = true
        processingParams.enableAutomaticGainControl = true
        audioProcessor.setProcessingParams(processingParams)
        
        // 初始化录音器
        audioRecorder = AudioRecorder(this, this)
        audioRecorder.init(sampleRate = 16000)
        
        // 初始化播放器
        audioPlayer = AudioPlayer(this, this)
        audioPlayer.init(sampleRate = 16000)
        
        // 设置开始按钮点击事件
        btn_start.setOnClickListener {
            // 检查麦克风权限
            if (ContextCompat.checkSelfPermission(
                    this, 
                    Manifest.permission.RECORD_AUDIO
                ) == PackageManager.PERMISSION_GRANTED
            ) {
                // 开始录音
                audioRecorder.startRecording()
                btn_start.isEnabled = false
                btn_stop.isEnabled = true
            } else {
                // 请求麦克风权限
                ActivityResultContracts.RequestPermission().launch(Manifest.permission.RECORD_AUDIO)
            }
        }
        
        // 设置停止按钮点击事件
        btn_stop.setOnClickListener {
            // 停止录音和播放
            audioRecorder.stopRecording()
            audioPlayer.stop()
            btn_start.isEnabled = true
            btn_stop.isEnabled = false
        }
    }
    
    // 实现AudioRecordCallback接口方法
    override fun onAudioDataAvailable(audioData: ByteArray) {
        // 处理音频数据
        val processedData = audioProcessor.processAudioData(audioData)
        
        // 播放处理后的音频数据
        audioPlayer.play(processedData)
        
        // 更新UI
        runOnUiThread {
            val volume = AudioUtils.calculateDecibels(audioData)
            input_volume.progress = ((volume + 100) / 100 * 100).toInt()
            
            val processedVolume = AudioUtils.calculateDecibels(processedData)
            output_volume.progress = ((processedVolume + 100) / 100 * 100).toInt()
        }
    }
    
    override fun onRecordingStart() {
        // 录音开始时的处理
        runOnUiThread {
            status_text.text = getString(R.string.processing)
        }
    }
    
    override fun onRecordingStop() {
        // 录音停止时的处理
        runOnUiThread {
            status_text.text = getString(R.string.stopped)
        }
    }
    
    override fun onError(error: String) {
        // 处理录音错误
        runOnUiThread {
            Toast.makeText(this, "Audio error: $error", Toast.LENGTH_SHORT).show()
        }
    }
    
    // 实现AudioPlaybackCallback接口方法
    override fun onPlaybackStart() {
        // 播放开始时不需要特殊处理，因为是实时处理
    }
    
    override fun onPlaybackStop() {
        // 播放停止时不需要特殊处理，因为是实时处理
    }
    
    override fun onPlaybackComplete() {
        // 播放完成时不需要特殊处理，因为是实时处理
    }
    
    override fun onDestroy() {
        super.onDestroy()
        // 释放资源
        audioRecorder.release()
        audioPlayer.release()
        audioProcessor.release()
        audioBufferPool.clear()
    }
}
```

## 10. 扩展与定制

### 10.1 添加音效处理

可以扩展音频处理模块，添加各种音效处理功能：

```kotlin
// 音效处理器接口
interface AudioEffect {
    fun process(audioData: ByteArray): ByteArray
    fun setParameters(params: Map<String, Any>)
    fun reset()
}

// 混响音效实现
class ReverbEffect : AudioEffect {
    private var roomSize = 0.5f
    private var damping = 0.5f
    private var wetLevel = 0.3f
    private var dryLevel = 0.7f
    
    override fun process(audioData: ByteArray): ByteArray {
        // 实现混响音效算法
        // ...
        return processedData
    }
    
    override fun setParameters(params: Map<String, Any>) {
        roomSize = params["roomSize"] as? Float ?: roomSize
        damping = params["damping"] as? Float ?: damping
        wetLevel = params["wetLevel"] as? Float ?: wetLevel
        dryLevel = params["dryLevel"] as? Float ?: dryLevel
    }
    
    override fun reset() {
        // 重置音效参数
        roomSize = 0.5f
        damping = 0.5f
        wetLevel = 0.3f
        dryLevel = 0.7f
    }
}

// 在AudioStreamProcessor中集成音效处理
class EnhancedAudioStreamProcessor(sampleRate: Int, channels: Int) : AudioStreamProcessor(sampleRate, channels) {
    private val effects = mutableListOf<AudioEffect>()
    
    // 添加音效
    fun addEffect(effect: AudioEffect) {
        effects.add(effect)
    }
    
    // 移除音效
    fun removeEffect(effect: AudioEffect) {
        effects.remove(effect)
    }
    
    // 清空所有音效
    fun clearEffects() {
        effects.clear()
    }
    
    override fun processAudioData(audioData: ByteArray): ByteArray {
        // 先进行基本处理
        var processedData = super.processAudioData(audioData)
        
        // 应用所有音效
        for (effect in effects) {
            processedData = effect.process(processedData)
        }
        
        return processedData
    }
    
    override fun reset() {
        super.reset()
        // 重置所有音效
        for (effect in effects) {
            effect.reset()
        }
    }
}
```

### 10.2 实现音频可视化

可以结合音频处理模块，实现音频可视化功能：

```kotlin
// 音频可视化器类
class AudioVisualizer {
    private val fft = FFT(1024)
    private val audioUtils = AudioUtils()
    
    // 计算音频数据的频谱
    fun calculateSpectrum(audioData: ByteArray): FloatArray {
        // 将字节数组转换为浮点数组
        val floatData = ShortArray(audioData.size / 2)
        for (i in floatData.indices) {
            floatData[i] = ((audioData[2 * i].toInt() and 0xFF) or 
                            (audioData[2 * i + 1].toInt() shl 8)).toShort()
        }
        
        // 执行FFT变换
        val real = FloatArray(floatData.size)
        val imag = FloatArray(floatData.size)
        
        for (i in floatData.indices) {
            real[i] = floatData[i].toFloat()
            imag[i] = 0f
        }
        
        fft.fft(real, imag)
        
        // 计算频谱幅度
        val spectrum = FloatArray(floatData.size / 2)
        for (i in spectrum.indices) {
            spectrum[i] = Math.sqrt((real[i] * real[i] + imag[i] * imag[i]).toDouble()).toFloat()
        }
        
        return spectrum
    }
    
    // 将频谱数据转换为可视化数据
    fun getVisualizationData(spectrum: FloatArray, numBars: Int): FloatArray {
        val barData = FloatArray(numBars)
        val bandWidth = spectrum.size / numBars
        
        for (i in 0 until numBars) {
            var sum = 0f
            val startIndex = i * bandWidth
            val endIndex = minOf(startIndex + bandWidth, spectrum.size)
            
            for (j in startIndex until endIndex) {
                sum += spectrum[j]
            }
            
            // 计算平均值并应用对数刻度以更好地匹配人耳感知
            val avg = sum / (endIndex - startIndex)
            barData[i] = Math.log10(1 + avg) / 3 // 归一化到0-1范围
        }
        
        return barData
    }
}

// 在Activity中使用音频可视化器
class VisualizationActivity : AppCompatActivity(), AudioRecordCallback {
    private lateinit var audioRecorder: AudioRecorder
    private lateinit var audioVisualizer: AudioVisualizer
    private lateinit var visualizationView: VisualizationView
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_visualization)
        
        // 初始化音频可视化器
        audioVisualizer = AudioVisualizer()
        
        // 获取可视化视图
        visualizationView = findViewById(R.id.visualization_view)
        
        // 初始化录音器
        audioRecorder = AudioRecorder(this, this)
        audioRecorder.init(sampleRate = 16000)
        
        // 设置开始按钮点击事件
        btn_start.setOnClickListener {
            // 检查麦克风权限并开始录音
            // ... 权限检查代码 ...
            audioRecorder.startRecording()
        }
        
        // 设置停止按钮点击事件
        btn_stop.setOnClickListener {
            audioRecorder.stopRecording()
        }
    }
    
    // 实现AudioRecordCallback接口方法
    override fun onAudioDataAvailable(audioData: ByteArray) {
        // 计算频谱
        val spectrum = audioVisualizer.calculateSpectrum(audioData)
        
        // 获取可视化数据
        val visualizationData = audioVisualizer.getVisualizationData(spectrum, 32)
        
        // 更新可视化视图
        runOnUiThread {
            visualizationView.updateVisualization(visualizationData)
        }
    }
    
    // 其他回调方法实现
    // ...
}

// 自定义可视化视图
class VisualizationView(context: Context, attrs: AttributeSet?) : View(context, attrs) {
    private val paint = Paint()
    private var visualizationData = FloatArray(0)
    
    init {
        // 初始化画笔
        paint.color = Color.BLUE
        paint.style = Paint.Style.FILL
    }
    
    // 更新可视化数据
    fun updateVisualization(data: FloatArray) {
        visualizationData = data
        invalidate() // 触发重绘
    }
    
    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        
        if (visualizationData.isEmpty()) {
            return
        }
        
        val width = width.toFloat()
        val height = height.toFloat()
        val barWidth = width / visualizationData.size - 2
        
        // 绘制频谱条
        for (i in visualizationData.indices) {
            val barHeight = visualizationData[i] * height
            val left = i * (barWidth + 2)
            val top = height - barHeight
            val right = left + barWidth
            val bottom = height
            
            canvas.drawRect(left, top, right, bottom, paint)
        }
    }
}
```