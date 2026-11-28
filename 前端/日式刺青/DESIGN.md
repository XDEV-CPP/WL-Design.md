---
version: 1.0
name: 日式刺青-design-analysis
description: "身体印记语境下的 日式刺青：以浮世绘题材、满背构图、波浪和鲤鱼把身体变成流动的画卷。以主色 #1F3A63、辅色 #C74A32 与 Noto Sans JP 建立界面骨架。"

colors:
  primary: "#1F3A63"
  secondary: "#C74A32"
  on-primary: "#FFFFFF"
  canvas: "#F1E6D0"
  surface: "#FBF3E5"
  hairline: "#8A8478"
  ink: "#1B1A18"
  muted: "#4F4B44"
  faint: "#6C675E"
  black: "#0B0A0A"

typography:
  display:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 68px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0.04em
  heading:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.04em
  title:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 27px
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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.sm}"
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

日式刺青 把皮肤当作画布：线条、黑度、留白、愈合后的质感与身体曲线共同决定构图。以浮世绘题材、满背构图、波浪和鲤鱼把身体变成流动的画卷。

数字界面通过近黑底色、纸/肌肤中性色、单点朱红或靛蓝、粗线几何、手稿式排版和局部特写来实现；它像一本刺青工作室的图册，而不是电商货架。

**Key Characteristics:**
- 近黑与肌肤中性色
- 粗线、黑灰渐变或点刺
- 身体曲线与留白
- 手稿/闪图式排版
- 单点强调色
- 愈合质感与颗粒
- 代表色：主色 `{colors.primary}`（#1F3A63），辅色 `{colors.secondary}`（#C74A32）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #1F3A63): `{colors.primary}` 是墨色或主图腾色，`{colors.secondary}` 是朱红、靛蓝或第二墨色；强调色只用于标记、编号与关键动作。
- **辅色** (`{colors.secondary}` — #C74A32): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 11.39:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #F1E6D0): `{colors.canvas}` 是纸/肌肤底色，`{colors.surface}` 是图稿纸或工作台面；`{colors.hairline}` 是辅助线，`{colors.black}` 是最深的墨。
- **surface** (`{colors.surface}` — #FBF3E5): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8A8478): 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0B0A0A): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1B1A18): `{colors.ink}` 是主文字与标题，`{colors.muted}` 是说明，`{colors.faint}` 是图稿编号与尺寸标注。文字要像工作室手记，精确、克制。 与 canvas 对比度 14.05:1。
- **muted** (`{colors.muted}` — #4F4B44): 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1。
- **faint** (`{colors.faint}` — #6C675E): 占位、元数据与不可用状态；与 surface 对比度 5.10:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`
- **Body / UI**: `Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 68px | 600 | 1.1 | 0.04em | 首屏/封面标题 |
| {typography.heading} | 42px | 700 | 1.12 | 0.04em | 章节标题 |
| {typography.title} | 27px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.8 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题像图稿标题：粗、短、可裁切。
- 正文 15–16px，行高 1.6。
- 图稿编号和尺寸用等宽字。
- 线条粗细建立层级，不靠阴影。
- 强调色只出现在一处。

### Note on Font Substitutes

展示字体首选 `Noto Sans JP`，回退链为 `Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`；正文/UI 首选 `Noto Sans JP`，回退链为 `Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 2px · `{spacing.xs}` 4px · `{spacing.sm}` 8px · `{spacing.md}` 12px · `{spacing.lg}` 16px · `{spacing.xl}` 24px · `{spacing.xxl}` 32px · `{spacing.xxxl}` 48px.

图稿间距紧凑：8–16px；章节之间 64–96px，让图稿呼吸。

### Grid & Container

以图稿板为骨架：12 栏或不等宽拼贴，最大宽度 1280–1440px；允许满幅身体摄影。

### Whitespace Philosophy

留白像皮肤：图稿周围必须留出安全距离，不要让元素贴边。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，图稿全宽，标题降至 32–40px |
| Tablet | 640–1023px | 双栏图稿，说明置于图下 |
| Laptop | 1024–1439px | 三栏图稿墙 |
| Desktop | ≥ 1440px | 内容锁定 1440px，两侧留白 |

#### Touch Targets

触摸目标 44px；图稿缩放和预约按钮保持 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠图稿说明，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

图像以刺青特写、身体局部、手稿、工作室场景为主；允许黑白、高对比和颗粒。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 图稿、背景 |
| 1 | 极浅纸面阴影 | 图稿卡、浮层 |
| Floating | 柔和深阴影 | 模态、预约面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。图稿、背景保持完全平面；只有模态、预约面板才使用柔和深阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是辅助线、编号、尺寸标注、印章和图稿胶带；不要用彩色渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 4px | 按钮 |
| {rounded.md} | 6px | 输入框 |
| {rounded.lg} | 10px | 图稿卡 |
| {rounded.xl} | 14px | 大面板 |
| {rounded.card} | 12px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

刺青特写、身体局部、黑白肖像、工作台与手稿；硬光、高对比、颗粒。

## Components

### Buttons

`button-primary` — 主按钮是墨色实色块；次级按钮是细线；图标按钮像图章。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 8px 16px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 8px 16px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 8px 16px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.sm}`。

### Navigation

`nav-bar` — 导航像工作室目录：等宽编号、少量链接、底部一条细线。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 24px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 4px 8px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 12px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.sm}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像预约单：浅底、细线、清晰标签。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 8px 12px, min-height 48px.

### Pills & Badges

`badge` — 标签像图稿编号：小、等宽、胶囊。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 2px 4px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 2px 4px。

### Cards & Containers

`card-base` — 卡片是图稿页：图像、编号、风格、尺寸。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 16px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 24px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 48px 32px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 48px 24px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 工作室首屏：满幅刺青特写 + 粗标题 + 预约按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 图稿卡：图像、编号、风格、尺寸。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 图稿长文：手稿、说明、辅助线。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 预约工具条：风格筛选 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.sm}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 作为墨色骨架。
- 让刺青特写成为主角。
- 用编号和尺寸标注建立图稿感。
- 保持黑白/肌肤色的克制。
- 强调色只用于一处。
- 让图稿周围留出安全距离。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用彩色糖果渐变。
- 不要把图稿做成电商产品卡。
- 不要给刺青照片加强滤镜。
- 不要用过多字体。
- 不要让装饰压过图像。
- 不要隐藏风格、尺寸和预约信息。
- 不要把 `{rounded.sm}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
