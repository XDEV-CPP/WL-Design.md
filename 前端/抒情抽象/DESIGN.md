---
version: 1.0
name: 抒情抽象-design-analysis
description: "抒情抽象：浅色界面，画布 #ECEAE4，主色 #6D8FB8，正文色 #2A3038，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 16px。"

colors:
  primary: "#6D8FB8"
  secondary: "#C98B9A"
  on-primary: "#000000"
  canvas: "#ECEAE4"
  surface: "#FCFBF7"
  hairline: "#858788"
  ink: "#2A3038"
  muted: "#494D53"
  faint: "#676A6E"
  black: "#111316"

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
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  card: 18px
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
    rounded: "{rounded.full}"
    padding: "20px 40px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "20px 40px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "20px 40px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    size: 48px
    minHeight: 48px
    minWidth: 48px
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
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "28px 0"
    minHeight: 48px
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
    padding: "20px 28px"
    minHeight: 48px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
    padding: "28px 40px"
---

# 抒情抽象 · 抒情抽象-design-analysis

**定位**：高饱和、强对比；粗体/压缩字体与夸张比例；不对称、倾斜、切割的构图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6D8FB8 | #6D8FB8 是情绪最响的一声，#C98B9A… |
| secondary | #C98B9A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 6.27:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #ECEAE4 | #ECEAE4 是纸/画布色，#FCFBF7 是略亮的色块；#111316… |
| surface | #FCFBF7 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.16:1 的视觉分层 |
| hairline | #858788 | 分隔线、边框与结构线；与 surface 对比度 3.49:1，满足 3:1 非文本边界要求 |
| ink | #2A3038 | #2A3038 是深色文字，#494D53 用于次级信息；在深色块上反转。文字必须清晰，不能被笔触吞没 |
| muted | #494D53 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #676A6E | 占位、元数据与不可用状态；与 surface 对比度 5.25:1 |
| black | #111316 | 最深色，用于页脚、深色区块或焦墨式文字 |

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
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 卡片 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮、圆形图标 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面色块 + 粗边界 | 背景、海报 |
| 1 | 硬边阴影（无模糊） | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #6D8FB8 | #000000 | 14px | 9999px | 20px 40px |  |  |
| button-secondary | #FCFBF7 | #2A3038 | 14px | 9999px | 20px 40px |  |  |
| button-ghost | transparent | #2A3038 | 14px | 9999px | 20px 40px |  |  |
| icon-button | #FCFBF7 | #2A3038 |  | 9999px |  |  |  |
| nav-bar | #ECEAE4 | #2A3038 | 14px |  | 0 56px |  |  |
| nav-link | transparent | #494D53 | 14px |  | 12px 20px |  |  |
| section-header | #ECEAE4 | #2A3038 | 40px |  | 28px 0 |  |  |
| accent-strip | #C98B9A |  |  | 9999px | 4px |  |  |
| input-field | #FCFBF7 | #2A3038 | 16px | 12px | 20px 28px |  |  |
| badge | #6D8FB8 | #000000 | 12px | 9999px | 8px 12px |  |  |
| tag | #FCFBF7 | #494D53 | 12px | 8px | 8px 12px |  |  |
| card-base | #FCFBF7 | #2A3038 | 16px | 18px | 40px |  |  |
| card-feature | #ECEAE4 | #2A3038 | 26px | 18px | 56px |  |  |
| hero-panel | #ECEAE4 | #2A3038 | 64px | 16px | 112px 80px |  |  |
| footer | #111316 | #ECEAE4 | 12px |  | 112px 56px |  |  |
| divider | #858788 |  |  |  | 1px |  |  |
| ex-hero-stage | #ECEAE4 | #2A3038 |  | 16px | 80px |  |  |
| ex-gallery-card | #FCFBF7 | #2A3038 |  | 18px | 40px |  |  |
| ex-editorial-spread | #ECEAE4 | #2A3038 |  | 12px | 56px |  |  |
| ex-control-strip | #FCFBF7 | #2A3038 |  | 9999px | 28px 40px |  |  |

## 必须

- 用 #6D8FB8 制造一个明确的情绪爆点
- 标题使用 64px 的粗体/压缩形态
- 用硬边阴影和粗边界代替柔和阴影
- 允许一处旋转或错位
- 保持正文可读
- 用色块建立层级
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #858788 的 3:1 边界表达层级，再辅以 #FCFBF7 与 #ECEAE4 的轻微明度差

## 禁止

- 不要让每屏都有三个以上爆点
- 不要用柔和、低对比的阴影
- 不要让正文被色块吞没
- 不要用过多装饰字体
- 不要让旋转影响阅读
- 不要把所有元素都做得同样响
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C98B9A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，旋转和重叠减少，标题 40–48px |
| Tablet | 640–1023px | 双栏错位，色块可以越界 |
| Laptop | 1024–1439px | 完整不对称构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 卡片内边距 24–40px，章节间距 64–96px
- 允许 12 栏网格被打破：元素越界、旋转 2–6°、重叠
