---
version: 1.0
name: 新艺术平面-design-analysis
description: "平面宣言语境下的 新艺术平面：以植物曲线、装饰边框、整体构图和手工感让海报成为流动的图案；标题使用手写体（script 字阶），强化新艺术的字形装饰。以主色 #6F7F5A、辅色 #8B6F9E 与 Pinyon Script 建立界面骨架。"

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
    fontFamily: "Pinyon Script, Snell Roundhand, Noto Serif SC, Songti SC, cursive"
    fontSize: 88px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "Pinyon Script, Snell Roundhand, Noto Serif SC, Songti SC, cursive"
    fontSize: 55px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Pinyon Script, Snell Roundhand, Noto Serif SC, Songti SC, cursive"
    fontSize: 35px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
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

## Overview

新艺术平面 让版面成为论点：网格、字号、留白和图像的裁剪本身就是修辞。以植物曲线、装饰边框、整体构图和手工感让海报成为流动的图案；标题使用手写体（script 字阶），强化新艺术的字形装饰。

数字界面通过强网格、超大标题、有限色板、编辑式图像和精确对齐来实现；它既可以极简，也可以极响。

**Key Characteristics:**
- 强网格与精确对齐
- 超大标题与编辑式层级
- 有限色板（黑/白/一强调色）
- 图像裁剪与拼贴
- 文字作为版面主角
- 高对比、低装饰
- 代表色：主色 `{colors.primary}`（#6F7F5A），辅色 `{colors.secondary}`（#8B6F9E）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #6F7F5A): `{colors.primary}` 是唯一的强调色，`{colors.secondary}` 是黑色或第二中性色；颜色少，但每一次出现都要有理由。
- **辅色** (`{colors.secondary}` — #8B6F9E): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 4.86:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EEE9DE): `{colors.canvas}` 是纸/屏幕底，`{colors.surface}` 是面板；`{colors.hairline}` 是栏线，`{colors.black}` 是标题与图像骨架。
- **surface** (`{colors.surface}` — #FBF7EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8A857D): 分隔线、边框与结构线；与 surface 对比度 3.43:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0E0C0A): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #231F1A): `{colors.ink}` 是主文字，`{colors.muted}` 是注释，`{colors.faint}` 是元数据。文字层级靠字号、字重和对齐，而不是颜色堆叠。 与 canvas 对比度 13.53:1。
- **muted** (`{colors.muted}` — #514C46): 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1。
- **faint** (`{colors.faint}` — #6D6962): 占位、元数据与不可用状态；与 surface 对比度 5.11:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Pinyon Script, Snell Roundhand, Noto Serif SC, Songti SC, cursive`
- **Body / UI**: `Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 88px | 400 | 1.05 | 0.02em | 首屏/封面标题 |
| {typography.heading} | 55px | 500 | 1.12 | 0.02em | 章节标题 |
| {typography.title} | 35px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 18px | 400 | 1.7 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以超大、超紧或超宽。
- 正文 15–17px，行高 1.6–1.7。
- 使用严格的栏线和基线。
- 全大写标签拉开字距。
- 强调用字号和位置，不用阴影。

### Note on Font Substitutes

展示字体首选 `Pinyon Script`，回退链为 `Snell Roundhand, Noto Serif SC, Songti SC, cursive`；正文/UI 首选 `Cormorant Garamond`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

栏间距 24–32px，章节 64–96px；以本风格的 token 刻度为准。

### Grid & Container

12 栏网格，最大宽度 1200–1440px；允许跨栏标题和全出血图像。

### Whitespace Philosophy

留白是版面的一部分，必须与栏线对齐；不要用随意空白。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，标题 40–52px，栏线隐藏 |
| Tablet | 640–1023px | 8 栏，图像跨栏 |
| Laptop | 1024–1439px | 12 栏完整网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

#### Touch Targets

触摸目标 44px；文字链接需要明确下划线。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠侧栏，再减少栏数，最后单列；导航收为简洁菜单。

#### Image Behavior

图像是编辑式裁剪、拼贴、黑白摄影或强对比插画；允许全出血和跨栏。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 版面、图像 |
| 1 | 无阴影，靠边界 | 卡片、浮层 |
| Floating | 硬边偏移阴影 | 模态、重点元素 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。版面、图像保持完全平面；只有模态、重点元素才使用硬边偏移阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是栏线、页码、箭头、色块和裁切线；不要用无意义的渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 6px | 按钮 |
| {rounded.md} | 10px | 输入框 |
| {rounded.lg} | 16px | 卡片 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 20px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

编辑式摄影、强对比黑白、局部裁切；允许跨页和全出血。

## Components

### Buttons

`button-primary` — 主按钮是实色块；次级按钮是粗描边；幽灵按钮是下划线文字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.md}`, padding 16px 32px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.md}`, padding 16px 32px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.md}`, padding 16px 32px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.md}`。

### Navigation

`nav-bar` — 导航是版面的一部分：等距链接、清晰栏线。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.md}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框方形、细边、清晰文字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 44px.

### Pills & Badges

`badge` — 标签是小型版面元素：全大写、宽字距。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是版面模块：图像、标题、栏线、注释。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 宣言式首屏：超大标题 + 一张全出血图。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 编辑卡：图像、编号、标题。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 跨页长文：多栏 + 引文。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 底部工具条：页码 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 做唯一的强调。
- 保持严格栏线和基线。
- 标题可以使用超大字号。
- 用图像裁剪制造节奏。
- 让留白与网格对齐。
- 用字号和位置建立层级。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用超过三种主色。
- 不要用柔和阴影。
- 不要让标题和正文争夺注意力。
- 不要用装饰性字体排正文。
- 不要随意打破栏线。
- 不要用无意义的图标装饰。
- 不要把 `{rounded.md}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
