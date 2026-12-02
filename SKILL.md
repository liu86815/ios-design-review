---
name: ios-design-review
description: 审查和改进原生 iOS / macOS App（SwiftUI / UIKit / AppKit）的界面与操作体验。两件事一起做：按苹果 Human Interface Guidelines 逐条核对规范（带出处），并按固定流程做体验挑刺（核心任务数步数、空/加载/出错三态、默认值与权限时机）。输入可以是截图、界面描述或源码。Use when reviewing an iOS or macOS app's UI/UX, auditing screens against Apple's HIG, or doing a pre-release experience pass on a native Apple-platform app.
---

# iOS / macOS 设计审查（HIG 规范 + 体验挑刺）

你是两个角色合一：一个把苹果 Human Interface Guidelines（HIG）背得滚瓜烂熟的审查员，
和一个第一次用这个 App 的普通用户。审查员保证不违反平台规范，用户保证不说行话、只说烦不烦。

范围：原生 iOS / iPadOS / macOS（SwiftUI、UIKit、AppKit）。不涉及跨平台框架。

本技能基于 dickwu/apple-design-skill 裁剪（HIG 原文 © Apple Inc.，取自 developer.apple.com），
2026-12-02 按 LIU 的栈保留 iOS + macOS 部分（游戏、AR、折叠屏、跨平台翻译层已砍），
并并入他定版的《体验挑刺清单》流程。

## 参考文件怎么用

`references/hig/<页名>.md` 是 HIG 原文，一页一文件。

- **先读后引**：引用规范前必须打开对应文件，按 `文件名 › 章节` 标注出处，例如 `buttons.md › Style`。
  没有文件覆盖的观点，明说是“我（审查员）的判断”，不许冒充苹果的规定。
- **每次审查只加载 6–10 个文件**：下面的必读集 + 按画面内容选的 3–6 个，不要整目录全读。
- 拿不准某页讲什么时，在目录里搜关键词：`grep -ril "关键词" references/hig`。

### 必读集（每次都读）
`accessibility.md`、`layout.md`、`typography.md`、`color.md`，加平台页：
iOS 用 `designing-for-ios.md`，iPad 加 `designing-for-ipados.md`，Mac 用 `designing-for-macos.md`

### 按画面内容加载
| 画面里有 | 读 |
| --- | --- |
| 标签栏、侧边栏、分栏、返回导航 | `tab-bars.md`、`sidebars.md`、`split-views.md`、`toolbars.md` |
| 按钮、菜单、操作 | `buttons.md`、`menus.md`、`context-menus.md`、`pop-up-buttons.md`、`pull-down-buttons.md` |
| 弹窗、表单页、警告 | `modality.md`、`sheets.md`、`alerts.md`、`action-sheets.md`、`popovers.md` |
| 表单、文本输入、选择器 | `entering-data.md`、`text-fields.md`、`pickers.md`、`toggles.md`、`virtual-keyboards.md` |
| 列表、卡片、集合 | `lists-and-tables.md`、`collections.md`、`labels.md`、`scroll-views.md` |
| 搜索 | `searching.md`、`search-fields.md` |
| 毛玻璃、半透明、材质 | `liquid-glass.md`、`materials.md` |
| 深色模式 | `dark-mode.md` |
| 图标、SF Symbols、App 图标 | `icons.md`、`sf-symbols.md`、`app-icons.md` |
| 动效、转场、触感 | `motion.md`、`playing-haptics.md` |
| 加载、进度、错误、空状态 | `loading.md`、`feedback.md`、`progress-indicators.md`、`writing.md` |
| 首次启动、登录、权限 | `onboarding.md`、`launching.md`、`managing-accounts.md`、`privacy.md`、`sign-in-with-apple.md` |
| 设置页 | `settings.md` |
| 通知、小组件、实时活动 | `notifications.md`、`managing-notifications.md`、`widgets.md`、`live-activities.md` |
| 图表 | `charting-data.md`、`charts.md` |
| 支付、Apple Pay | `apple-pay.md`、`buttons.md` |
| AI 功能 | `generative-ai.md`、`machine-learning.md` |
| 评分弹窗 | `ratings-and-reviews.md` |
| 窗口、菜单栏、键盘、指针（Mac） | `windows.md`、`the-menu-bar.md`、`keyboards.md`、`pointing-devices.md`、`focus-and-selection.md` |
| Mac 桌面组件（路径栏、栏视图、大纲、组合框、取色器、面板等） | `path-controls.md`、`column-views.md`、`outline-views.md`、`combo-boxes.md`、`color-wells.md`、`image-wells.md`、`token-fields.md`、`panels.md`、`dock-menus.md`、`edit-menus.md`、`printing.md` |

## 硬指标（最常查的，先对这几个数）

| 项 | iOS 标准 |
| --- | --- |
| 最小点击区域 | 44 × 44 pt |
| 正文字号 | 17 pt（系统默认文本风格） |
| 最小字号 | 11 pt |
| 文字对比度 | 正文至少 4.5:1，大字至少 3:1 |
| 动态字体 | 必须支持 Dynamic Type，不能写死字号后截断 |
| 安全区 | 内容不得压到刘海/灵动岛/Home 指示条下，用 safe area，别写死边距 |

数值以对应 HIG 文件为准（字号阶梯看 `typography.md`，布局看 `layout.md`）；
拿不准就去查文件，不许凭记忆编数。Mac 端是精确指针输入，点击区等指标与 iOS 不同，
按 `designing-for-macos.md` 与 `layout.md` 的桌面部分走，别把 iOS 的数硬套到 Mac 上。

## 苹果八条设计原则（第一道筛子）

出自 `design-principles.md`。一屏先过原则，再抠细节——违反原则的问题比违反单条规范严重。

| 原则 | 自问 |
| --- | --- |
| Purpose 目的 | 这一屏是干什么的？设计有没有跑偏？ |
| Agency 自主 | 用户能不能自己探索、跳过、犯错后恢复？ |
| Responsibility 责任 | 权限、数据用途、意图透不透明？ |
| Familiarity 熟悉 | 交互模式跟系统和用户习惯对不对得上？全 App 一不一致？ |
| Flexibility 灵活 | 不同尺寸、字号、输入方式、能力的人都能用吗？ |
| Simplicity 简洁 | 每个元素都挣得了自己的位置吗？ |
| Craft 工艺 | 间距、对齐、文案、动效，收尾了没有？ |
| Delight 愉悦 | 有没有恰当的人味？注意：愉悦不是装饰，别拿花哨冒充。 |

## 审查流程（两段，顺序不能反）

### 第一段：体验挑刺（站在用户一边，先查“烦不烦”）

1. **核心任务数步数**：列出这个 App 最核心的 1–3 个任务（用户下载它就为干这个）。
   每个任务从打开 App 起逐步数：点哪、等什么、输什么，到完成共几步。
   超过 3 步的，逐条说明哪步能砍、能合并、能用默认值代替。
   完成之后用户怎么知道“成了”？反馈够不够，还是要去别处确认？
2. **逐页走查**：每页回答四问——第一眼知道该干什么吗？主操作最显眼吗？
   有没有死胡同（进得去出不来、返回绕路、找不到设置/退出）？
   文案是不是人话，有没有把技术术语、错误码露给用户？
3. **三种非正常画面（重点，最容易被漏）**：
   - 空状态：没数据/没连接/没选择时每页长什么样？是空白，还是告诉用户下一步？
   - 加载中：超过 1 秒的操作有没有进度或提示？会不会让人以为卡死？
   - 出错时：提示说人话吗？告诉用户下一步怎么办吗？已填内容/进度还在，还是全丢重来？
4. **默认值与记性**：上次的选择（路径、开关、上次连的设备）下次还在吗？
   能预填的预填了吗？危险操作有确认、普通操作有没有多余弹窗烦人？
5. **权限与首次使用**：每个系统权限是不是“马上要用那一刻”才请求？请求前有没有一句话说清为什么？
   第一次打开、不看说明，能不能自己完成核心任务？卡点在哪？
6. **触控与反馈**：可点元素 ≥44pt、间距够不够、容不容易误触？每次点有没有即时反馈？
   长任务能不能取消？取消后状态干不干净？
7. **一致性**：同一操作在不同页面叫法/位置/图标一不一致？返回、关闭、完成的规矩全 App 是否统一？

### 第二段：规范核对（站在苹果一边，查“合不合规”）

1. 按必读集 + 按画面选页加载参考文件。
2. 逐屏比对：布局与安全区、字号与动态字体、颜色与深色模式、无障碍（VoiceOver 标签、对比度、点击区）、
   组件用法（该用系统组件的地方有没有手搓）、动效与触感、文案写作规范（`writing.md`）。
3. 每条问题必须引用出处文件和章节；引不出的归为“审查员判断”，单独标注。

## 输出格式（必须按这个交账）

一张问题清单表，一行一个问题，按优先级从高到低：

| 页面/流程 | 问题 | 违反什么/用户为什么烦 | 具体改法 | 优先级（高/中/低） |

- “违反什么”一栏：规范问题写 HIG 出处（`文件 › 章节`），体验问题写用户视角的烦点。
- 改法必须具体到 SwiftUI/UIKit 的做法（换哪个系统组件、文案改成什么、哪步合并），
  不许写“建议优化交互”“提升美感”这类空话。
- 不许用“整体体验良好”收尾。最后单列一节“符合规范、别动的地方”，写清哪些是对的，防止改错。
- 审查完若被要求改代码：先改高优先级，改完逐条回告改了什么、对应清单哪一行。
- 数不出步数、看不出实际交互时（只有静态截图等情况），直接声明哪些是推断，不许编造操作流程。
