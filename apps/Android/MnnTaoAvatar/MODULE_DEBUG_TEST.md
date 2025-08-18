# 调试与测试模块详细文档

## 1. 模块概述

调试与测试模块是MNN-TaoAvatar项目的重要组成部分，负责提供应用的调试工具、测试策略和质量保证机制。该模块包括调试功能、日志系统、单元测试、集成测试和性能测试等方面，确保应用的稳定性、可靠性和性能。

## 2. 目录结构

```
src/test/
├── java/com/taobao/meta/avatar/     # 单元测试代码
└── ...

src/androidTest/
├── java/com/taobao/meta/avatar/     # 仪器测试代码
└── ...

app/
├── DebugModule.kt                   # 调试模块实现
└── ...
```

## 3. 核心类与接口

### 3.1 DebugModule

调试模块的核心类，提供调试功能开关、日志控制、性能监控等功能。

**主要方法**：

```kotlin
// 初始化调试模块
fun init(context: Context)

// 开启调试模式
fun enableDebugMode()

// 关闭调试模式
fun disableDebugMode()

// 检查是否处于调试模式
fun isDebugMode(): Boolean

// 设置日志级别
fun setLogLevel(level: Int)

// 打印调试日志
fun d(tag: String, message: String)

// 打印信息日志
fun i(tag: String, message: String)

// 打印警告日志
fun w(tag: String, message: String)

// 打印错误日志
fun e(tag: String, message: String, throwable: Throwable? = null)

// 开始性能监控
fun startPerfMonitor(tag: String)

// 结束性能监控
fun stopPerfMonitor(tag: String)
```

**参数说明**：
- `context`: 上下文对象，用于访问应用资源
- `tag`: 日志标签，用于标识日志来源
- `message`: 日志消息内容
- `throwable`: 异常对象，用于记录异常信息
- `level`: 日志级别，控制日志的输出

## 4. 调试功能详解

### 4.1 日志系统

项目使用自定义的日志系统，提供灵活的日志控制功能：

```kotlin
// 在代码中使用日志系统
DebugModule.d("MainActivity", "onCreate called")
DebugModule.i("LlmService", "Model loaded successfully")
DebugModule.w("A2BSService", "Low memory warning")
DebugModule.e("RecognizeService", "Initialization failed", exception)
```

**日志级别**：
- DEBUG: 调试信息，仅在调试模式下输出
- INFO: 一般信息，在调试和发布模式下均可输出
- WARNING: 警告信息，表示可能存在的问题
- ERROR: 错误信息，表示发生了错误

### 4.2 调试模式开关

可以通过代码或配置文件开启/关闭调试模式：

```kotlin
// 在Application类中初始化调试模块
DebugModule.init(this)

// 开启调试模式
DebugModule.enableDebugMode()

// 或关闭调试模式
DebugModule.disableDebugMode()

// 检查是否处于调试模式
if (DebugModule.isDebugMode()) {
    // 执行调试相关操作
}
```

### 4.3 性能监控

调试模块提供性能监控功能，用于测量代码执行时间：

```kotlin
// 开始监控
DebugModule.startPerfMonitor("model_load")

// 执行需要监控的操作
loadModel()

// 结束监控
DebugModule.stopPerfMonitor("model_load")
```

性能监控结果会以日志形式输出，包括操作名称、执行时间等信息。

## 5. 测试策略

### 5.1 单元测试

单元测试用于测试单个类或方法的功能，不依赖于Android系统组件：

```kotlin
// 单元测试示例
@Test
fun testLlmServiceGenerate() {
    val llmService = LlmService()
    val result = llmService.generate("Hello")
    assertNotNull(result)
    assertFalse(result.isEmpty())
}
```

### 5.2 仪器测试

仪器测试用于测试依赖于Android系统组件的功能：

```kotlin
// 仪器测试示例
@RunWith(AndroidJUnit4::class)
class MainActivityTest {
    @get:Rule
    val activityScenarioRule = ActivityScenarioRule(MainActivity::class.java)
    
    @Test
    fun testStartChatButton() {
        activityScenarioRule.scenario.onActivity { activity ->
            val button = activity.findViewById<Button>(R.id.button_start_chat)
            assertNotNull(button)
            button.performClick()
            // 验证点击后的行为
        }
    }
}
```

### 5.3 集成测试

集成测试用于测试多个组件协同工作的功能：

```kotlin
// 集成测试示例
@RunWith(AndroidJUnit4::class)
class AvatarIntegrationTest {
    @Test
    fun testFullConversationFlow() {
        // 初始化各个服务
        val recognizeService = RecognizeService(activity)
        val llmService = LlmService()
        val ttsService = TtsService()
        
        // 模拟用户输入
        val userInput = "Hello, who are you?"
        
        // 测试完整的对话流程
        val llmResult = llmService.generate(userInput)
        assertNotNull(llmResult)
        
        // 验证结果
        // ...
    }
}
```

### 5.4 性能测试

性能测试用于测试应用在各种条件下的性能表现：

```kotlin
// 性能测试示例
@RunWith(AndroidJUnit4::class)
class PerformanceTest {
    @Test
    fun testModelInferenceTime() {
        val llmService = LlmService()
        val startTime = System.currentTimeMillis()
        
        // 执行模型推理
        llmService.generate("What's the weather today?")
        
        val endTime = System.currentTimeMillis()
        val inferenceTime = endTime - startTime
        
        // 验证推理时间是否在可接受范围内
        assertTrue("Inference time too long: $inferenceTime ms", inferenceTime < 2000)
    }
}
```

## 6. 测试工具

### 6.1 JUnit

JUnit是Java和Kotlin项目的标准测试框架：

```groovy
// 在build.gradle中添加JUnit依赖
dependencies {
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
}
```

### 6.2 Espresso

Espresso是Android UI测试框架，用于自动化UI测试：

```groovy
// 在build.gradle中添加Espresso依赖
dependencies {
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
    androidTestImplementation 'androidx.test.espresso:espresso-contrib:3.5.1'
    androidTestImplementation 'androidx.test.espresso:espresso-intents:3.5.1'
}
```

### 6.3 Mockito

Mockito是一个 mocking 框架，用于创建和配置模拟对象：

```groovy
// 在build.gradle中添加Mockito依赖
dependencies {
    testImplementation 'org.mockito:mockito-core:4.8.0'
    androidTestImplementation 'org.mockito:mockito-android:4.8.0'
}
```

### 6.4 Robolectric

Robolectric允许在JVM上运行Android测试，无需模拟器或真实设备：

```groovy
// 在build.gradle中添加Robolectric依赖
dependencies {
    testImplementation 'org.robolectric:robolectric:4.9'
}
```

## 7. 调试工具

### 7.1 Android Studio调试器

Android Studio提供了强大的调试工具：
- 断点调试
- 变量查看
- 调用栈查看
- 表达式求值

### 7.2 Logcat

Logcat用于查看应用输出的日志信息：
```bash
# 在命令行中查看Logcat
adb logcat -s MNN-TaoAvatar
```

### 7.3 Profiler

Android Profiler用于监控应用的性能：
- CPU使用情况
- 内存使用情况
- 网络活动
- 电池使用情况

### 7.4 Layout Inspector

Layout Inspector用于查看和分析应用的UI布局：
- 查看视图层次结构
- 检查视图属性
- 测量视图大小和位置

## 8. 常见调试场景与解决方案

### 8.1 崩溃问题
- 查看崩溃日志，定位崩溃原因
- 使用断点调试，逐步执行代码
- 检查空指针和类型转换问题
- 使用try-catch捕获异常

### 8.2 性能问题
- 使用Profiler监控CPU、内存和网络使用情况
- 使用DebugModule的性能监控功能测量代码执行时间
- 检查内存泄漏问题
- 优化耗时操作

### 8.3 功能异常
- 使用单元测试和集成测试验证功能正确性
- 模拟不同的输入和场景
- 检查边界条件和异常情况
- 使用日志记录关键操作和状态

## 9. 代码示例

### 9.1 使用DebugModule记录日志

```kotlin
// 在代码中使用DebugModule记录日志
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        DebugModule.d("MainActivity", "onCreate called with savedInstanceState: $savedInstanceState")
        
        try {
            setContentView(R.layout.activity_main)
            initializeServices()
        } catch (e: Exception) {
            DebugModule.e("MainActivity", "Initialization failed", e)
            Toast.makeText(this, "Initialization failed", Toast.LENGTH_SHORT).show()
        }
    }
    
    private fun initializeServices() {
        DebugModule.i("MainActivity", "Initializing services")
        // 初始化服务的代码
    }
}
```

### 9.2 编写单元测试

```kotlin
// 单元测试示例
package com.taobao.meta.avatar

import org.junit.Test
import org.junit.Assert.*

class LlmServiceTest {
    @Test
    fun testGenerate() {
        // 创建测试对象
        val llmService = LlmService()
        
        // 执行测试方法
        val result = llmService.generate("Hello")
        
        // 验证结果
        assertNotNull("Result should not be null", result)
        assertFalse("Result should not be empty", result.isEmpty())
    }
    
    @Test
    fun testGenerateWithEmptyInput() {
        val llmService = LlmService()
        val result = llmService.generate("")
        assertNotNull(result)
    }
}
```

### 9.3 编写仪器测试

```kotlin
// 仪器测试示例
package com.taobao.meta.avatar

import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.test.platform.app.InstrumentationRegistry
import org.junit.Test
import org.junit.runner.RunWith
import org.junit.Assert.*

@RunWith(AndroidJUnit4::class)
class MainActivityInstrumentedTest {
    @Test
    fun useAppContext() {
        // 获取应用上下文
        val appContext = InstrumentationRegistry.getInstrumentation().targetContext
        assertEquals("com.taobao.meta.avatar", appContext.packageName)
    }
    
    @Test
    fun testStartActivity() {
        val intent = Intent(InstrumentationRegistry.getInstrumentation().targetContext,
            MainActivity::class.java)
        intent.flags = Intent.FLAG_ACTIVITY_NEW_TASK
        val activity = InstrumentationRegistry.getInstrumentation().startActivitySync(intent)
        assertNotNull("Activity should not be null", activity)
        activity.finish()
    }
}
```

### 9.4 性能监控

```kotlin
// 性能监控示例
fun loadAndProcessModel() {
    // 监控模型加载时间
    DebugModule.startPerfMonitor("model_load")
    try {
        // 模型加载代码
        loadModel()
    } finally {
        DebugModule.stopPerfMonitor("model_load")
    }
    
    // 监控模型处理时间
    DebugModule.startPerfMonitor("model_process")
    try {
        // 模型处理代码
        processModel()
    } finally {
        DebugModule.stopPerfMonitor("model_process")
    }
}
```

## 10. 测试最佳实践

### 10.1 测试覆盖范围
- 测试核心功能和业务逻辑
- 测试边界条件和异常情况
- 测试关键路径和常用场景
- 定期运行测试以确保代码质量

### 10.2 测试命名约定
- 使用清晰、描述性的测试方法名称
- 遵循统一的命名约定
- 测试名称应反映测试的目的

### 10.3 测试隔离
- 确保测试之间相互独立
- 每个测试只测试一个功能点
- 使用模拟对象减少测试依赖

### 10.4 持续集成
- 集成测试到持续集成/持续部署(CI/CD)流程中
- 自动运行测试并报告结果
- 确保新代码不会破坏现有功能

## 11. 扩展与定制

### 11.1 添加自定义测试规则

可以创建自定义的测试规则来简化测试代码：

```kotlin
// 自定义测试规则示例
class ServiceTestRule : TestRule {
    private lateinit var llmService: LlmService
    private lateinit var ttsService: TtsService
    
    override fun apply(base: Statement, description: Description): Statement {
        return object : Statement() {
            override fun evaluate() {
                // 在测试前初始化服务
                llmService = LlmService()
                ttsService = TtsService()
                
                try {
                    // 执行测试
                    base.evaluate()
                } finally {
                    // 在测试后清理资源
                    // ...
                }
            }
        }
    }
    
    fun getLlmService(): LlmService {
        return llmService
    }
    
    fun getTtsService(): TtsService {
        return ttsService
    }
}
```

### 11.2 实现自定义调试工具

可以扩展DebugModule，添加更多调试功能：

```kotlin
// 扩展DebugModule
class AdvancedDebugModule : DebugModule() {
    // 添加网络请求监控功能
    fun monitorNetworkRequest(url: String, method: String, duration: Long, statusCode: Int) {
        if (isDebugMode()) {
            val status = if (statusCode in 200..299) "SUCCESS" else "FAILED"
            d("Network", "$method $url - $status ($duration ms)")
        }
    }
    
    // 添加内存使用监控功能
    fun logMemoryUsage(tag: String) {
        if (isDebugMode()) {
            val runtime = Runtime.getRuntime()
            val usedMemory = (runtime.totalMemory() - runtime.freeMemory()) / 1024 / 1024
            i(tag, "Memory usage: ${usedMemory}MB")
        }
    }
}
```

### 11.3 集成第三方测试框架

可以集成各种第三方测试框架来增强测试能力：

```groovy
// 在build.gradle中添加第三方测试框架依赖
dependencies {
    // 集成MockK（Kotlin的mock框架）
    testImplementation 'io.mockk:mockk:1.13.4'
    
    // 集成Truth（断言库）
    testImplementation 'com.google.truth:truth:1.1.3'
    
    // 集成JUnit 5
    testImplementation 'org.junit.jupiter:junit-jupiter-api:5.9.2'
    testRuntimeOnly 'org.junit.jupiter:junit-jupiter-engine:5.9.2'
}
```