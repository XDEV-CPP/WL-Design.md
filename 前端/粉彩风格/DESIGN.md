---
version: 1.0
name: 粉彩风格-design-analysis
description: "粉彩风格：浅色界面，画布 #F1E9E4，主色 #C98FA6，正文色 #2A1E22，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#C98FA6"
  secondary: "#B08D57"
  on-primary: "#000000"
  canvas: "#F1E9E4"
  surface: "#FFF9F6"
  hairline: "#8E8584"
  ink: "#2A1E22"
  muted: "#564A4D"
  faint: "#726768"
  black: "#110C0E"

typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 84px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 52px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 34px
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
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  card: 18px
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
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
    padding: "24px 32px"
---

# 粉彩风格 · 粉彩风格-design-analysis

**定位**：低对比、雾气般的色彩过渡；衬线标题与斜体强调；大幅氛围图像与自然母题

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #C98FA6 | #C98FA6 是雾蓝、玫瑰或暮色紫，#B08D57… |
| secondary | #B08D57 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 7.96:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1E9E4 | #F1E9E4 是雾白或羊皮纸色，#FFF9F6… |
| surface | #FFF9F6 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.15:1 的视觉分层 |
| hairline | #8E8584 | 分隔线、边框与结构线；与 surface 对比度 3.45:1，满足 3:1 非文本边界要求 |
| ink | #2A1E22 | #2A1E22 是深灰褐，#564A4D 是雾灰，#726768… |
| muted | #564A4D | 次级说明、注释与导航非当前项；与 canvas 对比度 7.06:1 |
| faint | #726768 | 占位、元数据与不可用状态；与 surface 对比度 5.22:1 |
| black | #110C0E | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif、Lora, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 400 | 1.05 | 0.02em | 首屏/封面标题 |
| heading | 52px | 500 | 1.12 | 0.02em | 章节标题 |
| title | 34px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 18px | 400 | 1.75 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮、标签 |
| md | 12px | 输入框 |
| lg | 16px | 图像框、卡片 |
| xl | 24px | 大型面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形图标按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠色彩层次 | 背景、长文 |
| 1 | 极浅的暖色阴影 | 卡片、浮层 |
| Floating | 柔和的扩散阴影 | 模态、悬浮卡 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #C98FA6 | #000000 | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #FFF9F6 | #2A1E22 | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #2A1E22 | 14px | 9999px | 16px 32px |  |  |
| icon-button | #FFF9F6 | #2A1E22 |  | 9999px |  |  |  |
| nav-bar | #F1E9E4 | #2A1E22 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #564A4D | 14px |  | 10px 16px |  |  |
| section-header | #F1E9E4 | #2A1E22 | 52px |  | 24px 0 |  |  |
| accent-strip | #B08D57 |  |  | 9999px | 4px |  |  |
| input-field | #FFF9F6 | #2A1E22 | 18px | 12px | 16px 24px |  |  |
| badge | #C98FA6 | #000000 | 12px | 9999px | 6px 10px |  |  |
| tag | #FFF9F6 | #564A4D | 12px | 8px | 6px 10px |  |  |
| card-base | #FFF9F6 | #2A1E22 | 18px | 18px | 32px |  |  |
| card-feature | #F1E9E4 | #2A1E22 | 34px | 18px | 48px |  |  |
| hero-panel | #F1E9E4 | #2A1E22 | 84px | 16px | 96px 64px |  |  |
| footer | #110C0E | #F1E9E4 | 12px |  | 96px 48px |  |  |
| divider | #8E8584 |  |  |  | 1px |  |  |
| ex-hero-stage | #F1E9E4 | #2A1E22 |  | 16px | 64px |  |  |
| ex-gallery-card | #FFF9F6 | #2A1E22 |  | 18px | 32px |  |  |
| ex-editorial-spread | #F1E9E4 | #2A1E22 |  | 12px | 48px |  |  |
| ex-control-strip | #FFF9F6 | #2A1E22 |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #F1E9E4 与图像建立雾一样的低对比
- 标题使用 84px，允许斜体
- 保持大段留白和宽松行高
- 让图像承担情绪，文字保持克制
- 用 #C98FA6 做柔和的重点
- 允许纸张颗粒和轻微柔焦
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8E8584 的 3:1 边界表达层级，再辅以 #FFF9F6 与 #F1E9E4 的轻微明度差

## 禁止

- 不要用高饱和霓虹色
- 不要让正文行高低于 1.6
- 不要用密集卡片网格填满页面
- 不要给所有元素加硬边阴影
- 不要让装饰纹样压过图像
- 不要用过于机械的无衬线标题
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B08D57 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，图像全宽，标题降至 40px |
| Tablet | 640–1023px | 图像与文字上下堆叠，保留大间距 |
| Laptop | 1024–1439px | 不对称双栏，图像越界 |
| Desktop | ≥ 1440px | 内容锁定 1280px，背景图像继续延伸 |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 间距偏大：段落 24–32px，章节 96–128px
- 以不对称的 5:7 或 4:6 分栏为主，最大宽度 1200–1360px
