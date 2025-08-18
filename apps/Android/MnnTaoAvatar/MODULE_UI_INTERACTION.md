# MNN Tao Avatar - 用户界面与交互模块

## 1. 模块概述

用户界面与交互模块是MnnTaoAvatar应用的核心组件，负责提供直观、流畅的用户体验，实现用户与虚拟形象之间的交互。该模块包含应用的所有视觉元素、交互逻辑和用户体验设计，确保用户能够轻松使用应用的各项功能。

主要功能包括：
- 应用界面的布局与设计
- 用户交互事件处理
- 导航与页面切换
- 动画与过渡效果
- 自定义UI组件
- 响应式布局适配
- 主题与样式管理

## 2. 目录结构

用户界面与交互模块采用组件化和分层设计，将界面元素、交互逻辑和数据绑定分离，便于维护和扩展。具体目录结构如下：

```
├── src/main/java/com/example/mnntaoavatar/ui/
│   ├── base/
│   │   ├── BaseActivity.java         // 基础Activity类
│   │   ├── BaseFragment.java         // 基础Fragment类
│   │   └── BaseAdapter.java          // 基础适配器类
│   ├── main/
│   │   ├── MainActivity.java         // 主Activity
│   │   ├── SplashActivity.java       // 启动页Activity
│   │   └── HomeFragment.java         // 主页Fragment
│   ├── session/
│   │   ├── SessionsActivity.java     // 会话列表Activity
│   │   ├── ChatActivity.java         // 聊天Activity
│   │   ├── SessionAdapter.java       // 会话适配器
│   │   └── MessageAdapter.java       // 消息适配器
│   ├── avatar/
│   │   ├── AvatarSettingsActivity.java  // 虚拟形象设置Activity
│   │   ├── AvatarCustomizationFragment.java  // 虚拟形象自定义Fragment
│   │   └── AvatarPreviewView.java    // 虚拟形象预览视图
│   ├── settings/
│   │   ├── SettingsActivity.java     // 设置Activity
│   │   ├── PreferencesFragment.java  // 偏好设置Fragment
│   │   └── AboutFragment.java        // 关于Fragment
│   ├── common/
│   │   ├── CustomDialog.java         // 自定义对话框
│   │   ├── LoadingDialog.java        // 加载对话框
│   │   └── ToastUtils.java           // Toast工具类
│   ├── widget/
│   │   ├── CircleImageView.java      // 圆形ImageView
│   │   ├── CustomSeekBar.java        // 自定义SeekBar
│   │   ├── AvatarView.java           // 虚拟形象视图
│   │   └── MessageBubbleView.java    // 消息气泡视图
│   └── util/
│       ├── UiUtils.java              // UI工具类
│       ├── AnimationUtils.java       // 动画工具类
│       └── NavigationUtils.java      // 导航工具类
├── src/main/res/
│   ├── layout/                      // 布局文件
│   ├── drawable/                    // 图像资源
│   ├── values/                      // 字符串、颜色、样式等
│   ├── anim/                        // 动画资源
│   └── menu/                        // 菜单资源
```

## 3. 核心类与接口

### 3.1 BaseActivity

所有Activity的基类，提供通用的功能和生命周期管理。

```java
public abstract class BaseActivity extends AppCompatActivity {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(getLayoutId());
        initView();
        initData();
        initListener();
    }
    
    // 获取布局ID
    protected abstract int getLayoutId();
    
    // 初始化视图
    protected abstract void initView();
    
    // 初始化数据
    protected abstract void initData();
    
    // 初始化监听器
    protected abstract void initListener();
    
    // 显示加载对话框
    protected void showLoadingDialog() { ... }
    
    // 隐藏加载对话框
    protected void hideLoadingDialog() { ... }
    
    // 显示Toast消息
    protected void showToast(String message) { ... }
    
    // 处理返回按钮点击事件
    @Override
    public void onBackPressed() {
        super.onBackPressed();
    }
}
```

### 3.2 BaseFragment

所有Fragment的基类，提供通用的功能和生命周期管理。

```java
public abstract class BaseFragment extends Fragment {
    @Nullable
    @Override
    public View onCreateView(@NonNull LayoutInflater inflater, 
                            @Nullable ViewGroup container, 
                            @Nullable Bundle savedInstanceState) {
        View view = inflater.inflate(getLayoutId(), container, false);
        initView(view);
        initData();
        initListener();
        return view;
    }
    
    // 获取布局ID
    protected abstract int getLayoutId();
    
    // 初始化视图
    protected abstract void initView(View view);
    
    // 初始化数据
    protected abstract void initData();
    
    // 初始化监听器
    protected abstract void initListener();
    
    // 显示加载对话框
    protected void showLoadingDialog() { ... }
    
    // 隐藏加载对话框
    protected void hideLoadingDialog() { ... }
    
    // 显示Toast消息
    protected void showToast(String message) { ... }
}
```

### 3.3 MainActivity

应用的主入口Activity，负责管理主要的Fragment切换和底部导航。

```java
public class MainActivity extends BaseActivity {
    private BottomNavigationView bottomNavigationView;
    private FragmentManager fragmentManager;
    private Fragment currentFragment;
    
    @Override
    protected int getLayoutId() {
        return R.layout.activity_main;
    }
    
    @Override
    protected void initView() {
        bottomNavigationView = findViewById(R.id.bottom_navigation);
        fragmentManager = getSupportFragmentManager();
    }
    
    @Override
    protected void initData() {
        // 初始化默认Fragment
        switchToFragment(new HomeFragment());
    }
    
    @Override
    protected void initListener() {
        // 设置底部导航监听器
        bottomNavigationView.setOnNavigationItemSelectedListener(
            item -> {
                switch (item.getItemId()) {
                    case R.id.nav_home:
                        switchToFragment(new HomeFragment());
                        return true;
                    case R.id.nav_sessions:
                        switchToFragment(new SessionsFragment());
                        return true;
                    case R.id.nav_avatar:
                        switchToFragment(new AvatarFragment());
                        return true;
                    case R.id.nav_settings:
                        switchToFragment(new SettingsFragment());
                        return true;
                    default:
                        return false;
                }
            }
        );
    }
    
    // 切换Fragment
    private void switchToFragment(Fragment fragment) {
        if (currentFragment != fragment) {
            FragmentTransaction transaction = fragmentManager.beginTransaction();
            
            if (currentFragment != null) {
                transaction.hide(currentFragment);
            }
            
            if (!fragment.isAdded()) {
                transaction.add(R.id.container, fragment);
            } else {
                transaction.show(fragment);
            }
            
            transaction.commit();
            currentFragment = fragment;
        }
    }
}
```

### 3.4 ChatActivity

聊天界面Activity，负责显示和处理用户与虚拟形象之间的对话。

```java
public class ChatActivity extends BaseActivity {
    private RecyclerView messagesRecyclerView;
    private EditText messageEditText;
    private Button sendButton;
    private MessageAdapter messageAdapter;
    private List<Message> messagesList;
    private String sessionId;
    private SessionManager sessionManager;
    
    @Override
    protected int getLayoutId() {
        return R.layout.activity_chat;
    }
    
    @Override
    protected void initView() {
        messagesRecyclerView = findViewById(R.id.messages_recycler_view);
        messageEditText = findViewById(R.id.message_edit_text);
        sendButton = findViewById(R.id.send_button);
        
        // 配置RecyclerView
        messagesRecyclerView.setLayoutManager(new LinearLayoutManager(this));
        messagesList = new ArrayList<>();
        messageAdapter = new MessageAdapter(messagesList);
        messagesRecyclerView.setAdapter(messageAdapter);
    }
    
    @Override
    protected void initData() {
        // 获取会话ID
        sessionId = getIntent().getStringExtra("SESSION_ID");
        
        // 初始化会话管理器
        sessionManager = SessionManager.getInstance(this);
        
        // 加载历史消息
        loadMessages();
        
        // 设置标题
        Session session = sessionManager.loadSession(sessionId);
        if (session != null) {
            setTitle(session.getTitle());
        }
    }
    
    @Override
    protected void initListener() {
        // 设置发送按钮点击事件
        sendButton.setOnClickListener(v -> sendMessage());
        
        // 设置回车键发送消息
        messageEditText.setOnEditorActionListener((v, actionId, event) -> {
            if (actionId == EditorInfo.IME_ACTION_SEND || 
                (event != null && event.getAction() == KeyEvent.ACTION_DOWN && 
                 event.getKeyCode() == KeyEvent.KEYCODE_ENTER)) {
                sendMessage();
                return true;
            }
            return false;
        });
    }
    
    // 加载历史消息
    private void loadMessages() {
        List<Message> messages = sessionManager.getMessages(sessionId);
        messagesList.clear();
        messagesList.addAll(messages);
        messageAdapter.notifyDataSetChanged();
        scrollToBottom();
    }
    
    // 发送消息
    private void sendMessage() {
        String content = messageEditText.getText().toString().trim();
        if (!content.isEmpty()) {
            // 创建用户消息
            Message userMessage = new Message(
                UUID.randomUUID().toString(),
                sessionId,
                content,
                MessageType.USER,
                System.currentTimeMillis()
            );
            
            // 添加到列表并刷新UI
            messagesList.add(userMessage);
            messageAdapter.notifyItemInserted(messagesList.size() - 1);
            scrollToBottom();
            
            // 保存消息
            sessionManager.saveMessage(userMessage);
            
            // 清空输入框
            messageEditText.setText("");
            
            // 模拟虚拟形象回复
            generateAvatarResponse(content);
        }
    }
    
    // 生成虚拟形象回复
    private void generateAvatarResponse(String userMessage) {
        // 显示加载状态
        showLoadingDialog();
        
        // 模拟网络请求延迟
        new Handler().postDelayed(() -> {
            hideLoadingDialog();
            
            // 创建虚拟形象消息
            String response = generateResponse(userMessage);
            Message avatarMessage = new Message(
                UUID.randomUUID().toString(),
                sessionId,
                response,
                MessageType.AVATAR,
                System.currentTimeMillis()
            );
            
            // 添加到列表并刷新UI
            messagesList.add(avatarMessage);
            messageAdapter.notifyItemInserted(messagesList.size() - 1);
            scrollToBottom();
            
            // 保存消息
            sessionManager.saveMessage(avatarMessage);
        }, 1500);
    }
    
    // 简单的回复生成逻辑
    private String generateResponse(String userMessage) {
        // 在实际应用中，这里会调用AI模型生成回复
        // 这里仅作为示例
        return "这是虚拟形象对\"" + userMessage + "\"的回复。";
    }
    
    // 滚动到底部
    private void scrollToBottom() {
        if (messagesList.size() > 0) {
            messagesRecyclerView.scrollToPosition(messagesList.size() - 1);
        }
    }
}
```

### 3.5 AvatarSettingsActivity

虚拟形象设置Activity，负责管理虚拟形象的外观和行为设置。

```java
public class AvatarSettingsActivity extends BaseActivity {
    private RecyclerView customizationOptionsRecyclerView;
    private CustomizationAdapter customizationAdapter;
    private List<CustomizationOption> customizationOptions;
    private AvatarManager avatarManager;
    
    @Override
    protected int getLayoutId() {
        return R.layout.activity_avatar_settings;
    }
    
    @Override
    protected void initView() {
        customizationOptionsRecyclerView = findViewById(R.id.customization_options_recycler_view);
        
        // 配置RecyclerView
        customizationOptionsRecyclerView.setLayoutManager(new GridLayoutManager(this, 2));
        customizationOptions = new ArrayList<>();
        customizationAdapter = new CustomizationAdapter(customizationOptions);
        customizationOptionsRecyclerView.setAdapter(customizationAdapter);
    }
    
    @Override
    protected void initData() {
        // 初始化虚拟形象管理器
        avatarManager = AvatarManager.getInstance(this);
        
        // 加载自定义选项
        loadCustomizationOptions();
    }
    
    @Override
    protected void initListener() {
        // 设置选项点击监听器
        customizationAdapter.setOnOptionClickListener(position -> {
            CustomizationOption option = customizationOptions.get(position);
            applyCustomization(option);
        });
    }
    
    // 加载自定义选项
    private void loadCustomizationOptions() {
        // 加载面部特征选项
        customizationOptions.add(new CustomizationOption(
            "脸型", 
            R.drawable.ic_face_shape, 
            CustomizationType.FACE_SHAPE
        ));
        customizationOptions.add(new CustomizationOption(
            "眼睛", 
            R.drawable.ic_eyes, 
            CustomizationType.EYES
        ));
        customizationOptions.add(new CustomizationOption(
            "嘴巴", 
            R.drawable.ic_mouth, 
            CustomizationType.MOUTH
        ));
        customizationOptions.add(new CustomizationOption(
            "鼻子", 
            R.drawable.ic_nose, 
            CustomizationType.NOSE
        ));
        customizationOptions.add(new CustomizationOption(
            "头发", 
            R.drawable.ic_hair, 
            CustomizationType.HAIR
        ));
        customizationOptions.add(new CustomizationOption(
            "服装", 
            R.drawable.ic_clothing, 
            CustomizationType.CLOTHING
        ));
        
        customizationAdapter.notifyDataSetChanged();
    }
    
    // 应用自定义选项
    private void applyCustomization(CustomizationOption option) {
        // 在实际应用中，这里会打开相应的自定义界面
        showToast("应用\"" + option.getName() + "\"自定义");
    }
    
    // 自定义选项类
    public static class CustomizationOption {
        private String name;
        private int iconResId;
        private CustomizationType type;
        
        public CustomizationOption(String name, int iconResId, CustomizationType type) {
            this.name = name;
            this.iconResId = iconResId;
            this.type = type;
        }
        
        // getter方法
        public String getName() { return name; }
        public int getIconResId() { return iconResId; }
        public CustomizationType getType() { return type; }
    }
    
    // 自定义类型枚举
    public enum CustomizationType {
        FACE_SHAPE, EYES, MOUTH, NOSE, HAIR, CLOTHING
    }
}
```

### 3.6 CustomDialog

自定义对话框类，提供灵活的对话框设计和交互。

```java
public class CustomDialog extends Dialog {
    private TextView titleTextView;
    private TextView messageTextView;
    private Button positiveButton;
    private Button negativeButton;
    private View contentView;
    
    public CustomDialog(@NonNull Context context) {
        super(context, R.style.CustomDialogStyle);
        setContentView(R.layout.dialog_custom);
        
        // 初始化视图
        titleTextView = findViewById(R.id.dialog_title);
        messageTextView = findViewById(R.id.dialog_message);
        positiveButton = findViewById(R.id.dialog_positive_button);
        negativeButton = findViewById(R.id.dialog_negative_button);
        
        // 设置默认按钮文本
        positiveButton.setText(android.R.string.ok);
        negativeButton.setText(android.R.string.cancel);
        
        // 设置默认按钮点击事件
        positiveButton.setOnClickListener(v -> dismiss());
        negativeButton.setOnClickListener(v -> dismiss());
        
        // 设置对话框属性
        setCancelable(true);
        setCanceledOnTouchOutside(true);
    }
    
    // 设置标题
    public void setTitle(String title) {
        titleTextView.setText(title);
        titleTextView.setVisibility(TextUtils.isEmpty(title) ? View.GONE : View.VISIBLE);
    }
    
    // 设置消息
    public void setMessage(String message) {
        messageTextView.setText(message);
        messageTextView.setVisibility(TextUtils.isEmpty(message) ? View.GONE : View.VISIBLE);
    }
    
    // 设置肯定按钮文本和点击监听器
    public void setPositiveButton(String text, OnClickListener listener) {
        positiveButton.setText(text);
        positiveButton.setOnClickListener(v -> {
            if (listener != null) {
                listener.onClick(this, BUTTON_POSITIVE);
            }
            dismiss();
        });
        positiveButton.setVisibility(TextUtils.isEmpty(text) ? View.GONE : View.VISIBLE);
    }
    
    // 设置否定按钮文本和点击监听器
    public void setNegativeButton(String text, OnClickListener listener) {
        negativeButton.setText(text);
        negativeButton.setOnClickListener(v -> {
            if (listener != null) {
                listener.onClick(this, BUTTON_NEGATIVE);
            }
            dismiss();
        });
        negativeButton.setVisibility(TextUtils.isEmpty(text) ? View.GONE : View.VISIBLE);
    }
    
    // 设置自定义内容视图
    public void setContentView(View view) {
        LinearLayout container = findViewById(R.id.dialog_content_container);
        if (contentView != null) {
            container.removeView(contentView);
        }
        contentView = view;
        container.addView(contentView);
    }
    
    // 显示对话框
    @Override
    public void show() {
        try {
            super.show();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## 4. 常量与配置

用户界面与交互模块使用一系列常量和配置参数来控制界面外观和行为。这些常量定义在资源文件中：

### 4.1 颜色资源 (colors.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- 主色调 -->
    <color name="colorPrimary">#4CAF50</color>
    <color name="colorPrimaryDark">#388E3C</color>
    <color name="colorAccent">#FFC107</color>
    
    <!-- 中性色 -->
    <color name="colorWhite">#FFFFFF</color>
    <color name="colorBlack">#000000</color>
    <color name="colorGray50">#F5F5F5</color>
    <color name="colorGray100">#F0F0F0</color>
    <color name="colorGray200">#E0E0E0</color>
    <color name="colorGray300">#C0C0C0</color>
    <color name="colorGray400">#A0A0A0</color>
    <color name="colorGray500">#808080</color>
    <color name="colorGray600">#606060</color>
    <color name="colorGray700">#404040</color>
    <color name="colorGray800">#202020</color>
    
    <!-- 状态颜色 -->
    <color name="colorSuccess">#4CAF50</color>
    <color name="colorWarning">#FF9800</color>
    <color name="colorError">#F44336</color>
    <color name="colorInfo">#2196F3</color>
    
    <!-- 消息气泡颜色 -->
    <color name="colorUserBubble">#4CAF50</color>
    <color name="colorAvatarBubble">#E0E0E0</color>
    <color name="colorUserBubbleText">#FFFFFF</color>
    <color name="colorAvatarBubbleText">#000000</color>
</resources>
```

### 4.2 尺寸资源 (dimens.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- 间距 -->
    <dimen name="spacing_4dp">4dp</dimen>
    <dimen name="spacing_8dp">8dp</dimen>
    <dimen name="spacing_12dp">12dp</dimen>
    <dimen name="spacing_16dp">16dp</dimen>
    <dimen name="spacing_24dp">24dp</dimen>
    <dimen name="spacing_32dp">32dp</dimen>
    
    <!-- 文本大小 -->
    <dimen name="text_size_small">12sp</dimen>
    <dimen name="text_size_normal">14sp</dimen>
    <dimen name="text_size_medium">16sp</dimen>
    <dimen name="text_size_large">18sp</dimen>
    <dimen name="text_size_xlarge">24sp</dimen>
    <dimen name="text_size_xxlarge">32sp</dimen>
    
    <!-- 按钮大小 -->
    <dimen name="button_height_normal">40dp</dimen>
    <dimen name="button_height_large">48dp</dimen>
    <dimen name="button_corner_radius">8dp</dimen>
    
    <!-- 输入框大小 -->
    <dimen name="edit_text_height">40dp</dimen>
    <dimen name="edit_text_corner_radius">20dp</dimen>
    
    <!-- 图像大小 -->
    <dimen name="avatar_size_small">32dp</dimen>
    <dimen name="avatar_size_normal">48dp</dimen>
    <dimen name="avatar_size_large">64dp</dimen>
    
    <!-- 圆角半径 -->
    <dimen name="radius_small">4dp</dimen>
    <dimen name="radius_normal">8dp</dimen>
    <dimen name="radius_large">16dp</dimen>
    <dimen name="radius_rounded">9999dp</dimen>
</resources>
```

### 4.3 样式资源 (styles.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- 应用主题 -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
    </style>
    
    <!-- 对话框样式 -->
    <style name="CustomDialogStyle" parent="Theme.AppCompat.Light.Dialog.Alert">
        <item name="android:windowBackground">@drawable/dialog_background</item>
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowIsFloating">true</item>
    </style>
    
    <!-- 按钮样式 -->
    <style name="PrimaryButton" parent="Widget.AppCompat.Button">
        <item name="android:background">@drawable/button_primary_background</item>
        <item name="android:textColor">@color/colorWhite</item>
        <item name="android:paddingHorizontal">@dimen/spacing_24dp</item>
        <item name="android:height">@dimen/button_height_normal</item>
        <item name="android:textSize">@dimen/text_size_normal</item>
        <item name="android:gravity">center</item>
    </style>
    
    <style name="SecondaryButton" parent="Widget.AppCompat.Button">
        <item name="android:background">@drawable/button_secondary_background</item>
        <item name="android:textColor">@color/colorGray700</item>
        <item name="android:paddingHorizontal">@dimen/spacing_24dp</item>
        <item name="android:height">@dimen/button_height_normal</item>
        <item name="android:textSize">@dimen/text_size_normal</item>
        <item name="android:gravity">center</item>
    </style>
    
    <!-- 输入框样式 -->
    <style name="CustomEditText" parent="Widget.AppCompat.EditText">
        <item name="android:background">@drawable/edit_text_background</item>
        <item name="android:paddingHorizontal">@dimen/spacing_16dp</item>
        <item name="android:height">@dimen/edit_text_height</item>
        <item name="android:textSize">@dimen/text_size_normal</item>
        <item name="android:textColor">@color/colorGray800</item>
        <item name="android:hintTextColor">@color/colorGray400</item>
    </style>
</resources>
```

## 5. 工作流程

### 5.1 应用启动流程

1. **启动页展示**
   - 显示SplashActivity
   - 执行初始化操作（加载配置、检查更新等）
   - 跳转到主界面

2. **主界面初始化**
   - 加载MainActivity
   - 初始化底部导航
   - 加载默认Fragment

```kotlin
// 应用启动流程示例
class SplashActivity : AppCompatActivity() {
    private val SPLASH_DISPLAY_TIME = 2000L // 2秒
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_splash)
        
        // 执行初始化操作
        initApp()
        
        // 延迟跳转到主界面
        Handler(Looper.getMainLooper()).postDelayed({
            val intent = Intent(this, MainActivity::class.java)
            startActivity(intent)
            finish()
        }, SPLASH_DISPLAY_TIME)
    }
    
    private fun initApp() {
        // 初始化应用配置
        AppConfig.init(this)
        
        // 初始化会话管理器
        SessionManager.getInstance(this)
        
        // 初始化虚拟形象管理器
        AvatarManager.getInstance(this)
        
        // 初始化调试模块
        DebugModule.init(this)
    }
}
```

### 5.2 会话管理流程

1. **会话列表展示**
   - 加载SessionsActivity
   - 从SessionManager获取会话列表
   - 显示会话列表

2. **会话选择与切换**
   - 用户点击会话项
   - 创建ChatActivity
   - 传递会话ID
   - 加载会话历史消息

3. **消息发送与接收**
   - 用户输入消息并点击发送
   - 保存用户消息
   - 显示用户消息
   - 生成虚拟形象回复
   - 保存并显示回复消息

```kotlin
// 会话列表Activity示例
class SessionsActivity : BaseActivity() {
    private lateinit var sessionsRecyclerView: RecyclerView
    private lateinit var sessionsAdapter: SessionAdapter
    private lateinit var sessionsList: MutableList<Session>
    private lateinit var sessionManager: SessionManager
    
    override fun getLayoutId(): Int {
        return R.layout.activity_sessions
    }
    
    override fun initView() {
        sessionsRecyclerView = findViewById(R.id.sessions_recycler_view)
        
        // 配置RecyclerView
        sessionsRecyclerView.layoutManager = LinearLayoutManager(this)
        sessionsList = mutableListOf()
        sessionsAdapter = SessionAdapter(sessionsList)
        sessionsRecyclerView.adapter = sessionsAdapter
    }
    
    override fun initData() {
        // 初始化会话管理器
        sessionManager = SessionManager.getInstance(this)
        
        // 加载会话列表
        loadSessions()
    }
    
    override fun initListener() {
        // 设置会话点击监听器
        sessionsAdapter.setOnSessionClickListener {
            // 打开聊天界面
            val intent = Intent(this, ChatActivity::class.java)
            intent.putExtra("SESSION_ID", it.sessionId)
            startActivity(intent)
        }
        
        // 设置长按监听器
        sessionsAdapter.setOnSessionLongClickListener {
            // 显示操作菜单
            showSessionOptionsMenu(it)
            true
        }
        
        // 设置新建会话按钮点击监听器
        findViewById<FloatingActionButton>(R.id.new_session_button).setOnClickListener {
            createNewSession()
        }
    }
    
    // 加载会话列表
    private fun loadSessions() {
        val sessions = sessionManager.getAllSessions()
        sessionsList.clear()
        sessionsList.addAll(sessions)
        sessionsAdapter.notifyDataSetChanged()
    }
    
    // 创建新会话
    private fun createNewSession() {
        val sessionId = sessionManager.createNewSession()
        
        // 打开新创建的会话
        val intent = Intent(this, ChatActivity::class.java)
        intent.putExtra("SESSION_ID", sessionId)
        startActivity(intent)
    }
    
    // 显示会话操作菜单
    private fun showSessionOptionsMenu(session: Session) {
        val menu = PopupMenu(this, findViewById(R.id.new_session_button))
        menu.menuInflater.inflate(R.menu.session_options_menu, menu.menu)
        
        menu.setOnMenuItemClickListener {
            when (it.itemId) {
                R.id.menu_rename -> {
                    renameSession(session)
                    true
                }
                R.id.menu_delete -> {
                    deleteSession(session)
                    true
                }
                else -> false
            }
        }
        
        menu.show()
    }
    
    // 重命名会话
    private fun renameSession(session: Session) {
        val editText = EditText(this)
        editText.setText(session.title)
        editText.setSelection(editText.text.length)
        
        val dialog = AlertDialog.Builder(this)
            .setTitle("重命名会话")
            .setView(editText)
            .setPositiveButton("确定") { _, _ ->
                val newTitle = editText.text.toString().trim()
                if (newTitle.isNotEmpty()) {
                    sessionManager.renameSession(session.sessionId, newTitle)
                    loadSessions()
                }
            }
            .setNegativeButton("取消", null)
            .create()
        
        dialog.show()
    }
    
    // 删除会话
    private fun deleteSession(session: Session) {
        AlertDialog.Builder(this)
            .setTitle("删除会话")
            .setMessage("确定要删除该会话吗？这将同时删除所有消息。")
            .setPositiveButton("确定") { _, _ ->
                sessionManager.deleteSession(session.sessionId)
                loadSessions()
            }
            .setNegativeButton("取消", null)
            .show()
    }
    
    // 在返回时重新加载会话列表
    override fun onResume() {
        super.onResume()
        loadSessions()
    }
}
```

### 5.3 虚拟形象交互流程

1. **虚拟形象预览**
   - 在主界面或专用预览界面显示虚拟形象
   - 根据用户操作实时更新虚拟形象

2. **虚拟形象自定义**
   - 打开AvatarSettingsActivity
   - 选择自定义选项
   - 应用更改并预览效果
   - 保存设置

3. **形象动作与表情控制**
   - 监听用户输入和系统事件
   - 根据输入生成相应的动作和表情
   - 更新虚拟形象显示

```kotlin
// 虚拟形象预览视图示例
class AvatarPreviewView @JvmOverloads constructor(
    context: Context, 
    attrs: AttributeSet? = null, 
    defStyleAttr: Int = 0
) : View(context, attrs, defStyleAttr) {
    private lateinit var avatarRenderer: AvatarRenderer
    private var avatarBitmap: Bitmap? = null
    private var expression: Expression = Expression.NEUTRAL
    private var scale = 1.0f
    private var rotation = 0f
    
    init {
        // 初始化渲染器
        avatarRenderer = AvatarRenderer(context)
        
        // 加载默认虚拟形象
        loadAvatar(AvatarType.DEFAULT)
        
        // 设置默认表情
        setExpression(Expression.NEUTRAL)
    }
    
    // 加载虚拟形象
    fun loadAvatar(avatarType: AvatarType) {
        // 加载虚拟形象资源
        avatarBitmap = avatarRenderer.renderAvatar(avatarType)
        invalidate()
    }
    
    // 设置表情
    fun setExpression(expression: Expression) {
        this.expression = expression
        
        // 更新虚拟形象表情
        if (avatarBitmap != null) {
            avatarBitmap = avatarRenderer.applyExpression(avatarBitmap!!, expression)
            invalidate()
        }
    }
    
    // 设置缩放
    fun setScale(scale: Float) {
        this.scale = scale
        invalidate()
    }
    
    // 设置旋转
    fun setRotation(rotation: Float) {
        this.rotation = rotation
        invalidate()
    }
    
    // 执行动画
    fun animateAvatar(animationType: AnimationType, duration: Long) {
        // 创建动画
        val animator = ValueAnimator.ofFloat(0f, 1f)
        animator.duration = duration
        animator.addUpdateListener {
            val progress = it.animatedValue as Float
            
            // 根据动画类型和进度更新虚拟形象
            when (animationType) {
                AnimationType.WAVE -> {
                    // 挥手动画
                    rotation = Math.sin(progress * Math.PI * 2).toFloat() * 20f
                }
                AnimationType.SMILE -> {
                    // 微笑动画
                    if (progress < 0.5f) {
                        setExpression(Expression.SMILE)
                    } else {
                        setExpression(Expression.NEUTRAL)
                    }
                }
                AnimationType.NOD -> {
                    // 点头动画
                    scale = 1.0f + Math.sin(progress * Math.PI * 2).toFloat() * 0.1f
                }
            }
            
            invalidate()
        }
        
        animator.start()
    }
    
    // 绘制虚拟形象
    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        
        if (avatarBitmap != null) {
            // 保存画布状态
            canvas.save()
            
            // 计算绘制中心点
            val centerX = width / 2f
            val centerY = height / 2f
            
            // 应用缩放和旋转
            canvas.translate(centerX, centerY)
            canvas.scale(scale, scale)
            canvas.rotate(rotation)
            
            // 绘制虚拟形象
            val bitmap = avatarBitmap!!
            val left = -bitmap.width / 2f
            val top = -bitmap.height / 2f
            canvas.drawBitmap(bitmap, left, top, null)
            
            // 恢复画布状态
            canvas.restore()
        }
    }
    
    // 表情枚举
    enum class Expression {
        NEUTRAL, SMILE, FROWN, SURPRISE, ANGRY
    }
    
    // 动画类型枚举
    enum class AnimationType {
        WAVE, SMILE, NOD
    }
    
    // 虚拟形象类型枚举
    enum class AvatarType {
        DEFAULT, CUSTOM1, CUSTOM2, CUSTOM3
    }
}
```

## 6. UI组件与自定义视图

### 6.1 自定义按钮组件

```kotlin
// 自定义波纹按钮
class RippleButton @JvmOverloads constructor(
    context: Context, 
    attrs: AttributeSet? = null, 
    defStyleAttr: Int = 0
) : AppCompatButton(context, attrs, defStyleAttr) {
    private var rippleColor: Int = Color.parseColor("#40000000")
    private var radius: Float = 0f
    private var animationDuration: Long = 300
    private var ripples: MutableList<Ripple> = mutableListOf()
    private val paint = Paint(Paint.ANTI_ALIAS_FLAG)
    
    init {
        // 读取自定义属性
        val typedArray = context.obtainStyledAttributes(attrs, R.styleable.RippleButton)
        rippleColor = typedArray.getColor(R.styleable.RippleButton_rippleColor, rippleColor)
        radius = typedArray.getDimension(R.styleable.RippleButton_rippleRadius, 0f)
        animationDuration = typedArray.getInt(R.styleable.RippleButton_rippleDuration, animationDuration.toInt()).toLong()
        typedArray.recycle()
        
        // 设置默认背景
        background = null
        
        // 启用点击效果
        isClickable = true
        
        // 初始化画笔
        paint.color = rippleColor
        paint.style = Paint.Style.FILL
    }
    
    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        
        // 绘制所有波纹
        val iterator = ripples.iterator()
        while (iterator.hasNext()) {
            val ripple = iterator.next()
            val progress = ripple.getProgress()
            
            if (progress >= 1f) {
                iterator.remove()
            } else {
                // 计算当前半径和透明度
                val currentRadius = radius * progress
                val alpha = (255 * (1 - progress)).toInt()
                
                // 设置画笔属性
                paint.alpha = alpha
                
                // 绘制波纹
                canvas.drawCircle(ripple.x, ripple.y, currentRadius, paint)
            }
        }
        
        // 如果有波纹正在动画中，继续绘制
        if (ripples.isNotEmpty()) {
            invalidate()
        }
    }
    
    override fun onTouchEvent(event: MotionEvent): Boolean {
        when (event.action) {
            MotionEvent.ACTION_DOWN -> {
                // 创建新的波纹
                val x = event.x
                val y = event.y
                val newRadius = radius.coerceAtLeast(max(width, height) / 2f)
                val ripple = Ripple(x, y, newRadius, animationDuration)
                ripples.add(ripple)
                invalidate()
            }
        }
        
        return super.onTouchEvent(event)
    }
    
    // 波纹内部类
    private inner class Ripple(
        val x: Float, 
        val y: Float, 
        val maxRadius: Float, 
        duration: Long
    ) {
        private val startTime = System.currentTimeMillis()
        private val endTime = startTime + duration
        
        // 获取当前进度
        fun getProgress(): Float {
            val currentTime = System.currentTimeMillis()
            if (currentTime >= endTime) {
                return 1f
            }
            return (currentTime - startTime).toFloat() / (endTime - startTime).toFloat()
        }
    }
}
```

### 6.2 消息气泡视图

```kotlin
// 自定义消息气泡视图
class MessageBubbleView @JvmOverloads constructor(
    context: Context, 
    attrs: AttributeSet? = null, 
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr) {
    private lateinit var messageTextView: TextView
    private lateinit var timeTextView: TextView
    private var isUserMessage: Boolean = false
    private var bubbleBackground: Drawable? = null
    
    init {
        // 加载布局
        LayoutInflater.from(context).inflate(R.layout.view_message_bubble, this, true)
        
        // 获取子视图
        messageTextView = findViewById(R.id.message_text_view)
        timeTextView = findViewById(R.id.time_text_view)
        
        // 读取自定义属性
        val typedArray = context.obtainStyledAttributes(attrs, R.styleable.MessageBubbleView)
        isUserMessage = typedArray.getBoolean(R.styleable.MessageBubbleView_isUserMessage, false)
        typedArray.recycle()
        
        // 设置气泡方向
        setOrientation(isUserMessage)
        
        // 设置气泡背景
        updateBubbleBackground()
    }
    
    // 设置消息文本
    fun setMessageText(text: String) {
        messageTextView.text = text
    }
    
    // 设置消息时间
    fun setMessageTime(time: String) {
        timeTextView.text = time
    }
    
    // 设置是否为用户消息
    fun setUserMessage(isUserMessage: Boolean) {
        this.isUserMessage = isUserMessage
        setOrientation(isUserMessage)
        updateBubbleBackground()
    }
    
    // 设置气泡方向
    private fun setOrientation(isUserMessage: Boolean) {
        // 设置布局方向
        if (isUserMessage) {
            gravity = Gravity.END or Gravity.CENTER_VERTICAL
        } else {
            gravity = Gravity.START or Gravity.CENTER_VERTICAL
        }
        
        // 设置文本颜色
        messageTextView.setTextColor(
            if (isUserMessage) {
                ContextCompat.getColor(context, R.color.colorUserBubbleText)
            } else {
                ContextCompat.getColor(context, R.color.colorAvatarBubbleText)
            }
        )
    }
    
    // 更新气泡背景
    private fun updateBubbleBackground() {
        bubbleBackground = if (isUserMessage) {
            ContextCompat.getDrawable(context, R.drawable.bubble_user)
        } else {
            ContextCompat.getDrawable(context, R.drawable.bubble_avatar)
        }
        
        // 设置背景
        if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.JELLY_BEAN) {
            messageTextView.background = bubbleBackground
        } else {
            @Suppress("DEPRECATION")
            messageTextView.setBackgroundDrawable(bubbleBackground)
        }
    }
}
```

### 6.3 进度条动画组件

```kotlin
// 自定义圆形进度条
class CircularProgressBar @JvmOverloads constructor(
    context: Context, 
    attrs: AttributeSet? = null, 
    defStyleAttr: Int = 0
) : View(context, attrs, defStyleAttr) {
    private var progress: Float = 0f
    private var maxProgress: Float = 100f
    private var progressColor: Int = Color.BLUE
    private var backgroundColor: Int = Color.GRAY
    private var strokeWidth: Float = 8f
    private var startAngle: Float = -90f
    private var paint: Paint = Paint(Paint.ANTI_ALIAS_FLAG)
    
    init {
        // 读取自定义属性
        val typedArray = context.obtainStyledAttributes(attrs, R.styleable.CircularProgressBar)
        progress = typedArray.getFloat(R.styleable.CircularProgressBar_progress, progress)
        maxProgress = typedArray.getFloat(R.styleable.CircularProgressBar_maxProgress, maxProgress)
        progressColor = typedArray.getColor(R.styleable.CircularProgressBar_progressColor, progressColor)
        backgroundColor = typedArray.getColor(R.styleable.CircularProgressBar_backgroundColor, backgroundColor)
        strokeWidth = typedArray.getDimension(R.styleable.CircularProgressBar_strokeWidth, strokeWidth)
        startAngle = typedArray.getFloat(R.styleable.CircularProgressBar_startAngle, startAngle)
        typedArray.recycle()
        
        // 初始化画笔
        paint.strokeWidth = strokeWidth
        paint.style = Paint.Style.STROKE
        paint.strokeCap = Paint.Cap.ROUND
    }
    
    // 设置进度
    fun setProgress(progress: Float) {
        this.progress = progress.coerceIn(0f, maxProgress)
        invalidate()
    }
    
    // 设置最大进度
    fun setMaxProgress(maxProgress: Float) {
        this.maxProgress = maxProgress.coerceAtLeast(0f)
        this.progress = progress.coerceIn(0f, maxProgress)
        invalidate()
    }
    
    // 设置进度颜色
    fun setProgressColor(color: Int) {
        this.progressColor = color
        invalidate()
    }
    
    // 设置背景颜色
    fun setBackgroundColor(color: Int) {
        this.backgroundColor = color
        invalidate()
    }
    
    // 绘制进度条
    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        
        // 计算中心点和半径
        val centerX = width / 2f
        val centerY = height / 2f
        val radius = min(centerX, centerY) - strokeWidth / 2f
        
        // 绘制背景圆环
        paint.color = backgroundColor
        canvas.drawCircle(centerX, centerY, radius, paint)
        
        // 绘制进度圆环
        paint.color = progressColor
        val sweepAngle = 360f * progress / maxProgress
        canvas.drawArc(
            centerX - radius, 
            centerY - radius, 
            centerX + radius, 
            centerY + radius, 
            startAngle, 
            sweepAngle, 
            false, 
            paint
        )
    }
    
    // 动画设置进度
    fun animateProgress(toProgress: Float, duration: Long = 500) {
        val animator = ValueAnimator.ofFloat(progress, toProgress)
        animator.duration = duration
        animator.addUpdateListener {
            setProgress(it.animatedValue as Float)
        }
        animator.start()
    }
}
```

## 7. 动画与过渡效果

### 7.1 页面过渡动画

```kotlin
// 页面过渡动画工具类
object PageTransitionUtils {
    // 淡入淡出过渡
    fun fadeTransition(activity: Activity) {
        activity.overridePendingTransition(
            android.R.anim.fade_in,
            android.R.anim.fade_out
        )
    }
    
    // 滑动过渡
    fun slideTransition(activity: Activity) {
        activity.overridePendingTransition(
            R.anim.slide_in_right,
            R.anim.slide_out_left
        )
    }
    
    // 放大缩小过渡
    fun scaleTransition(activity: Activity) {
        activity.overridePendingTransition(
            R.anim.scale_in,
            R.anim.scale_out
        )
    }
    
    // 自定义过渡动画
    fun customTransition(activity: Activity, enterAnim: Int, exitAnim: Int) {
        activity.overridePendingTransition(enterAnim, exitAnim)
    }
}

// 在Activity跳转时使用
val intent = Intent(this, NextActivity::class.java)
startActivity(intent)
PageTransitionUtils.slideTransition(this)
```

### 7.2 视图动画

```kotlin
// 视图动画工具类
object ViewAnimationUtils {
    // 淡入动画
    fun fadeIn(view: View, duration: Long = 300) {
        view.visibility = View.VISIBLE
        view.alpha = 0f
        
        view.animate()
            .alpha(1f)
            .setDuration(duration)
            .setInterpolator(LinearOutSlowInInterpolator())
            .start()
    }
    
    // 淡出动画
    fun fadeOut(view: View, duration: Long = 300) {
        view.animate()
            .alpha(0f)
            .setDuration(duration)
            .setInterpolator(AccelerateInterpolator())
            .withEndAction { view.visibility = View.GONE }
            .start()
    }
    
    // 滑动动画
    fun slideInFromRight(view: View, duration: Long = 300) {
        view.translationX = view.width.toFloat()
        view.visibility = View.VISIBLE
        
        view.animate()
            .translationX(0f)
            .setDuration(duration)
            .setInterpolator(DecelerateInterpolator())
            .start()
    }
    
    // 弹跳动画
    fun bounce(view: View, duration: Long = 500) {
        val animator = ObjectAnimator.ofFloat(view, "y", view.y, view.y - 50f, view.y)
        animator.duration = duration
        animator.interpolator = BounceInterpolator()
        animator.start()
    }
    
    // 旋转动画
    fun rotate(view: View, degrees: Float, duration: Long = 500) {
        view.animate()
            .rotation(degrees)
            .setDuration(duration)
            .setInterpolator(LinearInterpolator())
            .start()
    }
    
    // 缩放动画
    fun scale(view: View, scale: Float, duration: Long = 300) {
        view.animate()
            .scaleX(scale)
            .scaleY(scale)
            .setDuration(duration)
            .setInterpolator(DecelerateInterpolator())
            .start()
    }
    
    // 组合动画
    fun complexAnimation(view: View) {
        val animatorSet = AnimatorSet()
        
        val fadeIn = ObjectAnimator.ofFloat(view, "alpha", 0f, 1f)
        val slideIn = ObjectAnimator.ofFloat(view, "translationX", view.width.toFloat(), 0f)
        val rotate = ObjectAnimator.ofFloat(view, "rotation", 0f, 360f)
        
        animatorSet.duration = 1000
        animatorSet.playTogether(fadeIn, slideIn, rotate)
        animatorSet.start()
    }
}
```

### 7.3 属性动画

```kotlin
// 属性动画示例
fun animatePropertyExample(view: View) {
    // 动画改变背景色
    val colorAnim = ObjectAnimator.ofArgb(
        view, 
        "backgroundColor", 
        Color.RED, 
        Color.GREEN, 
        Color.BLUE
    )
    colorAnim.duration = 3000
    colorAnim.repeatCount = ValueAnimator.INFINITE
    colorAnim.repeatMode = ValueAnimator.REVERSE
    colorAnim.start()
    
    // 动画改变自定义属性
    val customPropertyAnim = ObjectAnimator.ofFloat(
        CustomView(), 
        "customProperty", 
        0f, 
        1f
    )
    customPropertyAnim.duration = 1000
    customPropertyAnim.start()
}

// 自定义视图中的属性动画支持
class CustomView {
    private var customPropertyValue = 0f
    
    // 需要添加getter和setter方法以支持属性动画
    fun getCustomProperty(): Float {
        return customPropertyValue
    }
    
    fun setCustomProperty(value: Float) {
        customPropertyValue = value
        // 在这里更新视图状态
        updateViewState()
    }
    
    private fun updateViewState() {
        // 根据属性值更新视图
    }
}
```

## 8. 响应式布局与适配

### 8.1 约束布局使用

约束布局是Android中强大的布局系统，可以创建灵活且响应式的界面。以下是一个使用约束布局的示例：

```xml
<!-- 约束布局示例 -->
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">
    
    <!-- 头像 -->
    <com.example.mnntaoavatar.ui.widget.CircleImageView
        android:id="@+id/avatar_image_view"
        android:layout_width="@dimen/avatar_size_large"
        android:layout_height="@dimen/avatar_size_large"
        android:src="@drawable/avatar_default"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toTopOf="@+id/message_bubble_view"
        android:layout_marginEnd="16dp" />
    
    <!-- 消息气泡 -->
    <com.example.mnntaoavatar.ui.widget.MessageBubbleView
        android:id="@+id/message_bubble_view"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintStart_toEndOf="@+id/avatar_image_view"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:isUserMessage="false"
        android:padding="8dp" />
    
    <!-- 底部工具栏 -->
    <LinearLayout
        android:id="@+id/toolbar_layout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:background="@color/colorGray100"
        android:padding="8dp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintBottom_toBottomOf="parent">
        
        <EditText
            android:id="@+id/message_edit_text"
            android:layout_width="0dp"
            android:layout_height="@dimen/edit_text_height"
            android:layout_weight="1"
            android:hint="输入消息..."
            android:maxLines="3"
            android:layout_marginEnd="8dp" />
        
        <Button
            android:id="@+id/send_button"
            android:layout_width="wrap_content"
            android:layout_height="@dimen/button_height_normal"
            android:text="发送" />
    </LinearLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

### 8.2 屏幕适配

为了确保应用在不同尺寸和分辨率的设备上都能提供良好的用户体验，需要进行屏幕适配。以下是一些常用的屏幕适配策略：

1. **使用dp和sp单位**
   - 使用dp（密度无关像素）作为尺寸单位
   - 使用sp（缩放无关像素）作为文本大小单位

2. **使用ConstraintLayout进行灵活布局**
   - 使用约束布局的特性来创建响应式界面
   - 避免使用硬编码的像素值

3. **提供不同尺寸的资源**
   - 在res目录下创建不同的资源文件夹（如layout-sw600dp）
   - 为不同屏幕尺寸提供不同的布局文件

4. **使用屏幕密度限定符**
   - 为不同密度的屏幕提供不同分辨率的图像资源
   - 使用drawable-mdpi、drawable-hdpi、drawable-xhdpi等文件夹

```kotlin
// 屏幕适配工具类
object ScreenUtils {
    // 获取屏幕宽度
    fun getScreenWidth(context: Context): Int {
        val windowManager = context.getSystemService(Context.WINDOW_SERVICE) as WindowManager
        val displayMetrics = DisplayMetrics()
        windowManager.defaultDisplay.getMetrics(displayMetrics)
        return displayMetrics.widthPixels
    }
    
    // 获取屏幕高度
    fun getScreenHeight(context: Context): Int {
        val windowManager = context.getSystemService(Context.WINDOW_SERVICE) as WindowManager
        val displayMetrics = DisplayMetrics()
        windowManager.defaultDisplay.getMetrics(displayMetrics)
        return displayMetrics.heightPixels
    }
    
    // 获取屏幕密度
    fun getScreenDensity(context: Context): Float {
        return context.resources.displayMetrics.density
    }
    
    // dp转px
    fun dpToPx(context: Context, dp: Float): Int {
        return (dp * getScreenDensity(context) + 0.5f).toInt()
    }
    
    // px转dp
    fun pxToDp(context: Context, px: Int): Float {
        return px / getScreenDensity(context)
    }
    
    // sp转px
    fun spToPx(context: Context, sp: Float): Int {
        return (sp * context.resources.displayMetrics.scaledDensity + 0.5f).toInt()
    }
    
    // px转sp
    fun pxToSp(context: Context, px: Int): Float {
        return px / context.resources.displayMetrics.scaledDensity
    }
    
    // 判断是否为平板设备
    fun isTablet(context: Context): Boolean {
        return (context.resources.configuration.screenLayout 
                and Configuration.SCREENLAYOUT_SIZE_MASK) >= Configuration.SCREENLAYOUT_SIZE_LARGE
    }
    
    // 判断是否为横屏
    fun isLandscape(context: Context): Boolean {
        return context.resources.configuration.orientation == Configuration.ORIENTATION_LANDSCAPE
    }
}
```

## 9. 主题与样式管理

### 9.1 主题切换

MnnTaoAvatar应用支持动态切换主题，用户可以根据自己的喜好选择明亮主题或暗黑主题。

```kotlin
// 主题管理类
class ThemeManager private constructor() {
    companion object {
        private const val PREFS_NAME = "theme_prefs"
        private const val KEY_THEME = "current_theme"
        
        // 主题类型
        const val THEME_LIGHT = 0
        const val THEME_DARK = 1
        const val THEME_SYSTEM = 2
        
        @Volatile
        private var instance: ThemeManager? = null
        
        fun getInstance(): ThemeManager {
            return instance ?: synchronized(this) {
                instance ?: ThemeManager().also { instance = it }
            }
        }
    }
    
    // 获取当前主题
    fun getCurrentTheme(context: Context): Int {
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        return prefs.getInt(KEY_THEME, THEME_SYSTEM)
    }
    
    // 设置主题
    fun setTheme(context: Context, themeType: Int) {
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        prefs.edit().putInt(KEY_THEME, themeType).apply()
    }
    
    // 应用主题
    fun applyTheme(activity: Activity) {
        val themeType = getCurrentTheme(activity)
        
        when (themeType) {
            THEME_LIGHT -> {
                activity.setTheme(R.style.AppTheme_Light)
                activity.delegate.localNightMode = AppCompatDelegate.MODE_NIGHT_NO
            }
            THEME_DARK -> {
                activity.setTheme(R.style.AppTheme_Dark)
                activity.delegate.localNightMode = AppCompatDelegate.MODE_NIGHT_YES
            }
            THEME_SYSTEM -> {
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                    val currentNightMode = activity.resources.configuration.uiMode and Configuration.UI_MODE_NIGHT_MASK
                    when (currentNightMode) {
                        Configuration.UI_MODE_NIGHT_NO -> {
                            activity.setTheme(R.style.AppTheme_Light)
                        }
                        Configuration.UI_MODE_NIGHT_YES -> {
                            activity.setTheme(R.style.AppTheme_Dark)
                        }
                    }
                    activity.delegate.localNightMode = AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM
                } else {
                    // 对于Android 10以下的设备，默认使用明亮主题
                    activity.setTheme(R.style.AppTheme_Light)
                    activity.delegate.localNightMode = AppCompatDelegate.MODE_NIGHT_AUTO_BATTERY
                }
            }
        }
    }
}

// 在Activity中应用主题
class ThemedActivity : AppCompatActivity() {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        // 在setContentView之前应用主题
        ThemeManager.getInstance().applyTheme(this);
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_themed);
        
        // 其他初始化代码...
    }
}

// 切换主题示例
fun switchTheme(context: Context, themeType: Int) {
    ThemeManager.getInstance().setTheme(context, themeType)
    
    // 重启应用以应用新主题
    val intent = context.packageManager.getLaunchIntentForPackage(context.packageName)
    intent?.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
    context.startActivity(intent)
    
    // 结束当前Activity
    if (context is Activity) {
        context.finish()
    }
}
```

### 9.2 样式覆盖

在某些情况下，可能需要覆盖特定组件的默认样式。可以通过创建自定义样式并在布局文件中应用来实现：

```xml
<!-- 自定义按钮样式 -->
<style name="CustomButton" parent="Widget.AppCompat.Button">
    <item name="android:background">@drawable/button_custom_background</item>
    <item name="android:textColor">@color/colorWhite</item>
    <item name="android:paddingHorizontal">16dp</item>
    <item name="android:paddingVertical">8dp</item>
    <item name="android:textSize">16sp</item>
    <item name="android:fontFamily">@font/roboto_medium</item>
    <item name="android:letterSpacing">0.02</item>
    <item name="android:shadowColor">@color/colorBlack</item>
    <item name="android:shadowDx">0</item>
    <item name="android:shadowDy">1</item>
    <item name="android:shadowRadius">2</item>
</style>

<!-- 在布局中应用自定义样式 -->
<Button
    android:id="@+id/custom_button"
    style="@style/CustomButton"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="自定义按钮" />
```

## 10. 性能优化

### 10.1 布局优化

布局优化是提高UI性能的重要手段，以下是一些常用的布局优化技巧：

1. **减少布局层级**
   - 使用ConstraintLayout代替嵌套的LinearLayout和RelativeLayout
   - 避免不必要的视图嵌套

2. **使用ViewStub延迟加载**
   - 对于不常用的复杂视图，使用ViewStub进行延迟加载
   - 只有在需要时才加载视图

3. **优化布局渲染**
   - 使用include标签复用布局
   - 使用merge标签减少布局层级

```xml
<!-- ViewStub示例 -->
<ViewStub
    android:id="@+id/stub_complex_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout="@layout/complex_view" />

<!-- 在代码中加载ViewStub -->
val stub = findViewById<ViewStub>(R.id.stub_complex_view)
if (showComplexView) {
    val complexView = stub.inflate()
    // 初始化复杂视图
}
```

### 10.2 列表优化

RecyclerView是显示列表数据的首选组件，以下是一些优化RecyclerView性能的技巧：

1. **使用合适的布局管理器**
   - 根据需求选择LinearLayoutManager、GridLayoutManager或StaggeredGridLayoutManager
   - 避免使用不适合的数据结构

2. **优化Adapter**
   - 实现RecyclerView.ViewHolder的缓存机制
   - 使用DiffUtil处理数据变化
   - 避免在onBindViewHolder中执行耗时操作

3. **预加载和缓存**
   - 使用RecyclerView的预加载功能
   - 实现自己的数据缓存机制

```kotlin
// 优化的RecyclerView适配器示例
class OptimizedAdapter(private val items: List<Item>) : RecyclerView.Adapter<OptimizedAdapter.ViewHolder>() {
    // 创建ViewHolder
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_layout, parent, false)
        return ViewHolder(view)
    }
    
    // 绑定数据
    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        val item = items[position]
        
        // 避免不必要的绑定
        if (holder.itemId != item.id) {
            holder.itemId = item.id
            
            // 绑定数据
            holder.titleTextView.text = item.title
            holder.descriptionTextView.text = item.description
            
            // 异步加载图片
            loadImageAsync(holder.imageView, item.imageUrl)
        }
    }
    
    // 获取项目数量
    override fun getItemCount(): Int {
        return items.size
    }
    
    // 异步加载图片
    private fun loadImageAsync(imageView: ImageView, imageUrl: String) {
        // 使用图片加载库（如Glide、Picasso等）异步加载图片
        Glide.with(imageView.context)
            .load(imageUrl)
            .placeholder(R.drawable.placeholder)
            .error(R.drawable.error_image)
            .diskCacheStrategy(DiskCacheStrategy.ALL)
            .into(imageView)
    }
    
    // ViewHolder类
    class ViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val imageView: ImageView = itemView.findViewById(R.id.item_image_view)
        val titleTextView: TextView = itemView.findViewById(R.id.item_title_text_view)
        val descriptionTextView: TextView = itemView.findViewById(R.id.item_description_text_view)
        var itemId: String? = null
    }
}

// 使用DiffUtil优化数据更新
class ItemDiffCallback(
    private val oldList: List<Item>,
    private val newList: List<Item>
) : DiffUtil.Callback() {
    override fun getOldListSize(): Int {
        return oldList.size
    }
    
    override fun getNewListSize(): Int {
        return newList.size
    }
    
    override fun areItemsTheSame(oldItemPosition: Int, newItemPosition: Int): Boolean {
        return oldList[oldItemPosition].id == newList[newItemPosition].id
    }
    
    override fun areContentsTheSame(oldItemPosition: Int, newItemPosition: Int): Boolean {
        return oldList[oldItemPosition] == newList[newItemPosition]
    }
    
    override fun getChangePayload(oldItemPosition: Int, newItemPosition: Int): Any? {
        // 如果只是部分内容改变，可以返回具体的变化信息
        val oldItem = oldList[oldItemPosition]
        val newItem = newList[newItemPosition]
        
        val payload = Bundle()
        if (oldItem.title != newItem.title) {
            payload.putString("title", newItem.title)
        }
        if (oldItem.description != newItem.description) {
            payload.putString("description", newItem.description)
        }
        if (oldItem.imageUrl != newItem.imageUrl) {
            payload.putString("imageUrl", newItem.imageUrl)
        }
        
        return if (payload.isEmpty) null else payload
    }
}

// 在Adapter中使用DiffUtil
fun updateItems(newItems: List<Item>) {
    val diffCallback = ItemDiffCallback(items, newItems)
    val diffResult = DiffUtil.calculateDiff(diffCallback)
    
    items.clear()
    items.addAll(newItems)
    diffResult.dispatchUpdatesTo(this)
}

### 10.3 视图回收与复用

Android系统提供了视图回收机制，通过RecyclerView和ListView等组件可以有效地复用视图，减少内存消耗和提高性能。以下是一些视图回收与复用的技巧：

1. **使用RecyclerView的内置回收机制**
   - RecyclerView会自动回收和复用不再显示的视图
   - 确保正确实现ViewHolder模式

2. **避免在视图中存储大量数据**
   - 不要在View或ViewHolder中存储大量数据
   - 使用弱引用或其他方式避免内存泄漏

3. **自定义视图回收逻辑**
   - 对于特殊需求，可以实现自定义的视图回收逻辑
   - 使用RecyclerView.RecycledViewPool共享视图池

```kotlin
// 自定义RecyclerView.RecycledViewPool
val recycledViewPool = RecyclerView.RecycledViewPool()

// 设置视图池的最大大小
recycledViewPool.setMaxRecycledViews(
    VIEW_TYPE_ITEM, // 视图类型
    5 // 最大回收数量
)

// 在多个RecyclerView之间共享视图池
recyclerView1.setRecycledViewPool(recycledViewPool)
recyclerView2.setRecycledViewPool(recycledViewPool)

// 自定义视图回收逻辑
class CustomRecyclerView(context: Context, attrs: AttributeSet?) : RecyclerView(context, attrs) {
    override fun onLayoutChildren(recycler: Recycler, state: State?) {
        try {
            super.onLayoutChildren(recycler, state)
        } catch (e: IndexOutOfBoundsException) {
            // 捕获布局异常
            Log.e("CustomRecyclerView", "IndexOutOfBoundsException in onLayoutChildren", e)
        }
    }
    
    // 清理所有子视图并回收
    fun clearAllViews() {
        while (childCount > 0) {
            val child = getChildAt(0)
            removeView(child)
            recycledViewPool.putRecycledView(getChildViewHolder(child))
        }
    }
}
```

### 10.4 动画性能优化

动画可以提升用户体验，但如果实现不当，也会影响应用性能。以下是一些动画性能优化的技巧：

1. **使用硬件加速**
   - 确保动画视图启用硬件加速
   - 避免在动画期间执行大量计算

2. **优化动画帧率**
   - 避免使用过高的帧率
   - 使用合适的插值器

3. **避免不必要的重绘**
   - 使用setWillNotDraw(true)避免不必要的视图绘制
   - 使用invalidate()的重载方法指定重绘区域

```kotlin
// 启用硬件加速
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
    view.setLayerType(View.LAYER_TYPE_HARDWARE, null)
}

// 优化动画性能
val animator = ValueAnimator.ofFloat(0f, 1f)
animator.duration = 300
animator.addUpdateListener {
    val progress = it.animatedValue as Float
    
    // 只更新必要的属性
    view.translationX = progress * 100f
    view.alpha = 1f - progress
}

// 动画开始时启用硬件加速
animator.addListener(object : AnimatorListenerAdapter() {
    override fun onAnimationStart(animation: Animator) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
            view.setLayerType(View.LAYER_TYPE_HARDWARE, null)
        }
    }
    
    override fun onAnimationEnd(animation: Animator) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
            view.setLayerType(View.LAYER_TYPE_NONE, null)
        }
    }
})

animator.start()

// 避免不必要的重绘
class OptimizedView(context: Context, attrs: AttributeSet?) : View(context, attrs) {
    init {
        // 如果视图不进行自定义绘制，设置为true
        if (!needsCustomDrawing()) {
            setWillNotDraw(true)
        }
    }
    
    private fun needsCustomDrawing(): Boolean {
        // 判断是否需要自定义绘制
        return false
    }
    
    // 重写invalidate方法，只重绘必要区域
    override fun invalidate() {
        if (isDirty) {
            super.invalidate()
        }
    }
    
    private val isDirty: Boolean
        get() {
            // 判断视图是否需要重绘
            return false
        }
}
```

### 10.5 延迟加载与预加载

延迟加载和预加载是优化UI性能的重要手段，可以根据用户需求动态加载内容，提高应用响应速度。

1. **使用ViewStub延迟加载视图**
   - 对于不立即显示的复杂视图，使用ViewStub延迟加载
   - 只有在需要时才加载视图资源

2. **实现RecyclerView的预加载**
   - 为RecyclerView实现预加载功能
   - 在用户滚动到特定位置前加载数据

3. **图片预加载**
   - 使用图片加载库的预加载功能
   - 提前加载可能需要显示的图片

```kotlin
// ViewStub延迟加载
val stub = findViewById<ViewStub>(R.id.stub_complex_view)
button.setOnClickListener {
    if (!isComplexViewLoaded) {
        val complexView = stub.inflate()
        // 初始化复杂视图
        isComplexViewLoaded = true
    }
}

// RecyclerView预加载
class PreloadRecyclerView(context: Context, attrs: AttributeSet?) : RecyclerView(context, attrs) {
    private var preloadAdapter: PreloadAdapter? = null
    private var preloadDistance = 5 // 预加载距离
    
    fun setPreloadAdapter(adapter: PreloadAdapter, preloadDistance: Int = 5) {
        this.preloadAdapter = adapter
        this.preloadDistance = preloadDistance
        setAdapter(adapter)
    }
    
    override fun onScrolled(dx: Int, dy: Int) {
        super.onScrolled(dx, dy)
        
        if (preloadAdapter != null) {
            val layoutManager = layoutManager as LinearLayoutManager
            val lastVisiblePosition = layoutManager.findLastVisibleItemPosition()
            val totalItemCount = adapter!!.itemCount
            
            // 当滚动到预加载距离时，触发预加载
            if (lastVisiblePosition + preloadDistance >= totalItemCount && 
                !preloadAdapter!!.isLoading && 
                preloadAdapter!!.hasMoreItems) {
                preloadAdapter!!.loadMoreItems()
            }
        }
    }
    
    // 预加载适配器接口
    interface PreloadAdapter {
        val isLoading: Boolean
        val hasMoreItems: Boolean
        fun loadMoreItems()
    }
}

// 实现预加载适配器
class MyAdapter(private val data: MutableList<Item>) : 
    RecyclerView.Adapter<MyAdapter.ViewHolder>(), 
    PreloadRecyclerView.PreloadAdapter {
    
    override var isLoading: Boolean = false
    override var hasMoreItems: Boolean = true
    
    override fun loadMoreItems() {
        if (!isLoading && hasMoreItems) {
            isLoading = true
            
            // 模拟加载更多数据
            loadMoreData {
                isLoading = false
            }
        }
    }
    
    private fun loadMoreData(callback: () -> Unit) {
        // 异步加载更多数据
        val handler = Handler(Looper.getMainLooper())
        handler.postDelayed({
            // 添加新数据
            val newItems = generateNewItems()
            if (newItems.isEmpty()) {
                hasMoreItems = false
            } else {
                data.addAll(newItems)
                notifyDataSetChanged()
            }
            
            // 执行回调
            callback()
        }, 1000)
    }
    
    private fun generateNewItems(): List<Item> {
        // 生成新数据
        val newItems = mutableListOf<Item>()
        // ... 生成数据逻辑
        return newItems
    }
    
    // 其他Adapter实现...
}