# 第2章：用数学画糖葫芦

这一章像包五彩糖葫芦：先讲基础数学，再串上顶点、纹理与批量绘制的实践。我们仍然坚守 2D，但要玩出光影、动效和素材管理。

## 2.1 坐标温柔乡
- **设备坐标**：以像素为单位，左上角是 (0,0)。
- **归一化设备坐标（NDC）**：着色器世界里，X/Y 都落在 [-1, 1]。
- **把像素塞进 NDC**：用一个正交矩阵即可。

```kotlin
object OrthoMatrix {
    fun build(width: Int, height: Int): FloatArray = FloatArray(16).apply {
        Matrix.orthoM(this, 0, 0f, width.toFloat(), 0f, height.toFloat(), -1f, 1f)
    }
}
```

## 2.2 顶点缓冲与 Attribute
在 2D 项目里，顶点信息通常包含：位置 (x, y) + 纹理坐标 (u, v) + 颜色 (r, g, b, a)。我们可以做一个小工具，把 FloatArray 变成 VBO：

```kotlin
fun FloatArray.toGlBuffer(): Int {
    val bufferIds = IntArray(1)
    GLES20.glGenBuffers(1, bufferIds, 0)
    GLES20.glBindBuffer(GLES20.GL_ARRAY_BUFFER, bufferIds[0])
    val floatBuffer = ByteBuffer.allocateDirect(size * 4)
        .order(ByteOrder.nativeOrder())
        .asFloatBuffer()
        .apply { put(this@toGlBuffer); position(0) }
    GLES20.glBufferData(
        GLES20.GL_ARRAY_BUFFER,
        size * 4,
        floatBuffer,
        GLES20.GL_STATIC_DRAW
    )
    GLES20.glBindBuffer(GLES20.GL_ARRAY_BUFFER, 0)
    return bufferIds[0]
}
```

## 2.3 着色器升级：加点颜色和纹理
Vertex Shader 负责把像素坐标转换到 NDC：

```glsl
attribute vec2 a_Position;
attribute vec2 a_TexCoord;
uniform mat4 u_Projection;
varying vec2 v_TexCoord;

void main() {
    vec4 worldPos = vec4(a_Position.xy, 0.0, 1.0);
    gl_Position = u_Projection * worldPos;
    v_TexCoord = a_TexCoord;
}
```

Fragment Shader 则把纹理和颜色混合：

```glsl
precision mediump float;
uniform sampler2D u_Texture;
uniform vec4 u_Tint;
varying vec2 v_TexCoord;

void main() {
    vec4 baseColor = texture2D(u_Texture, v_TexCoord);
    gl_FragColor = baseColor * u_Tint;
}
```

## 2.4 SpriteBatch：一次把好多糖串起来
批量绘制的关键点：
1. **收集命令**：每个 sprite 记录矩阵、纹理片段、混合模式。
2. **写入缓冲**：把多个 sprite 顶点拼进同一 VBO，减少 glDraw 调用。
3. **按纹理分组**：切换纹理最花时间，能少就少。

```kotlin
class SpriteBatch(private val maxSprites: Int) {
    private val floatsPerSprite = 6 * 4 // 6 个顶点 * (x,y,u,v)
    private val vertexData = FloatArray(maxSprites * floatsPerSprite)
    private var pointer = 0

    fun begin() { pointer = 0 }

    fun draw(texture: Texture, quad: Quad, tint: Color = Color.White) {
        if (pointer + floatsPerSprite > vertexData.size) flush(texture)
        pointer += quad.writeTo(vertexData, pointer, tint)
    }

    fun flush(texture: Texture) {
        if (pointer == 0) return
        texture.bind()
        vertexData.copyOf(pointer).toGlBuffer().also { bufferId ->
            GLES20.glBindBuffer(GLES20.GL_ARRAY_BUFFER, bufferId)
            // 设 attribute、上传矩阵略...
            GLES20.glDrawArrays(GLES20.GL_TRIANGLES, 0, pointer / 4)
            GLES20.glBindBuffer(GLES20.GL_ARRAY_BUFFER, 0)
            GLES20.glDeleteBuffers(1, intArrayOf(bufferId), 0)
        }
        pointer = 0
    }
}
```

## 2.5 动态纹理与字体
- **精灵表 (Sprite Sheet)**：用 JSON/Atlas 描述每帧坐标，协程在 IO 线程解码，主线程只接收 `Bitmap`。
- **动态文字**：用 Canvas 在 `Bitmap` 上画字，再上传为纹理；适合排行榜、弹幕。
- **NinePatch 也能放进纹理**：只要在 shader 中按比例计算拉伸区间，就能保留直角与圆角。

## 2.6 小测：做个软糖进度条
需求：左边圆角固定，右边根据进度缩放。实现步骤：
1. 用 SpriteBatch 画底层灰条（纹理 A）。
2. 根据进度生成一个裁剪矩阵，画高亮条（纹理 B）。
3. Fragment Shader 里根据 `u_Tint` 调整颜色，让“能量值”更跳眼。

这一章的重点是——别怕数学，它只是把你脑里的图案变成 GPU 能懂的数字。下一章我们会把这些积木塞进 MVVM + Koin 的架子里，让业务同学也能轻松驾驭。
