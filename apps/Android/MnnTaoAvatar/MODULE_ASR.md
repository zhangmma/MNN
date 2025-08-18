# ASR模块详细文档

## 1. 模块概述

ASR（Automatic Speech Recognition，自动语音识别）模块是MNN-TaoAvatar项目的关键组件之一，负责将用户的语音输入实时转换为文本。该模块基于本地运行的流式语音识别模型，支持中英文双语识别，实现了完全离线的语音交互功能。

## 2. 目录结构

```
src/main/java/com/taobao/meta/avatar/asr/
├── RecognizeService.kt    # ASR服务的核心实现
└── ...
```

## 3. 核心类与接口

### 3.1 RecognizeService

ASR服务的核心类，负责初始化模型、处理录音、进行语音识别等功能。

**主要方法**：

```kotlin
// 初始化识别器
suspend fun initRecognizer()

// 开始录音和识别
fun startRecord()

// 停止录音和识别
fun stopRecord()

// 识别结果回调
var onRecognizeText: ((String) -> Unit)? = null
```

**参数说明**：
- `onRecognizeText`: 识别结果回调函数，当识别到文本时会被调用

## 4. 工作流程

### 4.1 识别器初始化流程

```kotlin
// 在MainActivity中初始化识别器
suspend fun setupRecognizeService() {
    recognizeService.initRecognizer()
}
```

初始化流程主要步骤：
1. 检查模型文件是否存在
2. 加载ASR模型到内存
3. 初始化音频设备
4. 设置识别参数

### 4.2 录音和识别流程

```kotlin
// 在MainActivity中开始录音
fun startRecord() {
    mainView.textStatus.text = getString(R.string.listening)
    recognizeService.startRecord()
}

// 在MainActivity中停止录音
fun stopRecord() {
    recognizeService.stopRecord()
}
```

录音和识别流程主要步骤：
1. 启动录音设备
2. 采集音频数据
3. 实时进行语音识别
4. 通过回调返回识别结果
5. 停止录音和识别

### 4.3 识别结果处理

```kotlin
// 在MainActivity中设置识别结果回调
recognizeService.onRecognizeText = { text ->
    if (chatStatus == ChatStatus.STATUS_CALLING) {
        stopRecord()
        lifecycleScope.launch {
            processAsrText(text)
        }
    }
}
```

识别结果处理流程：
1. 接收识别到的文本
2. 检查当前是否处于通话状态
3. 停止录音
4. 处理识别到的文本（传递给LLM生成回复）

## 5. 关键实现细节

### 5.1 流式识别

该模块支持流式语音识别，特点如下：
- 实时处理音频流
- 边说边识别
- 低延迟响应

### 5.2 音频处理

音频处理是语音识别的关键环节：
- 音频采样率设置
- 音频数据格式转换
- 噪声消除和信号增强
- 音频帧处理

### 5.3 多语言支持

该模块支持中英文双语识别：
- 自动检测语言类型
- 适应不同语言的语音特性
- 优化识别准确率

## 6. 性能优化

### 6.1 实时性优化
- 使用多线程处理音频数据
- 优化识别算法的计算效率
- 采用增量式识别策略

### 6.2 内存优化
- 合理设置音频缓冲区大小
- 及时释放不再使用的音频数据
- 优化模型推理的内存占用

### 6.3 准确率优化
- 调整识别参数
- 使用语言模型进行后处理
- 优化声学特征提取

## 7. 常见问题与解决方案

### 7.1 录音权限问题
- 确保应用已获得录音权限
- 处理权限被拒绝的情况
- 引导用户开启权限

### 7.2 识别准确率低
- 检查麦克风是否正常工作
- 确保环境噪音较小
- 清晰、缓慢地说话
- 检查模型文件是否完整

### 7.3 识别延迟高
- 检查设备性能是否满足要求
- 关闭其他占用资源的应用
- 减少同时运行的服务

## 8. API参考

### 8.1 RecognizeService

```kotlin
// 构造函数
constructor(activity: MainActivity)

// 初始化识别器
suspend fun initRecognizer()

// 开始录音和识别
fun startRecord()

// 停止录音和识别
fun stopRecord()

// 识别结果回调
var onRecognizeText: ((String) -> Unit)? = null
```

## 9. 代码示例

### 9.1 初始化ASR服务

```kotlin
// 在MainActivity中初始化ASR服务
private val recognizeService: RecognizeService

// 在onCreate中初始化
recognizeService = RecognizeService(this)

// 在setupServices中设置回调
recognizeService.onRecognizeText = { text ->
    if (chatStatus == ChatStatus.STATUS_CALLING) {
        stopRecord()
        lifecycleScope.launch {
            processAsrText(text)
        }
    }
}
```

### 9.2 开始和停止录音

```kotlin
// 开始录音
fun startRecord() {
    mainView.textStatus.text = getString(R.string.listening)
    recognizeService.startRecord()
}

// 停止录音
fun stopRecord() {
    recognizeService.stopRecord()
}
```

### 9.3 处理识别结果

```kotlin
private fun processAsrText(text:String) {
    answerSession++
    lifecycleScope.launch {
        llmPresenter.onUserTextUpdate(text)
        mainView.textStatus.setText(R.string.click_to_stop)
    }
    llmPresenter.start()
    audioBendShapePlayer?.startNewSession(answerSession)
    lifecycleScope.launch {
        val callingSessionId = this@MainActivity.callingSessionId
        llmService.generate(text).collect { pair ->
            audioBendShapePlayer?.playStreamText(pair.first)
            if (pair.first != null) {
                llmPresenter.onLlmTextUpdate(pair.first!!, callingSessionId)
            }
        }
    }.apply { chatSessionJobs.add(this) }
}
```

## 10. 扩展与定制

### 10.1 支持更多语言
- 加载不同语言的模型文件
- 调整识别参数以适应不同语言
- 添加语言切换功能

### 10.2 自定义识别参数
- 调整识别阈值
- 设置最大识别长度
- 优化声学模型参数

### 10.3 增强功能
- 添加语音活动检测（VAD）
- 实现关键词唤醒
- 添加情感识别功能