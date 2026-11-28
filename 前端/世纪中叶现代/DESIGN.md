---
version: 1.0
name: 世纪中叶现代-design-analysis
description: "空间生活语境下的 世纪中叶现代：与「中世纪现代主义」同源：以胡桃木、芥末黄、橄榄绿、几何图案和轻松尺度重建战后家庭。以主色 #B08D3F、辅色 #1F5C4A 与 Inter 建立界面骨架。"

colors:
  primary: "#B08D3F"
  secondary: "#1F5C4A"
  on-primary: "#000000"
  canvas: "#F2EAD7"
  surface: "#FBF7ED"
  hairline: "#8B867C"
  ink: "#141414"
  muted: "#504D48"
  faint: "#6D6A63"
  black: "#080808"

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
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  card: 18px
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
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
    padding: "24px 32px"
---

## Overview

世纪中叶现代 把界面当作一间可居住的房间：光线、材质、家具尺度和人的动线决定一切。与「中世纪现代主义」同源：以胡桃木、芥末黄、橄榄绿、几何图案和轻松尺度重建战后家庭。

数字界面通过温暖中性色、天然材质、宽松留白、柔和阴影和生活方式摄影来实现；它让人先感到“想住进去”，再读信息。

**Key Characteristics:**
- 温暖中性色与天然材质
- 宽松留白与柔和阴影
- 生活方式摄影
- 家具/器物尺度
- 低对比、高触感
- 动线与停留感
- 代表色：主色 `{colors.primary}`（#B08D3F），辅色 `{colors.secondary}`（#1F5C4A）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #B08D3F): `{colors.primary}` 是木材、陶土、植物或纺织品的颜色，`{colors.secondary}` 是更深的自然色；强调色温和，不刺眼。
- **辅色** (`{colors.secondary}` — #1F5C4A): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 6.73:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #F2EAD7): `{colors.canvas}` 是墙面/纸色，`{colors.surface}` 是家具/织物面；`{colors.hairline}` 是接缝，`{colors.black}` 是深木/金属。
- **surface** (`{colors.surface}` — #FBF7ED): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8B867C): 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #080808): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #141414): `{colors.ink}` 是深色文字，`{colors.muted}` 是说明，`{colors.faint}` 是元数据。文字像房间里的标签，安静但清晰。 与 canvas 对比度 15.37:1。
- **muted** (`{colors.muted}` — #504D48): 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1。
- **faint** (`{colors.faint}` — #6D6A63): 占位、元数据与不可用状态；与 surface 对比度 5.04:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`
- **Body / UI**: `Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 64px | 600 | 1.05 | -0.03em | 首屏/封面标题 |
| {typography.heading} | 40px | 700 | 1.12 | -0.03em | 章节标题 |
| {typography.title} | 26px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题温和、字距略开。
- 正文 16–18px，行高 1.7–1.8。
- 强调用颜色和材质，不用粗体。
- 标签像家具铭牌：小、清晰。
- 允许手写或有机字形作为点缀。

### Note on Font Substitutes

展示字体首选 `Inter`，回退链为 `Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Inter`，回退链为 `Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

宽松：卡片内边距 24–40px，章节 80–128px；元素之间像家具一样留出通道。

### Grid & Container

12 栏网格，允许 5:7 的居住式分栏；最大宽度 1200–1440px。

### Whitespace Philosophy

留白是房间的空气和动线；不要用家具填满每个角落。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，图像全宽，标题 36–44px |
| Tablet | 640–1023px | 双栏，图像与文字错落 |
| Laptop | 1024–1439px | 完整空间布局 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

#### Touch Targets

触摸目标 44px；移动端主要操作 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠侧栏图像，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

生活方式摄影：自然光、真实空间、织物/木材/植物；允许柔和阴影和温暖色调。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠材质和色差 | 墙面、背景 |
| 1 | 柔和暖阴影 | 卡片、家具块 |
| Floating | 较大扩散阴影 | 模态、悬浮面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。墙面、背景保持无阴影，靠材质和色差；只有模态、悬浮面板才使用较大扩散阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是材质、植物、织物纹理和柔和光影；不要用霓虹和硬边几何。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签 |
| {rounded.sm} | 8px | 按钮 |
| {rounded.md} | 12px | 输入框 |
| {rounded.lg} | 16px | 卡片、图像框 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 圆形按钮 |

### Photography Geometry

自然光、真实空间、生活场景；强调材质和人的痕迹，避免过度摆拍。

## Components

### Buttons

`button-primary` — 主按钮是温暖实色胶囊；次级按钮是细边；图标按钮是圆形。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航安静、半透明或暖色底，链接字距略开。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框浅色、柔和边界、温暖文字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 48px.

### Pills & Badges

`badge` — 标签像家具标签：小、低对比。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是房间一角：大图、标题、材质说明。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 空间首屏：大图 + 左下标题 + 一个按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 房间卡：图像、材质、尺寸。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 生活方式长文：窄栏 + 大图。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 底部工具条：收藏、分享、主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的暖中性色建立空间。
- 保持宽松留白和柔和阴影。
- 标题使用温和衬线或温暖无衬线。
- 让摄影承担氛围。
- 用 `{colors.primary}` 做材质式强调。
- 保持移动端触控舒适。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用冷硬的霓虹色。
- 不要让阴影过重。
- 不要用密集网格填满空间。
- 不要用过多字体。
- 不要让装饰压过摄影。
- 不要用过度滤镜制造假生活。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
