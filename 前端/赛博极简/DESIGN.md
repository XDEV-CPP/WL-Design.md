---
version: 1.0
name: 赛博极简-design-analysis
description: "赛博极简：深色界面，画布 #070A12，主色 #00F0FF，正文色 #E8F6FF，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#00F0FF"
  secondary: "#FF2A6D"
  on-primary: "#000000"
  canvas: "#070A12"
  surface: "#1D2432"
  hairline: "#666E76"
  ink: "#E8F6FF"
  muted: "#A5B0B8"
  faint: "#828C94"
  black: "#000000"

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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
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
    rounded: "{rounded.xs}"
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
    textColor: "{colors.ink}"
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

# 赛博极简 · 赛博极简-design-analysis

**定位**：深色底 + 发光强调；等宽/技术字体；半透明层与网格

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00F0FF | #00F0FF 是信号色/交互色，#FF2A6D… |
| secondary | #FF2A6D | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 14.91:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #070A12 | #070A12 是屏幕暗底，#1D2432 是面板；#666E76… |
| surface | #1D2432 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.27:1 的视觉分层 |
| hairline | #666E76 | 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求 |
| ink | #E8F6FF | #E8F6FF 是主文字，#A5B0B8 是次级信息，#828C94… |
| muted | #A5B0B8 | 次级说明、注释与导航非当前项；与 canvas 对比度 8.95:1 |
| faint | #828C94 | 占位、元数据与不可用状态；与 surface 对比度 4.54:1 |
| black | #000000 | 最深色，用于页脚、深色区块或焦墨式文字 |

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
| lg | 6px | 面板 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 网格线 | 背景、数据层 |
| 1 | 微发光 + 半透明 | 面板、卡片 |
| Floating | 强发光 + 深阴影 | 模态、警报 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #00F0FF | #000000 | 14px | 0px | 20px 40px |  |  |
| button-secondary | #1D2432 | #E8F6FF | 14px | 0px | 20px 40px |  |  |
| button-ghost | transparent | #E8F6FF | 14px | 0px | 20px 40px |  |  |
| icon-button | #1D2432 | #E8F6FF |  | 0px |  |  |  |
| nav-bar | #070A12 | #E8F6FF | 14px |  | 0 56px |  |  |
| nav-link | transparent | #A5B0B8 | 14px |  | 12px 20px |  |  |
| section-header | #070A12 | #E8F6FF | 40px |  | 28px 0 |  |  |
| accent-strip | #FF2A6D |  |  | 0px | 4px |  |  |
| input-field | #1D2432 | #E8F6FF | 16px | 4px | 20px 28px |  |  |
| badge | #00F0FF | #000000 | 12px | 0px | 8px 12px |  |  |
| tag | #1D2432 | #A5B0B8 | 12px | 2px | 8px 12px |  |  |
| card-base | #1D2432 | #E8F6FF | 16px | 6px | 40px |  |  |
| card-feature | #070A12 | #E8F6FF | 26px | 6px | 56px |  |  |
| hero-panel | #070A12 | #E8F6FF | 64px | 6px | 112px 80px |  |  |
| footer | #000000 | #E8F6FF | 12px |  | 112px 56px |  |  |
| divider | #666E76 |  |  |  | 1px |  |  |
| ex-hero-stage | #070A12 | #E8F6FF |  | 6px | 80px |  |  |
| ex-gallery-card | #1D2432 | #E8F6FF |  | 6px | 40px |  |  |
| ex-editorial-spread | #070A12 | #E8F6FF |  | 4px | 56px |  |  |
| ex-control-strip | #1D2432 | #E8F6FF |  | 0px | 28px 40px |  |  |

## 必须

- 用 #00F0FF 标记交互与信号
- 保持暗底文字的对比度
- 用等宽字体显示数据
- 让发光只出现在关键状态
- 用网格建立秩序
- 为移动端保留足够触控区域
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #666E76 的 3:1 边界表达层级，再辅以 #1D2432 与 #070A12 的轻微明度差

## 禁止

- 不要让发光覆盖正文
- 不要用低对比灰字
- 不要给所有元素加光晕
- 不要用过多字体
- 不要让背景网格干扰阅读
- 不要忽略加载/错误状态
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #FF2A6D 强调条上直接排正文；强调条只承担图形层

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
