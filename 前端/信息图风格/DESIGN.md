---
version: 1.0
name: 信息图风格-design-analysis
description: "信息图风格：浅色界面，画布 #EDEFF1，主色 #1F6FB2，正文色 #1B2733，标题字体 IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#1F6FB2"
  secondary: "#E67E22"
  on-primary: "#FFFFFF"
  canvas: "#EDEFF1"
  surface: "#FFFFFF"
  hairline: "#838A92"
  ink: "#1B2733"
  muted: "#47515B"
  faint: "#656E76"
  black: "#0B1014"

typography:
  display:
    fontFamily: "IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 72px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.01em
  heading:
    fontFamily: "IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 45px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.01em
  title:
    fontFamily: "IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 29px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  xl: 14px
  card: 12px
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
    textColor: "{colors.canvas}"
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

# 信息图风格 · 信息图风格-design-analysis

**定位**：强网格与精确对齐；超大标题与编辑式层级；有限色板（黑/白/一强调色）

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F6FB2 | #1F6FB2 是唯一的强调色，#E67E22… |
| secondary | #E67E22 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.28:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EDEFF1 | #EDEFF1 是纸/屏幕底，#FFFFFF 是面板；#838A92… |
| surface | #FFFFFF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.15:1 的视觉分层 |
| hairline | #838A92 | 分隔线、边框与结构线；与 surface 对比度 3.49:1，满足 3:1 非文本边界要求 |
| ink | #1B2733 | #1B2733 是主文字，#47515B 是注释，#656E76… |
| muted | #47515B | 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1 |
| faint | #656E76 | 占位、元数据与不可用状态；与 surface 对比度 5.19:1 |
| black | #0B1014 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：IBM Plex Sans, Inter, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 72px | 600 | 1.05 | -0.01em | 首屏/封面标题 |
| heading | 45px | 700 | 1.12 | -0.01em | 章节标题 |
| title | 29px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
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
| md | 6px | 输入框 |
| lg | 10px | 卡片 |
| xl | 14px | 大面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 版面、图像 |
| 1 | 无阴影，靠边界 | 卡片、浮层 |
| Floating | 硬边偏移阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1F6FB2 | #FFFFFF | 14px | 4px | 6px 14px |  |  |
| button-secondary | #FFFFFF | #1B2733 | 14px | 4px | 6px 14px |  |  |
| button-ghost | transparent | #1B2733 | 14px | 4px | 6px 14px |  |  |
| icon-button | #FFFFFF | #1B2733 |  | 4px |  |  |  |
| nav-bar | #EDEFF1 | #1B2733 | 14px |  | 0 20px |  |  |
| nav-link | transparent | #47515B | 14px |  | 4px 6px |  |  |
| section-header | #EDEFF1 | #1B2733 | 45px |  | 10px 0 |  |  |
| accent-strip | #E67E22 |  |  | 4px | 4px |  |  |
| input-field | #FFFFFF | #1B2733 | 16px | 6px | 6px 10px |  |  |
| badge | #1F6FB2 | #FFFFFF | 12px | 2px | 2px 4px |  |  |
| tag | #FFFFFF | #47515B | 12px | 4px | 2px 4px |  |  |
| card-base | #FFFFFF | #1B2733 | 16px | 12px | 14px |  |  |
| card-feature | #EDEFF1 | #1B2733 | 29px | 12px | 20px |  |  |
| hero-panel | #EDEFF1 | #1B2733 | 72px | 10px | 40px 28px |  |  |
| footer | #0B1014 | #EDEFF1 | 12px |  | 40px 20px |  |  |
| divider | #838A92 |  |  |  | 1px |  |  |
| ex-hero-stage | #EDEFF1 | #1B2733 |  | 10px | 28px |  |  |
| ex-gallery-card | #FFFFFF | #1B2733 |  | 12px | 14px |  |  |
| ex-editorial-spread | #EDEFF1 | #1B2733 |  | 6px | 20px |  |  |
| ex-control-strip | #FFFFFF | #1B2733 |  | 4px | 10px 14px |  |  |

## 必须

- 用 #1F6FB2 做唯一的强调
- 保持严格栏线和基线
- 标题可以使用超大字号
- 用图像裁剪制造节奏
- 让留白与网格对齐
- 用字号和位置建立层级
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #838A92 的 3:1 边界表达层级，再辅以 #FFFFFF 与 #EDEFF1 的轻微明度差

## 禁止

- 不要用超过三种主色
- 不要用柔和阴影
- 不要让标题和正文争夺注意力
- 不要用装饰性字体排正文
- 不要随意打破栏线
- 不要用无意义的图标装饰
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #E67E22 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 40–52px，栏线隐藏 |
| Tablet | 640–1023px | 8 栏，图像跨栏 |
| Laptop | 1024–1439px | 12 栏完整网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 正文 15–17px，行高 1.6–1.7
- 栏间距 24–32px，章节 64–96px
