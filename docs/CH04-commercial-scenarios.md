# 第4章：把像素卖出去——三大商业场景实战

终于到实践舞台！我们挑选了三种常见商业需求：金融可视化、休闲游戏 HUD、线下零售海报。每个案例都给出架构切入点和关键代码，全部限定在 2D。

## 4.1 场景 A：金融数据热力图仪表盘
**需求**：实时展示股票板块热度，支持手势缩放。

### 技术拆解
- ViewModel 订阅数据流（WebSocket → Repository）。
- 协程把 JSON 转换为 `List<Tile>`，颜色映射根据涨跌幅。
- Renderer 用 SpriteBatch 画矩形格子，颜色存进 uniform。

```kotlin
data class HeatTile(val rect: RectF, val value: Float)

data class HeatUiState(
    val tiles: List<HeatTile> = emptyList(),
    val minValue: Float = -5f,
    val maxValue: Float = 5f
)
```

```kotlin
class HeatRenderer : GLSurfaceView.Renderer {
    private val batch = SpriteBatch(2048)
    private var currentState: HeatUiState = HeatUiState()

    fun submit(state: HeatUiState) { currentState = state }

    override fun onDrawFrame(gl: GL10?) {
        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT)
        batch.begin()
        currentState.tiles.forEach { tile ->
            val color = tile.value.mapToColor(currentState.minValue, currentState.maxValue)
            batch.draw(texture = Texture.WhitePixel, quad = tile.toQuad(), tint = color)
        }
        batch.flush(Texture.WhitePixel)
    }
}
```

### 商业亮点
- 图层透明度可与 Compose/传统 View 叠加，生成多维度仪表盘。
- 配合 Hilt/Koin 注入不同的数据源，可以打包成 SDK 给内部团队使用。

## 4.2 场景 B：休闲游戏 HUD + 粒子奖励雨
**需求**：玩家完成关卡后，HUD 上飘金币雨+文案动效。

### 技术拆解
- MVVM 负责关卡状态和奖励参数。
- Renderer 拆两个子系统：HUD SpriteBatch + 粒子系统。
- 用协程在后台生成粒子初始状态，主线程只更新 delta。

```kotlin
data class Particle(
    var x: Float,
    var y: Float,
    var vx: Float,
    var vy: Float,
    var life: Float
)

class ParticleSystem(private val capacity: Int) {
    private val particles = MutableList(capacity) { Particle(0f,0f,0f,0f,0f) }

    fun spawnBurst(center: PointF) {
        particles.forEach { particle ->
            particle.apply {
                x = center.x
                y = center.y
                vx = Random.nextFloat() * 0.02f - 0.01f
                vy = Random.nextFloat() * 0.03f
                life = 1f
            }
        }
    }

    fun update(delta: Float) {
        particles.forEach { particle ->
            if (particle.life <= 0f) return@forEach
            particle.x += particle.vx * delta
            particle.y += particle.vy * delta
            particle.vy -= 0.00098f * delta
            particle.life -= 0.8f * delta
        }
    }

    fun render(batch: SpriteBatch, texture: Texture) {
        particles.filter { it.life > 0f }.forEach { particle ->
            batch.draw(texture, Quad.fromPoint(particle.x, particle.y, size = particle.life), tint = Color.Gold)
        }
    }
}
```

### 商业亮点
- 金币雨在 GPU 上绘制，不占 UI 线程；可以直接复用到多个休闲游戏项目。
- HUD 元素仍在 View 层，方便无代码运营同学透传文案。

## 4.3 场景 C：零售数字海报（动态价签）
**需求**：线下门店用安卓平板滚动展示商品，背景有柔和粒子和磁贴布局。

### 技术拆解
- ViewModel 从远程配置平台拉取促销信息（Koin 注入 `PromoRepository`）。
- Renderer 里有“磁贴布局管理器”，根据库存状态切换边框颜色。
- 通过 `SurfaceView.setZOrderOnTop(false)` 把 GL 内容放在底层，再叠加 View 里的按钮。

```kotlin
class PromoRenderer(
    private val repository: PromoRepository
) : GLSurfaceView.Renderer {

    private val promoCards = mutableListOf<PromoCardSprite>()

    override fun onSurfaceCreated(gl: GL10?, config: EGLConfig?) {
        repository.loadAssets()
        promoCards += repository.promos.mapIndexed { index, promo ->
            PromoCardSprite(promo, column = index % 3, row = index / 3)
        }
    }

    override fun onDrawFrame(gl: GL10?) {
        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT)
        promoCards.forEach { it.draw() }
        drawSoftBackground()
    }
}
```

### 商业亮点
- 动态价签只需后台更新 JSON，不必重新打包。
- 依赖注入和 MVVM 让运营页面与 OpenGL 画面共享同一份数据模型，保留了审批链路。

## 4.4 交付建议
- **灰度发布**：把 Renderer 封装成模块，按 Feature Flag 开启。
- **监控**：在 ViewModel 层打埋点，记录帧率、触发事件。
- **可配置性**：Renderer 接收 JSON 参数（颜色、速度、纹理），形成“渲染皮肤”系统，让商业同学可以 A/B 测试。

三大案例覆盖了“数据可视化 + 互动 + 大屏展示”主流需求，你可以据此搭建自家素材库，把像素艺术真正变成可复用资产。
