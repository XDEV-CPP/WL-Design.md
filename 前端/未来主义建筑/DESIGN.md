---
version: 1.0
name: 未来主义建筑-design-analysis
description: "建筑结构语境下的 未来主义建筑：以速度、机械、垂直体和动态斜线想象城市，建筑像一台巨大的机器。以主色 #D12F26、辅色 #111111 与 Oswald 建立界面骨架。"

colors:
  primary: "#D12F26"
  secondary: "#111111"
  on-primary: "#FFFFFF"
  canvas: "#EFE9DC"
  surface: "#FAF6EE"
  hairline: "#89867F"
  ink: "#141414"
  muted: "#4E4C49"
  faint: "#6C6964"
  black: "#080808"

typography:
  display:
    fontFamily: "Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 84px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 34px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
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
  xs: 16px
  sm: 24px
  md: 32px
  lg: 48px
  xl: 72px
  xxl: 96px
  xxxl: 128px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "24px 48px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "24px 48px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "24px 48px"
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
    padding: "0 72px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "16px 24px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "32px 0"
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
    padding: "24px 32px"
    minHeight: 48px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "8px 16px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 48px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 72px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "128px 96px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "128px 72px"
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
    padding: 96px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 48px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 72px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "32px 48px"
---

## Overview

未来主义建筑 让结构成为形式：梁、柱、板、壳、网格与光线决定空间，也决定界面。以速度、机械、垂直体和动态斜线想象城市，建筑像一台巨大的机器。

数字界面通过混凝土/石材/玻璃色、严格模块、巨型标题、工程图和结构线来实现；它强调尺度、节点与材料的真实。

**Key Characteristics:**
- 混凝土/石材/玻璃色
- 严格模块与结构线
- 巨型标题与工程图
- 真实材料与节点
- 光影与尺度感
- 少装饰、重结构
- 代表色：主色 `{colors.primary}`（#D12F26），辅色 `{colors.secondary}`（#111111）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #D12F26): `{colors.primary}` 是结构材料色或信号色，`{colors.secondary}` 是阴影/玻璃色；强调色用于节点、尺寸和关键操作。
- **辅色** (`{colors.secondary}` — #111111): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 5.07:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFE9DC): `{colors.canvas}` 是混凝土/纸色，`{colors.surface}` 是玻璃/面板；`{colors.hairline}` 是结构线，`{colors.black}` 是阴影/钢。
- **surface** (`{colors.surface}` — #FAF6EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #89867F): 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #080808): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #141414): `{colors.ink}` 是主文字，`{colors.muted}` 是注释，`{colors.faint}` 是工程标注。文字像图纸标签，精确。 与 canvas 对比度 15.23:1。
- **muted** (`{colors.muted}` — #4E4C49): 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1。
- **faint** (`{colors.faint}` — #6C6964): 占位、元数据与不可用状态；与 surface 对比度 5.07:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif`
- **Body / UI**: `Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 84px | 700 | 1.05 | 0.02em | 首屏/封面标题 |
| {typography.heading} | 52px | 800 | 1.12 | 0.02em | 章节标题 |
| {typography.title} | 34px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.65 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以超大、超紧或全大写。
- 正文 16–17px，行高 1.6–1.7。
- 使用等宽字体标注尺寸。
- 全大写标签拉开字距。
- 强调用结构和位置，不用装饰。

### Note on Font Substitutes

展示字体首选 `Oswald`，回退链为 `Arial Narrow, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Roboto Condensed`，回退链为 `Arial Narrow, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 8px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 8px · `{spacing.xs}` 16px · `{spacing.sm}` 24px · `{spacing.md}` 32px · `{spacing.lg}` 48px · `{spacing.xl}` 72px · `{spacing.xxl}` 96px · `{spacing.xxxl}` 128px.

模块间距 16/24/32px，章节 80–128px；以本风格的 token 刻度为准。

### Grid & Container

12 栏或结构柱网，最大宽度 1280–1600px；允许全出血和巨型模块。

### Whitespace Philosophy

留白是空间，不是空白；它必须与结构线、模块和光线对齐。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，标题 40–52px，结构线简化 |
| Tablet | 640–1023px | 双栏模块，图像跨栏 |
| Laptop | 1024–1439px | 完整柱网与节点 |
| Desktop | ≥ 1440px | 内容锁定 1600px |

#### Touch Targets

触摸目标 44px；移动端主要操作 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠次要模块，再减少柱网，最后单列；导航收为结构菜单。

#### Image Behavior

建筑摄影、模型、工程图、材料节点；强调尺度、光线和真实材质。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 结构线 | 图纸、背景 |
| 1 | 浅阴影 + 材料边 | 面板、卡片 |
| Floating | 深阴影 + 玻璃模糊 | 模态、悬浮面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。图纸、背景保持平面 + 结构线；只有模态、悬浮面板才使用深阴影 + 玻璃模糊。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是结构线、节点、尺寸标注和材料接缝；不要用无意义的曲线。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 0px | 小标签 |
| {rounded.sm} | 2px | 按钮 |
| {rounded.md} | 4px | 输入框 |
| {rounded.lg} | 6px | 面板 |
| {rounded.xl} | 8px | 大面板 |
| {rounded.card} | 6px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

建筑摄影、模型、材料特写；强调透视、光线和尺度。

## Components

### Buttons

`button-primary` — 主按钮是实色块；次级按钮是细线；图标按钮是方形或圆形。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 24px 48px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 24px 48px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.xs}`, padding 24px 48px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.xs}`。

### Navigation

`nav-bar` — 导航像建筑标牌：清晰、等距、结构线分隔。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 72px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 16px 24px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 32px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.xs}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框方形、细边、工程标注式标签。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 24px 32px, min-height 48px.

### Pills & Badges

`badge` — 标签是尺寸标注：小、全大写、等宽。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 8px 16px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 8px 16px。

### Cards & Containers

`card-base` — 卡片是项目模块：图像、标题、地点、年份。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 48px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 72px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 128px 96px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 128px 72px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 建筑首屏：大幅照片 + 巨型标题。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 项目卡：图像、地点、年份。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 工程长文：图纸 + 窄栏说明。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 项目工具条：视图切换 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.xs}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的材料色建立尺度。
- 保持结构线和模块精确。
- 标题可以使用巨型无衬线。
- 用等宽字体标注尺寸。
- 让摄影和图纸承担细节。
- 保持移动端可读性。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用无意义的装饰曲线。
- 不要给结构线加阴影。
- 不要用过多颜色。
- 不要让标题压过图像。
- 不要忽略节点和材料信息。
- 不要用卡通圆角破坏结构。
- 不要把 `{rounded.xs}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
