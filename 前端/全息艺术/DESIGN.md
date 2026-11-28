---
version: 1.0
name: 全息艺术-design-analysis
description: "媒体现场语境下的 全息艺术：以光、干涉和空间成像制造悬浮的立体幻象，让图像脱离屏幕。以主色 #FF2E88、辅色 #00D9FF 与 Rajdhani 建立界面骨架。"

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
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 76px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: 0.08em
  heading:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 47px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.08em
  title:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    size: 48px
    minHeight: 48px
    minWidth: 48px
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
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "12px 0"
    minHeight: 48px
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
    minHeight: 48px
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

## Overview

全息艺术 把技术当作材料：声音、光、空间、生物或网络共同构成可体验的现场。以光、干涉和空间成像制造悬浮的立体幻象，让图像脱离屏幕。

数字界面通过暗场、发光/投影、空间坐标、时间轴和沉浸式图像来实现；它像一份展览手册或控制台，而不是普通网页。

**Key Characteristics:**
- 暗场与发光/投影
- 声音、光、空间作为材料
- 时间轴与坐标
- 沉浸式图像
- 技术标注
- 现场感与参与感
- 代表色：主色 `{colors.primary}`（#FF2E88），辅色 `{colors.secondary}`（#00D9FF）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #FF2E88): `{colors.primary}` 是光/信号/生物色，`{colors.secondary}` 是空间或第二媒介色；强调色用于标记时间、通道和交互点。
- **辅色** (`{colors.secondary}` — #00D9FF): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 6.00:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #140A2B): `{colors.canvas}` 是暗场/展厅底，`{colors.surface}` 是投影面或设备面板；`{colors.hairline}` 是坐标/时间线，`{colors.black}` 是空间深处。
- **surface** (`{colors.surface}` — #2F1E4A): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.27:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #766B87): 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #000000): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #F5E9FF): `{colors.ink}` 是主文字与作品名，`{colors.muted}` 是说明，`{colors.faint}` 是时间码与通道编号。文字必须像展览标签一样清楚。 与 canvas 对比度 16.23:1。
- **muted** (`{colors.muted}` — #B9ADC6): 次级说明、注释与导航非当前项；与 canvas 对比度 8.89:1。
- **faint** (`{colors.faint}` — #9489A3): 占位、元数据与不可用状态；与 surface 对比度 4.53:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif`
- **Body / UI**: `Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 76px | 600 | 1.05 | 0.08em | 首屏/封面标题 |
| {typography.heading} | 47px | 700 | 1.12 | 0.08em | 章节标题 |
| {typography.title} | 30px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题像作品名：简洁、可读，允许技术感。
- 正文 15–16px，行高 1.6。
- 时间码、通道和坐标使用等宽字。
- 用暗场和光建立焦点。
- 强调色只用于交互/时间标记。

### Note on Font Substitutes

展示字体首选 `Rajdhani`，回退链为 `Chakra Petch, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Chakra Petch`，回退链为 `Rajdhani, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 2px · `{spacing.xs}` 4px · `{spacing.sm}` 8px · `{spacing.md}` 12px · `{spacing.lg}` 16px · `{spacing.xl}` 24px · `{spacing.xxl}` 32px · `{spacing.xxxl}` 48px.

面板内边距 16–24px，展签区块 32–64px；间距取本风格的 token 刻度。

### Grid & Container

以展厅/时间轴为骨架：12 栏 + 时间线；最大宽度 1440–1600px。

### Whitespace Philosophy

留白是暗场：让光、声音和主体被看见/听见，不要让界面填满空间。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，关闭装饰性光晕，标题 32–40px |
| Tablet | 640–1023px | 双栏展签，时间线简化 |
| Laptop | 1024–1439px | 完整时间线与空间图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，暗场延伸 |

#### Touch Targets

触摸目标 44px；播放/交互按钮保持 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先收起次要时间线，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

图像是现场记录、投影画面、光效、设备与空间；允许暗场、长曝光和高对比。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 暗场、时间线 |
| 1 | 光晕/投影边 | 面板、作品卡 |
| Floating | 强光晕 + 深阴影 | 模态、播放面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。暗场、时间线保持完全平面；只有模态、播放面板才使用强光晕 + 深阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是时间码、坐标、通道编号、光晕和投影边框；不要用无意义的渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签 |
| {rounded.sm} | 8px | 按钮 |
| {rounded.md} | 12px | 输入框 |
| {rounded.lg} | 16px | 作品卡 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 胶囊按钮 |

### Photography Geometry

现场记录、投影画面、光效、设备与空间；暗场、长曝光、高对比。

## Components

### Buttons

`button-primary` — 主按钮是光色实色块；次级按钮是细线；图标按钮是圆形播放键。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 8px 16px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 8px 16px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 8px 16px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像展览目录：作品名、媒介、时间码，底部一条细线。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 24px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 4px 8px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 12px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像控制台：深色底、等宽字、清晰边界。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 8px 12px, min-height 48px.

### Pills & Badges

`badge` — 标签像通道/时间码：小、等宽、胶囊。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 2px 4px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 2px 4px。

### Cards & Containers

`card-base` — 卡片是展签：图像、作品名、媒介、时长。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 16px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 24px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 48px 32px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.ink}`，字体 `{typography.caption}`，padding 48px 24px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 展览首屏：现场图 + 作品名 + 进入按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 展签卡：图像、媒介、时长。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 展览长文：作品说明、时间线、技术标注。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 播放工具条：时间码 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 标记光/信号/交互。
- 让暗场和光建立焦点。
- 用时间码和坐标建立现场感。
- 保持正文在暗场中的对比度。
- 让强调色只出现在关键状态。
- 为移动端关闭装饰性光晕。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用明亮糖果色填满暗场。
- 不要让光晕覆盖正文。
- 不要用过多字体。
- 不要忽略时间/媒介信息。
- 不要用无意义的装饰渐变。
- 不要让界面压过现场图像。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
