---
version: 1.0
name: 新印象派-design-analysis
description: "浪漫氛围语境下的 新印象派：把颜色拆成规则的点，以科学的光学混合取代直觉笔触，画面因此获得冷静的颤动。以主色 #4F7F9E、辅色 #D9A441 与 Inter Tight 建立界面骨架。"

colors:
  primary: "#4F7F9E"
  secondary: "#D9A441"
  on-primary: "#000000"
  canvas: "#EDEAE1"
  surface: "#FCFAF2"
  hairline: "#848789"
  ink: "#26303A"
  muted: "#474E55"
  faint: "#656A6F"
  black: "#0F1317"

typography:
  display:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.04em
  heading:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 45px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.04em
  title:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 29px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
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
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  xl: 14px
  card: 12px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 14px
  md: 20px
  lg: 28px
  xl: 40px
  xxl: 56px
  xxxl: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 40px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 14px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "20px 0"
    minHeight: 44px
  accent-strip:
    backgroundColor: "{colors.secondary}"
    height: 4px
    rounded: "{rounded.sm}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.faint}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "14px 20px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "4px 8px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 28px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 40px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "80px 56px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "80px 40px"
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
    padding: 56px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 28px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 40px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "20px 28px"
---

## Overview

新印象派 把情绪、自然与崇高放在理性之前：雾、月光、废墟、织物和未完成感共同构成画面。把颜色拆成规则的点，以科学的光学混合取代直觉笔触，画面因此获得冷静的颤动。

数字界面通过柔和的低对比色、衬线斜体、诗意留白和大幅氛围图像来实现；它不追求效率，而追求被包围的感觉。

**Key Characteristics:**
- 低对比、雾气般的色彩过渡
- 衬线标题与斜体强调
- 大幅氛围图像与自然母题
- 诗意留白与不对称构图
- 柔和的边缘与织物纹理
- 情绪优先于信息密度
- 代表色：主色 `{colors.primary}`（#4F7F9E），辅色 `{colors.secondary}`（#D9A441）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #4F7F9E): `{colors.primary}` 是雾蓝、玫瑰或暮色紫，`{colors.secondary}` 是更深的自然色。强调色像天光一样弥散，不做硬边高亮。
- **辅色** (`{colors.secondary}` — #D9A441): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 4.86:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EDEAE1): `{colors.canvas}` 是雾白或羊皮纸色，`{colors.surface}` 是更亮的云层；`{colors.hairline}` 极淡，`{colors.black}` 只用于夜景或深色画框。
- **surface** (`{colors.surface}` — #FCFAF2): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.15:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #848789): 分隔线、边框与结构线；与 surface 对比度 3.46:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0F1317): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #26303A): `{colors.ink}` 是深灰褐，`{colors.muted}` 是雾灰，`{colors.faint}` 几乎融入背景。文字像在纸上轻轻落下。 与 canvas 对比度 11.15:1。
- **muted** (`{colors.muted}` — #474E55): 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1。
- **faint** (`{colors.faint}` — #656A6F): 占位、元数据与不可用状态；与 surface 对比度 5.23:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`
- **Body / UI**: `Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 72px | 700 | 1.05 | -0.04em | 首屏/封面标题 |
| {typography.heading} | 45px | 800 | 1.12 | -0.04em | 章节标题 |
| {typography.title} | 29px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 16px | 400 | 1.6 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以使用斜体或混合字重，制造手写般的呼吸。
- 正文行高 1.75–1.9，段落之间留出明显空白。
- 字距略开，避免紧促。
- 强调使用斜体或颜色变化，而不是粗体。
- 允许首字下沉和诗意短行。

### Note on Font Substitutes

展示字体首选 `Inter Tight`，回退链为 `Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Inter`，回退链为 `Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 14px · `{spacing.md}` 20px · `{spacing.lg}` 28px · `{spacing.xl}` 40px · `{spacing.xxl}` 56px · `{spacing.xxxl}` 80px.

间距偏大：段落 24–32px，章节 96–128px；卡片内边距 32–48px。

### Grid & Container

以不对称的 5:7 或 4:6 分栏为主，最大宽度 1200–1360px；图像可以越界，文字保持窄栏。

### Whitespace Philosophy

留白像雾气，包裹图像与文字；不要用密集网格填满页面。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，图像全宽，标题降至 40px |
| Tablet | 640–1023px | 图像与文字上下堆叠，保留大间距 |
| Laptop | 1024–1439px | 不对称双栏，图像越界 |
| Desktop | ≥ 1440px | 内容锁定 1280px，背景图像继续延伸 |

#### Touch Targets

触摸目标 44px；链接通过行高和内边距获得足够点击区域。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠侧栏图像，再折叠双栏，最后将标题与正文压成单列；导航收为简洁菜单。

#### Image Behavior

图像是氛围主角：雾、海、山、废墟、织物；允许柔焦、颗粒和低对比；避免锐利的商业产品图。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠色彩层次 | 背景、长文 |
| 1 | 极浅的暖色阴影 | 卡片、浮层 |
| Floating | 柔和的扩散阴影 | 模态、悬浮卡 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、长文保持无阴影，靠色彩层次；只有模态、悬浮卡才使用柔和的扩散阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰来自图像、纹理和光影，而不是几何纹样；允许纸张颗粒、边缘晕染和手绘线条。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 4px | 按钮、标签 |
| {rounded.md} | 6px | 输入框 |
| {rounded.lg} | 10px | 图像框、卡片 |
| {rounded.xl} | 14px | 大型面板 |
| {rounded.card} | 12px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

摄影以自然光、雾气和柔焦为主；构图留白，主体不必居中；允许胶片颗粒和低饱和。

## Components

### Buttons

`button-primary` — 主按钮是柔和的实色胶囊，次级按钮是细线或纯文字；避免硬边和高对比。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.sm}`。

### Navigation

`nav-bar` — 导航透明或半透明，像浮在画面上方；链接字距略开。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 40px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 8px 14px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 20px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.sm}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框浅色、细边、无强对比；聚焦时只增加一层柔和边界。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 14px 20px, min-height 44px.

### Pills & Badges

`badge` — 标签像书签：小、轻、低对比。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 4px 8px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 4px 8px。

### Cards & Containers

`card-base` — 卡片像画册页：大图、窄文字栏、柔和边界。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 28px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 40px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 80px 56px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 80px 40px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 雾景首屏：大幅图像、左下标题、少量文字。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 画册卡：图像、诗性标题、年份。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 窄栏长文 + 越界图像。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 半透明底部工具条。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.sm}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 与图像建立雾一样的低对比。
- 标题使用 `{typography.display}`，允许斜体。
- 保持大段留白和宽松行高。
- 让图像承担情绪，文字保持克制。
- 用 `{colors.primary}` 做柔和的重点。
- 允许纸张颗粒和轻微柔焦。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用高饱和霓虹色。
- 不要让正文行高低于 1.6。
- 不要用密集卡片网格填满页面。
- 不要给所有元素加硬边阴影。
- 不要让装饰纹样压过图像。
- 不要用过于机械的无衬线标题。
- 不要把 `{rounded.sm}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
