---
version: 1.0
name: 丝网印刷-design-analysis
description: "观念实验语境下的 丝网印刷：以刮板把油墨透过网孔压到承印物上，色块平整、边界锐利，适合复制与海报。以主色 #E63946、辅色 #F1C40F 与 Inter Tight 建立界面骨架。"

colors:
  primary: "#E63946"
  secondary: "#F1C40F"
  on-primary: "#000000"
  canvas: "#F1ECE0"
  surface: "#FFFBF2"
  hairline: "#8B8881"
  ink: "#161616"
  muted: "#504E4B"
  faint: "#6D6B67"
  black: "#090909"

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
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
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
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.sm}"
    padding: "12px 16px"
---

## Overview

丝网印刷 把“想法”放在“美”之前：挪用、反讽、日常物、文字与图像的错位都是材料。以刮板把油墨透过网孔压到承印物上，色块平整、边界锐利，适合复制与海报。

数字界面通过意外排版、现成图像、黑白与高饱和的碰撞、以及可被解读的结构来实现；它不追求和谐，而追求可讨论性。

**Key Characteristics:**
- 观念优先于形式
- 挪用、拼贴、反讽
- 文字作为图像
- 高对比与意外配色
- 反网格、错位、重复
- 可读性与挑衅之间的张力
- 代表色：主色 `{colors.primary}`（#E63946），辅色 `{colors.secondary}`（#F1C40F）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #E63946): `{colors.primary}` 可以是一个“被挪用的品牌色”，`{colors.secondary}` 是对抗色；颜色不必和谐，但必须有意图。
- **辅色** (`{colors.secondary}` — #F1C40F): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 5.04:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #F1ECE0): `{colors.canvas}` 是纸/屏幕底，`{colors.surface}` 是现成物表面；`{colors.hairline}` 可以变成粗线或扫描线。
- **surface** (`{colors.surface}` — #FFFBF2): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.14:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8B8881): 分隔线、边框与结构线；与 surface 对比度 3.43:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #090909): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #161616): `{colors.ink}` 是正文与标语，`{colors.muted}` 是注释；文字经常被放大、裁切或重复，成为图像本身。 与 canvas 对比度 15.35:1。
- **muted** (`{colors.muted}` — #504E4B): 次级说明、注释与导航非当前项；与 canvas 对比度 7.03:1。
- **faint** (`{colors.faint}` — #6D6B67): 占位、元数据与不可用状态；与 surface 对比度 5.15:1。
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

- 标题可以把文字当图像：超大、裁切、重复。
- 正文保持可读，但允许短句和碎片化。
- 使用等宽字体标注元信息，制造档案感。
- 强调用对比、错位和挪用，不用装饰。
- 允许一处“坏排版”，但只在一处。

### Note on Font Substitutes

展示字体首选 `Inter Tight`，回退链为 `Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Inter`，回退链为 `Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 2px · `{spacing.xs}` 4px · `{spacing.sm}` 8px · `{spacing.md}` 12px · `{spacing.lg}` 16px · `{spacing.xl}` 24px · `{spacing.xxl}` 32px · `{spacing.xxxl}` 48px.

间距可以是断奏式的：0、4、16、48px 交替；卡片内边距 16–32px。

### Grid & Container

允许网格可见、错位或被故意打破；最大宽度 1200–1440px，元素可以越界。

### Whitespace Philosophy

留白可以很大，也可以为零；关键是让它成为论点的一部分，而不是默认值。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，裁切和重叠减少，标语保持大号 |
| Tablet | 640–1023px | 双栏错位，图像与文字互相侵入 |
| Laptop | 1024–1439px | 完整反网格构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景继续延伸 |

#### Touch Targets

触摸目标 44px；文字链接必须有明确下划线或色块。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先移除重叠，再折叠双栏，最后单列；导航收为极简菜单。

#### Image Behavior

图像可以是现成物、扫描件、低分辨率截图、黑白照片；允许粗糙、裁切和重复。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 背景、文字 |
| 1 | 硬边阴影或扫描线 | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、文字保持完全平面；只有模态、重点元素才使用偏移硬阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是引号、箭头、编号、裁切线和重复文字；不要用无意义的渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 4px | 按钮 |
| {rounded.md} | 6px | 输入框 |
| {rounded.lg} | 10px | 卡片 |
| {rounded.xl} | 14px | 大面板 |
| {rounded.card} | 12px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

现成图像、档案照片、低分辨率截图、复印质感；允许黑白、过曝和像素化。

## Components

### Buttons

`button-primary` — 按钮可以像标签、印章或系统按钮；主按钮实色，次级按钮粗描边。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 8px 16px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 8px 16px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 8px 16px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.sm}`。

### Navigation

`nav-bar` — 导航可以极简，也可以像文件目录；用编号和等宽字建立档案感。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 24px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 4px 8px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 12px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.sm}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像表格或终端：等宽字、清晰边界、无装饰。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 8px 12px, min-height 44px.

### Pills & Badges

`badge` — 标签是印章或编号：小、紧凑、全大写。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 2px 4px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 2px 4px。

### Cards & Containers

`card-base` — 卡片是档案页：图像、标题、元数据、一条粗线。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 16px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 24px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 48px 32px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 48px 24px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 宣言式首屏：超大标语 + 一张现成图像。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 档案卡：图像、编号、注释。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 错位长文：正文、引文、扫描件并置。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 终端式工具条：等宽标签 + 一个主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.sm}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 制造一个有意图的冲突。
- 把文字当作图像来处理。
- 用等宽字体标注元信息。
- 允许一处刻意的错位或裁切。
- 保持正文的底线可读性。
- 让留白或密度成为论点。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要为了“酷”而失去信息层级。
- 不要用无意义的装饰性渐变。
- 不要让所有元素都错位。
- 不要用过多字体家族。
- 不要隐藏来源和注释。
- 不要用柔和的糖果色削弱锋芒。
- 不要把 `{rounded.sm}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
