# 第5章：调音台、性能与进阶路线

最后一章是工具箱：教你定位问题、维护性能，并规划下一步学习路线。即使项目上线了，也别忘了这些保养招式。

## 5.1 FPS 稳定小贴士
- **VBO 重用**：避免每帧 `glGenBuffers`，可以建对象池。
- **纹理图集**：把碎图打包成一张大图，减少 `glBindTexture`。
- **批处理排序**：确保 SpriteBatch 按纹理 + 混合模式排序，避免状态切换。
- **Z 字绘制**：虽然是 2D，也要处理绘制顺序；最简单的是在 CPU 层排序。

## 5.2 内存&资源管理
- `Renderer.onSurfaceDestroyed`（通过生命周期监听）里释放纹理与程序。
- 使用协程 + `Dispatchers.IO` 解码 Bitmap，完成后立刻调用 `bitmap.recycle()`。
- 用 `LruCache` 缓存纹理，配合 ViewModel 让多个 Activity 共享同一套素材。

## 5.3 调试工具
1. **Android GPU Inspector**：查 Draw Call、片段密度。
2. **adb shell dumpsys gfxinfo**：快速查看帧时间分布。
3. **自定义 FPS 叠层**：每帧记录 `System.nanoTime()`，输出到 View。

```kotlin
class FrameTimer {
    private var lastTimestamp = 0L
    var fps: Int = 0
        private set

    fun tick() {
        val now = System.nanoTime()
        if (lastTimestamp != 0L) {
            val delta = now - lastTimestamp
            fps = (1_000_000_000f / delta).roundToInt()
        }
        lastTimestamp = now
    }
}
```

## 5.4 自动化测试思路
- **Renderer 单元测试**：把矩阵和批处理逻辑提取成 Kotlin 类，用普通 JVM 测试验证。
- **截图回归**：用 `SurfaceView` + `PixelCopy` 导出帧，和基准图比对。
- **性能基线**：使用 Macrobenchmark（Jetpack）测量启动和动画性能。

## 5.5 下一步学习路径
1. **更丰富的 2D 特效**：Bloom、模糊、屏幕空间波纹，都能在 fragment shader 内完成。
2. **多线程渲染**：借助 `Choreographer` 或自建 RenderThread，让 UI 线程更轻。
3. **迁移到 Compose Multiplatform**：保留 OpenGL 层，外部 UI 换成 Compose。
4. **Vulkan 触底**：当你需要 3D 或更细颗粒度控制时再考虑迁移。

## 5.6 Checklist：上线前别忘了
- [ ] 使用 Release 构建（关闭 `GLSurfaceView.debugFlags`）
- [ ] 针对常见分辨率做适配（16:9、18:9、全屏平板）
- [ ] 给配置中心留入口，方便远程调色、切换主题
- [ ] 写一页 README 告诉后来者：View + Kotlin + 协程 + Koin + MVVM 是标配

恭喜你把 OpenGL ES 2D 从入门一路推到商业可交付！接下来只需要根据自家业务挑选章节，快速复制这些像素“秘方”。
