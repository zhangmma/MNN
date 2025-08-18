# LLM模块详细文档

## 1. 模块概述

LLM（Large Language Model）模块是MNN-TaoAvatar项目的核心组件之一，负责处理用户输入并生成智能回复。该模块基于本地运行的大语言模型Qwen2.5-1.5B MNN版本，实现了完全离线的自然语言交互功能。

## 2. 目录结构

```
src/main/java/com/taobao/meta/avatar/llm/
├── LlmService.kt       # LLM服务的核心实现
├── LlmPresenter.kt     # 负责管理LLM的UI展示
├── MHConfig.kt         # 配置信息
└── ...
```

## 3. 核心类与接口

### 3.1 LlmService

LLM服务的核心类，负责初始化模型、生成回复文本等功能。

**主要方法**：

```kotlin
// 初始化LLM模型
suspend fun init(modelDir: String): Boolean

// 生成文本回复
fun generate(prompt: String): Flow<Pair<String?, Boolean>>

// 开始新的对话会话
fun startNewSession()

// 请求停止生成
fun requestStop()
```

**参数说明**：
- `modelDir`: 模型文件存放路径
- `prompt`: 用户输入的文本提示
- `generate`方法返回的`Flow`中，`Pair`的第一个元素是生成的文本，第二个元素表示是否生成完成

### 3.2 LlmPresenter

负责管理LLM的UI展示，处理文本更新、会话管理等。

**主要方法**：

```kotlin
// 设置当前会话ID
fun setCurrentSessionId(sessionId: Long)

// 处理用户文本更新
fun onUserTextUpdate(text: String)

// 处理LLM文本更新
fun onLlmTextUpdate(text: String, sessionId: Long)

// 开始生成
fun start()

// 停止生成
fun stop()

// 重置状态
fun reset()

// 结束对话
fun onEndCall()
```

## 4. 工作流程

### 4.1 模型初始化流程

```kotlin
suspend fun loadLLMModel() {
    // 调用LlmService的init方法初始化模型
    llmService.init(MHConfig.LLM_MODEL_DIR)
}
```

初始化流程主要步骤：
1. 检查模型文件是否存在
2. 加载模型到内存
3. 初始化推理环境
4. 返回初始化结果

### 4.2 文本生成流程

```kotlin
lifecycleScope.launch {
    // 调用generate方法生成回复
    llmService.generate(text).collect { pair ->
        // 处理生成的文本片段
        audioBendShapePlayer?.playStreamText(pair.first)
        if (pair.first != null) {
            llmPresenter.onLlmTextUpdate(pair.first!!, callingSessionId)
        }
    }
}
```

生成流程主要步骤：
1. 接收用户输入的文本
2. 将文本作为提示传递给LLM模型
3. 模型生成回复文本
4. 以流式方式返回生成的文本片段
5. 更新UI显示
6. 当生成完成时，返回结束标记

### 4.3 会话管理

```kotlin
// 开始新的会话
fun startNewSession() {
    // 重置会话状态
    // 清空历史记录
    // 准备新的生成环境
}
```

会话管理主要功能：
1. 维护对话历史
2. 管理上下文信息
3. 支持多轮对话
4. 提供重置会话的功能

## 5. 关键实现细节

### 5.1 模型加载与管理

LLM模型文件较大，加载时需要注意内存管理：
- 使用异步加载避免阻塞主线程
- 合理设置模型运行的线程数
- 优化内存使用，避免OOM

### 5.2 流式生成

采用Kotlin Flow实现流式文本生成：
- 实时返回生成的文本片段
- 提高用户体验
- 支持中途停止生成

### 5.3 上下文处理

有效的上下文处理对于多轮对话至关重要：
- 维护适当长度的对话历史
- 合理构建提示词
- 处理上下文截断

## 6. 性能优化

### 6.1 内存优化
- 合理设置模型的内存占用
- 使用缓存机制减少重复计算
- 及时释放不再使用的资源

### 6.2 速度优化
- 合理配置模型推理参数
- 使用多线程加速推理
- 优化文本生成的批处理大小

## 7. 常见问题与解决方案

### 7.1 模型加载失败
- 检查模型文件是否完整
- 确认存储权限是否已授予
- 查看日志中的具体错误信息

### 7.2 生成速度慢
- 检查设备是否满足最低硬件要求
- 降低生成参数（如温度、top-k等）
- 关闭其他占用资源的应用

### 7.3 生成结果质量不高
- 优化提示词工程
- 调整生成参数
- 确保对话历史的连贯性

## 8. API参考

### 8.1 LlmService

```kotlin
// 初始化LLM模型
suspend fun init(modelDir: String): Boolean

// 生成文本回复
fun generate(prompt: String): Flow<Pair<String?, Boolean>>

// 开始新的对话会话
fun startNewSession()

// 请求停止生成
fun requestStop()
```

### 8.2 LlmPresenter

```kotlin
// 构造函数
constructor(textView: TextView)

// 设置当前会话ID
fun setCurrentSessionId(sessionId: Long)

// 处理用户文本更新
fun onUserTextUpdate(text: String)

// 处理LLM文本更新
fun onLlmTextUpdate(text: String, sessionId: Long)

// 开始生成
fun start()

// 停止生成
fun stop()

// 重置状态
fun reset()

// 结束对话
fun onEndCall()
```

## 9. 代码示例

### 9.1 初始化LLM服务

```kotlin
// 在MainActivity中初始化LLM服务
private suspend fun loadLLMModel() {
    llmService.init(MHConfig.LLM_MODEL_DIR)
}
```

### 9.2 处理用户输入并生成回复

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

### 10.1 更换模型
- 支持不同版本的Qwen模型
- 可以适配其他MNN格式的LLM模型
- 需要相应调整模型加载和推理代码

### 10.2 自定义生成参数
- 温度参数调整
- Top-k和Top-p采样策略
- 最大生成长度控制

### 10.3 增强功能
- 增加多模态输入支持
- 实现个性化对话风格
- 添加特定领域的知识库