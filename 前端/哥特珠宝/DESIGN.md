---
version: 1.0
name: 哥特珠宝-design-analysis
description: "时装珠宝语境下的 哥特珠宝：以黑色金属、十字架、骷髅、蕾丝和深色宝石表达浪漫的黑暗。以主色 #7A0F1F、辅色 #2B1B3D 与 UnifrakturCook 建立界面骨架。"

colors:
  primary: "#7A0F1F"
  secondary: "#2B1B3D"
  on-primary: "#FFFFFF"
  canvas: "#F0EBE3"
  surface: "#FBF8F4"
  hairline: "#8B8685"
  ink: "#120E14"
  muted: "#514D4F"
  faint: "#6E6A6A"
  black: "#070608"

typography:
  display:
    fontFamily: "UnifrakturCook, Old English Text MT, Noto Serif SC, Songti SC, serif"
    fontSize: 80px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "UnifrakturCook, Old English Text MT, Noto Serif SC, Songti SC, serif"
    fontSize: 50px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "UnifrakturCook, Old English Text MT, Noto Serif SC, Songti SC, serif"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Crimson Pro, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Crimson Pro, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Crimson Pro, Georgia, Noto Serif SC, Songti SC, serif"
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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    size: 48px
    minHeight: 48px
    minWidth: 48px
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
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "24px 0"
    minHeight: 48px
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
    minHeight: 48px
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

哥特珠宝 以身体为尺度：轮廓、材质、光泽、肌肤与姿态构成视觉。以黑色金属、十字架、骷髅、蕾丝和深色宝石表达浪漫的黑暗。

数字界面通过高对比黑白、金属/宝石色、超大衬线标题、宽字距和杂志式摄影来实现；它像一本时装画册，而不是一个工具。

**Key Characteristics:**
- 高对比黑白 + 金属/宝石色
- 超大衬线或细体标题
- 宽字距与全大写标签
- 杂志式摄影与裁切
- 大量留白与不对称
- 材质/光泽/肌肤细节
- 代表色：主色 `{colors.primary}`（#7A0F1F），辅色 `{colors.secondary}`（#2B1B3D）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #7A0F1F): `{colors.primary}` 是黑色、金属或宝石色，`{colors.secondary}` 是对比金属/肤色；强调色极少，但必须昂贵。
- **辅色** (`{colors.secondary}` — #2B1B3D): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 10.96:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #F0EBE3): `{colors.canvas}` 是纸/肌肤/石材底，`{colors.surface}` 是更亮的面板；`{colors.hairline}` 是缝线或金属边，`{colors.black}` 是轮廓。
- **surface** (`{colors.surface}` — #FBF8F4): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8B8685): 分隔线、边框与结构线；与 surface 对比度 3.39:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #070608): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #120E14): `{colors.ink}` 是主文字，`{colors.muted}` 是说明，`{colors.faint}` 是元数据。文字像杂志目录，精确而克制。 与 canvas 对比度 16.11:1。
- **muted** (`{colors.muted}` — #514D4F): 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1。
- **faint** (`{colors.faint}` — #6E6A6A): 占位、元数据与不可用状态；与 surface 对比度 5.04:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `UnifrakturCook, Old English Text MT, Noto Serif SC, Songti SC, serif`
- **Body / UI**: `Crimson Pro, Georgia, Noto Serif SC, Songti SC, serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 80px | 400 | 1.05 | 0.02em | 首屏/封面标题 |
| {typography.heading} | 50px | 500 | 1.12 | 0.02em | 章节标题 |
| {typography.title} | 32px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.7 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题超大、字距宽，像封面。
- 正文 15–17px，行高 1.7。
- 全大写标签使用宽字距。
- 强调用字号、留白和材质，不用粗体。
- 允许竖排和不对称标题。

### Note on Font Substitutes

展示字体首选 `UnifrakturCook`，回退链为 `Old English Text MT, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Crimson Pro`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

宽松：卡片内边距 24–48px，章节 96–160px；元素之间像秀场通道。

### Grid & Container

12 栏网格，允许 1:1、3:4、4:5 的时装比例；最大宽度 1200–1440px。

### Whitespace Philosophy

留白是秀场：让身体/产品成为唯一焦点，不要让 UI 抢戏。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，标题 40–52px，图像全宽 |
| Tablet | 640–1023px | 双栏，图像错落 |
| Laptop | 1024–1439px | 杂志式多栏 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

#### Touch Targets

触摸目标 44px；移动端主要操作 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠侧栏，再折叠双栏，最后单列；导航收为极简菜单。

#### Image Behavior

时装/珠宝摄影：高对比、硬光或柔光、肌肤与材质特写；允许裁切和竖幅。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 封面、正文 |
| 1 | 极浅阴影 | 产品卡、浮层 |
| Floating | 柔和深阴影 | 模态、购物袋 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。封面、正文保持完全平面；只有模态、购物袋才使用柔和深阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是缝线、金属边、细框和一处高光；不要用卡通图案。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 6px | 按钮 |
| {rounded.md} | 10px | 输入框 |
| {rounded.lg} | 16px | 产品卡 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 20px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

高对比黑白、硬光、肌肤/金属/织物特写；允许竖幅和极端裁切。

## Components

### Buttons

`button-primary` — 主按钮是黑色或金属实色胶囊；次级按钮是细线；图标按钮极小、精确。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.md}`, padding 16px 32px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.md}`, padding 16px 32px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.md}`, padding 16px 32px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.md}`。

### Navigation

`nav-bar` — 导航极简、宽字距、全大写，像杂志目录。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.md}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框细线、浅底、宽字距。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 48px.

### Pills & Badges

`badge` — 标签是全大写宽字距的小块。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是产品页：大图、名称、价格、材质。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 封面首屏：超大标题 + 全身/产品图。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 产品卡：图像、名称、价格。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 杂志跨页：图像 + 窄栏文字。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 购物工具条：收藏、尺码、购买。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 做昂贵的强调。
- 标题使用超大衬线/细体。
- 保持宽字距和全大写标签。
- 让摄影成为主角。
- 使用大面积留白。
- 保持移动端购物按钮清晰。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用廉价的高饱和渐变。
- 不要给产品图加强滤镜。
- 不要用过多字体。
- 不要让 UI 抢过产品。
- 不要用卡通圆角。
- 不要隐藏材质和尺码信息。
- 不要把 `{rounded.md}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
