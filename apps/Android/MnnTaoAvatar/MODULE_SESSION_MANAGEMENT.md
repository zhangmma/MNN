# 会话管理模块详细文档

## 1. 模块概述

会话管理模块是MNN-TaoAvatar项目的关键组件之一，负责管理用户与虚拟形象之间的交互会话。该模块实现了会话的创建、维护、切换和持久化等功能，确保对话历史能够被正确保存和恢复，为用户提供连贯的交互体验。

## 2. 目录结构

```
src/main/java/com/taobao/meta/avatar/session/
├── SessionManager.kt      # 会话管理器核心实现
├── Session.kt             # 会话数据模型
├── SessionStorage.kt      # 会话存储实现
├── ChatStatus.kt          # 聊天状态枚举
└── ...

app/src/main/assets/
├── session_templates/     # 会话模板资源
```

## 3. 核心类与接口

### 3.1 SessionManager

会话管理器的核心类，负责会话的创建、管理和切换。

**主要方法**：

```kotlin
// 构造函数
constructor(context: Context)

// 初始化会话管理器
fun init()

// 创建新会话
fun createNewSession(templateId: String? = null): String

// 获取当前会话
fun getCurrentSession(): Session?

// 设置当前会话
fun setCurrentSession(sessionId: String): Boolean

// 获取所有会话列表
fun getAllSessions(): List<Session>

// 保存当前会话
fun saveCurrentSession()

// 删除会话
fun deleteSession(sessionId: String): Boolean

// 清除所有会话
fun clearAllSessions()

// 添加消息到当前会话
fun addMessageToCurrentSession(message: Message)

// 获取当前会话的消息历史
fun getCurrentSessionMessages(): List<Message>

// 更新会话最后活跃时间
fun updateSessionLastActiveTime(sessionId: String)
```

**参数说明**：
- `context`: 上下文对象，用于访问应用资源和存储
- `templateId`: 会话模板ID，可选，用于基于模板创建新会话
- `sessionId`: 会话唯一标识符
- `message`: 要添加的消息对象

### 3.2 Session

会话数据模型类，包含会话的基本信息和状态。

**主要属性**：

```kotlin
val sessionId: String            // 会话唯一标识符
var title: String                // 会话标题
var startTime: Long              // 会话开始时间
var lastActiveTime: Long         // 会话最后活跃时间
var templateId: String?          // 会话模板ID
var isActive: Boolean            // 会话是否活跃
var isPinned: Boolean            // 会话是否置顶
var messageCount: Int            // 消息数量
```

**主要方法**：

```kotlin
// 构造函数
constructor(sessionId: String, 
            title: String = "", 
            templateId: String? = null)

// 添加消息
fun addMessage(message: Message)

// 获取消息历史
fun getMessages(): List<Message>

// 清除消息历史
fun clearMessages()

// 从JSON解析会话对象
fun fromJson(json: String): Session

// 转换为JSON字符串
fun toJson(): String
```

### 3.3 SessionStorage

会话存储类，负责会话数据的持久化存储和加载。

**主要方法**：

```kotlin
// 构造函数
constructor(context: Context)

// 保存会话
fun saveSession(session: Session)

// 加载会话
fun loadSession(sessionId: String): Session?

// 加载所有会话
fun loadAllSessions(): List<Session>

// 删除会话
fun deleteSession(sessionId: String)

// 清除所有会话
fun clearAllSessions()

// 保存当前会话ID
fun saveCurrentSessionId(sessionId: String)

// 加载当前会话ID
fun loadCurrentSessionId(): String?
```

**参数说明**：
- `context`: 上下文对象，用于访问应用存储
- `session`: 要保存的会话对象
- `sessionId`: 会话唯一标识符

### 3.4 Message

消息数据模型类，表示会话中的一条消息。

**主要属性**：

```kotlin
val messageId: String        // 消息唯一标识符
val sessionId: String        // 所属会话ID
val sender: Sender           // 发送者类型（用户或系统）
val content: String          // 消息内容
val contentType: ContentType // 消息内容类型
val timestamp: Long          // 消息时间戳
val isRead: Boolean          // 消息是否已读
val isAudioGenerated: Boolean // 音频是否已生成
val audioFilePath: String?   // 音频文件路径
val audioDuration: Int?      // 音频时长（毫秒）
val blendShapeData: String?  // 表情参数数据（JSON格式）
```

**主要方法**：

```kotlin
// 构造函数
constructor(sessionId: String, 
            sender: Sender, 
            content: String, 
            contentType: ContentType = ContentType.TEXT)

// 从JSON解析消息对象
fun fromJson(json: String): Message

// 转换为JSON字符串
fun toJson(): String
```

### 3.5 枚举类

#### 3.5.1 Sender

```kotlin
enum class Sender {
    USER,       // 用户发送的消息
    SYSTEM      // 系统（虚拟形象）发送的消息
}
```

#### 3.5.2 ContentType

```kotlin
enum class ContentType {
    TEXT,       // 文本消息
    VOICE,      // 语音消息
    IMAGE,      // 图片消息
    VIDEO       // 视频消息
}
```

#### 3.5.3 ChatStatus

```kotlin
enum class ChatStatus {
    IDLE,           // 空闲状态
    RECOGNIZING,    // 语音识别中
    THINKING,       // 思考中（生成回复）
    SPEAKING,       // 说话中（播放回复）
    ERROR           // 错误状态
}
```

## 4. 工作流程

### 4.1 会话创建流程

```kotlin
// 创建新会话
fun createNewSession(templateId: String? = null): String {
    // 生成唯一会话ID
    val sessionId = UUID.randomUUID().toString()
    
    // 获取会话标题
    val title = if (templateId != null) {
        // 从模板获取标题
        getTemplateTitle(templateId)
    } else {
        // 默认标题
        "会话 ${SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault()).format(Date())}"
    }
    
    // 创建会话对象
    val session = Session(sessionId, title, templateId)
    
    // 如果有模板，应用模板内容
    if (templateId != null) {
        applyTemplateToSession(session, templateId)
    }
    
    // 保存会话
    sessionStorage.saveSession(session)
    
    // 设置为当前会话
    currentSession = session
    sessionStorage.saveCurrentSessionId(sessionId)
    
    // 通知会话已创建
    notifySessionChanged()
    
    return sessionId
}

// 从模板获取标题
private fun getTemplateTitle(templateId: String): String {
    try {
        // 从assets加载模板配置
        val inputStream = context.assets.open("session_templates/$templateId.json")
        val templateJson = inputStream.bufferedReader().use { it.readText() }
        val template = JSONObject(templateJson)
        return template.getString("title")
    } catch (e: Exception) {
        DebugModule.e("SessionManager", "Failed to load template title", e)
        return "模板会话"
    }
}

// 应用模板到会话
private fun applyTemplateToSession(session: Session, templateId: String) {
    try {
        // 从assets加载模板配置
        val inputStream = context.assets.open("session_templates/$templateId.json")
        val templateJson = inputStream.bufferedReader().use { it.readText() }
        val template = JSONObject(templateJson)
        
        // 检查是否有初始消息
        if (template.has("initialMessages")) {
            val initialMessages = template.getJSONArray("initialMessages")
            
            for (i in 0 until initialMessages.length()) {
                val messageJson = initialMessages.getJSONObject(i)
                val sender = if (messageJson.getString("sender") == "system") {
                    Sender.SYSTEM
                } else {
                    Sender.USER
                }
                val content = messageJson.getString("content")
                
                // 创建初始消息并添加到会话
                val message = Message(session.sessionId, sender, content)
                session.addMessage(message)
            }
        }
        
        // 检查是否有额外配置
        if (template.has("config")) {
            // 处理模板配置
            val config = template.getJSONObject("config")
            // ... 应用配置 ...
        }
    } catch (e: Exception) {
        DebugModule.e("SessionManager", "Failed to apply template", e)
    }
}
```

### 4.2 会话切换流程

```kotlin
// 设置当前会话
fun setCurrentSession(sessionId: String): Boolean {
    try {
        // 保存当前会话（如果有）
        if (currentSession != null) {
            saveCurrentSession()
        }
        
        // 加载新的会话
        val session = sessionStorage.loadSession(sessionId)
        if (session == null) {
            DebugModule.e("SessionManager", "Session not found: $sessionId")
            return false
        }
        
        // 更新会话状态
        session.isActive = true
        session.lastActiveTime = System.currentTimeMillis()
        
        // 设置为当前会话
        currentSession = session
        sessionStorage.saveCurrentSessionId(sessionId)
        
        // 通知会话已切换
        notifySessionChanged()
        
        return true
    } catch (e: Exception) {
        DebugModule.e("SessionManager", "Failed to set current session", e)
        return false
    }
}

// 通知会话变更
private fun notifySessionChanged() {
    // 通过观察者模式通知会话变更
    for (listener in sessionListeners) {
        listener.onSessionChanged(currentSession)
    }
}
```

### 4.3 消息管理流程
  
```kotlin
// 添加消息到当前会话
fun addMessageToCurrentSession(message: Message): Boolean {
    try {
        if (currentSession == null) {
            DebugModule.e("SessionManager", "No current session")
            return false
        }
        
        // 添加消息到会话
        currentSession!!.addMessage(message)
        
        // 更新会话状态
        currentSession!!.lastActiveTime = System.currentTimeMillis()
        currentSession!!.messageCount = currentSession!!.getMessages().size
        
        // 保存会话
        saveCurrentSession()
        
        // 通知消息添加
        notifyMessageAdded(message)
        
        return true
    } catch (e: Exception) {
        DebugModule.e("SessionManager", "Failed to add message", e)
        return false
    }
}

// 通知消息添加
private fun notifyMessageAdded(message: Message) {
    // 通过观察者模式通知消息添加
    for (listener in sessionListeners) {
        listener.onMessageAdded(message)
    }
}
```

## 5. 会话存储实现

### 5.1 基于文件的会话存储

```kotlin
// SessionStorage类的核心存储实现
class SessionStorageImpl(context: Context) : SessionStorage(context) {
    private val sessionsDir: File
    private val currentSessionFile: File
    private val gson = Gson()
    
    init {
        // 初始化会话存储目录
        sessionsDir = File(context.filesDir, "sessions")
        if (!sessionsDir.exists()) {
            sessionsDir.mkdirs()
        }
        
        // 初始化当前会话文件
        currentSessionFile = File(context.filesDir, "current_session.txt")
    }
    
    override fun saveSession(session: Session) {
        try {
            // 将会话对象转换为JSON
            val sessionJson = gson.toJson(session)
            
            // 保存到文件
            val sessionFile = File(sessionsDir, "${session.sessionId}.json")
            FileOutputStream(sessionFile).use {
                it.write(sessionJson.toByteArray())
            }
            
            // 保存消息
            saveSessionMessages(session)
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to save session", e)
        }
    }
    
    override fun loadSession(sessionId: String): Session? {
        try {
            // 读取会话文件
            val sessionFile = File(sessionsDir, "${sessionId}.json")
            if (!sessionFile.exists()) {
                return null
            }
            
            val sessionJson = FileInputStream(sessionFile).use {
                ByteArrayOutputStream().use { baos ->
                    val buffer = ByteArray(1024)
                    var bytesRead: Int
                    while (it.read(buffer).also { bytesRead = it } != -1) {
                        baos.write(buffer, 0, bytesRead)
                    }
                    baos.toString()
                }
            }
            
            // 解析会话对象
            val session = gson.fromJson(sessionJson, Session::class.java)
            
            // 加载消息
            loadSessionMessages(session)
            
            return session
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to load session", e)
            return null
        }
    }
    
    override fun loadAllSessions(): List<Session> {
        val sessions = mutableListOf<Session>()
        
        try {
            // 获取会话目录中的所有文件
            val sessionFiles = sessionsDir.listFiles()
            if (sessionFiles != null) {
                for (file in sessionFiles) {
                    if (file.isFile && file.name.endsWith(".json")) {
                        if (!file.name.endsWith("_messages.json")) {
                            // 提取会话ID
                            val sessionId = file.name.substring(0, file.name.length - 5)
                            
                            // 加载会话
                            val session = loadSession(sessionId)
                            if (session != null) {
                                sessions.add(session)
                            }
                        }
                    }
                }
            }
            
            // 按最后活跃时间排序
            sessions.sortByDescending { it.lastActiveTime }
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to load all sessions", e)
        }
        
        return sessions
    }
    
    override fun deleteSession(sessionId: String) {
        try {
            // 删除会话文件
            val sessionFile = File(sessionsDir, "${sessionId}.json")
            if (sessionFile.exists()) {
                sessionFile.delete()
            }
            
            // 删除消息文件
            val messagesFile = File(sessionsDir, "${sessionId}_messages.json")
            if (messagesFile.exists()) {
                messagesFile.delete()
            }
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to delete session", e)
        }
    }
    
    override fun saveCurrentSessionId(sessionId: String) {
        try {
            FileOutputStream(currentSessionFile).use {
                it.write(sessionId.toByteArray())
            }
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to save current session ID", e)
        }
    }
    
    override fun loadCurrentSessionId(): String? {
        try {
            if (!currentSessionFile.exists()) {
                return null
            }
            
            return FileInputStream(currentSessionFile).use {
                ByteArrayOutputStream().use { baos ->
                    val buffer = ByteArray(1024)
                    var bytesRead: Int
                    while (it.read(buffer).also { bytesRead = it } != -1) {
                        baos.write(buffer, 0, bytesRead)
                    }
                    baos.toString()
                }
            }
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to load current session ID", e)
            return null
        }
    }
    
    // 保存会话消息
    private fun saveSessionMessages(session: Session) {
        try {
            // 获取消息列表
            val messages = session.getMessages()
            
            // 转换为JSON
            val messagesJson = gson.toJson(messages)
            
            // 保存到文件
            val messagesFile = File(sessionsDir, "${session.sessionId}_messages.json")
            FileOutputStream(messagesFile).use {
                it.write(messagesJson.toByteArray())
            }
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to save session messages", e)
        }
    }
    
    // 加载会话消息
    private fun loadSessionMessages(session: Session) {
        try {
            // 读取消息文件
            val messagesFile = File(sessionsDir, "${session.sessionId}_messages.json")
            if (!messagesFile.exists()) {
                return
            }
            
            val messagesJson = FileInputStream(messagesFile).use {
                ByteArrayOutputStream().use { baos ->
                    val buffer = ByteArray(1024)
                    var bytesRead: Int
                    while (it.read(buffer).also { bytesRead = it } != -1) {
                        baos.write(buffer, 0, bytesRead)
                    }
                    baos.toString()
                }
            }
            
            // 解析消息列表
            val type = object : TypeToken<List<Message>>() {}.type
            val messages = gson.fromJson<List<Message>>(messagesJson, type)
            
            // 清除现有消息并添加加载的消息
            session.clearMessages()
            for (message in messages) {
                session.addMessage(message)
            }
        } catch (e: Exception) {
            DebugModule.e("SessionStorage", "Failed to load session messages", e)
        }
    }
}
```

## 6. 状态管理
  
### 6.1 聊天状态管理

```kotlin
// 聊天状态管理器
class ChatStatusManager {
    private var currentStatus: ChatStatus = ChatStatus.IDLE
    private val statusListeners = mutableListOf<ChatStatusListener>()
    
    // 获取当前状态
    fun getCurrentStatus(): ChatStatus {
        return currentStatus
    }
    
    // 设置当前状态
    fun setCurrentStatus(status: ChatStatus) {
        if (currentStatus != status) {
            currentStatus = status
            notifyStatusChanged()
        }
    }
    
    // 添加状态监听器
    fun addStatusListener(listener: ChatStatusListener) {
        if (!statusListeners.contains(listener)) {
            statusListeners.add(listener)
        }
    }
    
    // 移除状态监听器
    fun removeStatusListener(listener: ChatStatusListener) {
        statusListeners.remove(listener)
    }
    
    // 通知状态变更
    private fun notifyStatusChanged() {
        for (listener in statusListeners) {
            listener.onChatStatusChanged(currentStatus)
        }
    }
}

// 聊天状态监听器接口
interface ChatStatusListener {
    fun onChatStatusChanged(status: ChatStatus)
}
```

### 6.2 会话状态持久化
  
```kotlin
// 会话状态持久化管理器
class SessionStateManager(private val context: Context) {
    private val sharedPreferences: SharedPreferences
    
    init {
        sharedPreferences = context.getSharedPreferences("session_state", Context.MODE_PRIVATE)
    }
    
    // 保存会话状态
    fun saveSessionState(sessionId: String, state: Map<String, Any>) {
        val editor = sharedPreferences.edit()
        
        // 保存状态键值对
        for ((key, value) in state) {
            val prefKey = "${sessionId}_$key"
            when (value) {
                is String -> editor.putString(prefKey, value)
                is Int -> editor.putInt(prefKey, value)
                is Long -> editor.putLong(prefKey, value)
                is Float -> editor.putFloat(prefKey, value)
                is Boolean -> editor.putBoolean(prefKey, value)
                else -> {
                    // 对于复杂对象，转换为JSON
                    val json = Gson().toJson(value)
                    editor.putString(prefKey, json)
                }
            }
        }
        
        editor.apply()
    }
    
    // 加载会话状态
    fun loadSessionState(sessionId: String): Map<String, Any> {
        val state = mutableMapOf<String, Any>()
        val allKeys = sharedPreferences.all.keys
        
        // 查找与会话相关的所有键
        val sessionPrefix = "${sessionId}_"
        for (key in allKeys) {
            if (key.startsWith(sessionPrefix)) {
                val stateKey = key.substring(sessionPrefix.length)
                val value = sharedPreferences.all[key]
                if (value != null) {
                    state[stateKey] = value
                }
            }
        }
        
        return state
    }
    
    // 清除会话状态
    fun clearSessionState(sessionId: String) {
        val editor = sharedPreferences.edit()
        val allKeys = sharedPreferences.all.keys
        
        // 查找并移除与会话相关的所有键
        val sessionPrefix = "${sessionId}_"
        for (key in allKeys) {
            if (key.startsWith(sessionPrefix)) {
                editor.remove(key)
            }
        }
        
        editor.apply()
    }
    
    // 清除所有会话状态
    fun clearAllSessionStates() {
        sharedPreferences.edit().clear().apply()
    }
}
```

## 7. 性能优化

### 7.1 消息分页加载
  
为了优化大量消息的加载性能，实现了消息分页加载机制：

```kotlin
// 消息分页加载
fun getMessagesPaged(sessionId: String, page: Int, pageSize: Int): List<Message> {
    try {
        // 加载会话
        val session = loadSession(sessionId)
        if (session == null) {
            return emptyList()
        }
        
        // 获取所有消息
        val allMessages = session.getMessages()
        
        // 计算分页范围
        val totalMessages = allMessages.size
        val startIndex = maxOf(0, totalMessages - page * pageSize)
        val endIndex = minOf(totalMessages - (page - 1) * pageSize, totalMessages)
        
        if (startIndex >= endIndex) {
            return emptyList()
        }
        
        // 返回分页消息
        return allMessages.subList(startIndex, endIndex)
    } catch (e: Exception) {
        DebugModule.e("SessionManager", "Failed to get paged messages", e)
        return emptyList()
    }
}
```

### 7.2 会话缓存机制

为了减少文件I/O操作，实现了会话缓存机制：

```kotlin
// 会话缓存
class SessionCache(private val maxCacheSize: Int = 10) {
    private val cache = LinkedHashMap<String, Session>(maxCacheSize, 0.75f, true)
    private val lock = ReentrantReadWriteLock()
    
    // 获取会话
    fun get(sessionId: String): Session? {
        lock.readLock().lock()
        try {
            return cache[sessionId]
        } finally {
            lock.readLock().unlock()
        }
    }
    
    // 存储会话
    fun put(session: Session) {
        lock.writeLock().lock()
        try {
            // 如果缓存已满，移除最少使用的会话
            if (cache.size >= maxCacheSize && !cache.containsKey(session.sessionId)) {
                val leastUsedSessionId = cache.keys.iterator().next()
                cache.remove(leastUsedSessionId)
            }
            
            // 存储会话
            cache[session.sessionId] = session
        } finally {
            lock.writeLock().unlock()
        }
    }
    
    // 移除会话
    fun remove(sessionId: String) {
        lock.writeLock().lock()
        try {
            cache.remove(sessionId)
        } finally {
            lock.writeLock().unlock()
        }
    }
    
    // 清除缓存
    fun clear() {
        lock.writeLock().lock()
        try {
            cache.clear()
        } finally {
            lock.writeLock().unlock()
        }
    }
    
    // 获取缓存大小
    fun size(): Int {
        lock.readLock().lock()
        try {
            return cache.size
        } finally {
            lock.readLock().unlock()
        }
    }
}

// 在SessionManager中使用会话缓存
class SessionManagerImpl(context: Context) : SessionManager(context) {
    private val sessionCache = SessionCache()
    
    override fun loadSession(sessionId: String): Session? {
        // 先从缓存获取
        var session = sessionCache.get(sessionId)
        
        if (session == null) {
            // 缓存未命中，从存储加载
            session = sessionStorage.loadSession(sessionId)
            
            // 存入缓存
            if (session != null) {
                sessionCache.put(session)
            }
        }
        
        return session
    }
    
    override fun saveSession(session: Session) {
        // 存入缓存
        sessionCache.put(session)
        
        // 持久化存储
        sessionStorage.saveSession(session)
    }
    
    override fun deleteSession(sessionId: String): Boolean {
        // 从缓存移除
        sessionCache.remove(sessionId)
        
        // 从存储删除
        return sessionStorage.deleteSession(sessionId)
    }
    
    override fun clearAllSessions() {
        // 清除缓存
        sessionCache.clear()
        
        // 清除存储
        sessionStorage.clearAllSessions()
    }
}
```

### 7.3 异步会话操作
  
为了避免在主线程执行耗时的会话操作，实现了异步操作机制：

```kotlin
// 异步会话操作管理器
class AsyncSessionManager(private val sessionManager: SessionManager) {
    private val executorService = Executors.newSingleThreadExecutor {
        Thread(it, "SessionThread")
    }
    
    // 异步创建会话
    fun createNewSessionAsync(templateId: String? = null, 
                             callback: ((String?) -> Unit)? = null) {
        executorService.submit {
            try {
                val sessionId = sessionManager.createNewSession(templateId)
                callback?.invoke(sessionId)
            } catch (e: Exception) {
                DebugModule.e("AsyncSessionManager", "Failed to create session", e)
                callback?.invoke(null)
            }
        }
    }
    
    // 异步加载会话列表
    fun loadAllSessionsAsync(callback: ((List<Session>) -> Unit)) {
        executorService.submit {
            try {
                val sessions = sessionManager.getAllSessions()
                callback.invoke(sessions)
            } catch (e: Exception) {
                DebugModule.e("AsyncSessionManager", "Failed to load sessions", e)
                callback.invoke(emptyList())
            }
        }
    }
    
    // 异步保存会话
    fun saveCurrentSessionAsync(callback: ((Boolean) -> Unit)? = null) {
        executorService.submit {
            try {
                sessionManager.saveCurrentSession()
                callback?.invoke(true)
            } catch (e: Exception) {
                DebugModule.e("AsyncSessionManager", "Failed to save session", e)
                callback?.invoke(false)
            }
        }
    }
    
    // 异步删除会话
    fun deleteSessionAsync(sessionId: String, callback: ((Boolean) -> Unit)? = null) {
        executorService.submit {
            try {
                val success = sessionManager.deleteSession(sessionId)
                callback?.invoke(success)
            } catch (e: Exception) {
                DebugModule.e("AsyncSessionManager", "Failed to delete session", e)
                callback?.invoke(false)
            }
        }
    }
    
    // 关闭执行器
    fun shutdown() {
        executorService.shutdown()
        try {
            if (!executorService.awaitTermination(5, TimeUnit.SECONDS)) {
                executorService.shutdownNow()
            }
        } catch (e: InterruptedException) {
            executorService.shutdownNow()
            Thread.currentThread().interrupt()
        }
    }
}
```
  
## 8. 错误处理与恢复

### 8.1 会话恢复机制

实现了会话自动恢复机制，在应用崩溃或重启后能够恢复之前的会话状态：

```kotlin
// 会话恢复管理器
class SessionRecoveryManager(private val context: Context) {
    private val recoveryPrefs: SharedPreferences
    
    init {
        recoveryPrefs = context.getSharedPreferences("session_recovery", Context.MODE_PRIVATE)
    }
    
    // 保存恢复点
    fun saveRecoveryPoint(sessionId: String, lastMessageId: String) {
        recoveryPrefs.edit()
            .putString("recovery_session_id", sessionId)
            .putString("recovery_last_message_id", lastMessageId)
            .putLong("recovery_timestamp", System.currentTimeMillis())
            .apply()
    }
    
    // 加载恢复点
    fun loadRecoveryPoint(): RecoveryPoint? {
        val sessionId = recoveryPrefs.getString("recovery_session_id", null)
        val lastMessageId = recoveryPrefs.getString("recovery_last_message_id", null)
        val timestamp = recoveryPrefs.getLong("recovery_timestamp", 0)
        
        // 检查恢复点是否有效（例如，不超过24小时）
        val now = System.currentTimeMillis()
        if (sessionId != null && lastMessageId != null && 
            timestamp > 0 && (now - timestamp) < 24 * 60 * 60 * 1000) {
            return RecoveryPoint(sessionId, lastMessageId, timestamp)
        }
        
        return null
    }
    
    // 清除恢复点
    fun clearRecoveryPoint() {
        recoveryPrefs.edit().clear().apply()
    }
    
    // 恢复点数据类
    data class RecoveryPoint(
        val sessionId: String,
        val lastMessageId: String,
        val timestamp: Long
    )
}

// 在SessionManager中集成恢复机制
class SessionManagerWithRecovery(context: Context) : SessionManagerImpl(context) {
    private val recoveryManager = SessionRecoveryManager(context)
    
    override fun init() {
        super.init()
        
        // 尝试恢复会话
        val recoveryPoint = recoveryManager.loadRecoveryPoint()
        if (recoveryPoint != null) {
            // 检查会话是否存在
            val session = loadSession(recoveryPoint.sessionId)
            if (session != null) {
                // 设置为当前会话
                setCurrentSession(session.sessionId)
                
                // 恢复到指定消息位置
                val messages = getCurrentSessionMessages()
                val lastMessageIndex = messages.indexOfFirst { 
                    it.messageId == recoveryPoint.lastMessageId 
                }
                
                if (lastMessageIndex != -1) {
                    // 可以通知UI滚动到该消息
                    notifyRecoveryComplete(session.sessionId, lastMessageIndex)
                }
            }
        }
    }
    
    override fun addMessageToCurrentSession(message: Message): Boolean {
        val result = super.addMessageToCurrentSession(message)
        
        // 保存恢复点
        if (result && currentSession != null) {
            recoveryManager.saveRecoveryPoint(currentSession!!.sessionId, message.messageId)
        }
        
        return result
    }
    
    // 通知恢复完成
    private fun notifyRecoveryComplete(sessionId: String, messageIndex: Int) {
        for (listener in sessionListeners) {
            if (listener is SessionRecoveryListener) {
                listener.onSessionRecovered(sessionId, messageIndex)
            }
        }
    }
}

// 会话恢复监听器接口
interface SessionRecoveryListener : SessionListener {
    fun onSessionRecovered(sessionId: String, lastMessageIndex: Int)
}
```

### 8.2 数据损坏处理

实现了会话数据损坏时的修复机制：

```kotlin
// 会话数据修复工具
class SessionRepairTool(private val context: Context) {
    private val sessionStorage: SessionStorage
    
    init {
        sessionStorage = SessionStorageImpl(context)
    }
    
    // 检查并修复会话数据
    fun checkAndRepairSessions(): RepairResult {
        val result = RepairResult()
        
        try {
            // 获取所有会话文件
            val sessionsDir = File(context.filesDir, "sessions")
            if (!sessionsDir.exists() || !sessionsDir.isDirectory) {
                return result
            }
            
            val sessionFiles = sessionsDir.listFiles()
            if (sessionFiles == null) {
                return result
            }
            
            // 分离会话文件和消息文件
            val sessionFileMap = mutableMapOf<String, File>()
            val messageFileMap = mutableMapOf<String, File>()
            
            for (file in sessionFiles) {
                if (file.isFile) {
                    if (file.name.endsWith(".json")) {
                        if (file.name.endsWith("_messages.json")) {
                            // 消息文件
                            val sessionId = file.name.substring(0, file.name.length - 14)
                            messageFileMap[sessionId] = file
                        } else {
                            // 会话文件
                            val sessionId = file.name.substring(0, file.name.length - 5)
                            sessionFileMap[sessionId] = file
                        }
                    }
                }
            }
            
            // 检查会话文件完整性
            for ((sessionId, sessionFile) in sessionFileMap) {
                try {
                    // 尝试解析会话文件
                    val sessionJson = sessionFile.readText()
                    val session = Gson().fromJson(sessionJson, Session::class.java)
                    
                    // 验证会话ID
                    if (session.sessionId != sessionId) {
                        throw IllegalArgumentException("Session ID mismatch")
                    }
                    
                    // 检查是否有对应的消息文件
                    if (!messageFileMap.containsKey(sessionId)) {
                        // 没有消息文件，创建空的消息文件
                        val messagesFile = File(sessionsDir, "${sessionId}_messages.json")
                        messagesFile.writeText("[]")
                        result.repairedSessions++
                    }
                } catch (e: Exception) {
                    // 会话文件损坏，尝试修复
                    DebugModule.e("SessionRepairTool", "Corrupted session file: ${sessionFile.name}", e)
                    
                    // 创建新的会话文件
                    val newSession = Session(sessionId, "已修复的会话")
                    val newSessionJson = Gson().toJson(newSession)
                    sessionFile.writeText(newSessionJson)
                    
                    // 创建空的消息文件
                    val messagesFile = File(sessionsDir, "${sessionId}_messages.json")
                    messagesFile.writeText("[]")
                    
                    result.repairedSessions++
                }
            }
            
            // 检查孤立的消息文件
            for ((sessionId, messageFile) in messageFileMap) {
                if (!sessionFileMap.containsKey(sessionId)) {
                    // 孤立的消息文件，删除它
                    messageFile.delete()
                    result.deletedOrphanedFiles++
                }
            }
            
            // 检查当前会话文件
            val currentSessionFile = File(context.filesDir, "current_session.txt")
            if (currentSessionFile.exists()) {
                try {
                    val currentSessionId = currentSessionFile.readText()
                    if (!sessionFileMap.containsKey(currentSessionId)) {
                        // 当前会话不存在，清除当前会话文件
                        currentSessionFile.delete()
                        result.fixedCurrentSession = true
                    }
                } catch (e: Exception) {
                    // 当前会话文件损坏，删除它
                    currentSessionFile.delete()
                    result.fixedCurrentSession = true
                }
            }
        } catch (e: Exception) {
            DebugModule.e("SessionRepairTool", "Failed to repair sessions", e)
            result.hasError = true
            result.errorMessage = e.message
        }
        
        return result
    }
    
    // 修复结果数据类
    data class RepairResult(
        var repairedSessions: Int = 0,
        var deletedOrphanedFiles: Int = 0,
        var fixedCurrentSession: Boolean = false,
        var hasError: Boolean = false,
        var errorMessage: String? = null
    )
}
```

## 9. 常见问题与解决方案

### 9.1 会话加载缓慢
- 实现会话缓存机制，减少文件I/O操作
- 使用异步加载，避免阻塞主线程
- 对消息进行分页加载，而不是一次性加载所有消息
- 优化JSON序列化和反序列化性能

### 9.2 会话数据丢失
- 定期自动保存会话数据
- 在关键操作（如添加消息）后立即保存会话数据
- 实现会话恢复机制，在应用崩溃后能够恢复会话
- 考虑使用事务性存储机制确保数据完整性

### 9.3 大量会话导致存储空间不足
- 实现会话自动清理功能，删除长时间不活跃的会话
- 提供手动清理选项，允许用户删除不需要的会话
- 对消息进行压缩存储
- 考虑使用外部存储或云端存储扩展存储空间

### 9.4 会话切换卡顿
- 使用后台线程进行会话加载和状态切换
- 实现会话预加载机制，提前加载可能需要的会话
- 优化UI更新逻辑，避免不必要的重绘
- 减少在会话切换时执行的复杂操作

## 10. 代码示例

### 10.1 初始化会话管理器

```kotlin
// 在Application类中初始化会话管理器
class MyApplication : Application() {
    lateinit var sessionManager: SessionManager
        private set
    
    override fun onCreate() {
        super.onCreate()
        
        // 初始化会话管理器
        sessionManager = SessionManagerImpl(this)
        sessionManager.init()
        
        // 添加会话监听器
        sessionManager.addSessionListener(object : SessionListener {
            override fun onSessionChanged(session: Session?) {
                // 会话切换时的处理
                Log.d("MyApplication", "Session changed: \${session?.sessionId}")
            }
            
            override fun onMessageAdded(message: Message) {
                // 消息添加时的处理
                Log.d("MyApplication", "Message added: \${message.messageId}")
            }
        })
        
        // 检查并修复会话数据
        val repairTool = SessionRepairTool(this)
        val repairResult = repairTool.checkAndRepairSessions()
        if (repairResult.repairedSessions > 0) {
            Log.i("MyApplication", "Repaired \${repairResult.repairedSessions} sessions")
        }
    }
}
```

### 10.2 创建和管理会话
  
```kotlin
// 在Activity中创建和管理会话
class SessionsActivity : AppCompatActivity() {
    private lateinit var sessionManager: SessionManager
    private lateinit var sessionsAdapter: SessionsAdapter
    private val sessions = mutableListOf<Session>()
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_sessions)
        
        // 获取会话管理器
        sessionManager = (application as MyApplication).sessionManager
        
        // 初始化适配器
        sessionsAdapter = SessionsAdapter(sessions) {
            // 会话点击事件
            openSession(it.sessionId)
        }
        
        // 设置RecyclerView
        recycler_view.apply {
            layoutManager = LinearLayoutManager(this@SessionsActivity)
            adapter = sessionsAdapter
        }
        
        // 设置新建会话按钮点击事件
        btn_new_session.setOnClickListener {
            // 创建新会话
            val sessionId = sessionManager.createNewSession()
            openSession(sessionId)
        }
        
        // 加载会话列表
        loadSessions()
    }
    
    // 加载会话列表
    private fun loadSessions() {
        // 使用异步方式加载会话列表，避免阻塞主线程
        val asyncSessionManager = AsyncSessionManager(sessionManager)
        asyncSessionManager.loadAllSessionsAsync { sessionsList ->
            runOnUiThread {
                sessions.clear()
                sessions.addAll(sessionsList)
                sessionsAdapter.notifyDataSetChanged()
                
                // 如果没有会话，自动创建一个
                if (sessions.isEmpty()) {
                    val sessionId = sessionManager.createNewSession()
                    openSession(sessionId)
                }
            }
        }
    }
    
    // 打开会话
    private fun openSession(sessionId: String) {
        // 跳转到聊天界面
        val intent = Intent(this, ChatActivity::class.java)
        intent.putExtra("SESSION_ID", sessionId)
        startActivity(intent)
    }
    
    override fun onResume() {
        super.onResume()
        // 刷新会话列表
        loadSessions()
    }
}

// 会话列表适配器
class SessionsAdapter(
    private val sessions: List<Session>,
    private val onSessionClick: (Session) -> Unit
) : RecyclerView.Adapter<SessionsAdapter.SessionViewHolder>() {
    
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): SessionViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_session, parent, false)
        return SessionViewHolder(view)
    }
    
    override fun onBindViewHolder(holder: SessionViewHolder, position: Int) {
        val session = sessions[position]
        holder.bind(session)
        holder.itemView.setOnClickListener {
            onSessionClick(session)
        }
    }
    
    override fun getItemCount(): Int {
        return sessions.size
    }
    
    class SessionViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        private val titleTextView = itemView.findViewById<TextView>(R.id.session_title)
        private val lastActiveTextView = itemView.findViewById<TextView>(R.id.session_last_active)
        private val messageCountTextView = itemView.findViewById<TextView>(R.id.session_message_count)
        
        fun bind(session: Session) {
            titleTextView.text = session.title
            
            // 格式化最后活跃时间
            val dateFormat = SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault())
            lastActiveTextView.text = dateFormat.format(Date(session.lastActiveTime))
            
            // 显示消息数量
            messageCountTextView.text = session.messageCount.toString()
        }
    }
}
```
  
### 10.3 会话聊天界面

```kotlin
// 会话聊天界面
class ChatActivity : AppCompatActivity(), SessionListener, ChatStatusListener {
    private lateinit var sessionManager: SessionManager
    private lateinit var chatStatusManager: ChatStatusManager
    private lateinit var messagesAdapter: MessagesAdapter
    private val messages = mutableListOf<Message>()
    private var sessionId: String? = null
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_chat)
        
        // 获取会话ID
        sessionId = intent.getStringExtra("SESSION_ID")
        if (sessionId == null) {
            finish()
            return
        }
        
        // 获取会话管理器和状态管理器
        sessionManager = (application as MyApplication).sessionManager
        chatStatusManager = (application as MyApplication).chatStatusManager
        
        // 设置为当前会话
        sessionManager.setCurrentSession(sessionId!!)
        
        // 添加会话监听器
        sessionManager.addSessionListener(this)
        
        // 添加状态监听器
        chatStatusManager.addStatusListener(this)
        
        // 初始化适配器
        messagesAdapter = MessagesAdapter(messages)
        
        // 设置RecyclerView
        recycler_view.apply {
            layoutManager = LinearLayoutManager(this@ChatActivity)
            adapter = messagesAdapter
        }
        
        // 加载消息历史
        loadMessages()
        
        // 设置发送按钮点击事件
        btn_send.setOnClickListener {
            sendMessage()
        }
        
        // 设置录音按钮长按事件
        btn_record.setOnLongClickListener {
            startRecording()
            true
        }
        
        btn_record.setOnClickListener {
            // 短按可以切换输入模式
            toggleInputMode()
        }
        
        // 设置返回按钮点击事件
        btn_back.setOnClickListener {
            finish()
        }
    }
    
    // 加载消息历史
    private fun loadMessages() {
        val currentSession = sessionManager.getCurrentSession()
        if (currentSession != null) {
            // 更新标题
            title = currentSession.title
            
            // 加载消息
            messages.clear()
            messages.addAll(sessionManager.getCurrentSessionMessages())
            messagesAdapter.notifyDataSetChanged()
            
            // 滚动到底部
            if (messages.isNotEmpty()) {
                recycler_view.scrollToPosition(messages.size - 1)
            }
        }
    }
    
    // 发送消息
    private fun sendMessage() {
        val messageText = edit_text.text.toString().trim()
        if (messageText.isEmpty()) {
            return
        }
        
        // 创建用户消息
        val message = Message(sessionId!!, Sender.USER, messageText)
        
        // 添加到会话
        sessionManager.addMessageToCurrentSession(message)
        
        // 清空输入框
        edit_text.setText("")
        
        // 发送到LLM处理
        // ...
    }
    
    // 开始录音
    private fun startRecording() {
        // 更新聊天状态
        chatStatusManager.setCurrentStatus(ChatStatus.RECOGNIZING)
        
        // 开始语音识别
        // ...
    }
    
    // 切换输入模式
    private fun toggleInputMode() {
        // 切换文本输入和语音输入模式
        // ...
    }
    
    // 实现SessionListener接口方法
    override fun onSessionChanged(session: Session?) {
        // 会话切换时的处理
        if (session != null && session.sessionId == sessionId) {
            loadMessages()
        }
    }
    
    override fun onMessageAdded(message: Message) {
        // 消息添加时的处理
        if (message.sessionId == sessionId) {
            runOnUiThread {
                messages.add(message)
                messagesAdapter.notifyItemInserted(messages.size - 1)
                recycler_view.scrollToPosition(messages.size - 1)
            }
        }
    }
    
    // 实现ChatStatusListener接口方法
    override fun onChatStatusChanged(status: ChatStatus) {
        // 更新UI状态
        runOnUiThread {
            when (status) {
                ChatStatus.IDLE -> {
                    status_text.text = getString(R.string.ready)
                    btn_record.isEnabled = true
                    btn_send.isEnabled = true
                }
                ChatStatus.RECOGNIZING -> {
                    status_text.text = getString(R.string.listening)
                    btn_record.isEnabled = false
                    btn_send.isEnabled = false
                }
                ChatStatus.THINKING -> {
                    status_text.text = getString(R.string.thinking)
                    btn_record.isEnabled = false
                    btn_send.isEnabled = false
                }
                ChatStatus.SPEAKING -> {
                    status_text.text = getString(R.string.speaking)
                    btn_record.isEnabled = false
                    btn_send.isEnabled = false
                }
                ChatStatus.ERROR -> {
                    status_text.text = getString(R.string.error)
                    btn_record.isEnabled = true
                    btn_send.isEnabled = true
                }
            }
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 移除监听器
        sessionManager.removeSessionListener(this)
        chatStatusManager.removeStatusListener(this)
        
        // 保存会话
        sessionManager.saveCurrentSession()
    }
}

// 消息列表适配器
class MessagesAdapter(private val messages: List<Message>) : 
    RecyclerView.Adapter<RecyclerView.ViewHolder>() {
    
    companion object {
        private const val VIEW_TYPE_USER = 0
        private const val VIEW_TYPE_SYSTEM = 1
    }
    
    override fun getItemViewType(position: Int): Int {
        return if (messages[position].sender == Sender.USER) {
            VIEW_TYPE_USER
        } else {
            VIEW_TYPE_SYSTEM
        }
    }
    
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        return if (viewType == VIEW_TYPE_USER) {
            val view = LayoutInflater.from(parent.context)
                .inflate(R.layout.item_message_user, parent, false)
            UserMessageViewHolder(view)
        } else {
            val view = LayoutInflater.from(parent.context)
                .inflate(R.layout.item_message_system, parent, false)
            SystemMessageViewHolder(view)
        }
    }
    
    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        val message = messages[position]
        if (holder is UserMessageViewHolder) {
            holder.bind(message)
        } else if (holder is SystemMessageViewHolder) {
            holder.bind(message)
        }
    }
    
    override fun getItemCount(): Int {
        return messages.size
    }
    
    class UserMessageViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        private val contentTextView = itemView.findViewById<TextView>(R.id.message_content)
        private val timeTextView = itemView.findViewById<TextView>(R.id.message_time)
        
        fun bind(message: Message) {
            contentTextView.text = message.content
            
            // 格式化时间
            val dateFormat = SimpleDateFormat("HH:mm", Locale.getDefault())
            timeTextView.text = dateFormat.format(Date(message.timestamp))
        }
    }
    
    class SystemMessageViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        private val contentTextView = itemView.findViewById<TextView>(R.id.message_content)
        private val timeTextView = itemView.findViewById<TextView>(R.id.message_time)
        private val avatarView = itemView.findViewById<AvatarTextureView>(R.id.avatar_view)
        private val playButton = itemView.findViewById<ImageButton>(R.id.play_button)
        
        fun bind(message: Message) {
            contentTextView.text = message.content
            
            // 格式化时间
            val dateFormat = SimpleDateFormat("HH:mm", Locale.getDefault())
            timeTextView.text = dateFormat.format(Date(message.timestamp))
            
            // 处理语音消息
            if (message.contentType == ContentType.VOICE && message.audioFilePath != null) {
                playButton.visibility = View.VISIBLE
                // 设置播放按钮点击事件
                playButton.setOnClickListener {
                    // 播放语音消息
                    // ...
                }
            } else {
                playButton.visibility = View.GONE
            }
        }
    }
}
```
  
## 11. 扩展与定制

### 11.1 实现会话模板功能

可以扩展会话管理模块，支持基于模板创建不同类型的会话：

```kotlin
// 会话模板管理器
class SessionTemplateManager(private val context: Context) {
    // 获取所有可用的会话模板
    fun getAvailableTemplates(): List<SessionTemplate> {
        val templates = mutableListOf<SessionTemplate>()
        
        try {
            // 列出assets中的模板文件
            val templateFiles = context.assets.list("session_templates")
            if (templateFiles != null) {
                for (fileName in templateFiles) {
                    if (fileName.endsWith(".json")) {
                        // 加载模板
                        val template = loadTemplate(fileName.substring(0, fileName.length - 5))
                        if (template != null) {
                            templates.add(template)
                        }
                    }
                }
            }
        } catch (e: Exception) {
            DebugModule.e("SessionTemplateManager", "Failed to load templates", e)
        }
        
        return templates
    }
    
    // 加载指定的会话模板
    fun loadTemplate(templateId: String): SessionTemplate? {
        try {
            // 从assets加载模板文件
            val inputStream = context.assets.open("session_templates/$templateId.json")
            val templateJson = inputStream.bufferedReader().use { it.readText() }
            
            // 解析模板
            val jsonObject = JSONObject(templateJson)
            val title = jsonObject.getString("title")
            val description = jsonObject.optString("description", "")
            val iconResId = jsonObject.optInt("iconResId", 0)
            
            return SessionTemplate(templateId, title, description, iconResId)
        } catch (e: Exception) {
            DebugModule.e("SessionTemplateManager", "Failed to load template: $templateId", e)
            return null
        }
    }
    
    // 会话模板数据类
    data class SessionTemplate(
        val templateId: String,
        val title: String,
        val description: String,
        val iconResId: Int
    )
}

// 在SessionsActivity中集成模板功能
class SessionsActivity : AppCompatActivity() {
    private lateinit var templateManager: SessionTemplateManager
    private lateinit var templatesBottomSheet: BottomSheetDialog
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_sessions)
        
        // 初始化模板管理器
        templateManager = SessionTemplateManager(this)
        
        // 设置带模板的新建会话按钮
        btn_new_session_with_template.setOnClickListener {
            showTemplatesBottomSheet()
        }
        
        // ... 其他初始化代码 ...
    }
    
    // 显示模板选择底部弹窗
    private fun showTemplatesBottomSheet() {
        // 创建底部弹窗
        templatesBottomSheet = BottomSheetDialog(this)
        val view = LayoutInflater.from(this).inflate(R.layout.bottom_sheet_templates, null)
        templatesBottomSheet.setContentView(view)
        
        // 获取RecyclerView
        val recyclerView = view.findViewById<RecyclerView>(R.id.templates_recycler_view)
        recyclerView.layoutManager = LinearLayoutManager(this)
        
        // 加载模板列表
        val templates = templateManager.getAvailableTemplates()
        val adapter = TemplatesAdapter(templates) { template ->
            // 选择模板后创建会话
            val sessionId = sessionManager.createNewSession(template.templateId)
            openSession(sessionId)
            templatesBottomSheet.dismiss()
        }
        recyclerView.adapter = adapter
        
        // 显示弹窗
        templatesBottomSheet.show()
    }
    
    // 模板列表适配器
    class TemplatesAdapter(
        private val templates: List<SessionTemplateManager.SessionTemplate>,
        private val onTemplateSelect: (SessionTemplateManager.SessionTemplate) -> Unit
    ) : RecyclerView.Adapter<TemplatesAdapter.TemplateViewHolder>() {
        
        override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): TemplateViewHolder {
            val view = LayoutInflater.from(parent.context)
                .inflate(R.layout.item_template, parent, false)
            return TemplateViewHolder(view)
        }
        
        override fun onBindViewHolder(holder: TemplateViewHolder, position: Int) {
            val template = templates[position]
            holder.bind(template)
            holder.itemView.setOnClickListener {
                onTemplateSelect(template)
            }
        }
        
        override fun getItemCount(): Int {
            return templates.size
        }
        
        class TemplateViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
            private val iconImageView = itemView.findViewById<ImageView>(R.id.template_icon)
            private val titleTextView = itemView.findViewById<TextView>(R.id.template_title)
            private val descriptionTextView = itemView.findViewById<TextView>(R.id.template_description)
            
            fun bind(template: SessionTemplateManager.SessionTemplate) {
                if (template.iconResId > 0) {
                    iconImageView.setImageResource(template.iconResId)
                }
                titleTextView.text = template.title
                descriptionTextView.text = template.description
            }
        }
    }
}
```

### 11.2 实现会话导出与导入功能

可以添加会话导出与导入功能，方便用户备份和分享会话：

```kotlin
// 会话导出导入管理器
class SessionExportImportManager(private val context: Context) {
    private val sessionManager: SessionManager
    
    init {
        sessionManager = (context.applicationContext as MyApplication).sessionManager
    }
    
    // 导出会话
    fun exportSession(sessionId: String, outputFile: File): Boolean {
        try {
            // 加载会话
            val session = sessionManager.loadSession(sessionId)
            if (session == null) {
                DebugModule.e("SessionExportImport", "Session not found: $sessionId")
                return false
            }
            
            // 创建导出数据结构
            val exportData = mutableMapOf<String, Any>()
            exportData["sessionId"] = session.sessionId
            exportData["title"] = session.title
            exportData["startTime"] = session.startTime
            exportData["lastActiveTime"] = session.lastActiveTime
            exportData["templateId"] = session.templateId ?: ""
            
            // 导出消息
            val messages = sessionManager.getCurrentSessionMessages()
            val messagesJson = Gson().toJson(messages)
            exportData["messages"] = JSONObject(messagesJson)
            
            // 转换为JSON
            val exportJson = JSONObject(exportData).toString(2) // 格式化输出，便于阅读
            
            // 写入文件
            FileOutputStream(outputFile).use { outputStream ->
                outputStream.write(exportJson.toByteArray())
            }
            
            return true
        } catch (e: Exception) {
            DebugModule.e("SessionExportImport", "Failed to export session", e)
            return false
        }
    }
    
    // 导入会话
    fun importSession(inputFile: File): String? {
        try {
            // 读取文件内容
            val importJson = FileInputStream(inputFile).use { inputStream ->
                ByteArrayOutputStream().use { baos ->
                    val buffer = ByteArray(1024)
                    var bytesRead: Int
                    while (inputStream.read(buffer).also { bytesRead = it } != -1) {
                        baos.write(buffer, 0, bytesRead)
                    }
                    baos.toString()
                }
            }
            
            // 解析JSON
            val importData = JSONObject(importJson)
            
            // 生成新的会话ID（避免冲突）
            val newSessionId = UUID.randomUUID().toString()
            
            // 创建新会话
            val title = importData.getString("title")
            val templateId = if (importData.has("templateId") && !importData.isNull("templateId")) {
                importData.getString("templateId")
            } else {
                null
            }
            
            val session = Session(newSessionId, title, templateId)
            
            // 导入消息
            if (importData.has("messages")) {
                val messagesJson = importData.getJSONObject("messages").toString()
                val type = object : TypeToken<List<Message>>() {}.type
                val messages = Gson().fromJson<List<Message>>(messagesJson, type)
                
                // 更新消息的会话ID
                for (message in messages) {
                    val updatedMessage = Message(
                        sessionId = newSessionId,
                        sender = message.sender,
                        content = message.content,
                        contentType = message.contentType
                    )
                    // 复制其他属性
                    updatedMessage.isRead = message.isRead
                    updatedMessage.isAudioGenerated = message.isAudioGenerated
                    // ... 复制其他属性 ...
                    
                    session.addMessage(updatedMessage)
                }
            }
            
            // 保存会话
            sessionManager.saveSession(session)
            
            return newSessionId
        } catch (e: Exception) {
            DebugModule.e("SessionExportImport", "Failed to import session", e)
            return null
        }
    }
    
    // 导出所有会话
    fun exportAllSessions(outputFile: File): Boolean {
        try {
            // 获取所有会话
            val sessions = sessionManager.getAllSessions()
            
            // 创建导出数据结构
            val exportData = mutableMapOf<String, Any>()
            exportData["version"] = "1.0"
            exportData["exportTime"] = System.currentTimeMillis()
            
            // 导出每个会话
            val sessionsArray = JSONArray()
            for (session in sessions) {
                val sessionData = mutableMapOf<String, Any>()
                sessionData["sessionId"] = session.sessionId
                sessionData["title"] = session.title
                sessionData["startTime"] = session.startTime
                sessionData["lastActiveTime"] = session.lastActiveTime
                sessionData["templateId"] = session.templateId ?: ""
                
                // 导出消息
                val messages = session.getMessages()
                val messagesJson = Gson().toJson(messages)
                sessionData["messages"] = JSONObject(messagesJson)
                
                sessionsArray.put(JSONObject(sessionData))
            }
            
            exportData["sessions"] = sessionsArray
            
            // 转换为JSON
            val exportJson = JSONObject(exportData).toString(2) // 格式化输出
            
            // 写入文件
            FileOutputStream(outputFile).use { outputStream ->
                outputStream.write(exportJson.toByteArray())
            }
            
            return true
        } catch (e: Exception) {
            DebugModule.e("SessionExportImport", "Failed to export all sessions", e)
            return false
        }
    }
}

// 在Activity中使用导出导入功能
class SessionBackupActivity : AppCompatActivity() {
    private lateinit var exportImportManager: SessionExportImportManager
    
    companion object {
        private const val REQUEST_EXPORT = 1
        private const val REQUEST_IMPORT = 2
    }
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_session_backup)
        
        // 初始化导出导入管理器
        exportImportManager = SessionExportImportManager(this)
        
        // 设置导出按钮点击事件
        btn_export_current_session.setOnClickListener {
            exportCurrentSession()
        }
        
        // 设置导出所有会话按钮点击事件
        btn_export_all_sessions.setOnClickListener {
            exportAllSessions()
        }
        
        // 设置导入按钮点击事件
        btn_import_session.setOnClickListener {
            importSession()
        }
    }
    
    // 导出当前会话
    private fun exportCurrentSession() {
        val sessionManager = (application as MyApplication).sessionManager
        val currentSession = sessionManager.getCurrentSession()
        if (currentSession == null) {
            Toast.makeText(this, "No current session", Toast.LENGTH_SHORT).show()
            return
        }
        
        // 打开文件选择器
        val intent = Intent(Intent.ACTION_CREATE_DOCUMENT)
        intent.addCategory(Intent.CATEGORY_OPENABLE)
        intent.type = "application/json"
        intent.putExtra(Intent.EXTRA_TITLE, "session_\${currentSession.title}.json")
        startActivityForResult(intent, REQUEST_EXPORT)
    }
    
    // 导出所有会话
    private fun exportAllSessions() {
        // 打开文件选择器
        val intent = Intent(Intent.ACTION_CREATE_DOCUMENT)
        intent.addCategory(Intent.CATEGORY_OPENABLE)
        intent.type = "application/json"
        intent.putExtra(Intent.EXTRA_TITLE, "all_sessions_backup.json")
        startActivityForResult(intent, REQUEST_EXPORT)
    }
    
    // 导入会话
    private fun importSession() {
        // 打开文件选择器
        val intent = Intent(Intent.ACTION_OPEN_DOCUMENT)
        intent.addCategory(Intent.CATEGORY_OPENABLE)
        intent.type = "application/json"
        startActivityForResult(intent, REQUEST_IMPORT)
    }
    
    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        
        if (resultCode == RESULT_OK && data != null) {
            val uri = data.data ?: return
            
            when (requestCode) {
                REQUEST_EXPORT -> {
                    try {
                        // 导出会话
                        val sessionManager = (application as MyApplication).sessionManager
                        val currentSession = sessionManager.getCurrentSession()
                        
                        // 创建临时文件
                        val tempFile = File.createTempFile("export", ".json", cacheDir)
                        
                        val success: Boolean
                        if (currentSession != null) {
                            // 导出当前会话
                            success = exportImportManager.exportSession(currentSession.sessionId, tempFile)
                        } else {
                            // 导出所有会话
                            success = exportImportManager.exportAllSessions(tempFile)
                        }
                        
                        if (success) {
                            // 将临时文件内容写入所选文件
                            contentResolver.openOutputStream(uri)?.use { outputStream ->
                                tempFile.inputStream().use { inputStream ->
                                    inputStream.copyTo(outputStream)
                                }
                            }
                            Toast.makeText(this, "Session exported successfully", Toast.LENGTH_SHORT).show()
                        } else {
                            Toast.makeText(this, "Failed to export session", Toast.LENGTH_SHORT).show()
                        }
                    } catch (e: Exception) {
                        DebugModule.e("SessionBackupActivity", "Export failed", e)
                        Toast.makeText(this, "Export failed: \${e.message}", Toast.LENGTH_SHORT).show()
                    } finally {
                        // 删除临时文件
                        tempFile.delete()
                    }
                }
                REQUEST_IMPORT -> {
                    try {
                        // 创建临时文件
                        val tempFile = File.createTempFile("import", ".json", cacheDir)
                        
                        // 从URI读取文件内容到临时文件
                        contentResolver.openInputStream(uri)?.use { inputStream ->
                            tempFile.outputStream().use { outputStream ->
                                inputStream.copyTo(outputStream)
                            }
                        }
                        
                        // 导入会话
                        val newSessionId = exportImportManager.importSession(tempFile)
                        if (newSessionId != null) {
                            Toast.makeText(this, "Session imported successfully", Toast.LENGTH_SHORT).show()
                            
                            // 打开导入的会话
                            val intent = Intent(this, ChatActivity::class.java)
                            intent.putExtra("SESSION_ID", newSessionId)
                            startActivity(intent)
                        } else {
                            Toast.makeText(this, "Failed to import session", Toast.LENGTH_SHORT).show()
                        }
                    } catch (e: Exception) {
                        DebugModule.e("SessionBackupActivity", "Import failed", e)
                        Toast.makeText(this, "Import failed: \${e.message}", Toast.LENGTH_SHORT).show()
                    }
                }
            }
        }
    }
}
```
    
## 11.3 实现会话置顶与归档功能

可以扩展会话管理模块，支持会话置顶和归档功能，帮助用户更好地组织和管理会话：

```kotlin
// 在SessionManager中添加会话置顶和归档功能
class SessionManagerWithPinAndArchive(context: Context) : SessionManagerWithRecovery(context) {
    // 置顶会话
    fun pinSession(sessionId: String): Boolean {
        try {
            val session = loadSession(sessionId)
            if (session == null) {
                DebugModule.e("SessionManager", "Session not found: $sessionId")
                return false
            }
            
            // 更新会话状态
            session.isPinned = true
            
            // 保存会话
            saveSession(session)
            
            // 通知会话变更
            notifySessionChanged()
            
            return true
        } catch (e: Exception) {
            DebugModule.e("SessionManager", "Failed to pin session", e)
            return false
        }
    }
    
    // 取消置顶会话
    fun unpinSession(sessionId: String): Boolean {
        try {
            val session = loadSession(sessionId)
            if (session == null) {
                DebugModule.e("SessionManager", "Session not found: $sessionId")
                return false
            }
            
            // 更新会话状态
            session.isPinned = false
            
            // 保存会话
            saveSession(session)
            
            // 通知会话变更
            notifySessionChanged()
            
            return true
        } catch (e: Exception) {
            DebugModule.e("SessionManager", "Failed to unpin session", e)
            return false
        }
    }
    
    // 归档会话
    fun archiveSession(sessionId: String): Boolean {
        try {
            val session = loadSession(sessionId)
            if (session == null) {
                DebugModule.e("SessionManager", "Session not found: $sessionId")
                return false
            }
            
            // 更新会话状态
            session.isArchived = true
            
            // 保存会话
            saveSession(session)
            
            // 如果是当前会话，切换到其他会话
            if (currentSession != null && currentSession!!.sessionId == sessionId) {
                val allSessions = getAllSessions()
                val activeSessions = allSessions.filter { !it.isArchived }
                
                if (activeSessions.isNotEmpty()) {
                    setCurrentSession(activeSessions[0].sessionId)
                } else {
                    // 如果没有活跃会话，创建一个新会话
                    val newSessionId = createNewSession()
                    setCurrentSession(newSessionId)
                }
            }
            
            // 通知会话变更
            notifySessionChanged()
            
            return true
        } catch (e: Exception) {
            DebugModule.e("SessionManager", "Failed to archive session", e)
            return false
        }
    }
    
    // 取消归档会话
    fun unarchiveSession(sessionId: String): Boolean {
        try {
            val session = loadSession(sessionId)
            if (session == null) {
                DebugModule.e("SessionManager", "Session not found: $sessionId")
                return false
            }
            
            // 更新会话状态
            session.isArchived = false
            
            // 保存会话
            saveSession(session)
            
            // 通知会话变更
            notifySessionChanged()
            
            return true
        } catch (e: Exception) {
            DebugModule.e("SessionManager", "Failed to unarchive session", e)
            return false
        }
    }
    
    // 获取活跃会话列表（不包括归档的会话）
    fun getActiveSessions(): List<Session> {
        val allSessions = getAllSessions()
        return allSessions.filter { !it.isArchived }
            .sortedWith(compareByDescending<Session> { it.isPinned }
                .thenByDescending { it.lastActiveTime })
    }
    
    // 获取归档会话列表
    fun getArchivedSessions(): List<Session> {
        val allSessions = getAllSessions()
        return allSessions.filter { it.isArchived }
            .sortedByDescending { it.lastActiveTime }
    }
}

// 在Session类中添加相关属性
class Session(sessionId: String, 
             title: String = "", 
             templateId: String? = null) {
    // ... 现有属性 ...
    var isArchived: Boolean = false
        set(value) {
            field = value
            // 如果会话被归档，取消置顶
            if (value) {
                isPinned = false
            }
        }
    // ... 现有方法 ...
}

// 在SessionsAdapter中支持置顶和归档功能
class SessionsAdapter(
    private val sessions: List<Session>,
    private val onSessionClick: (Session) -> Unit,
    private val onPinClick: (Session) -> Unit,
    private val onArchiveClick: (Session) -> Unit
) : RecyclerView.Adapter<SessionsAdapter.SessionViewHolder>() {
    
    // ... 现有代码 ...
    
    class SessionViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        // ... 现有代码 ...
        private val pinButton = itemView.findViewById<ImageButton>(R.id.pin_button)
        private val archiveButton = itemView.findViewById<ImageButton>(R.id.archive_button)
        private val pinnedIndicator = itemView.findViewById<View>(R.id.pinned_indicator)
        
        fun bind(session: Session, 
                onSessionClick: (Session) -> Unit, 
                onPinClick: (Session) -> Unit, 
                onArchiveClick: (Session) -> Unit) {
            // ... 现有绑定代码 ...
            
            // 设置置顶状态
            pinnedIndicator.visibility = if (session.isPinned) View.VISIBLE else View.GONE
            pinButton.setImageResource(if (session.isPinned) R.drawable.ic_pin_filled else R.drawable.ic_pin_outline)
            
            // 设置按钮点击事件
            pinButton.setOnClickListener {
                onPinClick(session)
            }
            
            archiveButton.setOnClickListener {
                onArchiveClick(session)
            }
        }
    }
}

// 在SessionsActivity中使用置顶和归档功能
class SessionsActivity : AppCompatActivity() {
    // ... 现有代码 ...
    private var showArchived = false
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_sessions)
        
        // ... 现有初始化代码 ...
        
        // 设置显示归档会话按钮
        btn_toggle_archived.setOnClickListener {
            showArchived = !showArchived
            btn_toggle_archived.text = if (showArchived) "显示活跃会话" else "显示归档会话"
            loadSessions()
        }
        
        // 初始化适配器
        sessionsAdapter = SessionsAdapter(sessions, 
                                        { openSession(it.sessionId) },
                                        { togglePinSession(it) },
                                        { archiveSession(it) })
        
        // ... 现有代码 ...
    }
    
    // 加载会话列表
    private fun loadSessions() {
        val asyncSessionManager = AsyncSessionManager(sessionManager)
        asyncSessionManager.loadAllSessionsAsync { sessionsList ->
            runOnUiThread {
                sessions.clear()
                
                // 根据当前模式过滤会话
                val filteredSessions = if (showArchived) {
                    sessionManager.getArchivedSessions()
                } else {
                    sessionManager.getActiveSessions()
                }
                
                sessions.addAll(filteredSessions)
                sessionsAdapter.notifyDataSetChanged()
            }
        }
    }
    
    // 切换会话置顶状态
    private fun togglePinSession(session: Session) {
        val asyncSessionManager = AsyncSessionManager(sessionManager)
        if (session.isPinned) {
            asyncSessionManager.unpinSessionAsync(session.sessionId) { success ->
                if (success) {
                    loadSessions()
                }
            }
        } else {
            asyncSessionManager.pinSessionAsync(session.sessionId) { success ->
                if (success) {
                    loadSessions()
                }
            }
        }
    }
    
    // 归档或取消归档会话
    private fun archiveSession(session: Session) {
        val asyncSessionManager = AsyncSessionManager(sessionManager)
        if (session.isArchived) {
            asyncSessionManager.unarchiveSessionAsync(session.sessionId) { success ->
                runOnUiThread {
                    if (success) {
                        Toast.makeText(this, "会话已取消归档", Toast.LENGTH_SHORT).show()
                        loadSessions()
                    }
                }
            }
        } else {
            asyncSessionManager.archiveSessionAsync(session.sessionId) { success ->
                runOnUiThread {
                    if (success) {
                        Toast.makeText(this, "会话已归档", Toast.LENGTH_SHORT).show()
                        loadSessions()
                    }
                }
            }
        }
    }
    
    // ... 现有代码 ...
}