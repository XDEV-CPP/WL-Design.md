---
version: 1.0
name: 赛博字体-design-analysis
description: "赛博字体：深色界面，画布 #070A12，主色 #00F0FF，正文色 #E8F6FF，标题字体 Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 12px。"

colors:
  primary: "#00F0FF"
  secondary: "#FF2A6D"
  on-primary: "#000000"
  canvas: "#070A12"
  surface: "#1D2432"
  hairline: "#666E76"
  ink: "#E8F6FF"
  muted: "#A5B0B8"
  faint: "#828C94"
  black: "#000000"

typography:
  display:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 84px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: 0.08em
  heading:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.08em
  title:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 18px
  card: 14px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 6px
  md: 10px
  lg: 14px
  xl: 20px
  xxl: 28px
  xxxl: 40px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 20px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 6px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "10px 0"
    minHeight: 44px
  accent-strip:
    backgroundColor: "{colors.secondary}"
    height: 4px
    rounded: "{rounded.sm}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.faint}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "6px 10px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "2px 4px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "2px 4px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 14px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 20px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "40px 28px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    padding: "40px 20px"
  divider:
    backgroundColor: "{colors.hairline}"
    height: 1px
  # ─── Examples (illustrative) — kit-mirror surfaces ───
  ex-hero-stage:
    description: "首屏分栏：标题与主视觉并置。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: 28px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 14px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 20px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
---

# 赛博字体 · 赛博字体-design-analysis

**定位**：文字作为主视觉；超大字标与极端字距；字体混排与字形裁切

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00F0FF | #00F0FF 是字形的强调色，#FF2A6D… |
| secondary | #FF2A6D | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 14.91:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #070A12 | #070A12 是纸/屏幕底，#1D2432… |
| surface | #1D2432 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.27:1 的视觉分层 |
| hairline | #666E76 | 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求 |
| ink | #E8F6FF | #E8F6FF 是主文字，#A5B0B8 是注释，#828C94… |
| muted | #A5B0B8 | 次级说明、注释与导航非当前项；与 canvas 对比度 8.95:1 |
| faint | #828C94 | 占位、元数据与不可用状态；与 surface 对比度 4.54:1 |
| black | #000000 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif、Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 600 | 1.05 | 0.08em | 首屏/封面标题 |
| heading | 52px | 700 | 1.12 | 0.08em | 章节标题 |
| title | 34px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 6px / 10px / 14px / 20px / 28px / 40px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 4px | 按钮 |
| md | 8px | 输入框 |
| lg | 12px | 字块 |
| xl | 18px | 大面板 |
| card | 14px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 文字、背景 |
| 1 | 无阴影，靠字重和色块 | 字块、浮层 |
| Floating | 硬边偏移阴影 | 模态、重点字块 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #00F0FF | #000000 | 14px | 4px | 6px 14px |  |  |
| button-secondary | #1D2432 | #E8F6FF | 14px | 4px | 6px 14px |  |  |
| button-ghost | transparent | #E8F6FF | 14px | 4px | 6px 14px |  |  |
| icon-button | #1D2432 | #E8F6FF |  | 4px |  |  |  |
| nav-bar | #070A12 | #E8F6FF | 14px |  | 0 20px |  |  |
| nav-link | transparent | #A5B0B8 | 14px |  | 4px 6px |  |  |
| section-header | #070A12 | #E8F6FF | 52px |  | 10px 0 |  |  |
| accent-strip | #FF2A6D |  |  | 4px | 4px |  |  |
| input-field | #1D2432 | #E8F6FF | 16px | 8px | 6px 10px |  |  |
| badge | #00F0FF | #000000 | 12px | 2px | 2px 4px |  |  |
| tag | #1D2432 | #A5B0B8 | 12px | 4px | 2px 4px |  |  |
| card-base | #1D2432 | #E8F6FF | 16px | 14px | 14px |  |  |
| card-feature | #070A12 | #E8F6FF | 34px | 14px | 20px |  |  |
| hero-panel | #070A12 | #E8F6FF | 84px | 12px | 40px 28px |  |  |
| footer | #000000 | #E8F6FF | 12px |  | 40px 20px |  |  |
| divider | #666E76 |  |  |  | 1px |  |  |
| ex-hero-stage | #070A12 | #E8F6FF |  | 12px | 28px |  |  |
| ex-gallery-card | #1D2432 | #E8F6FF |  | 14px | 14px |  |  |
| ex-editorial-spread | #070A12 | #E8F6FF |  | 8px | 20px |  |  |
| ex-control-strip | #1D2432 | #E8F6FF |  | 4px | 10px 14px |  |  |

## 必须

- 让文字成为主视觉
- 用字距和字重建立层级
- 保持基线网格
- 限制色彩，突出字形
- 为正文保留可读性
- 用编号和标点建立节奏
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #666E76 的 3:1 边界表达层级，再辅以 #1D2432 与 #070A12 的轻微明度差

## 禁止

- 不要让所有文字都超大
- 不要用过多字体家族
- 不要用低对比灰字排正文
- 不要让字距破坏可读性
- 不要用阴影替代字形对比
- 不要忽略移动端换行
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #FF2A6D 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 44–56px，字距收紧 |
| Tablet | 640–1023px | 双栏，标题跨栏 |
| Laptop | 1024–1439px | 完整基线网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 正文保持 15–17px 和 1.6 行高
- 以基线网格为核心：行高 24/32px，栏间距 24–32px，章节 64–112px
