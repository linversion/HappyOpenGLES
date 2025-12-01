# 第3章：把渲染塞进 MVVM 小洋房

理论再香也要落地。我们这一章用 View + Kotlin + 协程 + Koin + MVVM 做整洁架构，让 OpenGL ES 和业务层和平共处。

## 3.1 架构蓝图
- **View 层**：`GLSurfaceView` + 自定义 View（装载触摸、可组合）。
- **ViewModel 层**：暴露 StateFlow，驱动场景数据（例如颜色主题、动画参数）。
- **Repository**：处理网络/本地资源，IO 重活交给协程。
- **Koin**：注入渲染器、素材仓库、UseCase。

```
Activity → GlSceneView → SceneRenderer
          ↑           ↓
       ViewModel ← Flow/State
```

## 3.2 配置 Koin 模块

```kotlin
val sceneModule = module {
    single { TextureLoader(context = get()) }
    single { SceneRepository(textureLoader = get()) }
    factory { SceneRenderer(sceneRepository = get()) }
    viewModel { SceneViewModel(sceneRepository = get()) }
}
```

在 `App` 里启动：

```kotlin
class PixelApp : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@PixelApp)
            modules(sceneModule)
        }
    }
}
```

## 3.3 ViewModel：协程驱动的场景状态

```kotlin
class SceneViewModel(
    private val sceneRepository: SceneRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(SceneUiState())
    val uiState: StateFlow<SceneUiState> = _uiState.asStateFlow()

    fun loadInitialScene() {
        viewModelScope.launch {
            val sprites = withContext(Dispatchers.IO) {
                sceneRepository.loadSpriteDeck()
            }
            _uiState.update { it.copy(spriteDeck = sprites, isReady = true) }
        }
    }

    fun pulseColor() {
        viewModelScope.launch {
            _uiState.update { state ->
                state.copy(accentColor = state.accentColor.rotateHue(20f))
            }
        }
    }
}
```

`SceneUiState` 可以含有：主题色、sprite 列表、相机矩阵等。

## 3.4 自定义 View：ViewBinding + GLSurfaceView

```kotlin
class GlSceneView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null
) : FrameLayout(context, attrs) {

    private val binding = ViewSceneBinding.inflate(LayoutInflater.from(context), this, true)
    private val surfaceView = binding.glSurface
    private val renderer: SceneRenderer by inject()

    init {
        surfaceView.setEGLContextClientVersion(2)
        surfaceView.setRenderer(renderer)
        surfaceView.renderMode = GLSurfaceView.RENDERMODE_CONTINUOUSLY
    }

    fun bind(lifecycleOwner: LifecycleOwner, viewModel: SceneViewModel) {
        viewModel.uiState.onEach { state ->
            renderer.submitState(state)
        }.launchIn(lifecycleOwner.lifecycleScope)

        binding.btnPulse.setOnClickListener { viewModel.pulseColor() }
    }
}
```

## 3.5 Renderer 与状态同步

```kotlin
class SceneRenderer(
    private val sceneRepository: SceneRepository
) : GLSurfaceView.Renderer {

    private val stateQueue: AtomicReference<SceneUiState?> = AtomicReference(null)

    fun submitState(newState: SceneUiState) {
        stateQueue.set(newState)
    }

    override fun onSurfaceCreated(gl: GL10?, config: EGLConfig?) {
        GLES20.glClearColor(0f, 0f, 0f, 1f)
        sceneRepository.ensurePrograms()
    }

    override fun onSurfaceChanged(gl: GL10?, width: Int, height: Int) {
        GLES20.glViewport(0, 0, width, height)
        sceneRepository.updateProjection(width, height)
    }

    override fun onDrawFrame(gl: GL10?) {
        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT)
        stateQueue.getAndSet(null)?.let { sceneRepository.updateScene(it) }
        sceneRepository.draw()
    }
}
```

## 3.6 协程 + 纹理加载

```kotlin
class TextureLoader(private val context: Context) {
    suspend fun load(@RawRes resId: Int): Texture = withContext(Dispatchers.IO) {
        val bitmap = BitmapFactory.decodeResource(context.resources, resId)
        Texture.fromBitmap(bitmap)
    }
}
```

ViewModel 里调用 `sceneRepository.loadSpriteDeck()` 时，就能在后台线程解码，再把纹理 ID 抛回主线程。

## 3.7 触摸事件与手势
因为 `GLSurfaceView` 仍然是普通 View，我们可以覆盖 `onTouchEvent`，把坐标交给 ViewModel：

```kotlin
override fun onTouchEvent(event: MotionEvent): Boolean {
    when (event.actionMasked) {
        MotionEvent.ACTION_DOWN -> renderer.onPointerDown(event.x, event.y)
        MotionEvent.ACTION_MOVE -> renderer.onPointerMove(event.x, event.y)
        MotionEvent.ACTION_UP -> renderer.onPointerUp()
    }
    return true
}
```

Renderer 再把这些坐标转换成 NDC，驱动特效或视差滚动。

这章的成果：我们已经让 OpenGL ES 2D 在企业级架构里站稳脚跟。下一章开始就能把它用在真正的商业场景里。
