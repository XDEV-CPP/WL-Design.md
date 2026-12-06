---
version: 1.0
name: 冷抽象-design-analysis
description: "冷抽象：浅色界面，画布 #EFECE5，主色 #D62828，正文色 #111111，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#D62828"
  secondary: "#1D4E89"
  on-primary: "#FFFFFF"
  canvas: "#EFECE5"
  surface: "#FCFAF4"
  hairline: "#898884"
  ink: "#111111"
  muted: "#4F4E4D"
  faint: "#6D6B68"
  black: "#070707"

typography:
  display:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.03em
  heading:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.03em
  title:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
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
  xxs: 8px
  xs: 12px
  sm: 20px
  md: 28px
  lg: 40px
  xl: 56px
  xxl: 80px
  xxxl: 112px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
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
    padding: "0 56px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "12px 20px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "28px 0"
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
    padding: "20px 28px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "8px 12px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 40px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 56px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "112px 80px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "112px 56px"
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
    padding: 80px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 40px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 56px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "28px 40px"
---

# 冷抽象 · 冷抽象-design-analysis

**定位**：基本几何形与模块化网格；有限色板（2–4 色）；清晰边界与硬边

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #D62828 | #D62828 与 #1D4E89… |
| secondary | #1D4E89 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.01:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFECE5 | #EFECE5 是纸/画布底，#FCFAF4 是模块底；#898884… |
| surface | #FCFAF4 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #898884 | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #111111 | #111111 是正文，#4F4E4D 是注释；文字通常左对齐，避免居中造成的松散 |
| muted | #4F4E4D | 次级说明、注释与导航非当前项；与 canvas 对比度 7.04:1 |
| faint | #6D6B68 | 占位、元数据与不可用状态；与 surface 对比度 5.09:1 |
| black | #070707 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 64px | 600 | 1.05 | -0.03em | 首屏/封面标题 |
| heading | 40px | 700 | 1.12 | -0.03em | 章节标题 |
| title | 26px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 12px / 20px / 28px / 40px / 56px / 80px / 112px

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
| 0 | 无阴影，靠边界和色块 | 模块、背景 |
| 1 | 硬边偏移阴影 | 卡片、浮层 |
| Floating | 硬边大偏移阴影 | 模态、重点卡 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #D62828 | #FFFFFF | 14px | 0px | 20px 40px |  |  |
| button-secondary | #FCFAF4 | #111111 | 14px | 0px | 20px 40px |  |  |
| button-ghost | transparent | #111111 | 14px | 0px | 20px 40px |  |  |
| icon-button | #FCFAF4 | #111111 |  | 0px |  |  |  |
| nav-bar | #EFECE5 | #111111 | 14px |  | 0 56px |  |  |
| nav-link | transparent | #4F4E4D | 14px |  | 12px 20px |  |  |
| section-header | #EFECE5 | #111111 | 40px |  | 28px 0 |  |  |
| accent-strip | #1D4E89 |  |  | 0px | 4px |  |  |
| input-field | #FCFAF4 | #111111 | 16px | 4px | 20px 28px |  |  |
| badge | #D62828 | #FFFFFF | 12px | 0px | 8px 12px |  |  |
| tag | #FCFAF4 | #4F4E4D | 12px | 2px | 8px 12px |  |  |
| card-base | #FCFAF4 | #111111 | 16px | 6px | 40px |  |  |
| card-feature | #EFECE5 | #111111 | 26px | 6px | 56px |  |  |
| hero-panel | #EFECE5 | #111111 | 64px | 6px | 112px 80px |  |  |
| footer | #070707 | #EFECE5 | 12px |  | 112px 56px |  |  |
| divider | #898884 |  |  |  | 1px |  |  |
| ex-hero-stage | #EFECE5 | #111111 |  | 6px | 80px |  |  |
| ex-gallery-card | #FCFAF4 | #111111 |  | 6px | 40px |  |  |
| ex-editorial-spread | #EFECE5 | #111111 |  | 4px | 56px |  |  |
| ex-control-strip | #FCFAF4 | #111111 |  | 0px | 28px 40px |  |  |

## 必须

- 用 #D62828 和 #1D4E89 建立有限色板
- 保持统一间距刻度和模块比例
- 使用几何无衬线标题
- 用硬边和清晰边界
- 让留白可测量
- 用编号、网格和重复建立节奏
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #898884 的 3:1 边界表达层级，再辅以 #FCFAF4 与 #EFECE5 的轻微明度差

## 禁止

- 不要使用有机曲线和手绘纹理
- 不要引入超过四种主色
- 不要用柔和阴影和模糊边界
- 不要让文字居中失去轴线
- 不要用装饰性字体
- 不要随意打破网格而不说明原因
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #1D4E89 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 4 栏模块，标题 36–44px |
| Tablet | 640–1023px | 8 栏，模块重排 |
| Laptop | 1024–1439px | 12 栏完整网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 模块间距 16/24/32px，章节 64–96px
