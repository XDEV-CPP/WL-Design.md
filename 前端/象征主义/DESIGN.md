---
version: 1.0
name: 象征主义-design-analysis
description: "象征主义：浅色界面，画布 #EEE9DE，主色 #6F7F5A，正文色 #231F1A，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#6F7F5A"
  secondary: "#8B6F9E"
  on-primary: "#000000"
  canvas: "#EEE9DE"
  surface: "#FBF7EE"
  hairline: "#8A857D"
  ink: "#231F1A"
  muted: "#514C46"
  faint: "#6D6962"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 80px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 50px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.75
    letterSpacing: 0.01em
  ui:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 2px
  sm: 6px
  md: 10px
  lg: 16px
  xl: 24px
  card: 20px
  full: 9999px

spacing:
  xxs: 6px
  xs: 10px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  xxl: 64px
  xxxl: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 48px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "10px 16px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "24px 0"
    minHeight: 44px
  accent-strip:
    backgroundColor: "{colors.secondary}"
    height: 4px
    rounded: "{rounded.md}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.faint}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "16px 24px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "6px 10px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "6px 10px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 32px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 48px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "96px 64px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "96px 48px"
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
    padding: 64px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 32px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 48px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "24px 32px"
---

# 象征主义 · 象征主义-design-analysis

**定位**：低对比、雾气般的色彩过渡；衬线标题与斜体强调；大幅氛围图像与自然母题

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6F7F5A | #6F7F5A 是雾蓝、玫瑰或暮色紫，#8B6F9E… |
| secondary | #8B6F9E | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 4.86:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EEE9DE | #EEE9DE 是雾白或羊皮纸色，#FBF7EE… |
| surface | #FBF7EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8A857D | 分隔线、边框与结构线；与 surface 对比度 3.43:1，满足 3:1 非文本边界要求 |
| ink | #231F1A | #231F1A 是深灰褐，#514C46 是雾灰，#6D6962… |
| muted | #514C46 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1 |
| faint | #6D6962 | 占位、元数据与不可用状态；与 surface 对比度 5.11:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif、Lora, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 80px | 400 | 1.05 | 0.02em | 首屏/封面标题 |
| heading | 50px | 500 | 1.12 | 0.02em | 章节标题 |
| title | 32px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 18px | 400 | 1.75 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 6px | 按钮、标签 |
| md | 10px | 输入框 |
| lg | 16px | 图像框、卡片 |
| xl | 24px | 大型面板 |
| card | 20px | 标准卡片 |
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
| button-primary | #6F7F5A | #000000 | 14px | 10px | 16px 32px |  |  |
| button-secondary | #FBF7EE | #231F1A | 14px | 10px | 16px 32px |  |  |
| button-ghost | transparent | #231F1A | 14px | 10px | 16px 32px |  |  |
| icon-button | #FBF7EE | #231F1A |  | 10px |  |  |  |
| nav-bar | #EEE9DE | #231F1A | 14px |  | 0 48px |  |  |
| nav-link | transparent | #514C46 | 14px |  | 10px 16px |  |  |
| section-header | #EEE9DE | #231F1A | 50px |  | 24px 0 |  |  |
| accent-strip | #8B6F9E |  |  | 10px | 4px |  |  |
| input-field | #FBF7EE | #231F1A | 18px | 10px | 16px 24px |  |  |
| badge | #6F7F5A | #000000 | 12px | 6px | 6px 10px |  |  |
| tag | #FBF7EE | #514C46 | 12px | 6px | 6px 10px |  |  |
| card-base | #FBF7EE | #231F1A | 18px | 20px | 32px |  |  |
| card-feature | #EEE9DE | #231F1A | 32px | 20px | 48px |  |  |
| hero-panel | #EEE9DE | #231F1A | 80px | 16px | 96px 64px |  |  |
| footer | #0E0C0A | #EEE9DE | 12px |  | 96px 48px |  |  |
| divider | #8A857D |  |  |  | 1px |  |  |
| ex-hero-stage | #EEE9DE | #231F1A |  | 16px | 64px |  |  |
| ex-gallery-card | #FBF7EE | #231F1A |  | 20px | 32px |  |  |
| ex-editorial-spread | #EEE9DE | #231F1A |  | 10px | 48px |  |  |
| ex-control-strip | #FBF7EE | #231F1A |  | 10px | 24px 32px |  |  |

## 必须

- 用 #EEE9DE 与图像建立雾一样的低对比
- 标题使用 80px，允许斜体
- 保持大段留白和宽松行高
- 让图像承担情绪，文字保持克制
- 用 #6F7F5A 做柔和的重点
- 允许纸张颗粒和轻微柔焦
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8A857D 的 3:1 边界表达层级，再辅以 #FBF7EE 与 #EEE9DE 的轻微明度差

## 禁止

- 不要用高饱和霓虹色
- 不要让正文行高低于 1.6
- 不要用密集卡片网格填满页面
- 不要给所有元素加硬边阴影
- 不要让装饰纹样压过图像
- 不要用过于机械的无衬线标题
- 不要把 10px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #8B6F9E 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，图像全宽，标题降至 40px |
| Tablet | 640–1023px | 图像与文字上下堆叠，保留大间距 |
| Laptop | 1024–1439px | 不对称双栏，图像越界 |
| Desktop | ≥ 1440px | 内容锁定 1280px，背景图像继续延伸 |

## 其他参数

- 间距偏大：段落 24–32px，章节 96–128px
- 以不对称的 5:7 或 4:6 分栏为主，最大宽度 1200–1360px
