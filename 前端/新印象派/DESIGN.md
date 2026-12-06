---
version: 1.0
name: 新印象派-design-analysis
description: "新印象派：浅色界面，画布 #EDEAE1，主色 #4F7F9E，正文色 #26303A，标题字体 Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#4F7F9E"
  secondary: "#D9A441"
  on-primary: "#000000"
  canvas: "#EDEAE1"
  surface: "#FCFAF2"
  hairline: "#848789"
  ink: "#26303A"
  muted: "#474E55"
  faint: "#656A6F"
  black: "#0F1317"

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
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  xl: 14px
  card: 12px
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
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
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
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.sm}"
    padding: "20px 28px"
---

# 新印象派 · 新印象派-design-analysis

**定位**：低对比、雾气般的色彩过渡；衬线标题与斜体强调；大幅氛围图像与自然母题

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #4F7F9E | #4F7F9E 是雾蓝、玫瑰或暮色紫，#D9A441… |
| secondary | #D9A441 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 4.86:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EDEAE1 | #EDEAE1 是雾白或羊皮纸色，#FCFAF2… |
| surface | #FCFAF2 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.15:1 的视觉分层 |
| hairline | #848789 | 分隔线、边框与结构线；与 surface 对比度 3.46:1，满足 3:1 非文本边界要求 |
| ink | #26303A | #26303A 是深灰褐，#474E55 是雾灰，#656A6F… |
| muted | #474E55 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1 |
| faint | #656A6F | 占位、元数据与不可用状态；与 surface 对比度 5.23:1 |
| black | #0F1317 | 最深色，用于页脚、深色区块或焦墨式文字 |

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
| xs | 2px | 小标签 |
| sm | 4px | 按钮、标签 |
| md | 6px | 输入框 |
| lg | 10px | 图像框、卡片 |
| xl | 14px | 大型面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠色彩层次 | 背景、长文 |
| 1 | 极浅的暖色阴影 | 卡片、浮层 |
| Floating | 柔和的扩散阴影 | 模态、悬浮卡 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #4F7F9E | #000000 | 14px | 4px | 14px 28px |  |  |
| button-secondary | #FCFAF2 | #26303A | 14px | 4px | 14px 28px |  |  |
| button-ghost | transparent | #26303A | 14px | 4px | 14px 28px |  |  |
| icon-button | #FCFAF2 | #26303A |  | 4px |  |  |  |
| nav-bar | #EDEAE1 | #26303A | 14px |  | 0 40px |  |  |
| nav-link | transparent | #474E55 | 14px |  | 8px 14px |  |  |
| section-header | #EDEAE1 | #26303A | 45px |  | 20px 0 |  |  |
| accent-strip | #D9A441 |  |  | 4px | 4px |  |  |
| input-field | #FCFAF2 | #26303A | 16px | 6px | 14px 20px |  |  |
| badge | #4F7F9E | #000000 | 12px | 2px | 4px 8px |  |  |
| tag | #FCFAF2 | #474E55 | 12px | 4px | 4px 8px |  |  |
| card-base | #FCFAF2 | #26303A | 16px | 12px | 28px |  |  |
| card-feature | #EDEAE1 | #26303A | 29px | 12px | 40px |  |  |
| hero-panel | #EDEAE1 | #26303A | 72px | 10px | 80px 56px |  |  |
| footer | #0F1317 | #EDEAE1 | 12px |  | 80px 40px |  |  |
| divider | #848789 |  |  |  | 1px |  |  |
| ex-hero-stage | #EDEAE1 | #26303A |  | 10px | 56px |  |  |
| ex-gallery-card | #FCFAF2 | #26303A |  | 12px | 28px |  |  |
| ex-editorial-spread | #EDEAE1 | #26303A |  | 6px | 40px |  |  |
| ex-control-strip | #FCFAF2 | #26303A |  | 4px | 20px 28px |  |  |

## 必须

- 用 #EDEAE1 与图像建立雾一样的低对比
- 标题使用 72px，允许斜体
- 保持大段留白和宽松行高
- 让图像承担情绪，文字保持克制
- 用 #4F7F9E 做柔和的重点
- 允许纸张颗粒和轻微柔焦
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #848789 的 3:1 边界表达层级，再辅以 #FCFAF2 与 #EDEAE1 的轻微明度差

## 禁止

- 不要用高饱和霓虹色
- 不要让正文行高低于 1.6
- 不要用密集卡片网格填满页面
- 不要给所有元素加硬边阴影
- 不要让装饰纹样压过图像
- 不要用过于机械的无衬线标题
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #D9A441 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，图像全宽，标题降至 40px |
| Tablet | 640–1023px | 图像与文字上下堆叠，保留大间距 |
| Laptop | 1024–1439px | 不对称双栏，图像越界 |
| Desktop | ≥ 1440px | 内容锁定 1280px，背景图像继续延伸 |

## 其他参数

- 间距偏大：段落 24–32px，章节 96–128px； 卡片内边距 32–48px
- 以不对称的 5:7 或 4:6 分栏为主，最大宽度 1200–1360px
