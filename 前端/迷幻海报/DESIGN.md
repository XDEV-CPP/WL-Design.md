---
version: 1.0
name: 迷幻海报-design-analysis
description: "迷幻海报：深色界面，画布 #140A2B，主色 #FF2E88，正文色 #F5E9FF，标题字体 Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 16px。"

colors:
  primary: "#FF2E88"
  secondary: "#00D9FF"
  on-primary: "#000000"
  canvas: "#140A2B"
  surface: "#2F1E4A"
  hairline: "#766B87"
  ink: "#F5E9FF"
  muted: "#B9ADC6"
  faint: "#9489A3"
  black: "#000000"

typography:
  display:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 76px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.14em
  heading:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 47px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.14em
  title:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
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
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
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
    textColor: "{colors.ink}"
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
    rounded: "{rounded.full}"
    padding: "12px 16px"
---

# 迷幻海报 · 迷幻海报-design-analysis

**定位**：强网格与精确对齐；超大标题与编辑式层级；有限色板（黑/白/一强调色）

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FF2E88 | #FF2E88 是唯一的强调色，#00D9FF… |
| secondary | #00D9FF | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 6.00:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #140A2B | #140A2B 是纸/屏幕底，#2F1E4A 是面板；#766B87… |
| surface | #2F1E4A | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.27:1 的视觉分层 |
| hairline | #766B87 | 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求 |
| ink | #F5E9FF | #F5E9FF 是主文字，#B9ADC6 是注释，#9489A3… |
| muted | #B9ADC6 | 次级说明、注释与导航非当前项；与 canvas 对比度 8.89:1 |
| faint | #9489A3 | 占位、元数据与不可用状态；与 surface 对比度 4.53:1 |
| black | #000000 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif、Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 400 | 1.05 | 0.14em | 首屏/封面标题 |
| heading | 47px | 500 | 1.12 | 0.14em | 章节标题 |
| title | 30px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 卡片 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 版面、图像 |
| 1 | 无阴影，靠边界 | 卡片、浮层 |
| Floating | 硬边偏移阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FF2E88 | #000000 | 14px | 9999px | 8px 16px |  |  |
| button-secondary | #2F1E4A | #F5E9FF | 14px | 9999px | 8px 16px |  |  |
| button-ghost | transparent | #F5E9FF | 14px | 9999px | 8px 16px |  |  |
| icon-button | #2F1E4A | #F5E9FF |  | 9999px |  |  |  |
| nav-bar | #140A2B | #F5E9FF | 14px |  | 0 24px |  |  |
| nav-link | transparent | #B9ADC6 | 14px |  | 4px 8px |  |  |
| section-header | #140A2B | #F5E9FF | 47px |  | 12px 0 |  |  |
| accent-strip | #00D9FF |  |  | 9999px | 4px |  |  |
| input-field | #2F1E4A | #F5E9FF | 16px | 12px | 8px 12px |  |  |
| badge | #FF2E88 | #000000 | 12px | 9999px | 2px 4px |  |  |
| tag | #2F1E4A | #B9ADC6 | 12px | 8px | 2px 4px |  |  |
| card-base | #2F1E4A | #F5E9FF | 16px | 18px | 16px |  |  |
| card-feature | #140A2B | #F5E9FF | 30px | 18px | 24px |  |  |
| hero-panel | #140A2B | #F5E9FF | 76px | 16px | 48px 32px |  |  |
| footer | #000000 | #F5E9FF | 12px |  | 48px 24px |  |  |
| divider | #766B87 |  |  |  | 1px |  |  |
| ex-hero-stage | #140A2B | #F5E9FF |  | 16px | 32px |  |  |
| ex-gallery-card | #2F1E4A | #F5E9FF |  | 18px | 16px |  |  |
| ex-editorial-spread | #140A2B | #F5E9FF |  | 12px | 24px |  |  |
| ex-control-strip | #2F1E4A | #F5E9FF |  | 9999px | 12px 16px |  |  |

## 必须

- 用 #FF2E88 做唯一的强调
- 保持严格栏线和基线
- 标题可以使用超大字号
- 用图像裁剪制造节奏
- 让留白与网格对齐
- 用字号和位置建立层级
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #766B87 的 3:1 边界表达层级，再辅以 #2F1E4A 与 #140A2B 的轻微明度差

## 禁止

- 不要用超过三种主色
- 不要用柔和阴影
- 不要让标题和正文争夺注意力
- 不要用装饰性字体排正文
- 不要随意打破栏线
- 不要用无意义的图标装饰
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #00D9FF 强调条上直接排正文；强调条只承担图形层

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
