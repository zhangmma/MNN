# MNN Tao Avatar - 图像/视频处理模块

## 1. 模块概述

图像/视频处理模块是MnnTaoAvatar应用的核心组件之一，负责处理与虚拟形象相关的所有视觉内容，包括但不限于图像加载、视频捕捉、图像处理、视频特效应用以及渲染输出。该模块为虚拟形象的实时显示和交互提供坚实的技术支持。

主要功能包括：
- 图像与视频的加载和保存
- 实时摄像头预览与捕捉
- 图像/视频的滤镜与特效处理
- 人脸检测与关键点识别
- 虚拟形象渲染
- 视频编码与压缩

## 2. 目录结构

图像/视频处理模块采用分层设计，将底层图像处理、视频流处理、人脸检测和渲染等功能分离，以便于维护和扩展。具体目录结构如下：

```
├── src/main/java/com/example/mnntaoavatar/media/
│   ├── camera/
│   │   ├── CameraController.java     // 摄像头控制类
│   │   ├── CameraPreview.java        // 摄像头预览视图
│   │   └── CameraConfig.java         // 摄像头配置
│   ├── image/
│   │   ├── ImageLoader.java          // 图像加载器
│   │   ├── ImageProcessor.java       // 图像处理类
│   │   └── ImageUtils.java           // 图像工具方法
│   ├── video/
│   │   ├── VideoRecorder.java        // 视频录制类
│   │   ├── VideoPlayer.java          // 视频播放类
│   │   ├── VideoEncoder.java         // 视频编码器
│   │   └── VideoUtils.java           // 视频工具方法
│   ├── face/
│   │   ├── FaceDetector.java         // 人脸检测器
│   │   ├── FaceTracker.java          // 人脸跟踪器
│   │   └── FaceLandmarkDetector.java // 人脸关键点检测器
│   ├── render/
│   │   ├── AvatarRenderer.java       // 虚拟形象渲染器
│   │   ├── EffectRenderer.java       // 特效渲染器
│   │   └── GLRenderer.java           // OpenGL渲染基类
│   └── util/
│       ├── MediaConstants.java       // 媒体常量定义
│       └── PerformanceMonitor.java   // 性能监控工具
└── src/main/res/raw/
    ├── shader_vertex.glsl            // 顶点着色器
    └── shader_fragment.glsl          // 片段着色器
```

## 3. 核心类与接口

### 3.1 CameraController

摄像头控制器，负责管理设备摄像头的初始化、预览和参数设置。

```java
public class CameraController {
    private Camera camera;
    private CameraPreview preview;
    private CameraConfig config;
    
    // 初始化摄像头
    public void init(int cameraId, CameraPreview preview) { ... }
    
    // 开始预览
    public void startPreview() { ... }
    
    // 停止预览
    public void stopPreview() { ... }
    
    // 切换摄像头
    public boolean switchCamera() { ... }
    
    // 设置摄像头参数
    public void setParameters(CameraConfig config) { ... }
    
    // 释放摄像头资源
    public void release() { ... }
}
```

### 3.2 ImageProcessor

图像处理类，提供各种图像变换、滤镜和特效处理功能。

```java
public class ImageProcessor {
    // 缩放图像
    public static Bitmap scale(Bitmap bitmap, int width, int height) { ... }
    
    // 裁剪图像
    public static Bitmap crop(Bitmap bitmap, Rect rect) { ... }
    
    // 应用滤镜
    public static Bitmap applyFilter(Bitmap bitmap, FilterType filterType) { ... }
    
    // 调整亮度
    public static Bitmap adjustBrightness(Bitmap bitmap, float brightness) { ... }
    
    // 调整对比度
    public static Bitmap adjustContrast(Bitmap bitmap, float contrast) { ... }
    
    // 应用高斯模糊
    public static Bitmap applyGaussianBlur(Bitmap bitmap, int radius) { ... }
    
    // 将YUV数据转换为RGB
    public static Bitmap yuvToRgb(byte[] yuvData, int width, int height) { ... }
}
```

### 3.3 VideoRecorder

视频录制类，负责录制、编码和保存视频。

```java
public class VideoRecorder {
    private MediaRecorder mediaRecorder;
    private String outputPath;
    private int videoWidth;
    private int videoHeight;
    private int bitRate;
    private int frameRate;
    
    // 初始化视频录制器
    public void init(String outputPath, int width, int height, int bitRate, int frameRate) { ... }
    
    // 设置视频预览源
    public void setPreviewSurface(Surface surface) { ... }
    
    // 开始录制
    public void startRecording() { ... }
    
    // 停止录制
    public void stopRecording() { ... }
    
    // 释放资源
    public void release() { ... }
}
```

### 3.4 FaceDetector

人脸检测器，负责检测图像或视频帧中的人脸。

```java
public class FaceDetector {
    // 初始化人脸检测器
    public void init(Context context) { ... }
    
    // 检测人脸
    public List<Face> detectFaces(Bitmap bitmap) { ... }
    
    // 从视频帧中检测人脸
    public List<Face> detectFacesFromFrame(byte[] frameData, int width, int height) { ... }
    
    // 释放资源
    public void release() { ... }
}

public class Face {
    private Rect faceRect;             // 人脸矩形区域
    private float confidence;          // 检测置信度
    private long detectionTime;        // 检测时间戳
    
    // getter和setter方法
    public Rect getFaceRect() { return faceRect; }
    public float getConfidence() { return confidence; }
    // ... 其他方法 ...
}
```

### 3.5 AvatarRenderer

虚拟形象渲染器，负责将虚拟形象叠加到视频或图像上。

```java
public class AvatarRenderer extends GLRenderer {
    private int avatarTextureId;
    private List<Face> detectedFaces;
    private float[] mvpMatrix;
    
    // 初始化渲染器
    public void init(Context context) { ... }
    
    // 设置虚拟形象资源
    public void setAvatarResource(int resourceId) { ... }
    
    // 设置检测到的人脸
    public void setDetectedFaces(List<Face> faces) { ... }
    
    // 渲染虚拟形象
    public void render(float[] mvpMatrix) { ... }
    
    // 释放资源
    public void release() { ... }
}
```

### 3.6 EffectRenderer

特效渲染器，负责应用各种视觉特效。

```java
public class EffectRenderer {
    private GLRenderer glRenderer;
    private int effectType;
    private float[] effectParameters;
    
    // 初始化渲染器
    public void init(Context context) { ... }
    
    // 设置特效类型
    public void setEffectType(int effectType) { ... }
    
    // 设置特效参数
    public void setEffectParameters(float[] parameters) { ... }
    
    // 应用特效并渲染
    public void applyEffect(int textureId, float[] mvpMatrix) { ... }
    
    // 释放资源
    public void release() { ... }
}
```

## 4. 常量与配置

图像/视频处理模块使用一系列常量和配置参数来控制各种功能的行为。这些常量定义在`MediaConstants.java`文件中：

```java
public class MediaConstants {
    // 摄像头配置
    public static final int CAMERA_DEFAULT_WIDTH = 1280;
    public static final int CAMERA_DEFAULT_HEIGHT = 720;
    public static final int CAMERA_DEFAULT_FRAME_RATE = 30;
    
    // 视频录制配置
    public static final int VIDEO_DEFAULT_WIDTH = 1280;
    public static final int VIDEO_DEFAULT_HEIGHT = 720;
    public static final int VIDEO_DEFAULT_BITRATE = 8 * 1000 * 1000; // 8 Mbps
    public static final int VIDEO_DEFAULT_FRAME_RATE = 30;
    public static final String VIDEO_DEFAULT_FORMAT = "mp4";
    
    // 图像格式
    public static final int IMAGE_DEFAULT_QUALITY = 90;
    
    // 人脸检测参数
    public static final float FACE_DETECTION_THRESHOLD = 0.7f;
    public static final int FACE_TRACKING_MAX_FACES = 5;
    
    // 渲染配置
    public static final int RENDER_TEXTURE_WIDTH = 1024;
    public static final int RENDER_TEXTURE_HEIGHT = 1024;
    
    // 滤镜类型
    public enum FilterType {
        NORMAL,
        GRAYSCALE,
        SEPIA,
        INVERT,
        CONTRAST,
        BRIGHTNESS
    }
    
    // 特效类型
    public enum EffectType {
        NONE,
        BLUR,
        SHARPEN,
        EDGE_DETECTION,
        EMBOSS
    }
}
```

## 5. 工作流程

### 5.1 摄像头预览与处理流程

1. **初始化阶段**
   - 创建`CameraController`实例
   - 配置摄像头参数（分辨率、帧率等）
   - 设置预览回调

2. **预览与处理阶段**
   - 启动摄像头预览
   - 在预览回调中获取视频帧
   - 对视频帧进行人脸检测
   - 根据检测结果渲染虚拟形象
   - 应用特效滤镜

3. **结束阶段**
   - 停止摄像头预览
   - 释放摄像头资源

```kotlin
// 摄像头预览与处理流程示例
class CameraProcessingActivity : AppCompatActivity(), CameraController.CameraCallback {
    private lateinit var cameraController: CameraController
    private lateinit var faceDetector: FaceDetector
    private lateinit var avatarRenderer: AvatarRenderer
    private lateinit var previewView: SurfaceView
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_camera_processing)
        
        previewView = findViewById(R.id.preview_view)
        
        // 初始化组件
        cameraController = CameraController()
        faceDetector = FaceDetector()
        avatarRenderer = AvatarRenderer()
        
        // 初始化人脸检测器
        faceDetector.init(this)
        
        // 初始化渲染器
        avatarRenderer.init(this)
        
        // 初始化摄像头
        cameraController.init(Camera.CameraInfo.CAMERA_FACING_FRONT, 
                            CameraPreview(previewView.holder), this)
        
        // 配置摄像头
        val config = CameraConfig()
        config.width = MediaConstants.CAMERA_DEFAULT_WIDTH
        config.height = MediaConstants.CAMERA_DEFAULT_HEIGHT
        config.frameRate = MediaConstants.CAMERA_DEFAULT_FRAME_RATE
        cameraController.setParameters(config)
        
        // 开始预览
        cameraController.startPreview()
    }
    
    // 摄像头预览回调
    override fun onPreviewFrame(data: ByteArray, camera: Camera) {
        // 处理视频帧
        val cameraParams = camera.parameters
        val width = cameraParams.previewSize.width
        val height = cameraParams.previewSize.height
        
        // 检测人脸
        val faces = faceDetector.detectFacesFromFrame(data, width, height)
        
        // 设置检测到的人脸
        avatarRenderer.setDetectedFaces(faces)
        
        // 渲染虚拟形象
        avatarRenderer.render(createMvpMatrix())
    }
    
    private fun createMvpMatrix(): FloatArray {
        // 创建MVP矩阵
        // ... 实现代码 ...
        return floatArrayOf()
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放资源
        cameraController.stopPreview()
        cameraController.release()
        faceDetector.release()
        avatarRenderer.release()
    }
}
```

### 5.2 图像处理流程

1. **加载图像**
   - 使用`ImageLoader`加载图像文件或资源
   - 转换为适当的格式

2. **处理图像**
   - 应用`ImageProcessor`提供的各种处理方法
   - 可以链式调用多个处理方法

3. **保存或显示结果**
   - 将处理后的图像保存到文件
   - 或显示在UI上

```kotlin
// 图像处理流程示例
fun processImageExample(context: Context) {
    val imageLoader = ImageLoader()
    
    // 加载图像
    val bitmap = imageLoader.loadFromResource(context, R.drawable.sample_image)
    
    if (bitmap != null) {
        // 处理图像 - 链式调用
        val processedBitmap = ImageProcessor
            .scale(bitmap, 800, 600)                       // 缩放图像
            .applyFilter(MediaConstants.FilterType.SEPIA)  // 应用褐色滤镜
            .adjustBrightness(0.2f)                        // 增加亮度
            .applyGaussianBlur(5)                          // 应用高斯模糊
        
        // 保存处理后的图像
        ImageUtils.saveBitmapToFile(processedBitmap, "/sdcard/processed_image.jpg")
        
        // 回收资源
        bitmap.recycle()
        processedBitmap.recycle()
    }
}
```

### 5.3 视频录制流程

1. **初始化录制器**
   - 创建`VideoRecorder`实例
   - 配置录制参数（分辨率、比特率、帧率等）
   - 设置预览表面

2. **录制视频**
   - 开始录制
   - 录制过程中可以继续处理视频帧
   - 结束录制

3. **保存视频**
   - 视频自动保存到指定路径
   - 可以对保存的视频进行进一步处理

```kotlin
// 视频录制流程示例
class VideoRecordingActivity : AppCompatActivity() {
    private lateinit var cameraController: CameraController
    private lateinit var videoRecorder: VideoRecorder
    private lateinit var previewView: SurfaceView
    private var isRecording = false
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_video_recording)
        
        previewView = findViewById(R.id.preview_view)
        val recordButton = findViewById<Button>(R.id.record_button)
        
        // 初始化摄像头
        cameraController = CameraController()
        cameraController.init(Camera.CameraInfo.CAMERA_FACING_FRONT, 
                            CameraPreview(previewView.holder), null)
        
        // 初始化视频录制器
        videoRecorder = VideoRecorder()
        
        // 设置录制按钮点击事件
        recordButton.setOnClickListener {
            if (isRecording) {
                stopRecording()
            } else {
                startRecording()
            }
        }
    }
    
    private fun startRecording() {
        val outputPath = getOutputVideoPath()
        
        // 初始化录制器
        videoRecorder.init(outputPath,
                         MediaConstants.VIDEO_DEFAULT_WIDTH,
                         MediaConstants.VIDEO_DEFAULT_HEIGHT,
                         MediaConstants.VIDEO_DEFAULT_BITRATE,
                         MediaConstants.VIDEO_DEFAULT_FRAME_RATE)
        
        // 设置预览表面
        videoRecorder.setPreviewSurface(previewView.holder.surface)
        
        // 开始录制
        videoRecorder.startRecording()
        isRecording = true
    }
    
    private fun stopRecording() {
        // 停止录制
        videoRecorder.stopRecording()
        isRecording = false
        
        // 释放录制器资源
        videoRecorder.release()
    }
    
    private fun getOutputVideoPath(): String {
        val timestamp = System.currentTimeMillis()
        val directory = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MOVIES)
        return "$directory/avatar_$timestamp.${MediaConstants.VIDEO_DEFAULT_FORMAT}"
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 确保停止录制
        if (isRecording) {
            stopRecording()
        }
        
        // 释放摄像头资源
        cameraController.stopPreview()
        cameraController.release()
    }
}
```

## 6. 性能优化

### 6.1 图像处理性能优化

1. **使用内存缓存**
   - 缓存常用图像和处理结果
   - 避免重复加载和处理相同的图像

2. **异步处理**
   - 在后台线程中执行耗时的图像处理操作
   - 使用`Handler`或`AsyncTask`更新UI

3. **适当调整图像尺寸**
   - 根据实际需求调整图像大小
   - 避免处理不必要的高分辨率图像

4. **使用NDK加速**
   - 对计算密集型操作使用C/C++实现
   - 通过JNI调用原生代码

```kotlin
// 异步图像处理示例
class AsyncImageProcessor {
    fun processImageAsync(bitmap: Bitmap, 
                         filterType: MediaConstants.FilterType, 
                         callback: ProcessCallback) {
        val executor = Executors.newSingleThreadExecutor()
        
        executor.execute {
            try {
                // 在后台线程中处理图像
                val processedBitmap = ImageProcessor.applyFilter(bitmap, filterType)
                
                // 回调主线程通知处理完成
                Handler(Looper.getMainLooper()).post {
                    callback.onProcessComplete(processedBitmap)
                }
            } catch (e: Exception) {
                Handler(Looper.getMainLooper()).post {
                    callback.onProcessFailed(e)
                }
            }
        }
    }
    
    interface ProcessCallback {
        fun onProcessComplete(bitmap: Bitmap)
        fun onProcessFailed(exception: Exception)
    }
}
```

### 6.2 视频处理性能优化

1. **使用硬件加速**
   - 启用OpenGL ES渲染
   - 使用GPU进行图像处理和特效应用

2. **合理设置编码参数**
   - 平衡视频质量和比特率
   - 选择合适的视频分辨率和帧率

3. **视频帧处理优化**
   - 避免在UI线程中处理视频帧
   - 使用生产者-消费者模式处理视频帧队列

4. **使用MediaCodec进行高效编码**
   - 利用Android的硬件编码能力
   - 实现低延迟的视频处理和编码

```kotlin
// 使用MediaCodec进行视频编码示例
class EfficientVideoEncoder {
    private lateinit var mediaCodec: MediaCodec
    private lateinit var inputSurface: Surface
    private var outputFile: File? = null
    private var outputStream: FileOutputStream? = null
    
    fun init(width: Int, height: Int, bitRate: Int, frameRate: Int, outputPath: String) {
        try {
            // 配置MediaCodec
            val format = MediaFormat.createVideoFormat("video/avc", width, height)
            format.setInteger(MediaFormat.KEY_COLOR_FORMAT, MediaCodecInfo.CodecCapabilities.COLOR_FormatSurface)
            format.setInteger(MediaFormat.KEY_BIT_RATE, bitRate)
            format.setInteger(MediaFormat.KEY_FRAME_RATE, frameRate)
            format.setInteger(MediaFormat.KEY_I_FRAME_INTERVAL, 1)
            
            // 创建编码器
            mediaCodec = MediaCodec.createEncoderByType("video/avc")
            mediaCodec.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE)
            inputSurface = mediaCodec.createInputSurface()
            mediaCodec.start()
            
            // 准备输出文件
            outputFile = File(outputPath)
            outputStream = FileOutputStream(outputFile)
        } catch (e: Exception) {
            e.printStackTrace()
        }
    }
    
    fun getInputSurface(): Surface {
        return inputSurface
    }
    
    fun drainEncoder(endOfStream: Boolean) {
        val bufferInfo = MediaCodec.BufferInfo()
        
        if (endOfStream) {
            mediaCodec.signalEndOfInputStream()
        }
        
        var encoderOutputBuffers = mediaCodec.outputBuffers
        
        while (true) {
            val outputBufferIndex = mediaCodec.dequeueOutputBuffer(bufferInfo, 10000)
            
            if (outputBufferIndex == MediaCodec.INFO_TRY_AGAIN_LATER) {
                if (!endOfStream) {
                    break
                }
            } else if (outputBufferIndex == MediaCodec.INFO_OUTPUT_BUFFERS_CHANGED) {
                encoderOutputBuffers = mediaCodec.outputBuffers
            } else if (outputBufferIndex == MediaCodec.INFO_OUTPUT_FORMAT_CHANGED) {
                // 处理格式变化
            } else if (outputBufferIndex < 0) {
                // 其他状态
            } else {
                val encodedData = encoderOutputBuffers[outputBufferIndex]
                
                if ((bufferInfo.flags and MediaCodec.BUFFER_FLAG_CODEC_CONFIG) != 0) {
                    // 配置数据，如SPS和PPS
                    bufferInfo.size = 0
                }
                
                if (bufferInfo.size > 0) {
                    // 写入编码数据到文件
                    encodedData.position(bufferInfo.offset)
                    encodedData.limit(bufferInfo.offset + bufferInfo.size)
                    
                    val data = ByteArray(bufferInfo.size)
                    encodedData.get(data)
                    
                    try {
                        outputStream?.write(data)
                    } catch (e: IOException) {
                        e.printStackTrace()
                    }
                }
                
                mediaCodec.releaseOutputBuffer(outputBufferIndex, false)
                
                if ((bufferInfo.flags and MediaCodec.BUFFER_FLAG_END_OF_STREAM) != 0) {
                    break
                }
            }
        }
    }
    
    fun release() {
        try {
            mediaCodec.stop()
            mediaCodec.release()
            inputSurface.release()
            outputStream?.close()
        } catch (e: Exception) {
            e.printStackTrace()
        }
    }
}
```

### 6.3 人脸检测性能优化

1. **使用跟踪而非持续检测**
   - 对检测到的人脸进行跟踪
   - 仅在必要时进行完整的人脸检测

2. **降低检测频率**
   - 不必每一帧都进行人脸检测
   - 根据实际需求调整检测间隔

3. **使用ROI（感兴趣区域）**
   - 仅在图像的特定区域进行人脸检测
   - 减小搜索范围

4. **使用多线程优化**
   - 在单独的线程中执行人脸检测
   - 避免阻塞UI线程

```kotlin
// 高效的人脸检测实现
class EfficientFaceDetector {
    private lateinit var faceDetector: FaceDetector
    private lateinit var faceTracker: FaceTracker
    private var detectionIntervalMs = 500 // 检测间隔（毫秒）
    private var lastDetectionTime = 0L
    
    fun init(context: Context) {
        faceDetector = FaceDetector()
        faceTracker = FaceTracker()
        faceDetector.init(context)
    }
    
    fun detectFacesSmart(frameData: ByteArray, width: Int, height: Int): List<Face> {
        val currentTime = System.currentTimeMillis()
        val trackedFaces = faceTracker.getTrackedFaces()
        
        // 如果跟踪的人脸不为空且未到检测间隔，使用跟踪结果
        if (trackedFaces.isNotEmpty() && currentTime - lastDetectionTime < detectionIntervalMs) {
            return trackedFaces
        }
        
        // 执行完整的人脸检测
        val detectedFaces = faceDetector.detectFacesFromFrame(frameData, width, height)
        
        // 更新跟踪器
        faceTracker.updateTrackedFaces(detectedFaces)
        
        // 更新上次检测时间
        lastDetectionTime = currentTime
        
        return detectedFaces
    }
    
    fun setDetectionInterval(intervalMs: Int) {
        detectionIntervalMs = intervalMs
    }
    
    fun release() {
        faceDetector.release()
    }
}
```

## 7. 错误处理与恢复

图像/视频处理模块包含全面的错误处理机制，以应对各种可能的异常情况。以下是一些常见错误及其处理方法：

### 7.1 摄像头相关错误

- **摄像头不可用**
  - 检查设备是否有摄像头
  - 提示用户授予摄像头权限

- **摄像头参数设置失败**
  - 尝试使用备选参数
  - 降级使用较低的分辨率

```kotlin
// 摄像头错误处理示例
fun handleCameraError(e: Exception) {
    when (e) {
        is CameraAccessException -> {
            // 摄像头访问权限被拒绝
            Log.e("MediaProcessing", "Camera access denied: ${e.message}")
            // 提示用户授予权限
        }
        is RuntimeException -> {
            // 摄像头初始化失败
            Log.e("MediaProcessing", "Failed to initialize camera: ${e.message}")
            // 尝试使用备用摄像头或参数
        }
        else -> {
            // 其他摄像头错误
            Log.e("MediaProcessing", "Camera error: ${e.message}")
        }
    }
}
```

### 7.2 图像处理相关错误

- **图像加载失败**
  - 检查文件路径或资源ID是否正确
  - 处理文件格式不支持的情况

- **图像处理内存不足**
  - 适当降低图像分辨率
  - 及时回收不再使用的Bitmap

```kotlin
// 图像处理错误处理示例
fun handleImageProcessingError(e: Exception) {
    when (e) {
        is OutOfMemoryError -> {
            // 内存不足错误
            Log.e("MediaProcessing", "Out of memory during image processing")
            // 尝试降低图像分辨率
        }
        is IOException -> {
            // 文件读写错误
            Log.e("MediaProcessing", "IO error during image processing: ${e.message}")
            // 检查文件路径和权限
        }
        else -> {
            // 其他图像处理错误
            Log.e("MediaProcessing", "Image processing error: ${e.message}")
        }
    }
}
```

### 7.3 视频录制相关错误

- **录制初始化失败**
  - 检查存储权限
  - 确认输出路径有效

- **录制过程中断**
  - 保存已录制的部分
  - 提供错误提示

```kotlin
// 视频录制错误处理示例
fun handleVideoRecordingError(e: Exception) {
    when (e) {
        is IllegalStateException -> {
            // 录制器状态错误
            Log.e("MediaProcessing", "Video recorder state error: ${e.message}")
            // 重置录制器状态
        }
        is IOException -> {
            // 文件读写错误
            Log.e("MediaProcessing", "IO error during video recording: ${e.message}")
            // 检查存储权限和可用空间
        }
        else -> {
            // 其他视频录制错误
            Log.e("MediaProcessing", "Video recording error: ${e.message}")
        }
    }
}
```

### 7.4 人脸检测相关错误

- **检测模型加载失败**
  - 验证模型文件是否存在
  - 检查模型文件完整性

- **检测结果不准确**
  - 调整检测阈值
  - 提供备选检测策略

```kotlin
// 人脸检测错误处理示例
fun handleFaceDetectionError(e: Exception) {
    when (e) {
        is ModelLoadException -> {
            // 模型加载失败
            Log.e("MediaProcessing", "Failed to load face detection model: ${e.message}")
            // 检查模型文件
        }
        else -> {
            // 其他人脸检测错误
            Log.e("MediaProcessing", "Face detection error: ${e.message}")
        }
    }
}
```

## 8. 代码示例

### 8.1 实时人脸检测与虚拟形象叠加示例

```kotlin
class FaceAvatarActivity : AppCompatActivity(), CameraController.CameraCallback {
    private lateinit var cameraController: CameraController
    private lateinit var faceDetector: FaceDetector
    private lateinit var avatarRenderer: AvatarRenderer
    private lateinit var glSurfaceView: GLSurfaceView
    private lateinit var renderer: FaceAvatarRenderer
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_face_avatar)
        
        glSurfaceView = findViewById(R.id.gl_surface_view)
        
        // 配置OpenGL ES
        glSurfaceView.setEGLContextClientVersion(2)
        renderer = FaceAvatarRenderer(this)
        glSurfaceView.setRenderer(renderer)
        glSurfaceView.renderMode = GLSurfaceView.RENDERMODE_CONTINUOUSLY
        
        // 初始化摄像头
        cameraController = CameraController()
        cameraController.init(Camera.CameraInfo.CAMERA_FACING_FRONT, null, this)
        
        // 初始化人脸检测器
        faceDetector = FaceDetector()
        faceDetector.init(this)
        
        // 初始化虚拟形象渲染器
        avatarRenderer = AvatarRenderer()
        avatarRenderer.init(this)
        avatarRenderer.setAvatarResource(R.drawable.avatar_face)
        
        // 开始摄像头预览
        cameraController.startPreview()
    }
    
    // 摄像头预览回调
    override fun onPreviewFrame(data: ByteArray, camera: Camera) {
        val params = camera.parameters
        val width = params.previewSize.width
        val height = params.previewSize.height
        
        // 检测人脸
        val faces = faceDetector.detectFacesFromFrame(data, width, height)
        
        // 将检测结果传递给渲染器
        renderer.updateFaceData(faces, data, width, height)
    }
    
    // 自定义OpenGL渲染器
    inner class FaceAvatarRenderer(private val context: Context) : GLSurfaceView.Renderer {
        private var faceData: List<Face>? = null
        private var frameData: ByteArray? = null
        private var frameWidth = 0
        private var frameHeight = 0
        private var cameraTextureId = -1
        private var cameraTexture: SurfaceTexture? = null
        
        // OpenGL ES回调方法
        override fun onSurfaceCreated(gl: GL10, config: EGLConfig) {
            // 初始化OpenGL
            GLES20.glClearColor(0.0f, 0.0f, 0.0f, 1.0f)
            
            // 创建摄像头纹理
            val textures = IntArray(1)
            GLES20.glGenTextures(1, textures, 0)
            cameraTextureId = textures[0]
            
            // 配置纹理
            GLES20.glBindTexture(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, cameraTextureId)
            GLES20.glTexParameteri(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, 
                                   GLES20.GL_TEXTURE_MIN_FILTER, GLES20.GL_LINEAR)
            GLES20.glTexParameteri(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, 
                                   GLES20.GL_TEXTURE_MAG_FILTER, GLES20.GL_LINEAR)
            
            // 创建SurfaceTexture
            cameraTexture = SurfaceTexture(cameraTextureId)
            cameraTexture?.setOnFrameAvailableListener { 
                glSurfaceView.requestRender()
            }
            
            // 将SurfaceTexture设置为摄像头预览目标
            cameraController.setPreviewTexture(cameraTexture)
        }
        
        override fun onSurfaceChanged(gl: GL10, width: Int, height: Int) {
            GLES20.glViewport(0, 0, width, height)
        }
        
        override fun onDrawFrame(gl: GL10) {
            // 清除屏幕
            GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT)
            
            // 更新纹理
            cameraTexture?.updateTexImage()
            
            // 获取纹理变换矩阵
            val transformMatrix = FloatArray(16)
            cameraTexture?.getTransformMatrix(transformMatrix)
            
            // 绘制摄像头预览
            drawCameraPreview(transformMatrix)
            
            // 如果检测到人脸，绘制虚拟形象
            val faces = faceData
            if (faces != null && faces.isNotEmpty()) {
                // 对每个人脸应用虚拟形象
                for (face in faces) {
                    drawAvatar(face, transformMatrix)
                }
            }
        }
        
        // 更新人脸数据
        @Synchronized
        fun updateFaceData(faces: List<Face>, data: ByteArray, width: Int, height: Int) {
            this.faceData = faces
            this.frameData = data
            this.frameWidth = width
            this.frameHeight = height
        }
        
        // 绘制摄像头预览
        private fun drawCameraPreview(transformMatrix: FloatArray) {
            // 实现摄像头预览绘制
            // ...
        }
        
        // 绘制虚拟形象
        private fun drawAvatar(face: Face, transformMatrix: FloatArray) {
            // 根据人脸位置计算虚拟形象的位置和大小
            val faceRect = face.faceRect
            
            // 绘制虚拟形象
            avatarRenderer.render(computeMvpMatrix(faceRect, transformMatrix))
        }
        
        // 计算MVP矩阵
        private fun computeMvpMatrix(faceRect: Rect, transformMatrix: FloatArray): FloatArray {
            // 实现MVP矩阵计算
            // ...
            return floatArrayOf()
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放资源
        cameraController.stopPreview()
        cameraController.release()
        faceDetector.release()
        avatarRenderer.release()
        renderer.cameraTexture?.release()
    }
}
```

### 8.2 视频特效应用示例

```kotlin
class VideoEffectActivity : AppCompatActivity() {
    private lateinit var videoPlayer: VideoPlayer
    private lateinit var effectRenderer: EffectRenderer
    private lateinit var glSurfaceView: GLSurfaceView
    private lateinit var videoPath: String
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_video_effect)
        
        glSurfaceView = findViewById(R.id.gl_surface_view)
        val playButton = findViewById<Button>(R.id.play_button)
        val effectSpinner = findViewById<Spinner>(R.id.effect_spinner)
        
        // 配置OpenGL ES
        glSurfaceView.setEGLContextClientVersion(2)
        
        // 初始化视频播放路径
        videoPath = getSampleVideoPath()
        
        // 初始化视频播放器
        videoPlayer = VideoPlayer()
        videoPlayer.init(videoPath)
        
        // 初始化特效渲染器
        effectRenderer = EffectRenderer()
        effectRenderer.init(this)
        
        // 设置渲染器
        val renderer = VideoEffectRenderer(videoPlayer, effectRenderer)
        glSurfaceView.setRenderer(renderer)
        
        // 设置播放按钮点击事件
        playButton.setOnClickListener {
            if (videoPlayer.isPlaying) {
                videoPlayer.pause()
                playButton.text = "播放"
            } else {
                videoPlayer.play()
                playButton.text = "暂停"
            }
        }
        
        // 设置特效选择器
        val effects = arrayOf("无特效", "模糊", "锐化", "边缘检测", "浮雕")
        val adapter = ArrayAdapter(this, android.R.layout.simple_spinner_item, effects)
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        effectSpinner.adapter = adapter
        
        effectSpinner.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {
            override fun onItemSelected(parent: AdapterView<*>, view: View?, position: Int, id: Long) {
                // 根据选择设置特效
                when (position) {
                    0 -> effectRenderer.setEffectType(MediaConstants.EffectType.NONE.ordinal)
                    1 -> effectRenderer.setEffectType(MediaConstants.EffectType.BLUR.ordinal)
                    2 -> effectRenderer.setEffectType(MediaConstants.EffectType.SHARPEN.ordinal)
                    3 -> effectRenderer.setEffectType(MediaConstants.EffectType.EDGE_DETECTION.ordinal)
                    4 -> effectRenderer.setEffectType(MediaConstants.EffectType.EMBOSS.ordinal)
                }
            }
            
            override fun onNothingSelected(parent: AdapterView<*>) {
                // 未选择任何特效
            }
        }
    }
    
    private fun getSampleVideoPath(): String {
        // 返回示例视频路径
        val directory = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MOVIES)
        return "$directory/sample_video.mp4"
    }
    
    // 自定义视频特效渲染器
    class VideoEffectRenderer(
        private val videoPlayer: VideoPlayer,
        private val effectRenderer: EffectRenderer
    ) : GLSurfaceView.Renderer {
        private var videoTextureId = -1
        private var surfaceTexture: SurfaceTexture? = null
        private var surface: Surface? = null
        
        override fun onSurfaceCreated(gl: GL10, config: EGLConfig) {
            // 初始化OpenGL
            GLES20.glClearColor(0.0f, 0.0f, 0.0f, 1.0f)
            
            // 创建视频纹理
            val textures = IntArray(1)
            GLES20.glGenTextures(1, textures, 0)
            videoTextureId = textures[0]
            
            // 配置纹理
            GLES20.glBindTexture(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, videoTextureId)
            GLES20.glTexParameteri(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, 
                                   GLES20.GL_TEXTURE_MIN_FILTER, GLES20.GL_LINEAR)
            GLES20.glTexParameteri(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, 
                                   GLES20.GL_TEXTURE_MAG_FILTER, GLES20.GL_LINEAR)
            
            // 创建SurfaceTexture和Surface
            surfaceTexture = SurfaceTexture(videoTextureId)
            surfaceTexture?.setOnFrameAvailableListener { 
                // 请求渲染下一帧
            }
            surface = Surface(surfaceTexture)
            
            // 设置视频播放器的输出表面
            videoPlayer.setSurface(surface)
        }
        
        override fun onSurfaceChanged(gl: GL10, width: Int, height: Int) {
            GLES20.glViewport(0, 0, width, height)
        }
        
        override fun onDrawFrame(gl: GL10) {
            // 清除屏幕
            GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT)
            
            // 更新纹理
            surfaceTexture?.updateTexImage()
            
            // 获取纹理变换矩阵
            val transformMatrix = FloatArray(16)
            surfaceTexture?.getTransformMatrix(transformMatrix)
            
            // 应用特效并渲染
            effectRenderer.applyEffect(videoTextureId, transformMatrix)
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放资源
        videoPlayer.stop()
        videoPlayer.release()
        effectRenderer.release()
        renderer.surfaceTexture?.release()
        renderer.surface?.release()
    }
}
```

## 9. 扩展与定制

图像/视频处理模块设计为高度可扩展的，允许开发者根据需求进行定制和扩展。以下是一些常见的扩展点：

### 9.1 添加新的滤镜和特效

可以通过继承现有的`ImageProcessor`和`EffectRenderer`类来添加新的滤镜和特效。

```kotlin
// 自定义滤镜示例
class CustomFilterProcessor : ImageProcessor {
    // 添加自定义滤镜
    fun applyCustomFilter(bitmap: Bitmap, intensity: Float): Bitmap {
        // 创建输出位图
        val outputBitmap = bitmap.copy(Bitmap.Config.ARGB_8888, true)
        
        // 获取位图的像素数组
        val width = bitmap.width
        val height = bitmap.height
        val pixels = IntArray(width * height)
        outputBitmap.getPixels(pixels, 0, width, 0, 0, width, height)
        
        // 应用自定义滤镜算法
        for (i in pixels.indices) {
            val pixel = pixels[i]
            
            // 获取RGBA通道值
            val a = (pixel shr 24) and 0xff
            var r = (pixel shr 16) and 0xff
            var g = (pixel shr 8) and 0xff
            var b = pixel and 0xff
            
            // 应用自定义效果
            // 例如：色调分离效果
            val levels = 4 // 色调分离级别
            val step = 256 / levels
            r = (r / step) * step
            g = (g / step) * step
            b = (b / step) * step
            
            // 混合原始颜色和效果颜色
            r = (r * intensity + (1 - intensity) * ((pixel shr 16) and 0xff)).toInt()
            g = (g * intensity + (1 - intensity) * ((pixel shr 8) and 0xff)).toInt()
            b = (b * intensity + (1 - intensity) * (pixel and 0xff)).toInt()
            
            // 重新组合像素值
            pixels[i] = (a shl 24) or (r shl 16) or (g shl 8) or b
        }
        
        // 将处理后的像素写回位图
        outputBitmap.setPixels(pixels, 0, width, 0, 0, width, height)
        
        return outputBitmap
    }
}
```

### 9.2 自定义虚拟形象

可以通过实现`AvatarRenderer`接口来创建自定义的虚拟形象渲染器。

```kotlin
// 自定义虚拟形象渲染器
class CustomAvatarRenderer : AvatarRenderer {
    private var customAvatarTextureId = -1
    private var shaderProgram = -1
    
    override fun init(context: Context) {
        super.init(context)
        
        // 加载自定义虚拟形象资源
        loadCustomAvatarResource(context, R.raw.custom_avatar)
        
        // 加载自定义着色器程序
        loadCustomShaderProgram(context)
    }
    
    private fun loadCustomAvatarResource(context: Context, resourceId: Int) {
        // 加载自定义虚拟形象资源
        // ...
    }
    
    private fun loadCustomShaderProgram(context: Context) {
        // 加载自定义着色器
        val vertexShaderCode = loadShaderCode(context, R.raw.custom_vertex_shader)
        val fragmentShaderCode = loadShaderCode(context, R.raw.custom_fragment_shader)
        
        // 创建着色器程序
        shaderProgram = GLES20.glCreateProgram()
        // ...
    }
    
    private fun loadShaderCode(context: Context, resourceId: Int): String {
        // 从资源文件加载着色器代码
        val inputStream = context.resources.openRawResource(resourceId)
        val reader = BufferedReader(InputStreamReader(inputStream))
        val stringBuilder = StringBuilder()
        
        var line: String?
        while (reader.readLine().also { line = it } != null) {
            stringBuilder.append(line).append("\n")
        }
        
        reader.close()
        inputStream.close()
        
        return stringBuilder.toString()
    }
    
    override fun render(mvpMatrix: FloatArray) {
        // 自定义渲染逻辑
        // ...
    }
}
```

### 9.3 集成第三方视觉处理库

可以集成第三方视觉处理库以增强图像/视频处理能力。

```kotlin
// 集成第三方视觉处理库示例
class ThirdPartyVisionProcessor {
    private lateinit var thirdPartyDetector: ThirdPartyFaceDetector
    
    fun init(context: Context) {
        // 初始化第三方检测器
        thirdPartyDetector = ThirdPartyFaceDetector(context)
    }
    
    fun detectFaces(image: Bitmap): List<Face> {
        // 使用第三方库检测人脸
        val thirdPartyFaces = thirdPartyDetector.detect(image)
        
        // 转换为应用内部的Face对象
        val faces = mutableListOf<Face>()
        
        for (thirdPartyFace in thirdPartyFaces) {
            val face = Face()
            
            // 转换人脸位置和属性
            val rect = Rect(
                thirdPartyFace.left, 
                thirdPartyFace.top, 
                thirdPartyFace.right, 
                thirdPartyFace.bottom
            )
            face.faceRect = rect
            face.confidence = thirdPartyFace.confidence
            
            faces.add(face)
        }
        
        return faces
    }
    
    fun release() {
        // 释放第三方库资源
        thirdPartyDetector.release()
    }
}
```

## 10. 总结

图像/视频处理模块是MnnTaoAvatar应用的核心组成部分，提供了全面的视觉内容处理能力。该模块通过精心设计的类层次结构和接口，实现了功能的高度模块化和可扩展性，能够满足虚拟形象应用在不同场景下的需求。

通过合理使用该模块提供的API，开发者可以轻松实现图像加载与处理、视频录制与播放、人脸检测与跟踪以及虚拟形象渲染等功能。同时，模块内置的性能优化机制和错误处理策略，确保了应用在各种设备上的稳定运行。

未来，该模块可以进一步扩展，集成更多先进的计算机视觉技术，如实时3D面部表情捕捉、手势识别等，为虚拟形象应用带来更丰富的交互体验。