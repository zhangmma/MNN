# 相机模块 (Camera Module)

## 1. 模块概述

相机模块是MnnTaoAvatar应用的核心组件之一，负责处理相机预览、图像捕获、视频录制以及与虚拟形象渲染的交互。该模块提供了完整的相机操作接口，支持多种相机模式和参数配置，以满足不同场景下的需求。

## 2. 目录结构

相机模块的代码主要位于`app/src/main/java/com/taobao/meta/avatar/camera/`目录下，其结构如下：

```
camera/
├── CameraController.kt         # 相机控制核心类
├── CameraConfig.kt             # 相机配置类
├── CameraUtils.kt              # 相机工具类
├── CameraPermissionManager.kt  # 相机权限管理类
├── CameraPreview.kt            # 相机预览视图
├── CameraState.kt              # 相机状态枚举
└── CameraEventListener.kt      # 相机事件监听器接口
```

## 3. 核心类与接口

### 3.1 CameraController

`CameraController`是相机模块的核心类，负责管理相机的初始化、预览、参数设置和资源释放等操作。

```kotlin
class CameraController(private val context: Context) {
    // 相机相关变量
    private var camera: Camera? = null
    private var cameraId: Int = Camera.CameraInfo.CAMERA_FACING_FRONT
    private var isPreviewing: Boolean = false
    private var cameraConfig: CameraConfig = CameraConfig()
    private val eventListeners: MutableList<CameraEventListener> = mutableListOf()
    
    // 初始化相机
    fun initCamera(surfaceTexture: SurfaceTexture): Boolean {
        try {
            // 打开相机
            camera = Camera.open(cameraId)
            
            // 配置相机参数
            configureCamera()
            
            // 设置预览表面
            camera?.setPreviewTexture(surfaceTexture)
            
            // 开始预览
            startPreview()
            
            notifyCameraOpened()
            return true
        } catch (e: Exception) {
            Log.e(TAG, "Failed to initialize camera", e)
            notifyCameraError(e)
            return false
        }
    }
    
    // 配置相机参数
    private fun configureCamera() {
        val parameters = camera?.parameters ?: return
        
        // 设置预览尺寸
        val optimalSize = getOptimalPreviewSize(cameraConfig.previewWidth, cameraConfig.previewHeight)
        parameters.setPreviewSize(optimalSize.width, optimalSize.height)
        
        // 设置图片尺寸
        val pictureSize = getOptimalPictureSize(cameraConfig.pictureWidth, cameraConfig.pictureHeight)
        parameters.setPictureSize(pictureSize.width, pictureSize.height)
        
        // 设置对焦模式
        if (cameraConfig.autoFocus) {
            if (parameters.supportedFocusModes.contains(Camera.Parameters.FOCUS_MODE_CONTINUOUS_PICTURE)) {
                parameters.focusMode = Camera.Parameters.FOCUS_MODE_CONTINUOUS_PICTURE
            } else {
                parameters.focusMode = Camera.Parameters.FOCUS_MODE_AUTO
            }
        }
        
        // 设置闪光灯模式
        parameters.flashMode = when (cameraConfig.flashMode) {
            FlashMode.ON -> Camera.Parameters.FLASH_MODE_ON
            FlashMode.OFF -> Camera.Parameters.FLASH_MODE_OFF
            FlashMode.AUTO -> Camera.Parameters.FLASH_MODE_AUTO
            else -> Camera.Parameters.FLASH_MODE_OFF
        }
        
        // 应用参数
        camera?.parameters = parameters
    }
    
    // 开始预览
    fun startPreview() {
        try {
            camera?.startPreview()
            isPreviewing = true
            notifyPreviewStarted()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to start preview", e)
            notifyCameraError(e)
        }
    }
    
    // 停止预览
    fun stopPreview() {
        try {
            camera?.stopPreview()
            isPreviewing = false
            notifyPreviewStopped()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to stop preview", e)
        }
    }
    
    // 切换相机
    fun switchCamera(): Boolean {
        stopPreview()
        releaseCamera()
        
        // 切换前后摄像头
        cameraId = if (cameraId == Camera.CameraInfo.CAMERA_FACING_FRONT) {
            Camera.CameraInfo.CAMERA_FACING_BACK
        } else {
            Camera.CameraInfo.CAMERA_FACING_FRONT
        }
        
        // 重新初始化相机
        return initCamera(currentSurfaceTexture)
    }
    
    // 释放相机资源
    fun releaseCamera() {
        try {
            camera?.stopPreview()
            camera?.release()
            camera = null
            isPreviewing = false
            notifyCameraClosed()
        } catch (e: Exception) {
            Log.e(TAG, "Failed to release camera", e)
        }
    }
    
    // 添加事件监听器
    fun addEventListener(listener: CameraEventListener) {
        if (!eventListeners.contains(listener)) {
            eventListeners.add(listener)
        }
    }
    
    // 移除事件监听器
    fun removeEventListener(listener: CameraEventListener) {
        eventListeners.remove(listener)
    }
    
    // 通知相机事件
    private fun notifyCameraOpened() {
        eventListeners.forEach { it.onCameraOpened() }
    }
    
    private fun notifyCameraClosed() {
        eventListeners.forEach { it.onCameraClosed() }
    }
    
    private fun notifyPreviewStarted() {
        eventListeners.forEach { it.onPreviewStarted() }
    }
    
    private fun notifyPreviewStopped() {
        eventListeners.forEach { it.onPreviewStopped() }
    }
    
    private fun notifyCameraError(error: Exception) {
        eventListeners.forEach { it.onCameraError(error) }
    }
    
    // 内部方法：获取最佳预览尺寸
    private fun getOptimalPreviewSize(targetWidth: Int, targetHeight: Int): Camera.Size {
        // 实现代码...
    }
    
    // 内部方法：获取最佳图片尺寸
    private fun getOptimalPictureSize(targetWidth: Int, targetHeight: Int): Camera.Size {
        // 实现代码...
    }
    
    companion object {
        private const val TAG = "CameraController"
    }
}
```

### 3.2 CameraConfig

`CameraConfig`类用于存储和管理相机的配置参数，包括预览尺寸、图片尺寸、对焦模式、闪光灯模式等。

```kotlin
class CameraConfig {
    // 预览尺寸
    var previewWidth: Int = 1280
    var previewHeight: Int = 720
    
    // 图片尺寸
    var pictureWidth: Int = 1920
    var pictureHeight: Int = 1080
    
    // 自动对焦
    var autoFocus: Boolean = true
    
    // 闪光灯模式
    var flashMode: FlashMode = FlashMode.OFF
    
    // 相机方向
    var cameraFacing: CameraFacing = CameraFacing.FRONT
    
    // 相机参数
    var cameraParameters: MutableMap<String, Any> = mutableMapOf()
    
    // 构建者模式
    class Builder {
        private val config = CameraConfig()
        
        fun setPreviewSize(width: Int, height: Int): Builder {
            config.previewWidth = width
            config.previewHeight = height
            return this
        }
        
        fun setPictureSize(width: Int, height: Int): Builder {
            config.pictureWidth = width
            config.pictureHeight = height
            return this
        }
        
        fun setAutoFocus(enabled: Boolean): Builder {
            config.autoFocus = enabled
            return this
        }
        
        fun setFlashMode(mode: FlashMode): Builder {
            config.flashMode = mode
            return this
        }
        
        fun setCameraFacing(facing: CameraFacing): Builder {
            config.cameraFacing = facing
            return this
        }
        
        fun setParameter(key: String, value: Any): Builder {
            config.cameraParameters[key] = value
            return this
        }
        
        fun build(): CameraConfig {
            return config
        }
    }
}

// 闪光灯模式枚举
enum class FlashMode {
    ON,
    OFF,
    AUTO,
    TORCH
}

// 相机方向枚举
enum class CameraFacing {
    FRONT,
    BACK
}
```

### 3.3 CameraPreview

`CameraPreview`类是一个自定义视图，用于显示相机预览画面。

```kotlin
class CameraPreview(context: Context, attrs: AttributeSet? = null) : SurfaceView(context, attrs), SurfaceHolder.Callback {
    private val surfaceHolder: SurfaceHolder = holder
    private var cameraController: CameraController? = null
    private var isSurfaceCreated: Boolean = false
    
    init {
        // 设置SurfaceHolder的回调
        surfaceHolder.addCallback(this)
        
        // 保持屏幕常亮
        keepScreenOn = true
        
        // 设置透明背景（如果需要）
        setZOrderOnTop(false)
        surfaceHolder.setFormat(PixelFormat.TRANSPARENT)
    }
    
    // 设置相机控制器
    fun setCameraController(controller: CameraController) {
        this.cameraController = controller
        
        // 如果Surface已经创建，立即初始化相机
        if (isSurfaceCreated) {
            controller.initCamera(surfaceHolder.surface)
        }
    }
    
    // SurfaceHolder回调方法
    override fun surfaceCreated(holder: SurfaceHolder) {
        isSurfaceCreated = true
        
        // 初始化相机
        cameraController?.initCamera(holder.surface)
    }
    
    override fun surfaceChanged(holder: SurfaceHolder, format: Int, width: Int, height: Int) {
        // 处理Surface变化
        if (isSurfaceCreated) {
            // 先停止预览
            cameraController?.stopPreview()
            
            // 重新开始预览
            cameraController?.startPreview()
        }
    }
    
    override fun surfaceDestroyed(holder: SurfaceHolder) {
        isSurfaceCreated = false
        
        // 释放相机资源
        cameraController?.stopPreview()
    }
    
    // 调整预览尺寸以适应视图大小
    override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
        val width = MeasureSpec.getSize(widthMeasureSpec)
        val height = MeasureSpec.getSize(heightMeasureSpec)
        
        // 计算最佳宽高比
        val aspectRatio = 4f / 3f // 默认4:3
        
        // 根据宽高比调整视图尺寸
        if (width < height * aspectRatio) {
            setMeasuredDimension(width, (width / aspectRatio).toInt())
        } else {
            setMeasuredDimension((height * aspectRatio).toInt(), height)
        }
    }
}
```

### 3.4 CameraPermissionManager

`CameraPermissionManager`类用于管理相机权限的请求和检查。

```kotlin
class CameraPermissionManager(private val activity: Activity) {
    companion object {
        private const val REQUEST_CAMERA_PERMISSION = 1001
    }
    
    // 检查相机权限是否已授予
    fun hasCameraPermission(): Boolean {
        return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            activity.checkSelfPermission(Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED
        } else {
            true // Android M以下版本默认授予权限
        }
    }
    
    // 请求相机权限
    fun requestCameraPermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            activity.requestPermissions(
                arrayOf(Manifest.permission.CAMERA),
                REQUEST_CAMERA_PERMISSION
            )
        }
    }
    
    // 检查权限请求结果
    fun onRequestPermissionsResult(requestCode: Int, permissions: Array<String>, grantResults: IntArray): Boolean {
        if (requestCode == REQUEST_CAMERA_PERMISSION) {
            return grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED
        }
        return false
    }
    
    // 显示权限解释对话框
    fun showPermissionExplanationDialog() {
        AlertDialog.Builder(activity)
            .setTitle(R.string.permission_title)
            .setMessage(R.string.permission_message)
            .setPositiveButton(R.string.permission_ok) {
                dialog, which -> requestCameraPermission()
            }
            .setNegativeButton(R.string.permission_cancel) {
                dialog, which -> dialog.dismiss()
            }
            .show()
    }
    
    // 显示权限设置引导对话框
    fun showPermissionSettingsDialog() {
        AlertDialog.Builder(activity)
            .setTitle(R.string.permission_title)
            .setMessage(R.string.permission_denied_message)
            .setPositiveButton(R.string.settings) {
                dialog, which -> openAppSettings()
            }
            .setNegativeButton(R.string.cancel) {
                dialog, which -> dialog.dismiss()
            }
            .show()
    }
    
    // 打开应用设置页面
    private fun openAppSettings() {
        val intent = Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS)
        val uri = Uri.fromParts("package", activity.packageName, null)
        intent.data = uri
        activity.startActivity(intent)
    }
}
```

### 3.5 CameraEventListener

`CameraEventListener`接口定义了相机事件的回调方法，用于通知相机状态的变化。

```kotlin
interface CameraEventListener {
    // 相机打开事件
    fun onCameraOpened()
    
    // 相机关闭事件
    fun onCameraClosed()
    
    // 预览开始事件
    fun onPreviewStarted()
    
    // 预览停止事件
    fun onPreviewStopped()
    
    // 相机错误事件
    fun onCameraError(error: Exception)
    
    // 相机参数变化事件
    fun onCameraParametersChanged(parameters: Camera.Parameters)
}
```

### 3.6 CameraUtils

`CameraUtils`类提供了一些与相机相关的工具方法。

```kotlin
object CameraUtils {
    // 获取相机实例
    fun getCamera(cameraId: Int): Camera? {
        try {
            return Camera.open(cameraId)
        } catch (e: Exception) {
            Log.e("CameraUtils", "Failed to open camera $cameraId", e)
            return null
        }
    }
    
    // 获取相机信息
    fun getCameraInfo(cameraId: Int): Camera.CameraInfo? {
        val info = Camera.CameraInfo()
        try {
            Camera.getCameraInfo(cameraId, info)
            return info
        } catch (e: Exception) {
            Log.e("CameraUtils", "Failed to get camera info for $cameraId", e)
            return null
        }
    }
    
    // 检查是否有前置摄像头
    fun hasFrontCamera(): Boolean {
        return getCameraId(Camera.CameraInfo.CAMERA_FACING_FRONT) != -1
    }
    
    // 检查是否有后置摄像头
    fun hasBackCamera(): Boolean {
        return getCameraId(Camera.CameraInfo.CAMERA_FACING_BACK) != -1
    }
    
    // 获取指定方向的相机ID
    private fun getCameraId(facing: Int): Int {
        val cameraCount = Camera.getNumberOfCameras()
        val info = Camera.CameraInfo()
        
        for (i in 0 until cameraCount) {
            Camera.getCameraInfo(i, info)
            if (info.facing == facing) {
                return i
            }
        }
        
        return -1
    }
    
    // 计算相机预览方向
    fun calculatePreviewOrientation(activity: Activity, cameraId: Int): Int {
        val info = Camera.CameraInfo()
        Camera.getCameraInfo(cameraId, info)
        
        val rotation = activity.windowManager.defaultDisplay.rotation
        var degrees = 0
        
        when (rotation) {
            Surface.ROTATION_0 -> degrees = 0
            Surface.ROTATION_90 -> degrees = 90
            Surface.ROTATION_180 -> degrees = 180
            Surface.ROTATION_270 -> degrees = 270
        }
        
        var result: Int
        if (info.facing == Camera.CameraInfo.CAMERA_FACING_FRONT) {
            result = (info.orientation + degrees) % 360
            result = (360 - result) % 360 // 前置摄像头需要镜像
        } else {
            result = (info.orientation - degrees + 360) % 360
        }
        
        return result
    }
    
    // 获取支持的预览尺寸
    fun getSupportedPreviewSizes(camera: Camera): List<Camera.Size> {
        return camera.parameters.supportedPreviewSizes
    }
    
    // 获取支持的图片尺寸
    fun getSupportedPictureSizes(camera: Camera): List<Camera.Size> {
        return camera.parameters.supportedPictureSizes
    }
    
    // 选择最佳预览尺寸
    fun chooseOptimalSize(sizes: List<Camera.Size>, targetWidth: Int, targetHeight: Int): Camera.Size {
        // 实现代码...
    }
}
```

## 4. 工作流程

### 4.1 相机初始化与预览流程

相机模块的初始化与预览流程如下：

1. 检查并请求相机权限
2. 创建CameraController实例
3. 配置相机参数
4. 创建CameraPreview视图
5. 将CameraController与CameraPreview关联
6. 启动相机预览

```kotlin
// 相机初始化与预览示例
private fun initCamera() {
    // 1. 检查相机权限
    if (!cameraPermissionManager.hasCameraPermission()) {
        cameraPermissionManager.requestCameraPermission()
        return
    }
    
    // 2. 创建相机控制器
    cameraController = CameraController(this)
    
    // 3. 配置相机参数
    val cameraConfig = CameraConfig.Builder()
        .setPreviewSize(1280, 720)
        .setPictureSize(1920, 1080)
        .setAutoFocus(true)
        .setFlashMode(FlashMode.OFF)
        .setCameraFacing(CameraFacing.FRONT)
        .build()
    
    // 4. 设置相机配置
    cameraController.setConfig(cameraConfig)
    
    // 5. 添加相机事件监听器
    cameraController.addEventListener(cameraEventListener)
    
    // 6. 获取相机预览视图
    cameraPreview = findViewById(R.id.camera_preview)
    
    // 7. 关联相机控制器与预览视图
    cameraPreview.setCameraController(cameraController)
    
    // 8. 启动预览（在Surface创建后自动开始）
}
```

### 4.2 相机操作流程

相机模块支持多种操作，包括切换相机、拍照、录制视频等。以下是这些操作的基本流程：

#### 4.2.1 切换相机

1. 停止当前相机预览
2. 释放当前相机资源
3. 切换相机ID（前置/后置）
4. 重新初始化相机
5. 重新启动预览

```kotlin
// 切换相机示例
private fun switchCamera() {
    if (cameraController != null) {
        cameraController.switchCamera()
    }
}
```

#### 4.2.2 拍照

1. 检查相机是否处于预览状态
2. 设置拍照回调
3. 调用相机的takePicture方法
4. 在回调中处理拍摄的照片

```kotlin
// 拍照示例
private fun takePicture() {
    if (cameraController != null && cameraController.isPreviewing) {
        cameraController.takePicture(object : Camera.PictureCallback {
            override fun onPictureTaken(data: ByteArray?, camera: Camera?) {
                // 处理拍摄的照片数据
                if (data != null) {
                    // 将字节数组转换为Bitmap
                    val bitmap = BitmapFactory.decodeByteArray(data, 0, data.size)
                    
                    // 保存照片
                    saveImage(bitmap)
                    
                    // 重新开始预览
                    camera?.startPreview()
                }
            }
        })
    }
}
```

#### 4.2.3 录制视频

1. 检查相机是否处于预览状态
2. 准备视频录制参数
3. 开始录制视频
4. 停止录制视频
5. 处理录制的视频文件

```kotlin
// 视频录制示例
private fun startRecording() {
    if (cameraController != null && cameraController.isPreviewing) {
        // 准备视频录制参数
        val videoFile = File(getOutputMediaFile(MEDIA_TYPE_VIDEO))
        
        // 开始录制视频
        cameraController.startRecording(videoFile, object : VideoRecordCallback {
            override fun onRecordingStarted() {
                // 录制开始回调
                runOnUiThread {
                    recordingIndicator.visibility = View.VISIBLE
                }
            }
            
            override fun onRecordingStopped(videoFile: File) {
                // 录制停止回调
                runOnUiThread {
                    recordingIndicator.visibility = View.GONE
                    
                    // 处理录制的视频文件
                    processVideo(videoFile)
                }
            }
            
            override fun onRecordingError(error: Exception) {
                // 录制错误回调
                runOnUiThread {
                    recordingIndicator.visibility = View.GONE
                    Toast.makeText(this@MainActivity, "录制失败: ${error.message}", Toast.LENGTH_SHORT).show()
                }
            }
        })
    }
}

private fun stopRecording() {
    if (cameraController != null) {
        cameraController.stopRecording()
    }
}
```

## 5. 相机与虚拟形象渲染的集成

相机模块与虚拟形象渲染模块紧密集成，为虚拟形象提供实时的视频流数据。以下是集成的主要步骤：

1. 创建一个`SurfaceTexture`用于接收相机预览数据
2. 将`SurfaceTexture`传递给`AvatarRenderer`进行渲染
3. 在每一帧渲染完成后更新`SurfaceTexture`

```kotlin
// 相机与虚拟形象渲染集成示例
private fun initCameraAndAvatar() {
    // 1. 初始化相机控制器
    cameraController = CameraController(this)
    
    // 2. 创建SurfaceTexture用于接收相机预览数据
    val surfaceTexture = SurfaceTexture(0)
    surfaceTexture.setOnFrameAvailableListener {
        // 当有新的帧可用时，触发渲染
        avatarRenderer.requestRender()
    }
    
    // 3. 初始化虚拟形象渲染器
    avatarRenderer = AvatarRenderer(this)
    
    // 4. 设置相机预览数据到渲染器
    avatarRenderer.setCameraTexture(surfaceTexture)
    
    // 5. 初始化相机，使用创建的SurfaceTexture
    cameraController.initCamera(surfaceTexture)
    
    // 6. 启动渲染
    avatarRenderer.startRendering()
}
```

## 6. 性能优化

相机模块的性能优化主要包括以下几个方面：

1. **选择合适的预览尺寸**：根据设备性能和应用需求，选择合适的相机预览尺寸
2. **使用硬件加速**：启用硬件加速以提高相机预览和图像处理性能
3. **释放闲置资源**：在不需要使用相机时及时释放相机资源
4. **异步处理**：对于耗时的操作（如保存图片、处理视频），使用异步线程处理
5. **优化渲染**：使用OpenGL ES进行相机预览和虚拟形象的渲染

```kotlin
// 性能优化示例
private fun optimizeCameraPerformance() {
    // 1. 根据设备性能选择合适的预览尺寸
    val maxPreviewSize = getMaxSupportedPreviewSize()
    val optimalSize = calculateOptimalPreviewSize(maxPreviewSize)
    
    // 2. 配置相机参数
    val cameraConfig = CameraConfig.Builder()
        .setPreviewSize(optimalSize.width, optimalSize.height)
        .build()
    
    // 3. 设置硬件加速
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {
        cameraPreview.setLayerType(View.LAYER_TYPE_HARDWARE, null)
    }
    
    // 4. 使用异步处理保存图片
    fun saveImageAsync(bitmap: Bitmap) {
        Thread {
            try {
                // 保存图片的代码
                saveBitmapToFile(bitmap)
                
                // 在UI线程显示结果
                runOnUiThread {
                    Toast.makeText(this, "图片保存成功", Toast.LENGTH_SHORT).show()
                }
            } catch (e: Exception) {
                Log.e(TAG, "Failed to save image", e)
                runOnUiThread {
                    Toast.makeText(this, "图片保存失败", Toast.LENGTH_SHORT).show()
                }
            }
        }.start()
    }
}
```

## 7. 错误处理与恢复

相机模块包含完善的错误处理与恢复机制，以应对各种可能出现的问题：

1. **权限错误**：处理相机权限被拒绝的情况
2. **相机不可用**：处理相机被其他应用占用的情况
3. **参数设置失败**：处理相机参数设置失败的情况
4. **预览启动失败**：处理相机预览启动失败的情况
5. **资源释放异常**：确保相机资源能够被正确释放

```kotlin
// 错误处理示例
private val cameraEventListener = object : CameraEventListener {
    override fun onCameraOpened() {
        Log.d(TAG, "相机已打开")
    }
    
    override fun onCameraClosed() {
        Log.d(TAG, "相机已关闭")
    }
    
    override fun onPreviewStarted() {
        Log.d(TAG, "预览已开始")
    }
    
    override fun onPreviewStopped() {
        Log.d(TAG, "预览已停止")
    }
    
    override fun onCameraError(error: Exception) {
        Log.e(TAG, "相机错误: ${error.message}", error)
        
        // 在UI线程显示错误消息
        runOnUiThread {
            when (error) {
                is CameraAccessException -> {
                    Toast.makeText(this@MainActivity, "无法访问相机，请检查权限", Toast.LENGTH_SHORT).show()
                    // 引导用户去设置页面
                    showPermissionSettingsDialog()
                }
                is RuntimeException -> {
                    if (error.message?.contains("Camera is being used by another process") == true) {
                        Toast.makeText(this@MainActivity, "相机正在被其他应用使用，请稍后再试", Toast.LENGTH_SHORT).show()
                        // 尝试重新获取相机
                        scheduleCameraRetry()
                    } else {
                        Toast.makeText(this@MainActivity, "相机初始化失败: ${error.message}", Toast.LENGTH_SHORT).show()
                    }
                }
                else -> {
                    Toast.makeText(this@MainActivity, "相机错误: ${error.message}", Toast.LENGTH_SHORT).show()
                }
            }
        }
    }
    
    override fun onCameraParametersChanged(parameters: Camera.Parameters) {
        Log.d(TAG, "相机参数已更新")
    }
}

// 定时重试获取相机
private fun scheduleCameraRetry() {
    val handler = Handler(Looper.getMainLooper())
    handler.postDelayed({
        if (!isFinishing) {
            // 尝试重新初始化相机
            initCamera()
        }
    }, 2000) // 2秒后重试
}
```

## 8. 代码示例

### 8.1 基本相机预览示例

以下是一个基本的相机预览实现示例：

```kotlin
class CameraPreviewActivity : AppCompatActivity() {
    private lateinit var cameraPermissionManager: CameraPermissionManager
    private lateinit var cameraController: CameraController
    private lateinit var cameraPreview: CameraPreview
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_camera_preview)
        
        // 初始化相机权限管理器
        cameraPermissionManager = CameraPermissionManager(this)
        
        // 初始化相机预览视图
        cameraPreview = findViewById(R.id.camera_preview)
        
        // 初始化相机
        initCamera()
        
        // 设置切换相机按钮
        btn_switch_camera.setOnClickListener {
            switchCamera()
        }
    }
    
    private fun initCamera() {
        // 检查相机权限
        if (!cameraPermissionManager.hasCameraPermission()) {
            cameraPermissionManager.requestCameraPermission()
            return
        }
        
        // 创建相机控制器
        cameraController = CameraController(this)
        
        // 配置相机参数
        val config = CameraConfig.Builder()
            .setPreviewSize(1280, 720)
            .setAutoFocus(true)
            .build()
        cameraController.setConfig(config)
        
        // 添加相机事件监听器
        cameraController.addEventListener(object : CameraEventListener {
            override fun onCameraOpened() {
                Log.d("CameraPreview", "相机已打开")
            }
            
            override fun onCameraClosed() {
                Log.d("CameraPreview", "相机已关闭")
            }
            
            override fun onPreviewStarted() {
                Log.d("CameraPreview", "预览已开始")
            }
            
            override fun onPreviewStopped() {
                Log.d("CameraPreview", "预览已停止")
            }
            
            override fun onCameraError(error: Exception) {
                Log.e("CameraPreview", "相机错误: ${error.message}", error)
                Toast.makeText(this@CameraPreviewActivity, "相机错误: ${error.message}", Toast.LENGTH_SHORT).show()
            }
            
            override fun onCameraParametersChanged(parameters: Camera.Parameters) {
                Log.d("CameraPreview", "相机参数已更新")
            }
        })
        
        // 关联相机控制器与预览视图
        cameraPreview.setCameraController(cameraController)
    }
    
    private fun switchCamera() {
        if (this::cameraController.isInitialized) {
            cameraController.switchCamera()
        }
    }
    
    override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<out String>, grantResults: IntArray) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        
        if (cameraPermissionManager.onRequestPermissionsResult(requestCode, permissions, grantResults)) {
            // 相机权限已授予，初始化相机
            initCamera()
        } else {
            // 相机权限被拒绝
            if (shouldShowRequestPermissionRationale(Manifest.permission.CAMERA)) {
                // 显示权限解释
                cameraPermissionManager.showPermissionExplanationDialog()
            } else {
                // 引导用户去设置页面
                cameraPermissionManager.showPermissionSettingsDialog()
            }
        }
    }
    
    override fun onPause() {
        super.onPause()
        
        // 停止预览并释放相机资源
        if (this::cameraController.isInitialized) {
            cameraController.stopPreview()
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放相机资源
        if (this::cameraController.isInitialized) {
            cameraController.releaseCamera()
        }
    }
}
```

### 8.2 相机与虚拟形象渲染集成示例

以下是相机与虚拟形象渲染集成的实现示例：

```kotlin
class AvatarCameraActivity : AppCompatActivity() {
    private lateinit var cameraPermissionManager: CameraPermissionManager
    private lateinit var cameraController: CameraController
    private lateinit var avatarRenderer: AvatarRenderer
    private var surfaceTexture: SurfaceTexture? = null
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_avatar_camera)
        
        // 初始化相机权限管理器
        cameraPermissionManager = CameraPermissionManager(this)
        
        // 初始化虚拟形象渲染器
        avatarRenderer = AvatarRenderer(this)
        
        // 初始化相机和虚拟形象
        initCameraAndAvatar()
        
        // 设置控制按钮
        btn_take_picture.setOnClickListener {
            takePicture()
        }
        
        btn_start_recording.setOnClickListener {
            startRecording()
        }
        
        btn_stop_recording.setOnClickListener {
            stopRecording()
        }
    }
    
    private fun initCameraAndAvatar() {
        // 检查相机权限
        if (!cameraPermissionManager.hasCameraPermission()) {
            cameraPermissionManager.requestCameraPermission()
            return
        }
        
        // 创建SurfaceTexture
        surfaceTexture = SurfaceTexture(0)
        surfaceTexture?.setOnFrameAvailableListener {
            // 当有新的帧可用时，触发渲染
            avatarRenderer.requestRender()
        }
        
        // 设置渲染器的SurfaceTexture
        avatarRenderer.setCameraTexture(surfaceTexture!!)
        
        // 创建相机控制器
        cameraController = CameraController(this)
        
        // 配置相机参数
        val config = CameraConfig.Builder()
            .setPreviewSize(1280, 720)
            .setAutoFocus(true)
            .setCameraFacing(CameraFacing.FRONT)
            .build()
        cameraController.setConfig(config)
        
        // 添加相机事件监听器
        cameraController.addEventListener(object : CameraEventListener {
            override fun onCameraOpened() {
                Log.d("AvatarCamera", "相机已打开")
            }
            
            override fun onCameraClosed() {
                Log.d("AvatarCamera", "相机已关闭")
            }
            
            override fun onPreviewStarted() {
                Log.d("AvatarCamera", "预览已开始")
                // 开始渲染
                avatarRenderer.startRendering()
            }
            
            override fun onPreviewStopped() {
                Log.d("AvatarCamera", "预览已停止")
                // 停止渲染
                avatarRenderer.stopRendering()
            }
            
            override fun onCameraError(error: Exception) {
                Log.e("AvatarCamera", "相机错误: ${error.message}", error)
                Toast.makeText(this@AvatarCameraActivity, "相机错误: ${error.message}", Toast.LENGTH_SHORT).show()
            }
            
            override fun onCameraParametersChanged(parameters: Camera.Parameters) {
                Log.d("AvatarCamera", "相机参数已更新")
            }
        })
        
        // 初始化相机
        cameraController.initCamera(surfaceTexture!!)
    }
    
    private fun takePicture() {
        if (this::cameraController.isInitialized && cameraController.isPreviewing) {
            // 捕获渲染后的帧
            avatarRenderer.captureFrame(object : FrameCaptureCallback {
                override fun onFrameCaptured(bitmap: Bitmap) {
                    // 保存捕获的帧
                    saveCapturedFrame(bitmap)
                }
            })
        }
    }
    
    private fun startRecording() {
        if (this::cameraController.isInitialized && cameraController.isPreviewing) {
            // 开始录制视频
            val videoFile = File(getOutputMediaFile(MEDIA_TYPE_VIDEO))
            avatarRenderer.startRecording(videoFile, object : VideoRecordCallback {
                override fun onRecordingStarted() {
                    runOnUiThread {
                        btn_start_recording.isEnabled = false
                        btn_stop_recording.isEnabled = true
                        Toast.makeText(this@AvatarCameraActivity, "开始录制", Toast.LENGTH_SHORT).show()
                    }
                }
                
                override fun onRecordingStopped(videoFile: File) {
                    runOnUiThread {
                        btn_start_recording.isEnabled = true
                        btn_stop_recording.isEnabled = false
                        Toast.makeText(this@AvatarCameraActivity, "录制已停止: ${videoFile.absolutePath}", Toast.LENGTH_SHORT).show()
                    }
                }
                
                override fun onRecordingError(error: Exception) {
                    runOnUiThread {
                        btn_start_recording.isEnabled = true
                        btn_stop_recording.isEnabled = false
                        Toast.makeText(this@AvatarCameraActivity, "录制失败: ${error.message}", Toast.LENGTH_SHORT).show()
                    }
                }
            })
        }
    }
    
    private fun stopRecording() {
        if (this::avatarRenderer.isInitialized) {
            avatarRenderer.stopRecording()
        }
    }
    
    private fun saveCapturedFrame(bitmap: Bitmap) {
        Thread {
            try {
                val imageFile = getOutputMediaFile(MEDIA_TYPE_IMAGE)
                val outStream = FileOutputStream(imageFile)
                bitmap.compress(Bitmap.CompressFormat.JPEG, 90, outStream)
                outStream.flush()
                outStream.close()
                
                runOnUiThread {
                    Toast.makeText(this@AvatarCameraActivity, "图片已保存: ${imageFile.absolutePath}", Toast.LENGTH_SHORT).show()
                }
            } catch (e: Exception) {
                Log.e("AvatarCamera", "保存图片失败", e)
                runOnUiThread {
                    Toast.makeText(this@AvatarCameraActivity, "保存图片失败", Toast.LENGTH_SHORT).show()
                }
            }
        }.start()
    }
    
    private fun getOutputMediaFile(type: Int): File {
        // 实现获取输出媒体文件的逻辑
        // ...
    }
    
    override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<out String>, grantResults: IntArray) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        
        if (cameraPermissionManager.onRequestPermissionsResult(requestCode, permissions, grantResults)) {
            // 相机权限已授予，初始化相机和虚拟形象
            initCameraAndAvatar()
        } else {
            // 处理权限被拒绝的情况
            // ...
        }
    }
    
    override fun onPause() {
        super.onPause()
        
        // 停止录制和预览
        if (this::avatarRenderer.isInitialized) {
            avatarRenderer.stopRecording()
        }
        
        if (this::cameraController.isInitialized) {
            cameraController.stopPreview()
        }
    }
    
    override fun onDestroy() {
        super.onDestroy()
        
        // 释放资源
        if (this::avatarRenderer.isInitialized) {
            avatarRenderer.release()
        }
        
        if (this::cameraController.isInitialized) {
            cameraController.releaseCamera()
        }
        
        surfaceTexture?.release()
        surfaceTexture = null
    }
}
```

## 9. 扩展与定制

相机模块支持多种扩展和定制方式，以满足不同场景下的需求：

1. **自定义相机参数**：根据需求设置不同的相机参数
2. **自定义相机预览视图**：实现自定义的相机预览界面
3. **添加特效滤镜**：在相机预览和图像处理过程中添加特效滤镜
4. **集成第三方相机库**：可以集成第三方相机库以获取更多功能

```kotlin
// 自定义相机参数示例
fun customizeCameraParameters() {
    val config = CameraConfig.Builder()
        // 设置基本参数
        .setPreviewSize(1280, 720)
        .setPictureSize(1920, 1080)
        .setAutoFocus(true)
        
        // 添加自定义参数
        .setParameter("iso", 400)
        .setParameter("exposure_compensation", 0)
        .setParameter("white_balance", "auto")
        .setParameter("scene_mode", "portrait")
        .build()
    
    cameraController.setConfig(config)
}

// 自定义相机预览视图示例
class CustomCameraPreview(context: Context, attrs: AttributeSet? = null) : CameraPreview(context, attrs) {
    // 重写绘制方法以添加自定义UI元素
    override fun onDraw(canvas: Canvas?) {
        super.onDraw(canvas)
        
        // 绘制自定义UI元素，如焦点框、网格线等
        drawFocusIndicator(canvas)
        drawGridLines(canvas)
        drawCaptureButton(canvas)
    }
    
    private fun drawFocusIndicator(canvas: Canvas?) {
        // 实现绘制焦点指示器的逻辑
        // ...
    }
    
    private fun drawGridLines(canvas: Canvas?) {
        // 实现绘制网格线的逻辑
        // ...
    }
    
    private fun drawCaptureButton(canvas: Canvas?) {
        // 实现绘制捕获按钮的逻辑
        // ...
    }
}

// 添加特效滤镜示例
fun applyCameraFilter(filter: CameraFilter) {
    avatarRenderer.setCameraFilter(filter)
}

// 支持的滤镜类型
interface CameraFilter {
    fun apply(bitmap: Bitmap): Bitmap
}

// 灰度滤镜实现
class GrayscaleFilter : CameraFilter {
    override fun apply(bitmap: Bitmap): Bitmap {
        val width = bitmap.width
        val height = bitmap.height
        
        val result = Bitmap.createBitmap(width, height, bitmap.config)
        val pixels = IntArray(width * height)
        bitmap.getPixels(pixels, 0, width, 0, 0, width, height)
        
        for (i in pixels.indices) {
            val pixel = pixels[i]
            val r = Color.red(pixel)
            val g = Color.green(pixel)
            val b = Color.blue(pixel)
            
            // 计算灰度值
            val gray = (r * 0.299 + g * 0.587 + b * 0.114).toInt()
            
            // 设置像素值
            pixels[i] = Color.rgb(gray, gray, gray)
        }
        
        result.setPixels(pixels, 0, width, 0, 0, width, height)
        return result
    }
}
```

## 10. 最佳实践

在使用相机模块时，应遵循以下最佳实践：

1. **合理管理权限**：在使用相机前检查并请求权限
2. **及时释放资源**：在不需要使用相机时释放资源
3. **处理异常情况**：妥善处理各种可能出现的异常
4. **优化性能**：根据设备性能选择合适的参数
5. **提供良好的用户体验**：添加适当的反馈和提示
6. **测试兼容性**：在不同设备上测试相机功能

```kotlin
// 相机使用最佳实践示例
fun useCameraBestPractices() {
    // 1. 检查权限
    if (!cameraPermissionManager.hasCameraPermission()) {
        if (shouldShowRequestPermissionRationale(Manifest.permission.CAMERA)) {
            // 解释为什么需要权限
            showPermissionExplanation()
        } else {
            // 请求权限
            cameraPermissionManager.requestCameraPermission()
        }
        return
    }
    
    try {
        // 2. 初始化相机
        initCamera()
        
        // 3. 添加进度反馈
        showProgressIndicator()
        
        // 4. 执行相机操作
        performCameraOperation()
        
        // 5. 操作完成后隐藏进度
        hideProgressIndicator()
    } catch (e: Exception) {
        // 6. 处理异常
        handleCameraException(e)
        
        // 7. 隐藏进度
        hideProgressIndicator()
    } finally {
        // 8. 确保资源被释放
        ensureResourcesReleased()
    }
}
```