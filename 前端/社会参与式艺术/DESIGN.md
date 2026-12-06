---
version: 1.0
name: 社会参与式艺术-design-analysis
description: "社会参与式艺术：浅色界面，画布 #F0EEE9，主色 #1F1F1F，正文色 #1F1F1F，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#1F1F1F"
  secondary: "#8A8A8A"
  on-primary: "#FFFFFF"
  canvas: "#F0EEE9"
  surface: "#FFFFFF"
  hairline: "#8B8987"
  ink: "#1F1F1F"
  muted: "#504F4E"
  faint: "#6D6C6B"
  black: "#0C0C0C"

typography:
  display:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 68px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.03em
  heading:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.03em
  title:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 27px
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

# 社会参与式艺术 · 社会参与式艺术-design-analysis

**定位**：观念优先于形式；挪用、拼贴、反讽；文字作为图像

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F1F1F | #1F1F1F 可以是一个“被挪用的品牌色”，#8A8A8A… |
| secondary | #8A8A8A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 16.48:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F0EEE9 | #F0EEE9 是纸/屏幕底，#FFFFFF… |
| surface | #FFFFFF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.16:1 的视觉分层 |
| hairline | #8B8987 | 分隔线、边框与结构线；与 surface 对比度 3.48:1，满足 3:1 非文本边界要求 |
| ink | #1F1F1F | #1F1F1F 是正文与标语，#504F4E 是注释；文字经常被放大、裁切或重复，成为图像本身 |
| muted | #504F4E | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #6D6C6B | 占位、元数据与不可用状态；与 surface 对比度 5.24:1 |
| black | #0C0C0C | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 68px | 600 | 1.05 | -0.03em | 首屏/封面标题 |
| heading | 42px | 700 | 1.12 | -0.03em | 章节标题 |
| title | 27px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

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
| 0 | 完全平面 | 背景、文字 |
| 1 | 硬边阴影或扫描线 | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1F1F1F | #FFFFFF | 14px | 4px | 14px 28px |  |  |
| button-secondary | #FFFFFF | #1F1F1F | 14px | 4px | 14px 28px |  |  |
| button-ghost | transparent | #1F1F1F | 14px | 4px | 14px 28px |  |  |
| icon-button | #FFFFFF | #1F1F1F |  | 4px |  |  |  |
| nav-bar | #F0EEE9 | #1F1F1F | 14px |  | 0 40px |  |  |
| nav-link | transparent | #504F4E | 14px |  | 8px 14px |  |  |
| section-header | #F0EEE9 | #1F1F1F | 42px |  | 20px 0 |  |  |
| accent-strip | #8A8A8A |  |  | 4px | 4px |  |  |
| input-field | #FFFFFF | #1F1F1F | 16px | 6px | 14px 20px |  |  |
| badge | #1F1F1F | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #FFFFFF | #504F4E | 12px | 4px | 4px 8px |  |  |
| card-base | #FFFFFF | #1F1F1F | 16px | 12px | 28px |  |  |
| card-feature | #F0EEE9 | #1F1F1F | 27px | 12px | 40px |  |  |
| hero-panel | #F0EEE9 | #1F1F1F | 68px | 10px | 80px 56px |  |  |
| footer | #0C0C0C | #F0EEE9 | 12px |  | 80px 40px |  |  |
| divider | #8B8987 |  |  |  | 1px |  |  |
| ex-hero-stage | #F0EEE9 | #1F1F1F |  | 10px | 56px |  |  |
| ex-gallery-card | #FFFFFF | #1F1F1F |  | 12px | 28px |  |  |
| ex-editorial-spread | #F0EEE9 | #1F1F1F |  | 6px | 40px |  |  |
| ex-control-strip | #FFFFFF | #1F1F1F |  | 4px | 20px 28px |  |  |

## 必须

- 用 #1F1F1F 制造一个有意图的冲突
- 把文字当作图像来处理
- 用等宽字体标注元信息
- 允许一处刻意的错位或裁切
- 保持正文的底线可读性
- 让留白或密度成为论点
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8B8987 的 3:1 边界表达层级，再辅以 #FFFFFF 与 #F0EEE9 的轻微明度差

## 禁止

- 不要为了“酷”而失去信息层级
- 不要用无意义的装饰性渐变
- 不要让所有元素都错位
- 不要用过多字体家族
- 不要隐藏来源和注释
- 不要用柔和的糖果色削弱锋芒
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #8A8A8A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，裁切和重叠减少，标语保持大号 |
| Tablet | 640–1023px | 双栏错位，图像与文字互相侵入 |
| Laptop | 1024–1439px | 完整反网格构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景继续延伸 |

## 其他参数

- 间距可以是断奏式的：0、4、16、48px 交替； 卡片内边距 16–32px
