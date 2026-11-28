---
version: 1.0
name: 像素字体-design-analysis
description: "字体表现语境下的 像素字体：以网格像素构建字形，在低分辨率中追求辨识度与数字怀旧。以主色 #E63946、辅色 #2A6FDB 与 Press Start 2P 建立界面骨架。"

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
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0.06em
  heading:
    fontFamily: "Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.06em
  title:
    fontFamily: "Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace"
    fontSize: 19px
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
    rounded: "{rounded.xs}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
    padding: "12px 16px"
---

## Overview

像素字体 让文字成为图像：字形、字距、笔画和排版本身承担叙事，而不是只传递内容。以网格像素构建字形，在低分辨率中追求辨识度与数字怀旧。

数字界面通过超大字标、字体混排、字形裁切、动态字重和网格化排版来实现；阅读既是信息行为，也是视觉体验。

**Key Characteristics:**
- 文字作为主视觉
- 超大字标与极端字距
- 字体混排与字形裁切
- 网格化排版与基线
- 有限的色彩，强调字形
- 阅读节奏即叙事节奏
- 代表色：主色 `{colors.primary}`（#E63946），辅色 `{colors.secondary}`（#2A6FDB）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #E63946): `{colors.primary}` 是字形的强调色，`{colors.secondary}` 是背景或第二字重；颜色少，让字形和排版成为主角。
- **辅色** (`{colors.secondary}` — #2A6FDB): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 5.04:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFECE3): `{colors.canvas}` 是纸/屏幕底，`{colors.surface}` 是字块或面板；`{colors.hairline}` 是基线/栏线，`{colors.black}` 是主字形。
- **surface** (`{colors.surface}` — #FCF9F0): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #898883): 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #090909): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #161616): `{colors.ink}` 是主文字，`{colors.muted}` 是注释，`{colors.faint}` 是辅助字形。层级靠字号、字重、字距和位置。 与 canvas 对比度 15.32:1。
- **muted** (`{colors.muted}` — #4F4E4C): 次级说明、注释与导航非当前项；与 canvas 对比度 7.04:1。
- **faint** (`{colors.faint}` — #6C6B68): 占位、元数据与不可用状态；与 surface 对比度 5.06:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Press Start 2P, Silkscreen, Noto Sans SC, PingFang SC, monospace`
- **Body / UI**: `Silkscreen, Press Start 2P, Noto Sans SC, PingFang SC, monospace`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 48px | 400 | 1.1 | 0.06em | 首屏/封面标题 |
| {typography.heading} | 30px | 500 | 1.12 | 0.06em | 章节标题 |
| {typography.title} | 19px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 14px | 400 | 1.8 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以超大、裁切或重复。
- 正文保持 15–17px 和 1.6 行高。
- 字距是主要的表现参数。
- 使用基线网格对齐多栏文字。
- 强调用字重、字宽和位置，不用阴影。

### Note on Font Substitutes

展示字体首选 `Press Start 2P`，回退链为 `Silkscreen, Noto Sans SC, PingFang SC, monospace`；正文/UI 首选 `Silkscreen`，回退链为 `Press Start 2P, Noto Sans SC, PingFang SC, monospace`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 2px · `{spacing.xs}` 4px · `{spacing.sm}` 8px · `{spacing.md}` 12px · `{spacing.lg}` 16px · `{spacing.xl}` 24px · `{spacing.xxl}` 32px · `{spacing.xxxl}` 48px.

以基线网格为核心：行高 24/32px，栏间距 24–32px，章节 64–112px。

### Grid & Container

12 栏网格 + 基线网格，最大宽度 1200–1440px；允许文字跨栏、越界和旋转。

### Whitespace Philosophy

留白是字与字之间的呼吸；大字标周围需要足够空间，避免与正文争夺。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，标题 44–56px，字距收紧 |
| Tablet | 640–1023px | 双栏，标题跨栏 |
| Laptop | 1024–1439px | 完整基线网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

#### Touch Targets

触摸目标 44px；文字链接需要明确下划线或色块。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先缩小字标，再折叠多栏，最后单列；导航收为文字菜单。

#### Image Behavior

图像少而精，通常作为字形的背景或对照；允许黑白、裁切和文字叠加。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 文字、背景 |
| 1 | 无阴影，靠字重和色块 | 字块、浮层 |
| Floating | 硬边偏移阴影 | 模态、重点字块 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。文字、背景保持完全平面；只有模态、重点字块才使用硬边偏移阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是字形、标点、编号、基线和重复文字；不要用无意义的图形。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 0px | 小标签 |
| {rounded.sm} | 0px | 按钮 |
| {rounded.md} | 0px | 输入框 |
| {rounded.lg} | 0px | 字块 |
| {rounded.xl} | 0px | 大面板 |
| {rounded.card} | 0px | 标准卡片 |
| {rounded.full} | 0px | 直角端点；该体系不使用任何圆角 |

### Photography Geometry

以字体排印、纸面、屏幕和字形特写为主；允许黑白和高对比。

## Components

### Buttons

`button-primary` — 按钮是字块：实色或描边，文字本身就是视觉。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 8px 16px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 8px 16px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 8px 16px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.xs}`。

### Navigation

`nav-bar` — 导航是排版的一部分：等距、清晰、字重区分当前项。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 24px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 4px 8px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 12px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.xs}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像稿件栏：清晰边界、基线对齐。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 8px 12px, min-height 44px.

### Pills & Badges

`badge` — 标签是小型字标：全大写、宽字距。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 2px 4px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 2px 4px。

### Cards & Containers

`card-base` — 卡片是文字版面：标题、正文、注释、基线。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 16px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 24px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 48px 32px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 48px 24px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 字标首屏：超大标题 + 一句副文。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 字体样张卡：字形、字重、字距。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 多栏排版：正文、引文、注释。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 文字工具条：字号、字重、对齐。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.xs}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 让文字成为主视觉。
- 用字距和字重建立层级。
- 保持基线网格。
- 限制色彩，突出字形。
- 为正文保留可读性。
- 用编号和标点建立节奏。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要让所有文字都超大。
- 不要用过多字体家族。
- 不要用低对比灰字排正文。
- 不要让字距破坏可读性。
- 不要用阴影替代字形对比。
- 不要忽略移动端换行。
- 不要把 `{rounded.xs}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
