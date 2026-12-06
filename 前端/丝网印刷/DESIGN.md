---
version: 1.0
name: 丝网印刷-design-analysis
description: "丝网印刷：浅色界面，画布 #F1ECE0，主色 #E63946，正文色 #161616，标题字体 Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#E63946"
  secondary: "#F1C40F"
  on-primary: "#000000"
  canvas: "#F1ECE0"
  surface: "#FFFBF2"
  hairline: "#8B8881"
  ink: "#161616"
  muted: "#504E4B"
  faint: "#6D6B67"
  black: "#090909"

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
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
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
    padding: "0 24px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 8px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "12px 0"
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
    padding: "8px 12px"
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
    padding: 16px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 24px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "48px 32px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "48px 24px"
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
    padding: 32px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 16px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 24px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "12px 16px"
---

# 丝网印刷 · 丝网印刷-design-analysis

**定位**：观念优先于形式；挪用、拼贴、反讽；文字作为图像

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E63946 | #E63946 可以是一个“被挪用的品牌色”，#F1C40F… |
| secondary | #F1C40F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 5.04:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1ECE0 | #F1ECE0 是纸/屏幕底，#FFFBF2… |
| surface | #FFFBF2 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.14:1 的视觉分层 |
| hairline | #8B8881 | 分隔线、边框与结构线；与 surface 对比度 3.43:1，满足 3:1 非文本边界要求 |
| ink | #161616 | #161616 是正文与标语，#504E4B 是注释；文字经常被放大、裁切或重复，成为图像本身 |
| muted | #504E4B | 次级说明、注释与导航非当前项；与 canvas 对比度 7.03:1 |
| faint | #6D6B67 | 占位、元数据与不可用状态；与 surface 对比度 5.15:1 |
| black | #090909 | 最深色，用于页脚、深色区块或焦墨式文字 |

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

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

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
| button-primary | #E63946 | #000000 | 14px | 4px | 8px 16px |  |  |
| button-secondary | #FFFBF2 | #161616 | 14px | 4px | 8px 16px |  |  |
| button-ghost | transparent | #161616 | 14px | 4px | 8px 16px |  |  |
| icon-button | #FFFBF2 | #161616 |  | 4px |  |  |  |
| nav-bar | #F1ECE0 | #161616 | 14px |  | 0 24px |  |  |
| nav-link | transparent | #504E4B | 14px |  | 4px 8px |  |  |
| section-header | #F1ECE0 | #161616 | 45px |  | 12px 0 |  |  |
| accent-strip | #F1C40F |  |  | 4px | 4px |  |  |
| input-field | #FFFBF2 | #161616 | 16px | 6px | 8px 12px |  |  |
| badge | #E63946 | #000000 | 12px | 2px | 2px 4px |  |  |
| tag | #FFFBF2 | #504E4B | 12px | 4px | 2px 4px |  |  |
| card-base | #FFFBF2 | #161616 | 16px | 12px | 16px |  |  |
| card-feature | #F1ECE0 | #161616 | 29px | 12px | 24px |  |  |
| hero-panel | #F1ECE0 | #161616 | 72px | 10px | 48px 32px |  |  |
| footer | #090909 | #F1ECE0 | 12px |  | 48px 24px |  |  |
| divider | #8B8881 |  |  |  | 1px |  |  |
| ex-hero-stage | #F1ECE0 | #161616 |  | 10px | 32px |  |  |
| ex-gallery-card | #FFFBF2 | #161616 |  | 12px | 16px |  |  |
| ex-editorial-spread | #F1ECE0 | #161616 |  | 6px | 24px |  |  |
| ex-control-strip | #FFFBF2 | #161616 |  | 4px | 12px 16px |  |  |

## 必须

- 用 #E63946 制造一个有意图的冲突
- 把文字当作图像来处理
- 用等宽字体标注元信息
- 允许一处刻意的错位或裁切
- 保持正文的底线可读性
- 让留白或密度成为论点
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8B8881 的 3:1 边界表达层级，再辅以 #FFFBF2 与 #F1ECE0 的轻微明度差

## 禁止

- 不要为了“酷”而失去信息层级
- 不要用无意义的装饰性渐变
- 不要让所有元素都错位
- 不要用过多字体家族
- 不要隐藏来源和注释
- 不要用柔和的糖果色削弱锋芒
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #F1C40F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，裁切和重叠减少，标语保持大号 |
| Tablet | 640–1023px | 双栏错位，图像与文字互相侵入 |
| Laptop | 1024–1439px | 完整反网格构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景继续延伸 |
