# 2 · Google Material Design 3

适合跨设备应用和可调整大小的窗口。根据**应用当前可用的窗口**决定导航方式、内容列数和信息密度。分屏时，同一台设备也可能需要切换布局。

## 窗口宽度与布局

下表的宽度区间来自 Android 官方窗口大小类别。右列是收件箱页面的实现示例，具体分栏取决于内容最小宽度和可用高度。

| 宽度类别 | 可用宽度 w（dp） | 收件箱示例 |
| --- | --- | --- |
| Compact 紧凑 | w < 600 | 列表和正文分开显示，点选后进入正文 |
| Medium 中等 | 600 ≤ w < 840 | 视空间增加导航栏或摘要，正文仍可独占内容区 |
| Expanded 展开 | 840 ≤ w < 1200 | 列表与正文并排，列表保留选中项 |
| Large 较大 | 1200 ≤ w < 1600 | 限制正文行长，按需显示文件夹导航 |
| Extra large 超大 | w ≥ 1600 | 需要时展开附件或关联信息，保持阅读宽度 |

Android 的 dp 是密度无关单位。移植到 Web 时依据 CSS 可用宽度和内容实测设置断点，不按设备型号判断，也不要将 dp 当作物理像素。窗口高度很小时检查双栏是否仍有意义。

## 主题与交互

- **颜色**　使用主题角色配对，例如 `primary` 与 `onPrimary` 用于高强调操作，`primaryContainer` 与 `onPrimaryContainer` 可用于选中容器，`surface` 与 `onSurface` 用于普通内容。切换主题时同步更换前景和背景。
- **排版与形状**　按用途选用 display、headline、title、body、label 层级。页面标题、列表条目和按钮标签各用对应角色。同类控件共用形状与状态样式。
- **组件**　按任务选择主操作、导航与列表。收件箱可突出「写邮件」，已读与未读同时通过字重或文字区分。窄屏和宽屏切换时保留所选邮件、草稿与浏览位置。

**检查**　在 600、840 等实际采用的断点两侧测试。双栏缩成单栏时，正在阅读的邮件仍应可见。返回列表后能定位到原条目。

## 官方文档

[Material 3 栅格与间距](https://m3.material.io/m3/pages/grids-spacing) · [自适应列表](https://m3.material.io/components/lists/guidelines) · [窗口大小类别（中文）](https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes?hl=zh-cn) · [规范布局（中文）](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts?hl=zh-cn) · [Material 3 主题（中文）](https://developer.android.com/develop/ui/compose/designsystems/material3?hl=zh-cn)

[原 Material 窗口大小类别链接](https://m3.material.io/foundations/layout/applying-layout/window-size-classes) 在整理时返回 404，留作旧资料对照。日常查阅请使用上方入口。
