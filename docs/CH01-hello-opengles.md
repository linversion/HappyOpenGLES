# 第1章：像素勇士的第一课

这一章像一杯加了气泡的可乐，用最轻松的方式带你认识 OpenGL ES 2.0 在安卓上的 2D 威力。读完你会弄清它在系统里的位置、需要的工具，以及第一个彩色三角形是怎么上线的。

## 1.1 为什么盯上 OpenGL ES 2.0
- **跨厂牌稳定输出**：所有常见安卓机型都内置 OpenGL ES 2.0 驱动，2D 场景完全够用。
- **像素到业务闭环**：自定义渲染让品牌调性、动效、互动更自由。
- **学习曲线友好**：比新锐 API（Vulkan、Metal）更易调试，还能和既有 View 体系和平共处。

## 1.2 渲染流水线的奇幻漂流
1. **Kotlin 世界**：Activity/View 接收到事件，交给 `GLSurfaceView`。
2. **Native 能工巧匠**：EGL 建立上下文，GPU 按帧拉取 `Renderer` 的 onDrawFrame。
3. **着色器二人组**：Vertex Shader 决定顶点位置；Fragment Shader 决定像素颜色。
4. **帧缓冲输出**：最终像素写进屏幕，或交给后续特效链（但我们只玩 2D）。

> 记住：我们只画 2D，但管线仍是 3D 世界那一套。诀窍是把 Z 轴设为 0，把矩阵压扁。

## 1.3 安卓工地 Checklist
- Android Studio Iguana 以上，Kotlin 1.9+，Gradle 8+
- `minSdk` ≥ 21（保证硬件加速、EGL 配置更统一）
- `android:hardwareAccelerated="true"`（一般默认开启）
- 新建一个空 Activity 项目并启用 ViewBinding，方便后续与 MVVM、协程衔接。

Gradle 里可以顺手把常用依赖配齐：

```kotlin
dependencies {
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.8.4")
    implementation("io.insert-koin:koin-android:3.5.6")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
}
```

## 1.4 Hello Triangle：彩色开场动画
新建 `HelloTriangleActivity`，用最原始的 `GLSurfaceView`。

```kotlin
class HelloTriangleActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(HelloSurfaceView(this))
    }
}

private class HelloSurfaceView(context: Context) : GLSurfaceView(context) {
    private val renderer = HelloRenderer()

    init {
        setEGLContextClientVersion(2)
        setRenderer(renderer)
        renderMode = RENDERMODE_CONTINUOUSLY
    }
}
```

`Renderer` 里准备顶点、着色器和绘制逻辑：

```kotlin
private class HelloRenderer : GLSurfaceView.Renderer {
    private val vertexData = floatArrayOf(
        0f,  0.5f, 0f,
       -0.5f, -0.5f, 0f,
        0.5f, -0.5f, 0f
    )
    private val vertexBuffer: FloatBuffer =
        ByteBuffer.allocateDirect(vertexData.size * 4)
            .order(ByteOrder.nativeOrder())
            .asFloatBuffer()
            .apply { put(vertexData); position(0) }

    private var program = 0

    override fun onSurfaceCreated(gl: GL10?, config: EGLConfig?) {
        GLES20.glClearColor(0.07f, 0.07f, 0.1f, 1f)
        program = buildProgram(VERTEX_SHADER, FRAGMENT_SHADER)
        GLES20.glUseProgram(program)
    }

    override fun onSurfaceChanged(gl: GL10?, width: Int, height: Int) {
        GLES20.glViewport(0, 0, width, height)
    }

    override fun onDrawFrame(gl: GL10?) {
        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT)

        val positionHandle = GLES20.glGetAttribLocation(program, "a_Position")
        GLES20.glEnableVertexAttribArray(positionHandle)
        GLES20.glVertexAttribPointer(
            positionHandle,
            3,
            GLES20.GL_FLOAT,
            false,
            3 * 4,
            vertexBuffer
        )

        val colorHandle = GLES20.glGetUniformLocation(program, "u_Color")
        GLES20.glUniform4f(colorHandle, 1f, 0.4f, 0.2f, 1f)
        GLES20.glDrawArrays(GLES20.GL_TRIANGLES, 0, 3)
        GLES20.glDisableVertexAttribArray(positionHandle)
    }
}
```

配套着色器超短：

```kotlin
private const val VERTEX_SHADER = """
attribute vec4 a_Position;
void main() {
    gl_Position = a_Position;
}
"""

private const val FRAGMENT_SHADER = """
precision mediump float;
uniform vec4 u_Color;
void main() {
    gl_FragColor = u_Color;
}
"""
```

构建和运行后，你就能看到第一个三角形随帧率在屏幕上闪亮登场。恭喜你，OpenGL ES 2D 冒险正式开启！
