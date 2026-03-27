# LensCycle

[English](./README.md) | [Chinese](./README.zh-CN.md)

[下载最新版 `.scriptable`](https://github.com/AaronL725/LensCycle/releases/latest/download/LensCycle.scriptable) | [最新 Release](https://github.com/AaronL725/LensCycle/releases/latest) | [更新日志](./CHANGELOG.md) | [贡献说明](./CONTRIBUTING.md)

![License](https://img.shields.io/badge/license-MIT-2ea44f)
![Platform](https://img.shields.io/badge/platform-iOS%20%2B%20Scriptable-0a84ff)
![Widget](https://img.shields.io/badge/widget-medium-ff453a)

一个为 iPhone `Scriptable` 中号桌面组件设计的手动日数记录器。

它最初用于记录隐形眼镜已经佩戴了几天，但并不局限于隐形眼镜。只要修改 `MAX_DAY`，它也可以用来追踪任何需要“手动累计使用天数”的物品，例如护理周期、耗材轮换、更换间隔、药盒轮次，或者那些不应该按日历自动增加的习惯记录。

视觉风格基于《Cyberpunk 2077》中的 **Trauma Team** 氛围设计。图标直接以 Base64 内嵌在脚本里，不依赖任何外部图片资源或网络下载，轻量且完整自包含。

![LensCycle Demo](demo/demo.jpg)

![LensCycle Animated Demo](demo/demo_sequence.gif)

## 快速开始

如果你只想用最短路径完成安装：

1. 先从 App Store 安装 `Scriptable`
2. 下载最新版 [`LensCycle.scriptable`](https://github.com/AaronL725/LensCycle/releases/latest/download/LensCycle.scriptable)，并选择使用 `Scriptable` 打开
3. 添加一个 **中号** Scriptable 小组件，并将脚本设置为 `LensCycle`

## 为什么这个脚本有用

很多“按天数更换”的物品并不适合简单按日历自动累加。

- 隐形眼镜停戴几天，不应该自动算进周期
- 某一天忘记记录，需要可以连续点击补记
- 到达上限时，应该明确显示已经满额
- 最好能直接放在桌面上，轻量、直观、随手可点

LensCycle 的逻辑正是围绕这个场景设计的：

- 只有点击才会累计
- 停用期间不会自动增加
- 支持连续点击补记
- 达到上限后显示 `MAX`
- 再点击一次即可重新开始

## 功能特性

- 为 `Scriptable` **中号组件** 优化的布局
- 左侧点击 `Day N` 区域，手动 `+1 day`
- 右侧点击 Trauma Team 标志，执行 `Purge` 强制初始化
- 下方显示最近一次更新的时间
- 数据仅保存在本地 JSON 文件中
- 无网络请求、无依赖、无外部图标文件
- `MAX_DAY` 可自由修改，适合任意周期型记录需求

## 效果展示

### 初始状态

![Initial State](demo/demo_initial.jpg)

### 日常使用中

![In Progress](demo/demo.jpg)

### 达到上限

当计数达到 `MAX_DAY` 时，组件会显示 `MAX`。

![Max State](demo/demo_max.jpg)

### Purge 重置确认

点击右侧 Trauma Team 标志后，Scriptable 会弹出确认框，避免误清空记录。

![Purge Dialog](demo/demo_purge.jpg)

## 安装与使用

### 1. 安装 Scriptable

先在 iPhone 上从 App Store 下载 `Scriptable`：

- App Store: https://apps.apple.com/us/app/scriptable/id1405459188

### 2. 导入 `LensCycle.scriptable`

[`LensCycle.scriptable`](./LensCycle.scriptable) 是 Scriptable 可直接识别的导出脚本文件。

推荐导入方式：

1. 在 iPhone 上下载 `LensCycle.scriptable`
2. 在“文件”App 中找到该文件
3. 点击分享或“打开方式”
4. 选择 `Scriptable`
5. Scriptable 会自动导入脚本

如果系统没有直接出现 `Scriptable`：

1. 先点击“共享”
2. 选择“更多”
3. 在可用 App 列表中启用 `Scriptable`
4. 再次使用 `Scriptable` 打开该文件

### 3. 首次运行一次脚本

导入后，建议先在 Scriptable 中手动打开 `LensCycle` 并运行一次：

- 确认脚本导入成功
- 可以直接预览中号组件效果
- 先验证界面是否符合预期

### 4. 添加中号组件

将 Scriptable **中号组件** 添加到 iPhone 桌面，或者 iOS 最左侧的“今天视图”页面：

1. 长按桌面空白区域
2. 点击左上角 `+`
3. 搜索 `Scriptable`
4. 选择 **中号** 组件
5. 将组件添加到桌面或今天视图

不要选择小号组件。这个项目的布局和左右分区点击逻辑都是按中号组件设计的。

### 5. 指定脚本为 LensCycle

添加完 Scriptable 组件后：

1. 长按该组件
2. 选择“编辑小组件”
3. 在 `Script` 一项中选择 `LensCycle`
4. 关闭编辑界面

完成后，组件就会显示本项目的界面。

## 交互说明

### 左侧区域：增加一天

点击左侧 `Day N` 区域：

- 当前天数 `+1`
- 同时更新下方“最近一次更新时间”
- 如果漏记了，可以连续点击多次补记

### 满额后：再点一次即重置

默认 `MAX_DAY = 14`。

- 当天数达到 `14` 时，会显示 `MAX`
- 此时再次点击左侧区域，会将计数重置为 `0`

这很适合双周抛隐形眼镜，也适合任何固定上限的周期记录。

### 右侧区域：Purge 强制初始化

点击右侧 Trauma Team 标志：

- 会通过 Scriptable URL Scheme 执行脚本
- 弹出 `Purge Log?` 确认框
- 选择 `PURGE` 后，将当前记录强制清零

## 自定义

### 修改最大天数

打开 [`LensCycle.scriptable`](./LensCycle.scriptable)，找到：

```javascript
const MAX_DAY = 14
```

按需求改成任意数字即可，例如：

- `7`：周抛
- `14`：双周抛
- `30`：月抛
- `90`：季度耗材或更长周期

### 数据存储位置

脚本会在 Scriptable 的本地文稿目录中保存一个 JSON 文件：

```text
contactLensData.json
```

其中记录：

- 当前天数 `day`
- 最近一次累计时间 `lastIncrementAt`

这意味着：

- 数据完全本地保存
- 不依赖网络
- 不会因为几天没点就自动累加

## 实现说明

这个脚本不是简单的静态展示组件，而是利用了 Scriptable 提供的组件能力与 URL Scheme：

- 使用 `ListWidget` 构建中号组件界面
- 使用 `WidgetStack.url` 为左右区域分别设置点击动作
- 使用 `scriptable:///run?...` 触发 `increment` / `forceReset`
- 使用 `args.queryParameters` 读取动作参数
- 使用 `Script.setWidget(widget)` 输出最终组件

因为右侧 `Purge` 需要弹出确认框，所以点击后会唤起 Scriptable 执行对应动作。这是预期行为。

## 适合记录什么

- 隐形眼镜佩戴天数
- 美瞳护理周期
- 剃须刀片更换周期
- 滤芯或耗材更换间隔
- 药盒、保健品、护理品使用轮次
- 任何“只有手动使用时才应该累计”的东西

## 使用场景示例

除了默认的双周抛隐形眼镜，这个项目也适合下面这些场景：

- **周抛镜片**：将 `MAX_DAY = 7`
- **月抛镜片**：将 `MAX_DAY = 30`
- **剃须刀片轮换**：只统计真正使用过的天数
- **滤芯更换周期**：统计活跃使用天，而不是自然日
- **药品或保健品轮次**：只记录真实服用或使用的天数

只要你的需求更接近“用了几天”，而不是“过去了几天”，LensCycle 就很适合。

## 常见问题

### 为什么点右侧会跳转到 Scriptable？

因为右侧 `Purge` 需要先弹出确认框。Scriptable 必须打开 App，才能显示确认框并执行清空动作。

### 为什么组件不会每天自动加 1？

这是刻意设计成手动记录的。只有点击左侧区域才会增加一天，因此停戴或未使用的日子不会被自动算进去。

### 为什么分享菜单里找不到 Scriptable？

打开 iOS 分享菜单后，点 `更多`，然后在 App 列表里启用 `Scriptable`。启用后再次打开 `LensCycle.scriptable` 即可。

### 为什么不支持小号组件？

当前布局和左右分区点击逻辑都是按中号组件设计的。小号组件空间不足，无法保证左侧计数区和右侧重置区都保持清晰可用。

### 数据保存在哪里，如何彻底清空？

LensCycle 会把本地状态保存在 Scriptable 文稿目录中的 `contactLensData.json`。平时可以直接使用 `Purge` 清空；如果需要彻底移除，也可以在 Scriptable 的本地文件里手动删除该文件。

## 兼容性与注意事项

- 面向 iPhone / iOS 上的 Scriptable 用户
- 当前界面是为 **中号组件** 设计的
- 不建议用于小号组件，否则无法保持当前的分区布局与交互体验
- 组件刷新仍受 iOS 系统调度影响
- 点击动作触发后会立即运行对应脚本逻辑

## 参考资料

- Scriptable App Store: https://apps.apple.com/us/app/scriptable/id1405459188
- Scriptable Docs / ListWidget: https://docs.scriptable.app/listwidget/
- Scriptable Docs / WidgetStack: https://docs.scriptable.app/widgetstack/
- Scriptable Docs / args: https://docs.scriptable.app/args/
- Scriptable Docs / URLScheme: https://docs.scriptable.app/urlscheme/
- Scriptable Docs / Script: https://docs.scriptable.app/script/

## License

本项目采用 [MIT License](./LICENSE) 开源。
