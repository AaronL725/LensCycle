# LensCycle

![License](https://img.shields.io/badge/license-MIT-2ea44f)
![Platform](https://img.shields.io/badge/platform-iOS%20%2B%20Scriptable-0a84ff)
![Widget](https://img.shields.io/badge/widget-medium-ff453a)

一个为 iPhone `Scriptable` 中号桌面组件设计的手动日数记录器。

它最初用于记录隐形眼镜已经佩戴了几天，但并不局限于隐形眼镜。只要修改脚本中的 `MAX_DAY`，它也可以用来追踪任何需要“手动累计使用天数”的物品，例如护理周期、耗材轮换、药盒周期、实验记录或习惯打卡。

视觉风格基于《Cyberpunk 2077》中的 **Trauma Team** 氛围设计，图标直接以 Base64 内嵌在脚本里，不依赖任何外部图片资源、网络请求或额外安装步骤。

![LensCycle Demo](demo/demo.jpg)

## 为什么这个脚本有用

很多“按天数更换”的物品并不适合简单按日历自动累加。

- 隐形眼镜停戴几天，不应该自动算进周期
- 某一天忘记记录，需要可以连续补点几次
- 到达上限时，应该明确显示已经用满
- 需要一个足够轻量、直接放在桌面的可视化入口

LensCycle 的逻辑正是围绕这个场景设计的：

- 手动点击才会累计
- 停用期间不会自动增加
- 支持连续点击补记
- 达到上限后显示 `MAX`
- 再点击一次即可重新开始

## 功能特性

- 为 `Scriptable` 中号组件优化的双区域交互布局
- 左侧点击 `Day N` 区域，手动 `+1 day`
- 右侧点击 Trauma Team 标志，执行 `Purge` 强制初始化
- 下方显示最近一次更新的时间
- 数据仅保存在本地 JSON 文件中
- 无网络请求、无额外依赖、无外部图标文件
- `MAX_DAY` 可自由修改，适合记录任意周期型物品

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

这份仓库中的 [`LensCycle.scriptable`](./LensCycle.scriptable) 是 Scriptable 可直接识别的导出脚本文件。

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

- 这样可以确认脚本已成功导入
- 可以直接看到中号组件预览
- 也能先验证界面是否符合预期

### 4. 添加中号组件

将 Scriptable 中号组件添加到 iPhone 桌面，或者 iOS 最左侧的“今天视图”页面：

1. 长按桌面空白区域
2. 点击左上角 `+`
3. 搜索 `Scriptable`
4. 选择 **中号** 组件
5. 将组件添加到桌面或今天视图

不要选择小号组件。这个项目的布局与左右分区点击逻辑都是按中号组件设计的。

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

- 当天数达到 14 时，会显示 `MAX`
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
- `90`：季度耗材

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
- 不会因为你几天没点就自动累加

## 实现说明

这个脚本并不是普通“静态展示组件”，而是利用了 Scriptable 提供的组件能力与 URL Scheme：

- 使用 `ListWidget` 构建中号组件界面
- 使用 `WidgetStack.url` 为左右区域分别设置点击动作
- 使用 `scriptable:///run?...` 触发 `increment` / `forceReset`
- 使用 `args.queryParameters` 读取动作参数
- 使用 `Script.setWidget(widget)` 输出最终组件

因为右侧 `Purge` 需要弹出确认框，所以点击后会唤起 Scriptable 执行对应动作，这是当前设计的一部分，不是异常行为。

## 适合用来记录什么

- 隐形眼镜佩戴天数
- 美瞳护理周期
- 剃须刀片使用周期
- 滤芯或耗材更换周期
- 药盒、保健品、护理品使用轮次
- 任何“只有手动使用时才应该累计”的东西

## 兼容性与注意事项

- 面向 iPhone / iOS 上的 Scriptable 使用
- 当前界面是为 **中号组件** 设计的
- 不建议用于小号组件，否则无法保持当前的分区布局与交互体验
- 组件刷新仍然受 iOS 系统调度影响，但点击动作会立即触发脚本运行
- 左右分区点击依赖 Scriptable 对中号组件交互区域的支持

## 参考资料

以下文档有助于理解这个脚本的实现方式：

- Scriptable App Store: https://apps.apple.com/us/app/scriptable/id1405459188
- Scriptable Docs / ListWidget: https://docs.scriptable.app/listwidget/
- Scriptable Docs / WidgetStack: https://docs.scriptable.app/widgetstack/
- Scriptable Docs / args: https://docs.scriptable.app/args/
- Scriptable Docs / URLScheme: https://docs.scriptable.app/urlscheme/
- Scriptable Docs / Script: https://docs.scriptable.app/script/

## License

本项目采用 [MIT License](./LICENSE) 开源。
