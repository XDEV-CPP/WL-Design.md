---
version: 1.0
name: 和服美学-design-analysis
description: "服饰礼制语境下的 和服美学：以直线剪裁、腰带、季节纹样和织物肌理把身体包裹成平面构图。以主色 #1F3A63、辅色 #C74A32 与 Noto Serif JP 建立界面骨架。"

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
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.1em
  heading:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 50px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.1em
  title:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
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
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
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
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "24px 0"
    minHeight: 44px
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
    minHeight: 44px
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

和服美学 以身体、织物与礼制为尺度：领口、袖型、腰带、层叠和纹样共同标记身份、季节与场合。以直线剪裁、腰带、季节纹样和织物肌理把身体包裹成平面构图。

数字界面通过平面剪裁般的版式、织物纹理、传统色、宽字距和仪式化留白来实现；它像一册服饰图谱，而不是快时尚目录。

**Key Characteristics:**
- 平面剪裁与层叠结构
- 织物纹理与手工细节
- 传统色与身份符号
- 宽字距与竖排/横排混用
- 仪式化留白与对称
- 纹样即叙事
- 代表色：主色 `{colors.primary}`（#1F3A63），辅色 `{colors.secondary}`（#C74A32）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #1F3A63): `{colors.primary}` 是服饰的主色或身份色，`{colors.secondary}` 是镶边、腰带或纹样色；颜色少而庄重，强调材质与层次。
- **辅色** (`{colors.secondary}` — #C74A32): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 11.39:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #F1E6D0): `{colors.canvas}` 是纸/绢/织物底，`{colors.surface}` 是衣料或册页面；`{colors.hairline}` 是缝线/界格，`{colors.black}` 是深色织锦或墨。
- **surface** (`{colors.surface}` — #FBF3E5): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8A8478): 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0B0A0A): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1B1A18): `{colors.ink}` 是主文字，`{colors.muted}` 是说明，`{colors.faint}` 是元数据。文字像服饰图注，安静、精确、可追溯。 与 canvas 对比度 14.05:1。
- **muted** (`{colors.muted}` — #4F4B44): 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1。
- **faint** (`{colors.faint}` — #6C675E): 占位、元数据与不可用状态；与 surface 对比度 5.10:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif`
- **Body / UI**: `Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 80px | 500 | 1.05 | 0.1em | 首屏/封面标题 |
| {typography.heading} | 50px | 600 | 1.12 | 0.1em | 章节标题 |
| {typography.title} | 32px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.8 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以使用宽字距或竖排。
- 正文 16–18px，行高 1.75。
- 使用传统色与织物色，不用霓虹。
- 强调用层次、纹样和材质，不用粗体堆叠。
- 允许图注、编号和局部放大。

### Note on Font Substitutes

展示字体首选 `Noto Serif JP`，回退链为 `Yu Mincho, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Noto Serif JP`，回退链为 `Yu Mincho, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

间距偏松：图注与图像 16–24px，章节 80–112px；留白像册页。

### Grid & Container

以立轴/册页/图谱为骨架，最大宽度 1080–1280px；图像可以竖幅，文字窄栏。

### Whitespace Philosophy

留白是服饰的展台：让织物、纹样和轮廓被看清，不要用信息填满。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，竖排改横排，标题 40px |
| Tablet | 640–1023px | 图文上下错落 |
| Laptop | 1024–1439px | 册页式多栏 |
| Desktop | ≥ 1440px | 内容锁定 1200px，两侧留白如装裱 |

#### Touch Targets

触摸目标 44px；图注链接增加内边距。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠图注侧栏，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

服饰摄影、织物特写、纹样平铺、穿着姿态；允许竖幅、局部放大和纸绢纹理。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面，靠织物层次 | 册页、背景 |
| 1 | 极淡纸面阴影 | 卡片、浮层 |
| Floating | 柔和装裱阴影 | 模态、展开页 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。册页、背景保持完全平面，靠织物层次；只有模态、展开页才使用柔和装裱阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是缝线、镶边、纹样、界格和印章；不要用现代霓虹或塑料质感。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签 |
| {rounded.sm} | 8px | 按钮 |
| {rounded.md} | 12px | 输入框 |
| {rounded.lg} | 16px | 册页、卡片 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 圆形印章按钮 |

### Photography Geometry

服饰摄影以自然光、织物纹理和穿着姿态为主；允许平铺、局部和竖幅。

## Components

### Buttons

`button-primary` — 主按钮像织带或印章：实色、窄长或方形；次级按钮是细线或纯文字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像册页目录：安静、宽字距、少量链接。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像图注栏：浅纸底、细线、清晰文字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 44px.

### Pills & Badges

`badge` — 标签像织唛：小、方形或圆角、低对比。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是服饰图谱页：图像、名称、材质、场合。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 服饰首屏：竖幅图像 + 题名 + 一句说明。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 服饰卡：图像、名称、材质、年代。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 图谱长文：图像 + 窄栏图注。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 册页工具条：翻页、缩放、主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的纸/绢色建立温度。
- 让织物纹理和层次可见。
- 标题使用宽字距或竖排。
- 用传统色和身份符号。
- 保持图注可追溯。
- 让留白成为展台。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用霓虹色和塑料质感。
- 不要让纹样压过文字。
- 不要把所有图像裁成同一比例。
- 不要用过多字体。
- 不要省略材质和场合信息。
- 不要用快时尚式的密集促销。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
