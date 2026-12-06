---
version: 1.0
name: 日本平面设计-design-analysis
description: "日本平面设计：浅色界面，画布 #F3ECDF，主色 #2F4B7C，正文色 #1D1D1B，标题字体 Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#2F4B7C"
  secondary: "#C8452F"
  on-primary: "#FFFFFF"
  canvas: "#F3ECDF"
  surface: "#FDFAF4"
  hairline: "#8C8881"
  ink: "#1D1D1B"
  muted: "#504E4A"
  faint: "#6E6B65"
  black: "#0C0C0B"

typography:
  display:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0.04em
  heading:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.04em
  title:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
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

# 日本平面设计 · 日本平面设计-design-analysis

**定位**：强网格与精确对齐；超大标题与编辑式层级；有限色板（黑/白/一强调色）

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2F4B7C | #2F4B7C 是唯一的强调色，#C8452F… |
| secondary | #C8452F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 8.68:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F3ECDF | #F3ECDF 是纸/屏幕底，#FDFAF4 是面板；#8C8881… |
| surface | #FDFAF4 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8C8881 | 分隔线、边框与结构线；与 surface 对比度 3.39:1，满足 3:1 非文本边界要求 |
| ink | #1D1D1B | #1D1D1B 是主文字，#504E4A 是注释，#6E6B65… |
| muted | #504E4A | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #6E6B65 | 占位、元数据与不可用状态；与 surface 对比度 5.10:1 |
| black | #0C0C0B | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 64px | 600 | 1.1 | 0.04em | 首屏/封面标题 |
| heading | 40px | 700 | 1.12 | 0.04em | 章节标题 |
| title | 26px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.8 | 0.01em | 正文段落 |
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
| button-primary | #2F4B7C | #FFFFFF | 14px | 0px | 14px 28px |  |  |
| button-secondary | #FDFAF4 | #1D1D1B | 14px | 0px | 14px 28px |  |  |
| button-ghost | transparent | #1D1D1B | 14px | 0px | 14px 28px |  |  |
| icon-button | #FDFAF4 | #1D1D1B |  | 0px |  |  |  |
| nav-bar | #F3ECDF | #1D1D1B | 14px |  | 0 40px |  |  |
| nav-link | transparent | #504E4A | 14px |  | 8px 14px |  |  |
| section-header | #F3ECDF | #1D1D1B | 40px |  | 20px 0 |  |  |
| accent-strip | #C8452F |  |  | 0px | 4px |  |  |
| input-field | #FDFAF4 | #1D1D1B | 17px | 4px | 14px 20px |  |  |
| badge | #2F4B7C | #FFFFFF | 12px | 0px | 4px 8px |  |  |
| tag | #FDFAF4 | #504E4A | 12px | 2px | 4px 8px |  |  |
| card-base | #FDFAF4 | #1D1D1B | 17px | 6px | 28px |  |  |
| card-feature | #F3ECDF | #1D1D1B | 26px | 6px | 40px |  |  |
| hero-panel | #F3ECDF | #1D1D1B | 64px | 6px | 80px 56px |  |  |
| footer | #0C0C0B | #F3ECDF | 12px |  | 80px 40px |  |  |
| divider | #8C8881 |  |  |  | 1px |  |  |
| ex-hero-stage | #F3ECDF | #1D1D1B |  | 6px | 56px |  |  |
| ex-gallery-card | #FDFAF4 | #1D1D1B |  | 6px | 28px |  |  |
| ex-editorial-spread | #F3ECDF | #1D1D1B |  | 4px | 40px |  |  |
| ex-control-strip | #FDFAF4 | #1D1D1B |  | 0px | 20px 28px |  |  |

## 必须

- 用 #2F4B7C 做唯一的强调
- 保持严格栏线和基线
- 标题可以使用超大字号
- 用图像裁剪制造节奏
- 让留白与网格对齐
- 用字号和位置建立层级
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8C8881 的 3:1 边界表达层级，再辅以 #FDFAF4 与 #F3ECDF 的轻微明度差

## 禁止

- 不要用超过三种主色
- 不要用柔和阴影
- 不要让标题和正文争夺注意力
- 不要用装饰性字体排正文
- 不要随意打破栏线
- 不要用无意义的图标装饰
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C8452F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 40–52px，栏线隐藏 |
| Tablet | 640–1023px | 8 栏，图像跨栏 |
| Laptop | 1024–1439px | 12 栏完整网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 栏间距 24–32px，章节 64–96px
