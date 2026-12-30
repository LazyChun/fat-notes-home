---
sidebar_position: 10
title: 其他
sidebar_label: 其他
description: "FatNotes 其他类系统组件详解：图片、视频、IFrame、二维码、时钟任务与屏幕操作。"
---

# 其他

> 「其他」收纳**媒体展示与自动化**：放媒体用图片 / 视频 / IFrame / 二维码，做自动化用时钟任务与屏幕操作。写说明用的文本、Markdown、富文本已经归入[文档](./office.md)分类。

## 分类速览

| 组件 | 类别 | 典型场景 |
| --- | --- | --- |
| **图片** | 媒体 | 截图、示意图、封面 |
| **视频** | 媒体 | 演示录像、教程 |
| **IFrame** | 嵌入 | 嵌入外部网页或内部系统 |
| **二维码** | 生成 | 把链接 / 文本生成码 |
| **时钟任务** | 自动化 | 定时触发刷新、通知、联动 |
| **屏幕操作** | 自动化 | 编排屏幕、鼠标、键盘完成界面任务 |

![其他分类的示例页面：内容块与自动化块](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-blocks-misc-example.png)

*示例页下排是二维码、IFrame 与时钟任务；**红框**标出的是二维码块，内容由一段 URL 直接生成。上排的文本三兄弟现在属于「文档」分类。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-blocks-misc-example.png" target="_blank" rel="noopener">查看大图</a>

## 逐个组件详解

「其他」分两组：媒体与嵌入负责放资源，自动化负责定时与操作。下面 6 个块逐个列出私有配置与显示效果；没有独立私有表单的块会注明配置实际所在位置。

### 1. 图片 `pic`

**做什么**：展示图片资源，同时是**触发类块**：可给图片配置点击事件，做成可点击的入口或示意图。

![图片显示效果](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-blocks-misc-example.png)

*该块未单独放置于示例页，图中为本分类示例页总览；实际显示以本机组件面板为准。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-blocks-misc-example.png" target="_blank" rel="noopener">查看大图</a>

**私有配置**：

**资源与事件**

| 配置项 | 可选值 / 默认 | 说明 |
| --- | --- | --- |
| 图片资源 | 在块内选择 / 粘贴图片 | 配置抽屉没有独立的私有表单，只有公共的「关联标签」；资源在块内设置。 |
| 点击事件 | 联动 / 跳转 / 切换页面 | 点击图片打开[抽屉](./dialog.md)图注，或跳转到另一个页面。 |

### 2. 视频 `video`

**做什么**：播放视频文件或视频链接，适合放操作演示；具体可用项随安装版本与插件变化。首次播放或转码时，宿主会在后台准备 ffmpeg，界面会提示下载与解压进度。

![视频显示效果](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-blocks-misc-example.png)

*该块未单独放置于示例页，图中为本分类示例页总览；实际显示以本机组件面板为准。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-blocks-misc-example.png" target="_blank" rel="noopener">查看大图</a>

**私有配置**：

**版本相关配置**

| 配置项 | 可选值 / 默认 | 说明 |
| --- | --- | --- |
| 视频地址 / 文件 | 在块内或配置抽屉设置 | 该类型不在内置默认配置表里，以本机组件面板显示为准。 |
| 自动播放 / 循环 / 控件 | 开 / 关 | 演示页面建议关闭自动播放，避免多个视频同时出声。 |

### 3. IFrame `iframe`

**做什么**：填 URL 即可嵌入外部网页；左侧还有**自定义数据配置**，可从接口或网页取数后展示。

![IFrame显示效果](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-block-iframe.png)

*显示效果：示例页未设置 URL 时显示「暂无数据」占位；填入 URL 后由目标页面接管。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-block-iframe.png" target="_blank" rel="noopener">查看大图</a>

**私有配置**：

**基础 / 数据**

| 配置项 | 可选值 / 默认 | 说明 |
| --- | --- | --- |
| URL | 网页地址；默认空 | 目标站点需允许被嵌入；设置了 `X-Frame-Options` 的网站会显示空白。 |
| 自定义数据配置 | 接口请求 / 网页、GET / POST、请求入参、出参取值转换 | IFrame 是除图表外少数会显示「数据」配置区的原生块，可作轻量数据入口。 |
| Cron 执行时间 | 表达式或预设；默认不定时 | 与数据获取块相同，可周期性重新取数。 |

### 4. 二维码 `qrcode`

**做什么**：把文本或链接生成二维码，可设渲染方式、尺寸、颜色与中间图标。

![二维码显示效果](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-block-qrcode.png)

*显示效果：黑白二维码方块，中间可放图标，尺寸由「二维码大小」控制。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-block-qrcode.png" target="_blank" rel="noopener">查看大图</a>

**私有配置**：

**基础**

| 配置项 | 可选值 / 默认 | 说明 |
| --- | --- | --- |
| 内容 `value` | 文本或 URL；默认空 | 内容越长码越密，建议用短链接。 |
| 渲染类型 `renderType` | Canvas / SVG；默认 `canvas` | 需要矢量导出或高分辨率打印时选 SVG。 |
| 中间图标 `icon` / 图标大小 `iconSize` | 图标 URL 或 `[icon]名称`；默认空 / `40` | 图标过大会影响识别，建议不超过码的 20%。 |
| 二维码大小 `size` | 像素；默认 `160` | 投屏或打印时适当调大。 |
| 二维码颜色 `color` / 背景颜色 `backgroundColor` | 默认 `#000000` / `#ffffff` | 需保持足够对比度，浅色前景容易扫不出来。 |

### 5. 时钟任务 `clock`

**做什么**：按设定时间触发事件，联动其他块；运行时块上能看到状态、下次触发倒计时与「暂停 / 立即触发」。

![时钟任务显示效果](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-block-clock.png)

*显示效果：运行中状态、当前时间与距下次触发的倒计时。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-block-clock.png" target="_blank" rel="noopener">查看大图</a>

**私有配置**：

**调度与运行态**

| 配置项 | 可选值 / 默认 | 说明 |
| --- | --- | --- |
| 触发时间 | Cron 表达式或间隔预设 | 每天 9 点刷新查询、定时推送消息等场景。 |
| 状态 / 倒计时 / 暂停 / 立即触发 | 运行时块内操作 | 无需打开配置抽屉即可验证调度是否生效。 |
| 联动动作 | 输出时触发，联动目标块 | 可触发[Flow组件](./flow-widget.md)、[消息 / 通知](./dialog.md)或刷新图表。 |

> **提示**：时钟任务与页面绑定，页面关闭后不再触发；需要持续运行请改用 Flow 工作流的定时运行。

### 6. 屏幕操作 `screenTask`

**做什么**：编排屏幕、鼠标、键盘操作完成界面自动化；它是一张流程卡片，节点面板分类固定。

![屏幕操作显示效果](pathname:///fat-notes-home/img/instruction/sysBlocks/zh/sys-block-screenTask.png)

*显示效果：内嵌流程画布，含「开始 → 输入」等节点与节点面板。* · <a href="/fat-notes-home/img/instruction/sysBlocks/zh/sys-block-screenTask.png" target="_blank" rel="noopener">查看大图</a>

**私有配置**：

**样式 / 画布**

| 配置项 | 可选值 / 默认 | 说明 |
| --- | --- | --- |
| 流程数据 `screenFlow` | 节点与连线 JSON；默认空画布 | 节点分类固定为屏幕、鼠标、键盘、浏览器、剪切板、媒体、系统。 |
| 流程图样式 `flowStyle` | 连线路径 / 输出点 / 输入点大小与颜色 / 卡片背景与阴影 | 只影响画布外观，不改变节点逻辑。 |
| 工具栏 `toolbar` | 是否显示（默认 `开`）、悬停或常态化、位置与外观 | 演示页可设为「鼠标移入显示」，让画布更干净。 |

> **提示**：详见 [Flow组件](./flow-widget.md)：三张工作流卡片共用运行、定时运行与联动机制。

## 配置速查

| 需求 | 用哪个块 | 关键配置 |
| --- | --- | --- |
| 页面标题 / 提示条 | [文本](./office.md) | 内容、字号、对齐、颜色、高亮 |
| 长篇说明、模板 | [Markdown](./office.md) | 内容、行高、允许滚动、新窗口打开链接 |
| 带样式的短段落 | [富文本](./office.md) | 选中文字调工具栏 |
| 可点击的示意图 | 图片 | 资源 + 事件 → 联动 / 跳转 |
| 嵌入外部系统 | IFrame | URL / 自定义数据配置 |
| 分享链接 | 二维码 | 内容、尺寸、颜色、中间图标 |
| 定时刷新 | 时钟任务 | 触发时间 + 联动动作 |
| 界面自动化 | 屏幕操作 | 流程节点编排 |

## 典型组合

1. **图文看板** — 图表旁放 IFrame 嵌入帮助中心，页脚用二维码给出手机端链接。
2. **定时播报** — 时钟任务每天 9 点触发流程 → 结果写入变量 → [通知](./dialog.md)卡片提示 → [文本](./office.md)块显示更新时间。
3. **交互示意图** — 图片配置点击事件 → [抽屉](./dialog.md)展开图注与操作说明。

## 注意事项

- IFrame 依赖目标站点允许被嵌入；部分网站设置了 `X-Frame-Options`，会显示空白。
- 二维码内容越长、尺寸越小越难扫；建议控制长度并保持足够尺寸。
- 时钟任务与页面绑定的自动化块在页面关闭后不再触发；需要持续运行请改用[Flow组件](./flow-widget.md)的定时运行。
- 图片、视频、代码、终端等块的具体可用性会随安装版本与插件变化，以本机组件面板为准。
- 首次需要播放或转码时，ffmpeg 会在后台下载；失败后，下次使用仍会再试一次。

## 相关文档

- [总览](./overview.md) — 全部系统组件的分类清单
- [文档](./office.md) — 文本、Markdown、富文本与办公文件
- [公共配置](./common-config.md) — 标题高亮、外框与内边距
- [窗口](./window.md) — 代码与终端块
- [Flow组件](./flow-widget.md) — 屏幕操作与定时调度
