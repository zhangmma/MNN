# 音频模块 (Audio Module)

## 1. 模块概述

音频模块是MnnTaoAvatar应用的重要组件，负责处理音频的录制、播放、处理和分析等功能。该模块为应用提供了完整的音频处理能力，包括语音识别、语音合成、音效处理等，是实现虚拟形象语音交互的基础。

## 2. 目录结构

音频模块的代码主要位于`app/src/main/java/com/taobao/meta/avatar/audio/`目录下，其结构如下：

```
audio/
├── AudioManager.kt            # 音频管理核心类
├── AudioConfig.kt             # 音频配置类
├── AudioRecorder.kt           # 音频录制类
├── AudioPlayer.kt             # 音频播放类
├── AudioProcessor.kt          # 音频处理类
├── AudioEffectManager.kt      # 音频特效管理类
├── AudioDeviceManager.kt      # 音频设备管理类
├── AudioAnalyzer.kt           # 音频分析类
├── AudioConstants.kt          # 音频常量定义
└── AudioEventListener.kt      # 音频事件监听器接口
```

## 3. 核心类与接口

### 3.1 AudioManager

`AudioManager`是音频模块的核心类，负责管理音频的录制、播放、处理等操作，以及协调各个音频组件之间的交互。

```kotlin
class AudioManager private constructor(private val context: Context) {
    // 音频组件
    private var audioRecorder: AudioRecorder? = null
    private var audioPlayer: AudioPlayer? = null
    private var audioProcessor: AudioProcessor? = null
    private var audioEffectManager: AudioEffectManager? = null
    private var audioDeviceManager: AudioDeviceManager? = null
    private var audioAnalyzer: AudioAnalyzer? = null
    
    // 音频配置
    private var audioConfig: AudioConfig = AudioConfig()
    
    // 事件监听器
    private val eventListeners: MutableList<AudioEventListener> = mutableListOf()
    
    // 初始化音频模块
    fun initialize(): Boolean {
        try {
            // 初始化音频配置
            audioConfig = AudioConfig.getDefaultConfig()
            
            // 初始化音频设备管理器
            audioDeviceManager = AudioDeviceManager(context)
            audioDeviceManager?.initialize()
            
            // 初始化音频录制器
            audioRecorder = AudioRecorder(context)
            audioRecorder?.initialize(audioConfig)
            
            // 初始化音频播放器
            audioPlayer = AudioPlayer(context)
            audioPlayer?.initialize(audioConfig)
            
            // 初始化音频处理器
            audioProcessor = AudioProcessor(context)
            audioProcessor?.initialize(audioConfig)
            
            // 初始化音频特效管理器
            audioEffectManager = AudioEffectManager(context)
            audioEffectManager?.initialize(audioConfig)
            
            // 初始化音频分析器
            audioAnalyzer = AudioAnalyzer(context)
            audioAnalyzer?.initialize(audioConfig)
            
            // 注册设备状态监听器
            audioDeviceManager?.addAudioDeviceListener(audioDeviceListener)
            
            notifyAudioInitialized()
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to initialize audio manager", e)
            notifyAudioError(e)
            return false
        }
    }
    
    // 配置音频参数
    fun configure(config: AudioConfig): Boolean {
        try {
            this.audioConfig = config
            
            // 应用配置到各个组件
            audioRecorder?.configure(config)
            audioPlayer?.configure(config)
            audioProcessor?.configure(config)
            audioEffectManager?.configure(config)
            audioAnalyzer?.configure(config)
            
            notifyAudioConfigChanged(config)
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to configure audio", e)
            notifyAudioError(e)
            return false
        }
    }
    
    // 开始音频录制
    fun startRecording(): Boolean {
        return try {
            audioRecorder?.startRecording() ?: false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to start recording", e)
            notifyAudioError(e)
            false
        }
    }
    
    // 停止音频录制
    fun stopRecording(): Boolean {
        return try {
            audioRecorder?.stopRecording() ?: false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to stop recording", e)
            notifyAudioError(e)
            false
        }
    }
    
    // 播放音频
    fun playAudio(audioData: ByteArray): Boolean {
        return try {
            audioPlayer?.playAudio(audioData) ?: false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to play audio", e)
            notifyAudioError(e)
            false
        }
    }
    
    // 播放音频文件
    fun playAudioFile(filePath: String): Boolean {
        return try {
            audioPlayer?.playAudioFile(filePath) ?: false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to play audio file", e)
            notifyAudioError(e)
            false
        }
    }
    
    // 停止音频播放
    fun stopPlayback(): Boolean {
        return try {
            audioPlayer?.stopPlayback() ?: false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to stop playback", e)
            notifyAudioError(e)
            false
        }
    }
    
    // 处理音频数据
    fun processAudio(audioData: ByteArray): ByteArray {
        return try {
            audioProcessor?.processAudio(audioData) ?: audioData
        } catch (e: Exception) {
            Log.e(TAG, "Failed to process audio", e)
            notifyAudioError(e)
            audioData
        }
    }
    
    // 应用音频特效
    fun applyAudioEffect(audioData: ByteArray, effectType: AudioEffectType, effectParams: Map<String, Any>): ByteArray {
        return try {
            audioEffectManager?.applyEffect(audioData, effectType, effectParams) ?: audioData
        } catch (e: Exception) {
            Log.e(TAG, "Failed to apply audio effect", e)
            notifyAudioError(e)
            audioData
        }
    }
    
    // 分析音频数据
    fun analyzeAudio(audioData: ByteArray): AudioAnalysisResult {
        return try {
            audioAnalyzer?.analyzeAudio(audioData) ?: AudioAnalysisResult()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to analyze audio", e)
            notifyAudioError(e)
            AudioAnalysisResult()
        }
    }
    
    // 添加音频事件监听器
    fun addAudioEventListener(listener: AudioEventListener) {
        if (!eventListeners.contains(listener)) {
            eventListeners.add(listener)
        }
    }
    
    // 移除音频事件监听器
    fun removeAudioEventListener(listener: AudioEventListener) {
        eventListeners.remove(listener)
    }
    
    // 释放资源
    fun release() {
        try {
            // 停止所有音频操作
            stopRecording()
            stopPlayback()
            
            // 释放各个组件
            audioRecorder?.release()
            audioPlayer?.release()
            audioProcessor?.release()
            audioEffectManager?.release()
            audioAnalyzer?.release()
            
            // 释放设备管理器
            if (audioDeviceManager != null) {
                audioDeviceManager?.removeAudioDeviceListener(audioDeviceListener)
                audioDeviceManager?.release()
            }
            
            // 清空监听器列表
            eventListeners.clear()
            
            notifyAudioReleased()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to release audio resources", e)
        }
    }
    
    // 音频设备监听器
    private val audioDeviceListener = object : AudioDeviceListener {
        override fun onAudioDeviceChanged(deviceType: AudioDeviceType) {
            // 处理音频设备变化事件
            notifyAudioDeviceChanged(deviceType)
        }
        
        override fun onAudioDeviceError(error: Exception) {
            // 处理音频设备错误事件
            notifyAudioError(error)
        }
    }
    
    // 通知音频事件
    private fun notifyAudioInitialized() {
        eventListeners.forEach { it.onAudioInitialized() }
    }
    
    private fun notifyAudioConfigChanged(config: AudioConfig) {
        eventListeners.forEach { it.onAudioConfigChanged(config) }
    }
    
    private fun notifyAudioDeviceChanged(deviceType: AudioDeviceType) {
        eventListeners.forEach { it.onAudioDeviceChanged(deviceType) }
    }
    
    private fun notifyAudioError(error: Exception) {
        eventListeners.forEach { it.onAudioError(error) }
    }
    
    private fun notifyAudioReleased() {
        eventListeners.forEach { it.onAudioReleased() }
    }
    
    companion object {
        private const val TAG = "AudioManager"
        private var instance: AudioManager? = null
        
        // 单例模式
        fun getInstance(context: Context): AudioManager {
            if (instance == null) {
                synchronized(AudioManager::class.java) {
                    if (instance == null) {
                        instance = AudioManager(context.applicationContext)
                    }
                }
            }
            return instance!!
        }
        
        // 释放单例
        fun releaseInstance() {
            instance?.release()
            instance = null
        }
    }
}
```

### 3.2 AudioConfig

`AudioConfig`类用于存储和管理音频的配置参数，包括采样率、声道数、位深度等。

```kotlin
class AudioConfig {
    // 采样率
    var sampleRate: Int = 16000
    
    // 声道数
    var channelCount: Int = 1
    
    // 位深度
    var bitsPerSample: Int = 16
    
    // 缓冲区大小
    var bufferSize: Int = 4096
    
    // 音频格式
    var audioFormat: AudioFormat = AudioFormat.PCM_16BIT
    
    // 录音源
    var audioSource: AudioSource = AudioSource.MIC
    
    // 音频编码器
    var audioEncoder: String = MediaRecorder.AudioEncoder.AAC
    
    // 音频输出格式
    var outputFormat: String = MediaRecorder.OutputFormat.MPEG_4
    
    // 音量
    var volume: Float = 1.0f
    
    // 是否启用音频处理
    var enableAudioProcessing: Boolean = true
    
    // 是否启用音频特效
    var enableAudioEffects: Boolean = true
    
    // 构建者模式
    class Builder {
        private val config = AudioConfig()
        
        fun setSampleRate(sampleRate: Int): Builder {
            config.sampleRate = sampleRate
            return this
        }
        
        fun setChannelCount(channelCount: Int): Builder {
            config.channelCount = channelCount
            return this
        }
        
        fun setBitsPerSample(bitsPerSample: Int): Builder {
            config.bitsPerSample = bitsPerSample
            return this
        }
        
        fun setBufferSize(bufferSize: Int): Builder {
            config.bufferSize = bufferSize
            return this
        }
        
        fun setAudioFormat(format: AudioFormat): Builder {
            config.audioFormat = format
            return this
        }
        
        fun setAudioSource(source: AudioSource): Builder {
            config.audioSource = source
            return this
        }
        
        fun setAudioEncoder(encoder: String): Builder {
            config.audioEncoder = encoder
            return this
        }
        
        fun setOutputFormat(format: String): Builder {
            config.outputFormat = format
            return this
        }
        
        fun setVolume(volume: Float): Builder {
            config.volume = volume
            return this
        }
        
        fun enableAudioProcessing(enable: Boolean): Builder {
            config.enableAudioProcessing = enable
            return this
        }
        
        fun enableAudioEffects(enable: Boolean): Builder {
            config.enableAudioEffects = enable
            return this
        }
        
        fun build(): AudioConfig {
            return config
        }
    }
    
    companion object {
        // 默认配置
        fun getDefaultConfig(): AudioConfig {
            return Builder().build()
        }
        
        // 高质量配置
        fun getHighQualityConfig(): AudioConfig {
            return Builder()
                .setSampleRate(44100)
                .setChannelCount(2)
                .setBitsPerSample(24)
                .setBufferSize(8192)
                .build()
        }
        
        // 低延迟配置
        fun getLowLatencyConfig(): AudioConfig {
            return Builder()
                .setSampleRate(48000)
                .setChannelCount(1)
                .setBitsPerSample(16)
                .setBufferSize(1024)
                .build()
        }
    }
}

// 音频格式枚举
enum class AudioFormat {
    PCM_8BIT,
    PCM_16BIT,
    PCM_24BIT,
    PCM_FLOAT,
    AAC,
    MP3
}

// 音频源枚举
enum class AudioSource {
    MIC,
    VOICE_RECOGNITION,
    VOICE_COMMUNICATION,
    UNPROCESSED
}
```

### 3.3 AudioRecorder

`AudioRecorder`类负责音频录制功能，支持不同的音频源、格式和参数配置。

```kotlin
class AudioRecorder(private val context: Context) {
    // 音频录制相关变量
    private var audioRecord: AudioRecord? = null
    private var audioConfig: AudioConfig = AudioConfig.getDefaultConfig()
    private var isRecording: Boolean = false
    private var recordingThread: Thread? = null
    private val audioDataListeners: MutableList<AudioDataListener> = mutableListOf()
    
    // 初始化音频录制器
    fun initialize(config: AudioConfig): Boolean {
        try {
            this.audioConfig = config
            
            // 计算最小缓冲区大小
            val minBufferSize = AudioRecord.getMinBufferSize(
                config.sampleRate,
                if (config.channelCount > 1) AudioFormat.CHANNEL_IN_STEREO else AudioFormat.CHANNEL_IN_MONO,
                AudioFormat.ENCODING_PCM_16BIT
            )
            
            // 创建AudioRecord实例
            audioRecord = AudioRecord(
                getAudioSource(config.audioSource),
                config.sampleRate,
                if (config.channelCount > 1) AudioFormat.CHANNEL_IN_STEREO else AudioFormat.CHANNEL_IN_MONO,
                AudioFormat.ENCODING_PCM_16BIT,
                maxOf(minBufferSize, config.bufferSize)
            )
            
            return audioRecord?.state == AudioRecord.STATE_INITIALIZED
        } catch (e: Exception) {
            Log.e(TAG, "Failed to initialize audio recorder", e)
            return false
        }
    }
    
    // 配置音频录制参数
    fun configure(config: AudioConfig): Boolean {
        try {
            // 停止录制
            stopRecording()
            
            // 释放资源
            release()
            
            // 重新初始化
            return initialize(config)
        } catch (e: Exception) {
            Log.e(TAG, "Failed to configure audio recorder", e)
            return false
        }
    }
    
    // 开始录制
    fun startRecording(): Boolean {
        try {
            if (audioRecord?.state != AudioRecord.STATE_INITIALIZED || isRecording) {
                return false
            }
            
            // 开始录制
            audioRecord?.startRecording()
            isRecording = true
            
            // 创建录制线程
            recordingThread = Thread { recordingLoop() }
            recordingThread?.start()
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to start recording", e)
            isRecording = false
            return false
        }
    }
    
    // 停止录制
    fun stopRecording(): Boolean {
        try {
            if (!isRecording || audioRecord == null) {
                return false
            }
            
            isRecording = false
            
            // 停止录制
            try {
                audioRecord?.stop()
            } catch (e: Exception) {
                Log.e(TAG, "Error stopping audio recording", e)
            }
            
            // 等待录制线程结束
            if (recordingThread != null) {
                try {
                    recordingThread?.join(1000)
                } catch (e: InterruptedException) {
                    Log.e(TAG, "Interrupted while waiting for recording thread", e)
                }
                recordingThread = null
            }
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to stop recording", e)
            isRecording = false
            return false
        }
    }
    
    // 录制循环
    private fun recordingLoop() {
        val buffer = ByteArray(audioConfig.bufferSize)
        
        while (isRecording && !Thread.interrupted()) {
            try {
                // 读取音频数据
                val readSize = audioRecord?.read(buffer, 0, buffer.size) ?: 0
                
                if (readSize > 0 && isRecording) {
                    // 处理读取到的音频数据
                    processAudioData(buffer, readSize)
                }
            } catch (e: Exception) {
                Log.e(TAG, "Error in recording loop", e)
                break
            }
        }
    }
    
    // 处理音频数据
    private fun processAudioData(buffer: ByteArray, size: Int) {
        // 创建数据副本以避免并发问题
        val audioData = ByteArray(size)
        System.arraycopy(buffer, 0, audioData, 0, size)
        
        // 通知所有监听器
        for (listener in audioDataListeners) {
            try {
                listener.onAudioDataReceived(audioData)
            } catch (e: Exception) {
                Log.e(TAG, "Error notifying audio data listener", e)
            }
        }
    }
    
    // 添加音频数据监听器
    fun addAudioDataListener(listener: AudioDataListener) {
        if (!audioDataListeners.contains(listener)) {
            audioDataListeners.add(listener)
        }
    }
    
    // 移除音频数据监听器
    fun removeAudioDataListener(listener: AudioDataListener) {
        audioDataListeners.remove(listener)
    }
    
    // 获取录制状态
    fun isRecording(): Boolean {
        return isRecording
    }
    
    // 释放资源
    fun release() {
        try {
            stopRecording()
            
            if (audioRecord != null) {
                audioRecord?.release()
                audioRecord = null
            }
            
            audioDataListeners.clear()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to release audio recorder", e)
        }
    }
    
    // 辅助方法：获取音频源
    private fun getAudioSource(source: AudioSource): Int {
        return when (source) {
            AudioSource.MIC -> MediaRecorder.AudioSource.MIC
            AudioSource.VOICE_RECOGNITION -> MediaRecorder.AudioSource.VOICE_RECOGNITION
            AudioSource.VOICE_COMMUNICATION -> MediaRecorder.AudioSource.VOICE_COMMUNICATION
            AudioSource.UNPROCESSED -> if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
                MediaRecorder.AudioSource.UNPROCESSED
            } else {
                MediaRecorder.AudioSource.MIC
            }
            else -> MediaRecorder.AudioSource.MIC
        }
    }
    
    companion object {
        private const val TAG = "AudioRecorder"
    }
}

// 音频数据监听器接口
interface AudioDataListener {
    fun onAudioDataReceived(audioData: ByteArray)
}
```

### 3.4 AudioPlayer

`AudioPlayer`类负责音频播放功能，支持播放原始音频数据或音频文件。

```kotlin
class AudioPlayer(private val context: Context) {
    // 音频播放相关变量
    private var audioTrack: AudioTrack? = null
    private var audioConfig: AudioConfig = AudioConfig.getDefaultConfig()
    private var isPlaying: Boolean = false
    private var playbackThread: Thread? = null
    private val audioQueue: BlockingQueue<ByteArray> = LinkedBlockingQueue()
    private val playbackListeners: MutableList<PlaybackListener> = mutableListOf()
    
    // 初始化音频播放器
    fun initialize(config: AudioConfig): Boolean {
        try {
            this.audioConfig = config
            
            // 计算最小缓冲区大小
            val minBufferSize = AudioTrack.getMinBufferSize(
                config.sampleRate,
                if (config.channelCount > 1) AudioFormat.CHANNEL_OUT_STEREO else AudioFormat.CHANNEL_OUT_MONO,
                AudioFormat.ENCODING_PCM_16BIT
            )
            
            // 创建AudioTrack实例
            audioTrack = AudioTrack(
                AudioManager.STREAM_MUSIC,
                config.sampleRate,
                if (config.channelCount > 1) AudioFormat.CHANNEL_OUT_STEREO else AudioFormat.CHANNEL_OUT_MONO,
                AudioFormat.ENCODING_PCM_16BIT,
                maxOf(minBufferSize, config.bufferSize),
                AudioTrack.MODE_STREAM
            )
            
            return audioTrack?.state == AudioTrack.STATE_INITIALIZED
        } catch (e: Exception) {
            Log.e(TAG, "Failed to initialize audio player", e)
            return false
        }
    }
    
    // 配置音频播放参数
    fun configure(config: AudioConfig): Boolean {
        try {
            // 停止播放
            stopPlayback()
            
            // 清空播放队列
            audioQueue.clear()
            
            // 释放资源
            release()
            
            // 重新初始化
            return initialize(config)
        } catch (e: Exception) {
            Log.e(TAG, "Failed to configure audio player", e)
            return false
        }
    }
    
    // 播放音频数据
    fun playAudio(audioData: ByteArray): Boolean {
        try {
            if (audioTrack?.state != AudioTrack.STATE_INITIALIZED) {
                return false
            }
            
            // 将音频数据添加到播放队列
            audioQueue.offer(audioData)
            
            // 如果没有正在播放，开始播放
            if (!isPlaying) {
                startPlaybackThread()
            }
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to play audio", e)
            return false
        }
    }
    
    // 播放音频文件
    fun playAudioFile(filePath: String): Boolean {
        try {
            // 读取音频文件
            val audioData = readAudioFile(filePath)
            
            // 播放音频数据
            return playAudio(audioData)
        } catch (e: Exception) {
            Log.e(TAG, "Failed to play audio file", e)
            return false
        }
    }
    
    // 开始播放线程
    private fun startPlaybackThread() {
        if (isPlaying || playbackThread != null) {
            return
        }
        
        isPlaying = true
        
        // 创建播放线程
        playbackThread = Thread { playbackLoop() }
        playbackThread?.start()
        
        // 通知播放开始
        notifyPlaybackStarted()
    }
    
    // 播放循环
    private fun playbackLoop() {
        while (isPlaying && !Thread.interrupted()) {
            try {
                // 从队列中获取音频数据
                val audioData = audioQueue.poll(100, TimeUnit.MILLISECONDS)
                
                if (audioData != null) {
                    // 播放音频数据
                    playAudioData(audioData)
                } else if (audioQueue.isEmpty()) {
                    // 队列为空，停止播放
                    stopPlayback()
                    break
                }
            } catch (e: InterruptedException) {
                Log.d(TAG, "Playback thread interrupted")
                break
            } catch (e: Exception) {
                Log.e(TAG, "Error in playback loop", e)
                break
            }
        }
    }
    
    // 播放音频数据
    private fun playAudioData(audioData: ByteArray) {
        try {
            if (audioTrack?.playState == AudioTrack.PLAYSTATE_STOPPED) {
                audioTrack?.play()
            }
            
            // 写入音频数据
            val written = audioTrack?.write(audioData, 0, audioData.size) ?: 0
            
            // 通知播放进度
            notifyPlaybackProgress(audioData.size)
            
            if (written < 0) {
                Log.e(TAG, "Error writing audio data: $written")
                stopPlayback()
            }
        } catch (e: Exception) {
            Log.e(TAG, "Error playing audio data", e)
            stopPlayback()
        }
    }
    
    // 停止播放
    fun stopPlayback(): Boolean {
        try {
            if (!isPlaying || audioTrack == null) {
                return false
            }
            
            isPlaying = false
            
            // 停止播放
            try {
                if (audioTrack?.playState == AudioTrack.PLAYSTATE_PLAYING) {
                    audioTrack?.stop()
                }
            } catch (e: Exception) {
                Log.e(TAG, "Error stopping audio playback", e)
            }
            
            // 清空播放队列
            audioQueue.clear()
            
            // 等待播放线程结束
            if (playbackThread != null) {
                try {
                    playbackThread?.interrupt()
                    playbackThread?.join(1000)
                } catch (e: InterruptedException) {
                    Log.e(TAG, "Interrupted while waiting for playback thread", e)
                }
                playbackThread = null
            }
            
            // 通知播放停止
            notifyPlaybackStopped()
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to stop playback", e)
            isPlaying = false
            return false
        }
    }
    
    // 暂停播放
    fun pausePlayback(): Boolean {
        try {
            if (!isPlaying || audioTrack == null) {
                return false
            }
            
            // 暂停播放
            if (audioTrack?.playState == AudioTrack.PLAYSTATE_PLAYING) {
                audioTrack?.pause()
            }
            
            // 通知播放暂停
            notifyPlaybackPaused()
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to pause playback", e)
            return false
        }
    }
    
    // 继续播放
    fun resumePlayback(): Boolean {
        try {
            if (!isPlaying || audioTrack == null) {
                return false
            }
            
            // 继续播放
            if (audioTrack?.playState == AudioTrack.PLAYSTATE_PAUSED) {
                audioTrack?.play()
            }
            
            // 通知播放继续
            notifyPlaybackResumed()
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to resume playback", e)
            return false
        }
    }
    
    // 设置音量
    fun setVolume(volume: Float): Boolean {
        try {
            if (audioTrack == null) {
                return false
            }
            
            // 确保音量在有效范围内
            val clampedVolume = volume.coerceIn(0.0f, 1.0f)
            
            // 设置音量
            audioTrack?.setVolume(clampedVolume)
            
            // 更新配置
            audioConfig.volume = clampedVolume
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to set volume", e)
            return false
        }
    }
    
    // 获取播放状态
    fun isPlaying(): Boolean {
        return isPlaying
    }
    
    // 添加播放监听器
    fun addPlaybackListener(listener: PlaybackListener) {
        if (!playbackListeners.contains(listener)) {
            playbackListeners.add(listener)
        }
    }
    
    // 移除播放监听器
    fun removePlaybackListener(listener: PlaybackListener) {
        playbackListeners.remove(listener)
    }
    
    // 读取音频文件
    private fun readAudioFile(filePath: String): ByteArray {
        val file = File(filePath)
        val inputStream = FileInputStream(file)
        val byteArrayOutputStream = ByteArrayOutputStream()
        
        val buffer = ByteArray(4096)
        var bytesRead: Int
        
        while (inputStream.read(buffer).also { bytesRead = it } != -1) {
            byteArrayOutputStream.write(buffer, 0, bytesRead)
        }
        
        inputStream.close()
        
        return byteArrayOutputStream.toByteArray()
    }
    
    // 通知播放事件
    private fun notifyPlaybackStarted() {
        playbackListeners.forEach { it.onPlaybackStarted() }
    }
    
    private fun notifyPlaybackStopped() {
        playbackListeners.forEach { it.onPlaybackStopped() }
    }
    
    private fun notifyPlaybackPaused() {
        playbackListeners.forEach { it.onPlaybackPaused() }
    }
    
    private fun notifyPlaybackResumed() {
        playbackListeners.forEach { it.onPlaybackResumed() }
    }
    
    private fun notifyPlaybackProgress(bytesPlayed: Int) {
        playbackListeners.forEach { it.onPlaybackProgress(bytesPlayed) }
    }
    
    // 释放资源
    fun release() {
        try {
            stopPlayback()
            
            if (audioTrack != null) {
                audioTrack?.release()
                audioTrack = null
            }
            
            playbackListeners.clear()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to release audio player", e)
        }
    }
    
    companion object {
        private const val TAG = "AudioPlayer"
    }
}

// 播放监听器接口
interface PlaybackListener {
    fun onPlaybackStarted()
    fun onPlaybackStopped()
    fun onPlaybackPaused()
    fun onPlaybackResumed()
    fun onPlaybackProgress(bytesPlayed: Int)
}
```

### 3.5 AudioProcessor

`AudioProcessor`类负责音频数据的处理，包括降噪、回声消除、自动增益控制等功能。

```kotlin
class AudioProcessor(private val context: Context) {
    // 音频处理相关变量
    private var audioConfig: AudioConfig = AudioConfig.getDefaultConfig()
    private var noiseSuppressor: NoiseSuppressor? = null
    private var echoCanceller: EchoCanceller? = null
    private var automaticGainControl: AutomaticGainControl? = null
    private var audioEffects: MutableList<AudioEffect> = mutableListOf()
    
    // 初始化音频处理器
    fun initialize(config: AudioConfig): Boolean {
        try {
            this.audioConfig = config
            
            // 初始化降噪器
            if (NoiseSuppressor.isAvailable()) {
                noiseSuppressor = NoiseSuppressor.create(0)
                noiseSuppressor?.enabled = true
            }
            
            // 初始化回声消除器
            if (EchoCanceller.isAvailable()) {
                echoCanceller = EchoCanceller.create(0)
                echoCanceller?.enabled = true
            }
            
            // 初始化自动增益控制器
            if (AutomaticGainControl.isAvailable()) {
                automaticGainControl = AutomaticGainControl.create(0)
                automaticGainControl?.enabled = true
            }
            
            // 初始化自定义音频效果
            initializeAudioEffects()
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to initialize audio processor", e)
            return false
        }
    }
    
    // 配置音频处理器
    fun configure(config: AudioConfig): Boolean {
        try {
            this.audioConfig = config
            
            // 更新音频效果配置
            updateAudioEffectsConfig()
            
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to configure audio processor", e)
            return false
        }
    }
    
    // 处理音频数据
    fun processAudio(audioData: ByteArray): ByteArray {
        // 如果禁用音频处理，直接返回原始数据
        if (!audioConfig.enableAudioProcessing) {
            return audioData
        }
        
        try {
            // 创建数据副本以避免修改原始数据
            var processedData = audioData.copyOf()
            
            // 应用各种音频处理算法
            processedData = applyNoiseSuppression(processedData)
            processedData = applyEchoCancellation(processedData)
            processedData = applyAutomaticGainControl(processedData)
            
            // 应用自定义音频效果
            for (effect in audioEffects) {
                processedData = effect.apply(processedData)
            }
            
            return processedData
        } catch (e: Exception) {
            Log.e(TAG, "Failed to process audio", e)
            return audioData
        }
    }
    
    // 应用降噪处理
    private fun applyNoiseSuppression(audioData: ByteArray): ByteArray {
        // 实现降噪算法
        // ...
        return audioData
    }
    
    // 应用回声消除处理
    private fun applyEchoCancellation(audioData: ByteArray): ByteArray {
        // 实现回声消除算法
        // ...
        return audioData
    }
    
    // 应用自动增益控制
    private fun applyAutomaticGainControl(audioData: ByteArray): ByteArray {
        // 实现自动增益控制算法
        // ...
        return audioData
    }
    
    // 初始化自定义音频效果
    private fun initializeAudioEffects() {
        // 添加自定义音频效果
        // ...
    }
    
    // 更新音频效果配置
    private fun updateAudioEffectsConfig() {
        // 更新自定义音频效果的配置
        // ...
    }
    
    // 启用/禁用降噪
    fun setNoiseSuppressionEnabled(enabled: Boolean): Boolean {
        try {
            if (noiseSuppressor != null) {
                noiseSuppressor?.enabled = enabled
                return true
            }
            return false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to set noise suppression enabled", e)
            return false
        }
    }
    
    // 启用/禁用回声消除
    fun setEchoCancellationEnabled(enabled: Boolean): Boolean {
        try {
            if (echoCanceller != null) {
                echoCanceller?.enabled = enabled
                return true
            }
            return false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to set echo cancellation enabled", e)
            return false
        }
    }
    
    // 启用/禁用自动增益控制
    fun setAutomaticGainControlEnabled(enabled: Boolean): Boolean {
        try {
            if (automaticGainControl != null) {
                automaticGainControl?.enabled = enabled
                return true
            }
            return false
        } catch (e: Exception) {
            Log.e(TAG, "Failed to set automatic gain control enabled", e)
            return false
        }
    }
    
    // 添加自定义音频效果
    fun addAudioEffect(effect: AudioEffect) {
        if (!audioEffects.contains(effect)) {
            audioEffects.add(effect)
        }
    }
    
    // 移除自定义音频效果
    fun removeAudioEffect(effect: AudioEffect) {
        audioEffects.remove(effect)
    }
    
    // 释放资源
    fun release() {
        try {
            // 释放内置音频效果
            noiseSuppressor?.release()
            noiseSuppressor = null
            
            echoCanceller?.release()
            echoCanceller = null
            
            automaticGainControl?.release()
            automaticGainControl = null
            
            // 释放自定义音频效果
            for (effect in audioEffects) {
                effect.release()
            }
            audioEffects.clear()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to release audio processor", e)
        }
    }
    
    companion object {
        private const val TAG = "AudioProcessor"
    }
}

// 音频效果接口
interface AudioEffect {
    fun apply(audioData: ByteArray): ByteArray
    fun release()
}
```

## 4. 工作流程

### 4.1 音频录制流程

音频录制流程如下：

1. 初始化`AudioManager`
2. 配置音频录制参数
3. 开始录制
4. 处理录制的音频数据
5. 停止录制

```kotlin
// 音频录制示例
private fun startAudioRecording() {
    // 1. 初始化AudioManager
    val audioManager = AudioManager.getInstance(context)
    audioManager.initialize()
    
    // 2. 配置音频参数
    val config = AudioConfig.Builder()
        .setSampleRate(16000)
        .setChannelCount(1)
        .setBitsPerSample(16)
        .setAudioSource(AudioSource.VOICE_RECOGNITION)
        .build()
    audioManager.configure(config)
    
    // 3. 添加音频数据监听器
    audioManager.addAudioDataListener(object : AudioDataListener {
        override fun onAudioDataReceived(audioData: ByteArray) {
            // 4. 处理录制的音频数据
            processRecordedAudio(audioData)
        }
    })
    
    // 5. 开始录制
    val started = audioManager.startRecording()
    if (started) {
        Log.d("AudioDemo", "Recording started successfully")
    } else {
        Log.e("AudioDemo", "Failed to start recording")
    }
}

private fun stopAudioRecording() {
    val audioManager = AudioManager.getInstance(context)
    val stopped = audioManager.stopRecording()
    if (stopped) {
        Log.d("AudioDemo", "Recording stopped successfully")
    } else {
        Log.e("AudioDemo", "Failed to stop recording")
    }
}

private fun processRecordedAudio(audioData: ByteArray) {
    // 处理录制的音频数据
    // 例如进行语音识别、音频分析等
    
    // 语音识别示例
    val recognizedText = speechRecognizer.recognize(audioData)
    if (recognizedText.isNotEmpty()) {
        Log.d("AudioDemo", "Recognized text: $recognizedText")
    }
    
    // 音频分析示例
    val audioAnalysisResult = audioManager.analyzeAudio(audioData)
    Log.d("AudioDemo", "Audio level: ${audioAnalysisResult.audioLevel}")
}
```

### 4.2 音频播放流程

音频播放流程如下：

1. 初始化`AudioManager`
2. 配置音频播放参数
3. 准备音频数据或音频文件
4. 开始播放
5. 监控播放进度
6. 停止播放

```kotlin
// 音频播放示例
private fun playAudioData(audioData: ByteArray) {
    // 1. 初始化AudioManager
    val audioManager = AudioManager.getInstance(context)
    audioManager.initialize()
    
    // 2. 配置音频参数
    val config = AudioConfig.Builder()
        .setSampleRate(44100)
        .setChannelCount(2)
        .setBitsPerSample(16)
        .build()
    audioManager.configure(config)
    
    // 3. 添加播放监听器
    audioManager.addPlaybackListener(object : PlaybackListener {
        override fun onPlaybackStarted() {
            Log.d("AudioDemo", "Playback started")
        }
        
        override fun onPlaybackStopped() {
            Log.d("AudioDemo", "Playback stopped")
        }
        
        override fun onPlaybackPaused() {
            Log.d("AudioDemo", "Playback paused")
        }
        
        override fun onPlaybackResumed() {
            Log.d("AudioDemo", "Playback resumed")
        }
        
        override fun onPlaybackProgress(bytesPlayed: Int) {
            // 更新播放进度
            updatePlaybackProgress(bytesPlayed)
        }
    })
    
    // 4. 设置音量
    audioManager.setVolume(0.8f)
    
    // 5. 播放音频数据
    val played = audioManager.playAudio(audioData)
    if (played) {
        Log.d("AudioDemo", "Audio playback started successfully")
    } else {
        Log.e("AudioDemo", "Failed to start audio playback")
    }
}

private fun playAudioFile(filePath: String) {
    val audioManager = AudioManager.getInstance(context)
    val played = audioManager.playAudioFile(filePath)
    if (played) {
        Log.d("AudioDemo", "Audio file playback started successfully")
    } else {
        Log.e("AudioDemo", "Failed to start audio file playback")
    }
}

private fun stopAudioPlayback() {
    val audioManager = AudioManager.getInstance(context)
    val stopped = audioManager.stopPlayback()
    if (stopped) {
        Log.d("AudioDemo", "Playback stopped successfully")
    } else {
        Log.e("AudioDemo", "Failed to stop playback")
    }
}

private fun updatePlaybackProgress(bytesPlayed: Int) {
    // 更新播放进度UI
    runOnUiThread {
        val totalBytes = currentAudioTotalBytes
        if (totalBytes > 0) {
            val progress = (bytesPlayed.toFloat() / totalBytes * 100).toInt()
            playbackProgressBar.progress = progress
        }
    }
}
```

## 5. 音频特效与处理

音频模块支持多种音频特效和处理功能，可以根据需要应用不同的音频效果。

### 5.1 内置音频特效

音频模块内置了一些常用的音频特效，如降噪、回声消除、自动增益控制等。

```kotlin
// 启用/禁用内置音频特效
private fun configureBuiltInAudioEffects() {
    val audioManager = AudioManager.getInstance(context)
    val audioProcessor = audioManager.getAudioProcessor()
    
    // 启用降噪
    audioProcessor.setNoiseSuppressionEnabled(true)
    
    // 启用回声消除
    audioProcessor.setEchoCancellationEnabled(true)
    
    // 启用自动增益控制
    audioProcessor.setAutomaticGainControlEnabled(true)
}
```

### 5.2 自定义音频特效

除了内置的音频特效外，音频模块还支持自定义音频特效。可以通过实现`AudioEffect`接口来创建自定义音频特效。

```kotlin
// 自定义音频特效示例
class ReverbEffect : AudioEffect {
    private var roomSize: Float = 0.5f
    private var damping: Float = 0.5f
    
    fun setRoomSize(size: Float) {
        this.roomSize = size.coerceIn(0.0f, 1.0f)
    }
    
    fun setDamping(damp: Float) {
        this.damping = damp.coerceIn(0.0f, 1.0f)
    }
    
    override fun apply(audioData: ByteArray): ByteArray {
        // 实现混响效果算法
        // ...
        return audioData
    }
    
    override fun release() {
        // 释放资源
    }
}

class PitchShiftEffect : AudioEffect {
    private var pitchFactor: Float = 1.0f
    
    fun setPitchFactor(factor: Float) {
        this.pitchFactor = factor.coerceIn(0.5f, 2.0f)
    }
    
    override fun apply(audioData: ByteArray): ByteArray {
        // 实现 pitch shift 算法
        // ...
        return audioData
    }
    
    override fun release() {
        // 释放资源
    }
}

// 添加自定义音频特效
private fun addCustomAudioEffects() {
    val audioManager = AudioManager.getInstance(context)
    val audioProcessor = audioManager.getAudioProcessor()
    
    // 创建混响效果
    val reverbEffect = ReverbEffect()
    reverbEffect.setRoomSize(0.8f)
    reverbEffect.setDamping(0.4f)
    
    // 创建 pitch shift 效果
    val pitchShiftEffect = PitchShiftEffect()
    pitchShiftEffect.setPitchFactor(1.2f)
    
    // 添加自定义效果到音频处理器
    audioProcessor.addAudioEffect(reverbEffect)
    audioProcessor.addAudioEffect(pitchShiftEffect)
}
```

## 6. 音频分析与可视化

音频模块提供了音频分析功能，可以分析音频的频谱、音量、音调等特性，并支持音频可视化。

### 6.1 音频分析

`AudioAnalyzer`类用于分析音频数据的各种特性。

```kotlin
// 音频分析示例
private fun analyzeAudioData(audioData: ByteArray) {
    val audioManager = AudioManager.getInstance(context)
    
    // 分析音频数据
    val analysisResult = audioManager.analyzeAudio(audioData)
    
    // 获取分析结果
    val audioLevel = analysisResult.audioLevel // 音频电平
    val pitch = analysisResult.pitch // 音调
    val spectralCentroid = analysisResult.spectralCentroid // 频谱质心
    val rms = analysisResult.rms // 均方根
    val isSilence = analysisResult.isSilence // 是否为静音
    
    // 处理分析结果
    Log.d("AudioAnalysis", "Audio level: $audioLevel")
    Log.d("AudioAnalysis", "Pitch: $pitch")
    Log.d("AudioAnalysis", "Spectral centroid: $spectralCentroid")
    Log.d("AudioAnalysis", "RMS: $rms")
    Log.d("AudioAnalysis", "Is silence: $isSilence")
    
    // 根据分析结果进行处理
    if (isSilence) {
        // 处理静音情况
        handleSilence()
    } else {
        // 处理非静音情况
        handleAudio(audioLevel, pitch)
    }
}
```

### 6.2 音频可视化

音频可视化可以将音频数据转换为视觉效果，提升用户体验。

```kotlin
// 音频可视化示例
private fun setupAudioVisualization() {
    // 创建音频可视化视图
    val audioVisualizer = AudioVisualizerView(context)
    
    // 添加到布局
    visualizationContainer.addView(audioVisualizer)
    
    // 配置音频管理器以支持可视化
    val audioManager = AudioManager.getInstance(context)
    
    // 添加音频数据监听器进行可视化
    audioManager.addAudioDataListener(object : AudioDataListener {
        override fun onAudioDataReceived(audioData: ByteArray) {
            // 分析音频数据
            val analysisResult = audioManager.analyzeAudio(audioData)
            
            // 更新可视化视图
            runOnUiThread {
                audioVisualizer.updateVisualization(analysisResult)
            }
        }
    })
}

// 自定义音频可视化视图
class AudioVisualizerView(context: Context, attrs: AttributeSet? = null) : View(context, attrs) {
    private val paint = Paint()
    private var spectrumData: FloatArray = FloatArray(0)
    private var audioLevel: Float = 0f
    
    init {
        // 初始化画笔
        paint.color = Color.BLUE
        paint.style = Paint.Style.FILL
        paint.strokeWidth = 2f
    }
    
    fun updateVisualization(analysisResult: AudioAnalysisResult) {
        // 更新频谱数据
        spectrumData = analysisResult.spectrumData
        
        // 更新音频电平
        audioLevel = analysisResult.audioLevel
        
        // 触发重绘
        invalidate()
    }
    
    override fun onDraw(canvas: Canvas?) {
        super.onDraw(canvas)
        
        if (canvas == null) return
        
        val width = width.toFloat()
        val height = height.toFloat()
        
        // 绘制频谱可视化
        if (spectrumData.isNotEmpty()) {
            val barWidth = width / spectrumData.size
            
            for (i in spectrumData.indices) {
                val barHeight = spectrumData[i] * height
                val x = i * barWidth
                val y = height - barHeight
                
                // 绘制频谱条
                canvas.drawRect(x, y, x + barWidth - 1, height, paint)
            }
        }
        
        // 绘制音频电平指示器
        val levelWidth = width * audioLevel
        canvas.drawRect(0f, 0f, levelWidth, 10f, paint)
    }
}
```

## 7. 错误处理与恢复

音频模块包含完善的错误处理与恢复机制，以应对各种可能出现的问题。

### 7.1 异常处理

在音频操作过程中，可能会遇到各种异常情况，如权限被拒绝、设备不可用等。音频模块提供了异常处理机制，可以捕获并处理这些异常。

```kotlin
// 音频异常处理示例
private fun setupAudioErrorHandling() {
    val audioManager = AudioManager.getInstance(context)
    
    // 添加音频事件监听器
    audioManager.addAudioEventListener(object : AudioEventListener {
        override fun onAudioInitialized() {
            Log.d("AudioErrorHandling", "Audio initialized successfully")
        }
        
        override fun onAudioConfigChanged(config: AudioConfig) {
            Log.d("AudioErrorHandling", "Audio configuration changed")
        }
        
        override fun onAudioDeviceChanged(deviceType: AudioDeviceType) {
            Log.d("AudioErrorHandling", "Audio device changed: $deviceType")
        }
        
        override fun onAudioError(error: Exception) {
            // 处理音频错误
            handleAudioError(error)
        }
        
        override fun onAudioReleased() {
            Log.d("AudioErrorHandling", "Audio resources released")
        }
    })
}

private fun handleAudioError(error: Exception) {
    // 根据错误类型进行处理
    when (error) {
        is SecurityException -> {
            // 处理权限错误
            Log.e("AudioError", "Security exception: ${error.message}")
            showPermissionErrorDialog()
        }
        is IllegalStateException -> {
            // 处理状态错误
            Log.e("AudioError", "Illegal state: ${error.message}")
            resetAudioState()
        }
        is IOException -> {
            // 处理IO错误
            Log.e("AudioError", "IO exception: ${error.message}")
            showStorageErrorDialog()
        }
        is AudioFormatNotSupportedException -> {
            // 处理音频格式不支持错误
            Log.e("AudioError", "Unsupported audio format: ${error.message}")
            useFallbackAudioFormat()
        }
        else -> {
            // 处理其他错误
            Log.e("AudioError", "Unknown audio error: ${error.message}", error)
            showGenericErrorDialog()
        }
    }
}

// 自定义音频异常类
class AudioFormatNotSupportedException(message: String) : Exception(message)
```

### 7.2 资源管理

音频模块提供了完善的资源管理机制，确保音频资源能够被正确地创建和释放，避免资源泄漏。

```kotlin
// 音频资源管理示例
private fun manageAudioResources() {
    // 在Activity的onCreate中初始化音频管理器
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // ...
        
        // 初始化音频管理器
        audioManager = AudioManager.getInstance(this)
        audioManager.initialize()
    }
    
    // 在Activity的onPause中暂停音频操作
    override fun onPause() {
        super.onPause()
        
        // 暂停音频播放
        if (audioManager.isPlaying()) {
            audioManager.pausePlayback()
        }
        
        // 如果需要，停止音频录制
        if (audioManager.isRecording()) {
            audioManager.stopRecording()
        }
    }
    
    // 在Activity的onResume中恢复音频操作
    override fun onResume() {
        super.onResume()
        
        // 恢复音频播放
        if (audioManager.isPaused()) {
            audioManager.resumePlayback()
        }
    }
    
    // 在Activity的onDestroy中释放音频资源
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放音频管理器资源
        audioManager.release()
        
        // 释放单例实例（如果适用）
        AudioManager.releaseInstance()
    }
}
```

## 8. 代码示例

### 8.1 基本音频录制与播放示例

以下是一个基本的音频录制与播放实现示例：

```kotlin
class AudioDemoActivity : AppCompatActivity() {
    private lateinit var audioManager: AudioManager
    private var isRecording = false
    private var recordedAudioData: ByteArray = ByteArray(0)
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_audio_demo)
        
        // 初始化音频管理器
        audioManager = AudioManager.getInstance(this)
        audioManager.initialize()
        
        // 配置音频参数
        val config = AudioConfig.Builder()
            .setSampleRate(16000)
            .setChannelCount(1)
            .setBitsPerSample(16)
            .build()
        audioManager.configure(config)
        
        // 设置录制按钮点击事件
        btn_record.setOnClickListener {
            if (!isRecording) {
                startRecording()
            } else {
                stopRecording()
            }
        }
        
        // 设置播放按钮点击事件
        btn_play.setOnClickListener {
            if (recordedAudioData.isNotEmpty()) {
                playRecordedAudio()
            } else {
                Toast.makeText(this, "没有录制的音频数据", Toast.LENGTH_SHORT).show()
            }
        }
        
        // 设置停止按钮点击事件
        btn_stop.setOnClickListener {
            stopPlayback()
        }
        
        // 设置音频事件监听器
        audioManager.addAudioEventListener(object : AudioEventListener {
            override fun onAudioInitialized() {
                Log.d("AudioDemo", "Audio initialized")
            }
            
            override fun onAudioConfigChanged(config: AudioConfig) {
                Log.d("AudioDemo", "Audio config changed")
            }
            
            override fun onAudioDeviceChanged(deviceType: AudioDeviceType) {
                Log.d("AudioDemo", "Audio device changed: $deviceType")
            }
            
            override fun onAudioError(error: Exception) {
                Log.e("AudioDemo", "Audio error: ${error.message}", error)
                Toast.makeText(this@AudioDemoActivity, "音频错误: ${error.message}", Toast.LENGTH_SHORT).show()
            }
            
            override fun onAudioReleased() {
                Log.d("AudioDemo", "Audio released")
            }
        })
        
        // 添加音频数据监听器
        audioManager.addAudioDataListener(object : AudioDataListener {
            override fun onAudioDataReceived(audioData: ByteArray) {
                // 处理录制的音频数据
                processRecordedAudio(audioData)
            }
        })
        
        // 添加播放监听器
        audioManager.addPlaybackListener(object : PlaybackListener {
            override fun onPlaybackStarted() {
                Log.d("AudioDemo", "Playback started")
                runOnUiThread {
                    btn_play.isEnabled = false
                    btn_stop.isEnabled = true
                }
            }
            
            override fun onPlaybackStopped() {
                Log.d("AudioDemo", "Playback stopped")
                runOnUiThread {
                    btn_play.isEnabled = true
                    btn_stop.isEnabled = false
                }
            }
            
            override fun onPlaybackPaused() {
                Log.d("AudioDemo", "Playback paused")
            }
            
            override fun onPlaybackResumed() {
                Log.d("AudioDemo", "Playback resumed")
            }
            
            override fun onPlaybackProgress(bytesPlayed: Int) {
                // 更新播放进度
                runOnUiThread {
                    updatePlaybackProgress(bytesPlayed)
                }
            }
        })
    }
    
    private fun startRecording() {
        // 清除之前录制的数据
        recordedAudioData = ByteArray(0)
        
        // 开始录制
        val started = audioManager.startRecording()
        if (started) {
            isRecording = true
            runOnUiThread {
                btn_record.text = "停止录制"
                btn_play.isEnabled = false
                Toast.makeText(this, "开始录制", Toast.LENGTH_SHORT).show()
            }
        } else {
            Toast.makeText(this, "录制失败", Toast.LENGTH_SHORT).show()
        }
    }
    
    private fun stopRecording() {
        // 停止录制
        val stopped = audioManager.stopRecording()
        if (stopped) {
            isRecording = false
            runOnUiThread {
                btn_record.text = "开始录制"
                btn_play.isEnabled = true
                Toast.makeText(this, "录制停止", Toast.LENGTH_SHORT).show()
            }
        } else {
            Toast.makeText(this, "停止录制失败", Toast.LENGTH_SHORT).show()
        }
    }
    
    private fun processRecordedAudio(audioData: ByteArray) {
        // 将新录制的数据追加到已有数据
        val newData = ByteArray(recordedAudioData.size + audioData.size)
        System.arraycopy(recordedAudioData, 0, newData, 0, recordedAudioData.size)
        System.arraycopy(audioData, 0, newData, recordedAudioData.size, audioData.size)
        recordedAudioData = newData
    }
    
    private fun playRecordedAudio() {
        // 播放录制的音频
        val played = audioManager.playAudio(recordedAudioData)
        if (!played) {
            Toast.makeText(this, "播放失败", Toast.LENGTH_SHORT).show()
        }
    }
    
    private fun stopPlayback() {
        // 停止播放
        audioManager.stopPlayback()
    }
    
    private fun updatePlaybackProgress(bytesPlayed: Int) {
        // 更新进度条
        val totalBytes = recordedAudioData.size
        if (totalBytes > 0) {
            val progress = (bytesPlayed.toFloat() / totalBytes * 100).toInt()
            progress_bar.progress = progress
        }
    }
    
    override fun onPause() {
        super.onPause()
        
        // 暂停音频播放
        if (audioManager.isPlaying()) {
            audioManager.pausePlayback()
        }
        
        // 停止音频录制
        if (isRecording) {
            stopRecording()
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放音频资源
        audioManager.release()
    }
}
```

### 8.2 音频特效与处理示例

以下是音频特效与处理的实现示例：

```kotlin
class AudioEffectsActivity : AppCompatActivity() {
    private lateinit var audioManager: AudioManager
    private var recordedAudioData: ByteArray = ByteArray(0)
    private var processedAudioData: ByteArray = ByteArray(0)
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_audio_effects)
        
        // 初始化音频管理器
        audioManager = AudioManager.getInstance(this)
        audioManager.initialize()
        
        // 配置音频参数
        val config = AudioConfig.Builder()
            .setSampleRate(44100)
            .setChannelCount(2)
            .setBitsPerSample(16)
            .enableAudioProcessing(true)
            .enableAudioEffects(true)
            .build()
        audioManager.configure(config)
        
        // 设置录制按钮点击事件
        btn_record.setOnClickListener {
            startRecording()
        }
        
        // 设置停止录制按钮点击事件
        btn_stop_record.setOnClickListener {
            stopRecording()
        }
        
        // 设置应用特效按钮点击事件
        btn_apply_effects.setOnClickListener {
            applyAudioEffects()
        }
        
        // 设置播放原始音频按钮点击事件
        btn_play_original.setOnClickListener {
            if (recordedAudioData.isNotEmpty()) {
                playAudio(recordedAudioData)
            }
        }
        
        // 设置播放处理后音频按钮点击事件
        btn_play_processed.setOnClickListener {
            if (processedAudioData.isNotEmpty()) {
                playAudio(processedAudioData)
            }
        }
        
        // 设置停止播放按钮点击事件
        btn_stop_play.setOnClickListener {
            audioManager.stopPlayback()
        }
        
        // 添加音频数据监听器
        audioManager.addAudioDataListener(object : AudioDataListener {
            override fun onAudioDataReceived(audioData: ByteArray) {
                // 处理录制的音频数据
                val newData = ByteArray(recordedAudioData.size + audioData.size)
                System.arraycopy(recordedAudioData, 0, newData, 0, recordedAudioData.size)
                System.arraycopy(audioData, 0, newData, recordedAudioData.size, audioData.size)
                recordedAudioData = newData
            }
        })
    }
    
    private fun startRecording() {
        // 清除之前录制的数据
        recordedAudioData = ByteArray(0)
        processedAudioData = ByteArray(0)
        
        // 开始录制
        val started = audioManager.startRecording()
        if (started) {
            runOnUiThread {
                Toast.makeText(this, "开始录制", Toast.LENGTH_SHORT).show()
            }
        } else {
            runOnUiThread {
                Toast.makeText(this, "录制失败", Toast.LENGTH_SHORT).show()
            }
        }
    }
    
    private fun stopRecording() {
        // 停止录制
        val stopped = audioManager.stopRecording()
        if (stopped) {
            runOnUiThread {
                Toast.makeText(this, "录制停止", Toast.LENGTH_SHORT).show()
            }
        } else {
            runOnUiThread {
                Toast.makeText(this, "停止录制失败", Toast.LENGTH_SHORT).show()
            }
        }
    }
    
    private fun applyAudioEffects() {
        if (recordedAudioData.isEmpty()) {
            runOnUiThread {
                Toast.makeText(this, "没有录制的音频数据", Toast.LENGTH_SHORT).show()
            }
            return
        }
        
        // 应用不同的音频特效
        val effectType = getSelectedEffectType()
        val effectParams = getEffectParameters(effectType)
        
        // 处理音频数据
        processedAudioData = audioManager.applyAudioEffect(recordedAudioData, effectType, effectParams)
        
        runOnUiThread {
            Toast.makeText(this, "音频特效已应用", Toast.LENGTH_SHORT).show()
        }
    }
    
    private fun getSelectedEffectType(): AudioEffectType {
        // 根据UI选择获取特效类型
        val effectTypeSpinner = findViewById<Spinner>(R.id.effect_type_spinner)
        val selectedEffect = effectTypeSpinner.selectedItem.toString()
        
        return when (selectedEffect) {
            "混响" -> AudioEffectType.REVERB
            "变声" -> AudioEffectType.PITCH_SHIFT
            "均衡器" -> AudioEffectType.EQUALIZER
            "压缩器" -> AudioEffectType.COMPRESSOR
            "延迟" -> AudioEffectType.DELAY
            else -> AudioEffectType.REVERB
        }
    }
    
    private fun getEffectParameters(effectType: AudioEffectType): Map<String, Any> {
        // 根据特效类型获取参数
        val params = mutableMapOf<String, Any>()
        
        when (effectType) {
            AudioEffectType.REVERB -> {
                params["roomSize"] = findViewById<SeekBar>(R.id.reverb_room_size).progress / 100f
                params["damping"] = findViewById<SeekBar>(R.id.reverb_damping).progress / 100f
            }
            AudioEffectType.PITCH_SHIFT -> {
                params["pitchFactor"] = 0.5f + findViewById<SeekBar>(R.id.pitch_factor).progress / 100f
            }
            AudioEffectType.EQUALIZER -> {
                params["lowGain"] = (findViewById<SeekBar>(R.id.eq_low).progress - 50) / 10f
                params["midGain"] = (findViewById<SeekBar>(R.id.eq_mid).progress - 50) / 10f
                params["highGain"] = (findViewById<SeekBar>(R.id.eq_high).progress - 50) / 10f
            }
            AudioEffectType.COMPRESSOR -> {
                params["threshold"] = findViewById<SeekBar>(R.id.compressor_threshold).progress / 10f
                params["ratio"] = 1f + findViewById<SeekBar>(R.id.compressor_ratio).progress / 10f
            }
            AudioEffectType.DELAY -> {
                params["delayTime"] = findViewById<SeekBar>(R.id.delay_time).progress.toLong()
                params["feedback"] = findViewById<SeekBar>(R.id.delay_feedback).progress / 100f
            }
        }
        
        return params
    }
    
    private fun playAudio(audioData: ByteArray) {
        val played = audioManager.playAudio(audioData)
        if (!played) {
            runOnUiThread {
                Toast.makeText(this, "播放失败", Toast.LENGTH_SHORT).show()
            }
        }
    }
    
    override fun onPause() {
        super.onPause()
        
        // 暂停音频播放
        if (audioManager.isPlaying()) {
            audioManager.pausePlayback()
        }
        
        // 停止音频录制
        if (audioManager.isRecording()) {
            stopRecording()
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放音频资源
        audioManager.release()
    }
}

## 8.3 音频分析与可视化示例

以下是音频分析与可视化的实现示例：

```kotlin
class AudioAnalysisActivity : AppCompatActivity() {
    private lateinit var audioManager: AudioManager
    private lateinit var audioVisualizerView: AudioVisualizerView
    private var isAnalyzing = false
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_audio_analysis)
        
        // 初始化音频管理器
        audioManager = AudioManager.getInstance(this)
        audioManager.initialize()
        
        // 配置音频参数
        val config = AudioConfig.Builder()
            .setSampleRate(44100)
            .setChannelCount(1)
            .setBitsPerSample(16)
            .enableAudioAnalysis(true)
            .build()
        audioManager.configure(config)
        
        // 初始化可视化视图
        audioVisualizerView = findViewById(R.id.audio_visualizer_view)
        
        // 设置开始分析按钮点击事件
        btn_start_analysis.setOnClickListener {
            startAudioAnalysis()
        }
        
        // 设置停止分析按钮点击事件
        btn_stop_analysis.setOnClickListener {
            stopAudioAnalysis()
        }
    }
    
    private fun startAudioAnalysis() {
        if (isAnalyzing) {
            return
        }
        
        // 开始录制
        val started = audioManager.startRecording()
        if (started) {
            isAnalyzing = true
            
            // 添加音频数据监听器进行分析
            audioManager.addAudioDataListener(object : AudioDataListener {
                override fun onAudioDataReceived(audioData: ByteArray) {
                    // 分析音频数据
                    val analysisResult = audioManager.analyzeAudio(audioData)
                    
                    // 更新可视化视图
                    runOnUiThread {
                        audioVisualizerView.updateVisualization(analysisResult)
                        updateAnalysisResults(analysisResult)
                    }
                }
            })
            
            runOnUiThread {
                Toast.makeText(this, "开始音频分析", Toast.LENGTH_SHORT).show()
                btn_start_analysis.isEnabled = false
                btn_stop_analysis.isEnabled = true
            }
        } else {
            runOnUiThread {
                Toast.makeText(this, "分析启动失败", Toast.LENGTH_SHORT).show()
            }
        }
    }
    
    private fun stopAudioAnalysis() {
        if (!isAnalyzing) {
            return
        }
        
        // 停止录制
        val stopped = audioManager.stopRecording()
        if (stopped) {
            isAnalyzing = false
            
            // 清除音频数据监听器
            audioManager.clearAudioDataListeners()
            
            runOnUiThread {
                Toast.makeText(this, "音频分析已停止", Toast.LENGTH_SHORT).show()
                btn_start_analysis.isEnabled = true
                btn_stop_analysis.isEnabled = false
            }
        }
    }
    
    private fun updateAnalysisResults(result: AudioAnalysisResult) {
        // 更新UI显示分析结果
        tv_audio_level.text = "音频电平: %.2f".format(result.audioLevel)
        tv_pitch.text = "音调: %.2f Hz".format(result.pitch)
        tv_rms.text = "RMS: %.4f".format(result.rms)
        tv_is_silence.text = "是否静音: \${if (result.isSilence) "是" else "否"}"
        tv_spectral_centroid.text = "频谱质心: %.2f Hz".format(result.spectralCentroid)
    }
    
    override fun onPause() {
        super.onPause()
        
        if (isAnalyzing) {
            stopAudioAnalysis()
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放音频资源
        audioManager.release()
    }
}

## 9. 扩展与定制

### 9.1 添加自定义音频特效

如果你需要添加自定义音频特效，可以通过实现`AudioEffect`接口来创建新的特效，并将其注册到`AudioEffectManager`中。

```kotlin
// 自定义音频特效示例
class CustomAudioEffect : AudioEffect {
    override val type: AudioEffectType = AudioEffectType.CUSTOM
    
    override fun apply(audioData: ByteArray, params: Map<String, Any>): ByteArray {
        // 实现自定义音频处理逻辑
        val processedData = ByteArray(audioData.size)
        
        // 示例: 简单的增益调整
        val gain = params["gain"] as? Float ?: 1.0f
        
        for (i in audioData.indices step 2) {
            if (i + 1 < audioData.size) {
                // 读取16位PCM样本
                val sample = (audioData[i + 1].toInt() shl 8) or (audioData[i].toInt() and 0xFF)
                
                // 应用增益
                var processedSample = (sample * gain).toInt()
                
                // 确保样本在有效范围内
                processedSample = Math.max(Short.MIN_VALUE.toInt(), Math.min(Short.MAX_VALUE.toInt(), processedSample))
                
                // 写回处理后的样本
                processedData[i] = (processedSample and 0xFF).toByte()
                processedData[i + 1] = (processedSample shr 8).toByte()
            }
        }
        
        return processedData
    }
}

// 注册自定义音频特效
val customEffect = CustomAudioEffect()
audioEffectManager.registerEffect(customEffect)

// 使用自定义音频特效
val params = mapOf("gain" to 1.5f)
val processedAudio = audioEffectManager.applyEffect(audioData, AudioEffectType.CUSTOM, params)
```

### 9.2 自定义音频分析器

如果你需要添加自定义音频分析功能，可以扩展`AudioAnalyzer`类或实现`AudioAnalyzerInterface`接口。

```kotlin
// 自定义音频分析器示例
class CustomAudioAnalyzer : AudioAnalyzerInterface {
    override fun analyze(audioData: ByteArray): AudioAnalysisResult {
        val result = AudioAnalysisResult()
        
        // 基础音频分析
        result.rms = calculateRMS(audioData)
        result.audioLevel = calculateAudioLevel(result.rms)
        result.isSilence = result.audioLevel < SILENCE_THRESHOLD
        
        // 自定义分析: 计算音频的零交叉率
        result.customProperties["zeroCrossingRate"] = calculateZeroCrossingRate(audioData)
        
        // 自定义分析: 检测音频节奏
        result.customProperties["beatDetected"] = detectBeat(audioData)
        
        return result
    }
    
    private fun calculateZeroCrossingRate(audioData: ByteArray): Float {
        // 计算零交叉率实现
        var crossings = 0
        var prevSign = 0
        
        for (i in 0 until audioData.size step 2) {
            if (i + 1 < audioData.size) {
                val sample = (audioData[i + 1].toInt() shl 8) or (audioData[i].toInt() and 0xFF)
                val sign = if (sample >= 0) 1 else -1
                
                if (prevSign != 0 && sign != prevSign) {
                    crossings++
                }
                
                prevSign = sign
            }
        }
        
        return crossings.toFloat() / (audioData.size / 2)
    }
    
    private fun detectBeat(audioData: ByteArray): Boolean {
        // 简单的节拍检测实现
        val rms = calculateRMS(audioData)
        
        // 这里应该有更复杂的节拍检测算法
        // 简化版本: 如果RMS超过阈值，则认为检测到节拍
        return rms > BEAT_THRESHOLD
    }
    
    // 其他辅助方法...
}

// 使用自定义音频分析器
audioManager.setAudioAnalyzer(CustomAudioAnalyzer())
```

### 9.3 自定义音频可视化

你可以通过扩展`AudioVisualizerView`类来创建自定义的音频可视化效果。

```kotlin
// 自定义波形可视化视图
class WaveformVisualizerView(context: Context, attrs: AttributeSet? = null) : View(context, attrs) {
    private val paint = Paint()
    private var waveformData: FloatArray = FloatArray(0)
    
    init {
        paint.color = Color.GREEN
        paint.style = Paint.Style.STROKE
        paint.strokeWidth = 2f
    }
    
    fun updateWaveform(audioData: ByteArray) {
        // 将音频数据转换为波形数据
        val newWaveformData = FloatArray(audioData.size / 100) // 降采样
        
        for (i in newWaveformData.indices) {
            val index = i * 100
            if (index < audioData.size - 1) {
                // 读取16位PCM样本
                val sample = (audioData[index + 1].toInt() shl 8) or (audioData[index].toInt() and 0xFF)
                
                // 归一化到[-1, 1]
                newWaveformData[i] = sample.toFloat() / Short.MAX_VALUE
            }
        }
        
        waveformData = newWaveformData
        invalidate()
    }
    
    override fun onDraw(canvas: Canvas?) {
        super.onDraw(canvas)
        
        if (canvas == null || waveformData.isEmpty()) return
        
        val width = width.toFloat()
        val height = height.toFloat()
        val centerY = height / 2
        val step = width / waveformData.size
        
        // 绘制中心线
        canvas.drawLine(0f, centerY, width, centerY, paint)
        
        // 绘制波形
        var lastX = 0f
        var lastY = centerY
        
        for (i in waveformData.indices) {
            val x = i * step
            val y = centerY - waveformData[i] * centerY
            
            if (i > 0) {
                canvas.drawLine(lastX, lastY, x, y, paint)
            }
            
            lastX = x
            lastY = y
        }
    }
}

// 使用自定义波形可视化
val waveformView = WaveformVisualizerView(context)
visualizationContainer.addView(waveformView)

audioManager.addAudioDataListener(object : AudioDataListener {
    override fun onAudioDataReceived(audioData: ByteArray) {
        runOnUiThread {
            waveformView.updateWaveform(audioData)
        }
    }
})
```

## 10. 总结

音频模块是MnnTaoAvatar应用的重要组成部分，提供了完整的音频处理能力，包括录制、播放、处理、分析和可视化等功能。通过本文档，你应该了解了音频模块的核心类与接口、工作流程、错误处理以及如何扩展和定制音频功能。

音频模块的设计遵循了模块化和可扩展性原则，使得开发者可以方便地集成、使用和扩展音频功能。在实际应用中，你可以根据具体需求，合理配置音频参数，选择适合的音频处理方式，并通过监听音频事件来实现交互逻辑。

通过合理利用音频模块提供的功能，你可以为MnnTaoAvatar应用创建更加丰富和沉浸式的用户体验，使虚拟形象的交互更加自然和生动。