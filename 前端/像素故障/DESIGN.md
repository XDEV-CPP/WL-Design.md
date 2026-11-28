---
version: 1.0
name: 像素故障-design-analysis
description: "数字前沿语境下的 像素故障：让像素错位、色偏和扫描线暴露数字图像的构造，制造低分辨率的眩晕。以主色 #E63946、辅色 #2A6FDB 与 Press Start 2P 建立界面骨架。"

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

## Overview

像素故障 把屏幕当作光、代码与网络的界面：像素、信号、故障和实时生成都是材料。让像素错位、色偏和扫描线暴露数字图像的构造，制造低分辨率的眩晕。

数字界面通过深色底、发光强调、等宽/技术字体、半透明层和动态网格来实现；它既可以是反乌托邦的，也可以是极度理性的。

**Key Characteristics:**
- 深色底 + 发光强调
- 等宽/技术字体
- 半透明层与网格
- 像素、故障、扫描线
- 实时/生成/交互感
- 高对比信息层级
- 代表色：主色 `{colors.primary}`（#E63946），辅色 `{colors.secondary}`（#2A6FDB）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #E63946): `{colors.primary}` 是信号色/交互色，`{colors.secondary}` 是警报或第二频道；发光只用于状态和关键操作。
- **辅色** (`{colors.secondary}` — #2A6FDB): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 5.04:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFECE3): `{colors.canvas}` 是屏幕暗底，`{colors.surface}` 是面板；`{colors.hairline}` 是网格线，`{colors.black}` 是设备边框。
- **surface** (`{colors.surface}` — #FCF9F0): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #898883): 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #090909): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #161616): `{colors.ink}` 是主文字，`{colors.muted}` 是次级信息，`{colors.faint}` 是禁用/背景数据。文字必须能在暗底上快速读取。 与 canvas 对比度 15.32:1。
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
| {typography.display} | 52px | 400 | 1.1 | 0.06em | 首屏/封面标题 |
| {typography.heading} | 32px | 500 | 1.12 | 0.06em | 章节标题 |
| {typography.title} | 21px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 14px | 400 | 1.8 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题使用技术感/等宽字体，字距略开。
- 正文 15–17px，行高 1.6–1.7。
- 数据使用等宽数字。
- 标签全大写，拉开字距。
- 发光只用于可交互和状态。

### Note on Font Substitutes

展示字体首选 `Press Start 2P`，回退链为 `Silkscreen, Noto Sans SC, PingFang SC, monospace`；正文/UI 首选 `Silkscreen`，回退链为 `Press Start 2P, Noto Sans SC, PingFang SC, monospace`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 2px · `{spacing.xs}` 4px · `{spacing.sm}` 6px · `{spacing.md}` 10px · `{spacing.lg}` 14px · `{spacing.xl}` 20px · `{spacing.xxl}` 28px · `{spacing.xxxl}` 40px.

面板内边距 16–24px，网格间距 8–16px；间距取本风格的 token 刻度。

### Grid & Container

以 12 栏网格为骨架；最大宽度 1440–1600px，支持全屏。

### Whitespace Philosophy

暗底上的留白是“负空间信号”：让发光元素之间保持距离，避免噪声。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，发光减少，标题 32–40px |
| Tablet | 640–1023px | 双栏面板，网格简化 |
| Laptop | 1024–1439px | 完整网格与悬浮层 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景网格延伸 |

#### Touch Targets

触摸目标 44px；移动端主要操作不小于 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先收起次要面板，再折叠双栏，最后单列；导航收为图标菜单。

#### Image Behavior

图像是渲染图、界面截图、故障纹理、数据可视化；允许高对比和发光。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 网格线 | 背景、数据层 |
| 1 | 微发光 + 半透明 | 面板、卡片 |
| Floating | 强发光 + 深阴影 | 模态、警报 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、数据层保持平面 + 网格线；只有模态、警报才使用强发光 + 深阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是扫描线、网格、光晕、故障切片和坐标标记；不要用纸张纹理。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 0px | 小标签 |
| {rounded.sm} | 0px | 按钮 |
| {rounded.md} | 0px | 输入框 |
| {rounded.lg} | 0px | 面板 |
| {rounded.xl} | 0px | 大面板 |
| {rounded.card} | 0px | 标准卡片 |
| {rounded.full} | 0px | 直角端点；该体系不使用任何圆角 |

### Photography Geometry

以 3D 渲染、屏幕截图、数据图和故障艺术为主；强调光、像素和结构。

## Components

### Buttons

`button-primary` — 主按钮是发光实色块；次级按钮是描边；图标按钮是圆形或方形。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 6px 14px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 6px 14px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 6px 14px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.xs}`。

### Navigation

`nav-bar` — 导航是系统栏：深色底、亮色当前项、等宽标签。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 20px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 4px 6px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 10px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.xs}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像终端：深色底、亮色文字、清晰边界。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 6px 10px, min-height 48px.

### Pills & Badges

`badge` — 标签是状态芯片：小、亮色、全大写。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 2px 4px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 2px 4px。

### Cards & Containers

`card-base` — 卡片是数据面板：深色底、标题、指标、状态条。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 14px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 20px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 40px 28px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 40px 20px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 系统首屏：大标题 + 实时数据 + 发光按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 数据卡：指标、图表、状态。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 控制台长文：日志 + 说明。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 系统工具条：状态灯 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.xs}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 标记交互与信号。
- 保持暗底文字的对比度。
- 用等宽字体显示数据。
- 让发光只出现在关键状态。
- 用网格建立秩序。
- 为移动端保留足够触控区域。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要让发光覆盖正文。
- 不要用低对比灰字。
- 不要给所有元素加光晕。
- 不要用过多字体。
- 不要让背景网格干扰阅读。
- 不要忽略加载/错误状态。
- 不要把 `{rounded.xs}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
