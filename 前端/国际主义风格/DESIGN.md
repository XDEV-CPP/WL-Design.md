---
version: 1.0
name: 国际主义风格-design-analysis
description: "国际主义风格：浅色界面，画布 #F2F2EF，主色 #D0021B，正文色 #111111，标题字体 Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#D0021B"
  secondary: "#111111"
  on-primary: "#FFFFFF"
  canvas: "#F2F2EF"
  surface: "#FFFFFF"
  hairline: "#8C8C8B"
  ink: "#111111"
  muted: "#515151"
  faint: "#6E6E6D"
  black: "#070707"

typography:
  display:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.04em
  heading:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 45px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.04em
  title:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 29px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  ui:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 0px
  sm: 2px
  md: 4px
  lg: 6px
  xl: 8px
  card: 6px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 14px
  md: 20px
  lg: 28px
  xl: 40px
  xxl: 56px
  xxxl: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 40px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 14px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "20px 0"
    minHeight: 44px
  accent-strip:
    backgroundColor: "{colors.secondary}"
    height: 4px
    rounded: "{rounded.xs}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.faint}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "14px 20px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "4px 8px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 28px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 40px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "80px 56px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "80px 40px"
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
    padding: 56px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 28px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 40px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "20px 28px"
---

# 国际主义风格 · 国际主义风格-design-analysis

**定位**：强网格与精确对齐；超大标题与编辑式层级；有限色板（黑/白/一强调色）

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #D0021B | #D0021B 是唯一的强调色，#111111… |
| secondary | #111111 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.67:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F2F2EF | #F2F2EF 是纸/屏幕底，#FFFFFF 是面板；#8C8C8B… |
| surface | #FFFFFF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8C8C8B | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #111111 | #111111 是主文字，#515151 是注释，#6E6E6D… |
| muted | #515151 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.08:1 |
| faint | #6E6E6D | 占位、元数据与不可用状态；与 surface 对比度 5.10:1 |
| black | #070707 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif、Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 72px | 700 | 1.05 | -0.04em | 首屏/封面标题 |
| heading | 45px | 800 | 1.12 | -0.04em | 章节标题 |
| title | 29px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.6 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 2px | 按钮 |
| md | 4px | 输入框 |
| lg | 6px | 卡片 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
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
| button-primary | #D0021B | #FFFFFF | 14px | 0px | 14px 28px |  |  |
| button-secondary | #FFFFFF | #111111 | 14px | 0px | 14px 28px |  |  |
| button-ghost | transparent | #111111 | 14px | 0px | 14px 28px |  |  |
| icon-button | #FFFFFF | #111111 |  | 0px |  |  |  |
| nav-bar | #F2F2EF | #111111 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #515151 | 14px |  | 8px 14px |  |  |
| section-header | #F2F2EF | #111111 | 45px |  | 20px 0 |  |  |
| accent-strip | #111111 |  |  | 0px | 4px |  |  |
| input-field | #FFFFFF | #111111 | 16px | 4px | 14px 20px |  |  |
| badge | #D0021B | #FFFFFF | 12px | 0px | 4px 8px |  |  |
| tag | #FFFFFF | #515151 | 12px | 2px | 4px 8px |  |  |
| card-base | #FFFFFF | #111111 | 16px | 6px | 28px |  |  |
| card-feature | #F2F2EF | #111111 | 29px | 6px | 40px |  |  |
| hero-panel | #F2F2EF | #111111 | 72px | 6px | 80px 56px |  |  |
| footer | #070707 | #F2F2EF | 12px |  | 80px 40px |  |  |
| divider | #8C8C8B |  |  |  | 1px |  |  |
| ex-hero-stage | #F2F2EF | #111111 |  | 6px | 56px |  |  |
| ex-gallery-card | #FFFFFF | #111111 |  | 6px | 28px |  |  |
| ex-editorial-spread | #F2F2EF | #111111 |  | 4px | 40px |  |  |
| ex-control-strip | #FFFFFF | #111111 |  | 0px | 20px 28px |  |  |

## 必须

- 用 #D0021B 做唯一的强调
- 保持严格栏线和基线
- 标题可以使用超大字号
- 用图像裁剪制造节奏
- 让留白与网格对齐
- 用字号和位置建立层级
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8C8C8B 的 3:1 边界表达层级，再辅以 #FFFFFF 与 #F2F2EF 的轻微明度差

## 禁止

- 不要用超过三种主色
- 不要用柔和阴影
- 不要让标题和正文争夺注意力
- 不要用装饰性字体排正文
- 不要随意打破栏线
- 不要用无意义的图标装饰
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #111111 强调条上直接排正文；强调条只承担图形层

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
