---
version: 1.0
name: 日式极简-design-analysis
description: "极简静默语境下的 日式极简：以榻榻米尺度、原木、白墙、收纳和留白让空间回到安静的必要。以主色 #6B5D4F、辅色 #8C7A5B 与 Noto Sans JP 建立界面骨架。"

colors:
  primary: "#6B5D4F"
  secondary: "#8C7A5B"
  on-primary: "#FFFFFF"
  canvas: "#EEE8DC"
  surface: "#F9F5EE"
  hairline: "#8A857C"
  ink: "#2A251E"
  muted: "#514B44"
  faint: "#6E6860"
  black: "#110F0C"

typography:
  display:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0.04em
  heading:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.04em
  title:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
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
    rounded: "{rounded.xs}"
    padding: "28px 40px"
---

## Overview

日式极简 以少胜多：结构、材质和空白必须各自承担明确职责。以榻榻米尺度、原木、白墙、收纳和留白让空间回到安静的必要。

数字界面通过大面积留白、单一强调色、细线、精确对齐和克制的动效来实现；它不是“空”，而是高度控制。

**Key Characteristics:**
- 大面积留白
- 单一强调色或无色
- 细线与精确对齐
- 克制的字重与字号
- 材质/光影替代装饰
- 高度控制的信息层级
- 代表色：主色 `{colors.primary}`（#6B5D4F），辅色 `{colors.secondary}`（#8C7A5B）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #6B5D4F): `{colors.primary}` 是唯一的强调色，通常是接近黑/深灰的低饱和色，也可以是雾蓝、灰绿等克制的自然色；`{colors.secondary}` 是更浅的中性色。颜色越少，出现越要准确，不把“极简”误解为只能用黑色。
- **辅色** (`{colors.secondary}` — #8C7A5B): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 6.36:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EEE8DC): `{colors.canvas}` 是近乎无色的底，`{colors.surface}` 是纯白或微灰面板；`{colors.hairline}` 是几乎看不见的线，`{colors.black}` 是文字与焦点。
- **surface** (`{colors.surface}` — #F9F5EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8A857C): 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #110F0C): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #2A251E): `{colors.ink}` 是主文字，`{colors.muted}` 是说明，`{colors.faint}` 是占位。层级靠字号、字重和留白，而不是颜色。 与 canvas 对比度 12.46:1。
- **muted** (`{colors.muted}` — #514B44): 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1。
- **faint** (`{colors.faint}` — #6E6860): 占位、元数据与不可用状态；与 surface 对比度 5.07:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`
- **Body / UI**: `Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 64px | 600 | 1.1 | 0.04em | 首屏/封面标题 |
| {typography.heading} | 40px | 700 | 1.12 | 0.04em | 章节标题 |
| {typography.title} | 26px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.8 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题字重克制，字距略紧。
- 正文 16–17px，行高 1.6–1.7。
- 使用极少字重：400/500/600。
- 标签全大写、宽字距。
- 强调用位置和留白，不用装饰。

### Note on Font Substitutes

展示字体首选 `Noto Sans JP`，回退链为 `Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`；正文/UI 首选 `Noto Sans JP`，回退链为 `Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 4px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 8px · `{spacing.xs}` 12px · `{spacing.sm}` 20px · `{spacing.md}` 28px · `{spacing.lg}` 40px · `{spacing.xl}` 56px · `{spacing.xxl}` 80px · `{spacing.xxxl}` 112px.

宽松且精确：卡片内边距 32–48px，章节 96–160px；所有间距遵循同一套 token 刻度。

### Grid & Container

12 栏网格，最大宽度 1120–1280px；正文窄栏，图像可以全宽。

### Whitespace Philosophy

留白是主体；不要用内容填满屏幕，让每个元素有独立的存在理由。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，标题 36–44px，边距 24px |
| Tablet | 640–1023px | 双栏，保持大间距 |
| Laptop | 1024–1439px | 12 栏完整网格 |
| Desktop | ≥ 1440px | 内容锁定 1200px |

#### Touch Targets

触摸目标 44px；图标按钮保持 44–48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先隐藏次要说明，再折叠双栏，最后单列；导航收为极简菜单。

#### Image Behavior

图像少而精：产品、材质、光影；允许大量留白和单一主体。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 背景、正文 |
| 1 | 1px 细线或无阴影 | 卡片、浮层 |
| Floating | 极淡扩散阴影 | 模态、悬浮面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、正文保持完全平面；只有模态、悬浮面板才使用极淡扩散阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

几乎没有装饰；如果需要，只用一条线、一个点或一处材质。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 0px | 小标签 |
| {rounded.sm} | 2px | 按钮 |
| {rounded.md} | 4px | 输入框 |
| {rounded.lg} | 6px | 卡片 |
| {rounded.xl} | 8px | 大面板 |
| {rounded.card} | 6px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

产品/材质/光影，背景干净，主体单一；允许大面积留白。

## Components

### Buttons

`button-primary` — 主按钮是实色胶囊或方形；次级按钮是细线；幽灵按钮是文字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 20px 40px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 20px 40px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 20px 40px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.xs}`。

### Navigation

`nav-bar` — 导航极简：少量链接、细线分隔、当前页用字重标记。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 56px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 12px 20px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 28px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.xs}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框细线、浅底、无强对比。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 20px 28px, min-height 48px.

### Pills & Badges

`badge` — 标签小、轻、低对比。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 8px 12px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 8px 12px。

### Cards & Containers

`card-base` — 卡片是留白中的一块面：细线、少量文字、无重阴影。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 40px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 56px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 112px 80px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 112px 56px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 极简首屏：一句话 + 一个按钮 + 大量留白。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 产品卡：单一图像 + 名称 + 价格。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 窄栏长文：大量留白。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 极简工具条：两个图标 + 一个主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.xs}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的大面积留白。
- 只保留一个强调色。
- 使用细线和精确对齐。
- 标题字重克制。
- 让图像和材质承担细节。
- 所有间距遵循同一套 token 刻度。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用装饰性渐变。
- 不要增加第二个强调色。
- 不要让阴影变重。
- 不要用过多字重。
- 不要用密集卡片填满屏幕。
- 不要为了“极简”而牺牲可用性。
- 不要把 `{rounded.xs}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
