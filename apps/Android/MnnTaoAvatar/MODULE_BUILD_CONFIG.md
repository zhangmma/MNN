# 项目配置与构建模块详细文档

## 1. 模块概述

项目配置与构建模块负责MNN-TaoAvatar应用的构建系统、依赖管理、编译配置等关键功能。该模块基于Gradle构建系统，定义了应用的编译参数、依赖项、构建变体等配置，确保应用能够正确编译、打包和运行。

## 2. 目录结构

```
app/
├── build.gradle        # 应用模块的构建配置文件
├── CMakeLists.txt      # CMake构建配置文件
├── proguard-rules.pro  # 代码混淆规则文件
├── src/
│   ├── main/           # 主源代码目录
│   └── ...             # 其他源代码目录（如测试代码）
└── ...
```

## 3. 核心配置文件

### 3.1 build.gradle

应用模块的构建配置文件，定义了应用的基本信息、编译参数、依赖项等。

**主要配置项**：

```groovy
// 插件配置
plugins {
    id 'com.android.application'
    id 'kotlin-android'
}

// Android配置
android {
    compileSdk 35
    ndkVersion '27.2.12479018'
    defaultConfig {
        applicationId 'com.taobao.meta.avatar'
        minSdk 26
        targetSdk 35
        versionCode 1
        versionName '1.0'
        ndk {
            abiFilters 'arm64-v8a'
        }
        externalNativeBuild {
            cmake {
                cppFlags ''
            }
        }
    }
    externalNativeBuild {
        cmake {
            path 'CMakeLists.txt'
            version '3.22.1'
        }
    }
    // 其他配置...
}

// 依赖项配置
dependencies {
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.11.0'
    // 其他依赖...
}

// 自定义任务
tasks.register('downloadAndUnzipNativeLibs') {
    // 任务实现...
}
```

### 3.2 CMakeLists.txt

CMake构建配置文件，用于配置原生代码的编译参数和依赖项。

**主要配置项**：

```cmake
# CMake版本要求
cmake_minimum_required(VERSION 3.22.1)

# 项目名称
project("taoavatar")

# 添加子目录
add_subdirectory(src/main/cpp/3rd_party)
add_subdirectory(src/main/cpp/a2bs)
add_subdirectory(src/main/cpp/a2bs_droid)
add_subdirectory(src/main/cpp/common)
add_subdirectory(src/main/cpp/llm_droid)
add_subdirectory(src/main/cpp/tts)
add_subdirectory(src/main/cpp/tts_droid)

# 添加共享库
add_library(
        taoavatar
        SHARED
        # 源文件列表...
)

# 链接库
target_link_libraries(
        taoavatar
        # 链接的库列表...
)
```

### 3.3 AndroidManifest.xml

应用的清单文件，定义了应用的基本信息、组件、权限等。

**主要配置项**：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- 权限声明 -->
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".MyApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">
        <!-- 主Activity -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/FullscreenTheme">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <!-- 设置Activity -->
        <activity
            android:name=".MainSettingsActivity"
            android:exported="true" />
    </application>
</manifest>
```

## 4. 构建系统详解

### 4.1 Gradle构建流程

MNN-TaoAvatar项目使用Gradle构建系统，构建流程主要包括：

1. **配置阶段**：加载并解析build.gradle文件，配置构建环境
2. **任务图生成**：根据依赖关系生成任务执行图
3. **执行阶段**：按顺序执行构建任务
4. **打包阶段**：将编译后的代码和资源打包成APK文件

### 4.2 主要构建任务

```bash
# 清理构建产物
./gradlew clean

# 构建Debug版本
./gradlew assembleDebug

# 构建Release版本
./gradlew assembleRelease

# 安装Debug版本
./gradlew installDebug

# 运行单元测试
./gradlew test
```

### 4.3 自定义构建任务

项目中定义了自定义的Gradle任务，用于下载和准备原生库：

```groovy
// 下载并解压原生库
tasks.register('downloadAndUnzipNativeLibs') {
    group 'custom'
    description 'Download and unzip native libs from CDN'
    doLast {
        // 实现下载和解压逻辑
    }
}

// 在构建前执行下载任务
preBuild.dependsOn 'downloadAndUnzipNativeLibs'
```

## 5. 依赖管理

### 5.1 主要依赖项

项目依赖的主要库和框架：

| 依赖项 | 版本 | 用途 |
|-------|------|-----|
| AndroidX Core KTX | 1.12.0 | Android核心功能的Kotlin扩展 |
| AndroidX AppCompat | 1.6.1 | 提供向后兼容的UI组件 |
| Material Components | 1.11.0 | Material Design UI组件 |
| OkHttp | 4.9.3 | 网络请求库 |
| Wave-Recorder | 1.3.0 | 音频录制库 |
| SpinKit | 1.4.0 | 加载动画组件 |
| OkDownload | 自定义版本 | 文件下载库 |

### 5.2 本地依赖

项目还依赖了一些本地库，通过CMake集成到构建系统中：

```cmake
# 添加子目录
add_subdirectory(src/main/cpp/3rd_party)
add_subdirectory(src/main/cpp/a2bs)
add_subdirectory(src/main/cpp/a2bs_droid)
add_subdirectory(src/main/cpp/common)
add_subdirectory(src/main/cpp/llm_droid)
add_subdirectory(src/main/cpp/tts)
add_subdirectory(src/main/cpp/tts_droid)
```

## 6. NDK与原生代码构建

### 6.1 NDK配置

项目使用Android NDK构建原生代码：

```groovy
// NDK配置
android {
    ndkVersion '27.2.12479018'
    defaultConfig {
        ndk {
            abiFilters 'arm64-v8a'
        }
    }
}
```

### 6.2 原生代码构建流程

原生代码通过CMake构建系统集成到Gradle构建流程中：

1. Gradle调用CMake生成原生代码的构建文件
2. 编译原生代码生成共享库（.so文件）
3. 将共享库打包到APK文件中

## 7. 构建变体与 flavors

### 7.1 构建类型

项目支持两种主要的构建类型：

```groovy
android {
    buildTypes {
        debug {
            // Debug构建配置
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
        release {
            // Release构建配置
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
    }
}
```

### 7.2 产品风味

项目可以配置不同的产品风味，以支持不同的构建变体：

```groovy
android {
    flavorDimensions "version"
    productFlavors {
        demo {
            dimension "version"
            applicationIdSuffix ".demo"
            versionNameSuffix "-demo"
        }
        full {
            dimension "version"
        }
    }
}
```

## 8. 代码混淆

### 8.1 ProGuard配置

项目使用ProGuard进行代码混淆，保护应用的知识产权：

```groovy
android {
    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### 8.2 自定义混淆规则

在proguard-rules.pro文件中定义自定义的混淆规则：

```
# 保持特定类不被混淆
-keep class com.taobao.meta.avatar.** { *; }

# 保持native方法不被混淆
-keepclasseswithmembernames class * {
    native <methods>;
}

# 保持Activity和Fragment不被混淆
-keep public class * extends androidx.appcompat.app.AppCompatActivity
-keep public class * extends androidx.fragment.app.Fragment

# 其他混淆规则...
```

## 9. 资源管理

### 9.1 资源目录结构

项目的资源文件组织在src/main/res目录下：

```
src/main/res/
├── drawable/     # 图像资源
├── layout/       # 布局文件
├── values/       # 字符串、颜色、样式等
├── mipmap/       # 应用图标
└── ...
```

### 9.2 资源限定符

Android支持使用资源限定符为不同的设备配置提供特定的资源：

```
res/layout/            # 默认布局
res/layout-land/       # 横屏布局
res/layout-sw600dp/    # 大屏幕布局
res/values-en/         # 英文字符串
res/values-zh/         # 中文字符串
res/drawable-hdpi/     # 高分辨率图像
```

## 10. 构建优化

### 10.1 增量构建

Gradle支持增量构建，只重新编译修改过的代码：

```groovy
# 在gradle.properties中启用增量构建
org.gradle.caching=true
org.gradle.parallel=true
org.gradle.configureondemand=true
```

### 10.2 构建缓存

启用构建缓存可以加速连续构建：

```groovy
# 在gradle.properties中启用构建缓存
org.gradle.caching=true
```

### 10.3 并行构建

启用并行构建可以利用多核处理器加速构建过程：

```groovy
# 在gradle.properties中启用并行构建
org.gradle.parallel=true
```

## 11. 常见构建问题与解决方案

### 11.1 依赖冲突
- 使用`./gradlew dependencies`命令查看依赖树
- 使用`exclude`排除冲突的依赖项
- 使用`force`强制使用特定版本的依赖

### 11.2 构建缓慢
- 启用增量构建和构建缓存
- 优化Gradle配置
- 减少不必要的依赖项
- 升级Gradle和Android Gradle Plugin版本

### 11.3 原生代码编译错误
- 检查CMakeLists.txt配置是否正确
- 确保NDK版本与项目兼容
- 检查原生代码语法和依赖项

## 12. 构建脚本示例

### 12.1 完整的build.gradle示例

```groovy
plugins {
    id 'com.android.application'
    id 'kotlin-android'
}

android {
    compileSdk 35
    ndkVersion '27.2.12479018'
    defaultConfig {
        applicationId 'com.taobao.meta.avatar'
        minSdk 26
        targetSdk 35
        versionCode 1
        versionName '1.0'
        ndk {
            abiFilters 'arm64-v8a'
        }
        externalNativeBuild {
            cmake {
                cppFlags ''
            }
        }
    }
    buildTypes {
        debug {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    externalNativeBuild {
        cmake {
            path 'CMakeLists.txt'
            version '3.22.1'
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = '1.8'
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.11.0'
    implementation 'com.squareup.okhttp3:okhttp:4.9.3'
    implementation 'com.github.yqritc:android-waveformview:1.0.5'
    implementation 'com.github.yqritc:android-scalablevideoview:1.0.4'
    implementation 'com.github.yqritc:android-spinkit:1.4.0'
    implementation 'com.liulishuo.okdownload:okdownload:1.0.7'
}

// 下载并解压原生库
tasks.register('downloadAndUnzipNativeLibs') {
    group 'custom'
    description 'Download and unzip native libs from CDN'
    doLast {
        // 实现下载和解压逻辑
    }
}

// 在构建前执行下载任务
preBuild.dependsOn 'downloadAndUnzipNativeLibs'
```

### 12.2 自定义Gradle任务示例

```groovy
// 定义自定义任务
 tasks.register('customTask') {
    group 'custom'
    description 'A custom Gradle task'
    doLast {
        println 'Executing custom task...'
        // 任务实现逻辑
    }
}

// 定义依赖关系
assembleDebug.dependsOn 'customTask'
```

## 13. 扩展与定制

### 13.1 添加新的构建变体

可以通过添加新的产品风味来创建不同的构建变体：

```groovy
android {
    flavorDimensions "version", "environment"
    productFlavors {
        demo {
            dimension "version"
            // 配置
        }
        full {
            dimension "version"
            // 配置
        }
        dev {
            dimension "environment"
            // 配置
        }
        prod {
            dimension "environment"
            // 配置
        }
    }
}
```

### 13.2 自定义构建逻辑

可以通过Gradle脚本自定义构建逻辑：

```groovy
// 自定义构建逻辑
android.applicationVariants.all { variant ->
    variant.outputs.each { output ->
        def outputFile = output.outputFile
        if (outputFile != null && outputFile.name.endsWith('.apk')) {
            def fileName = "${variant.flavorName}-${variant.buildType.name}-v${variant.versionName}.apk"
            output.outputFile = new File(outputFile.parent, fileName)
        }
    }
}
```

### 13.3 集成第三方构建工具

可以集成各种第三方构建工具来增强构建流程：

```groovy
// 集成Firebase Crashlytics
apply plugin: 'com.google.firebase.crashlytics'

// 集成Dagger Hilt
apply plugin: 'dagger.hilt.android.plugin'

// 集成Kotlin Parcelize
apply plugin: 'kotlin-parcelize'
```