---
version: 1.0
name: 像素故障-design-analysis
description: "像素故障：浅色界面，画布 #EFECE3，主色 #E63946，正文色 #161616，标题字体 Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace，卡片圆角 0px。"

colors:
  primary: "#E63946"
  secondary: "#2A6FDB"
  on-primary: "#000000"
  canvas: "#EFECE3"
  surface: "#FCF9F0"
  hairline: "#898883"
  ink: "#161616"
  muted: "#4F4E4C"
  faint: "#6C6B68"
  black: "#090909"

typography:
  display:
    fontFamily: "Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace"
    fontSize: 52px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0.06em
  heading:
    fontFamily: "Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.06em
  title:
    fontFamily: "Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace"
    fontSize: 21px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Silkscreen, Press Start 2P, Noto Sans SC, PingFang SC, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Silkscreen, Press Start 2P, Noto Sans SC, PingFang SC, monospace"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Silkscreen, Press Start 2P, Noto Sans SC, PingFang SC, monospace"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 0px
  sm: 0px
  md: 0px
  lg: 0px
  xl: 0px
  card: 0px
  full: 0px

spacing:
  xxs: 2px
  xs: 4px
  sm: 6px
  md: 10px
  lg: 14px
  xl: 20px
  xxl: 28px
  xxxl: 40px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "6px 14px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "6px 14px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "6px 14px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    size: 48px
    minHeight: 48px
    minWidth: 48px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 20px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 6px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "10px 0"
    minHeight: 48px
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
    padding: "6px 10px"
    minHeight: 48px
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
    padding: 14px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 20px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "40px 28px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "40px 20px"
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
    padding: 28px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 14px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 20px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "10px 14px"
---

# 像素故障 · 像素故障-design-analysis

**定位**：深色底 + 发光强调；等宽/技术字体；半透明层与网格

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E63946 | #E63946 是信号色/交互色，#2A6FDB… |
| secondary | #2A6FDB | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 5.04:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFECE3 | #EFECE3 是屏幕暗底，#FCF9F0 是面板；#898883… |
| surface | #FCF9F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #898883 | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #161616 | #161616 是主文字，#4F4E4C 是次级信息，#6C6B68… |
| muted | #4F4E4C | 次级说明、注释与导航非当前项；与 canvas 对比度 7.04:1 |
| faint | #6C6B68 | 占位、元数据与不可用状态；与 surface 对比度 5.06:1 |
| black | #090909 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace、Silkscreen, Press Start 2P, Noto Sans SC, PingFang SC, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 52px | 400 | 1.1 | 0.06em | 首屏/封面标题 |
| heading | 32px | 500 | 1.12 | 0.06em | 章节标题 |
| title | 21px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 14px | 400 | 1.8 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 6px / 10px / 14px / 20px / 28px / 40px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 0px | 按钮 |
| md | 0px | 输入框 |
| lg | 0px | 面板 |
| xl | 0px | 大面板 |
| card | 0px | 标准卡片 |
| full | 0px | 直角端点；该体系不使用任何圆角 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 网格线 | 背景、数据层 |
| 1 | 微发光 + 半透明 | 面板、卡片 |
| Floating | 强发光 + 深阴影 | 模态、警报 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E63946 | #000000 | 14px | 0px | 6px 14px |  |  |
| button-secondary | #FCF9F0 | #161616 | 14px | 0px | 6px 14px |  |  |
| button-ghost | transparent | #161616 | 14px | 0px | 6px 14px |  |  |
| icon-button | #FCF9F0 | #161616 |  | 0px |  |  |  |
| nav-bar | #EFECE3 | #161616 | 14px |  | 0 20px |  |  |
| nav-link | transparent | #4F4E4C | 14px |  | 4px 6px |  |  |
| section-header | #EFECE3 | #161616 | 32px |  | 10px 0 |  |  |
| accent-strip | #2A6FDB |  |  | 0px | 4px |  |  |
| input-field | #FCF9F0 | #161616 | 14px | 0px | 6px 10px |  |  |
| badge | #E63946 | #000000 | 12px | 0px | 2px 4px |  |  |
| tag | #FCF9F0 | #4F4E4C | 12px | 0px | 2px 4px |  |  |
| card-base | #FCF9F0 | #161616 | 14px | 0px | 14px |  |  |
| card-feature | #EFECE3 | #161616 | 21px | 0px | 20px |  |  |
| hero-panel | #EFECE3 | #161616 | 52px | 0px | 40px 28px |  |  |
| footer | #090909 | #EFECE3 | 12px |  | 40px 20px |  |  |
| divider | #898883 |  |  |  | 1px |  |  |
| ex-hero-stage | #EFECE3 | #161616 |  | 0px | 28px |  |  |
| ex-gallery-card | #FCF9F0 | #161616 |  | 0px | 14px |  |  |
| ex-editorial-spread | #EFECE3 | #161616 |  | 0px | 20px |  |  |
| ex-control-strip | #FCF9F0 | #161616 |  | 0px | 10px 14px |  |  |

## 必须

- 用 #E63946 标记交互与信号
- 保持暗底文字的对比度
- 用等宽字体显示数据
- 让发光只出现在关键状态
- 用网格建立秩序
- 为移动端保留足够触控区域
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #898883 的 3:1 边界表达层级，再辅以 #FCF9F0 与 #EFECE3 的轻微明度差

## 禁止

- 不要让发光覆盖正文
- 不要用低对比灰字
- 不要给所有元素加光晕
- 不要用过多字体
- 不要让背景网格干扰阅读
- 不要忽略加载/错误状态
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2A6FDB 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，发光减少，标题 32–40px |
| Tablet | 640–1023px | 双栏面板，网格简化 |
| Laptop | 1024–1439px | 完整网格与悬浮层 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景网格延伸 |

## 其他参数

- 正文 15–17px，行高 1.6–1.7
- 面板内边距 16–24px，网格间距 8–16px
- 最大宽度 1440–1600px，支持全屏
- 触摸目标 44px
