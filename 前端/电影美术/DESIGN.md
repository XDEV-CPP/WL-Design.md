---
version: 1.0
name: 电影美术-design-analysis
description: "舞台银幕语境下的 电影美术：以场景、道具、色彩和光线构建镜头中的世界，让每一帧都服务叙事。以主色 #1F3A5F、辅色 #B07A3F 与 Rajdhani 建立界面骨架。"

colors:
  primary: "#1F3A5F"
  secondary: "#B07A3F"
  on-primary: "#FFFFFF"
  canvas: "#0F1218"
  surface: "#181E28"
  hairline: "#66686E"
  ink: "#EEF0F5"
  muted: "#A5A8AD"
  faint: "#82858A"
  black: "#000000"

typography:
  display:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: 0.08em
  heading:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.08em
  title:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 32px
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
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 18px
  card: 14px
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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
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
    padding: "0 40px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 14px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "20px 0"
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
    padding: "14px 20px"
    minHeight: 48px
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
    textColor: "{colors.ink}"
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

电影美术 用空间、光线、服装与调度讲故事：画面不是孤立的，而是为观看的时间与距离服务。以场景、道具、色彩和光线构建镜头中的世界，让每一帧都服务叙事。

数字界面通过深色观众席、聚光灯式高亮、宽银幕比例、戏剧性衬线标题和分镜式卡片来实现；它像一张制作手册或剧目海报。

**Key Characteristics:**
- 深色底与聚光灯
- 宽银幕/舞台画框
- 戏剧性标题
- 分镜式信息层级
- 材质、服装与灯光
- 叙事性图像
- 代表色：主色 `{colors.primary}`（#1F3A5F），辅色 `{colors.secondary}`（#B07A3F）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #1F3A5F): `{colors.primary}` 是聚光灯色或主视觉色，`{colors.secondary}` 是服装/布景的对比色；强调色像舞台追光，只落在关键动作上。
- **辅色** (`{colors.secondary}` — #B07A3F): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 11.48:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #0F1218): `{colors.canvas}` 是观众席/暗场，`{colors.surface}` 是布景或银幕面；`{colors.hairline}` 是台口/画框线，`{colors.black}` 是侧幕与阴影。
- **surface** (`{colors.surface}` — #181E28): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #66686E): 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #000000): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #EEF0F5): `{colors.ink}` 是主文字与剧目名，`{colors.muted}` 是演职员与说明，`{colors.faint}` 是场次与时间码。标题可以有戏剧性，正文保持节目单的清晰。 与 canvas 对比度 16.44:1。
- **muted** (`{colors.muted}` — #A5A8AD): 次级说明、注释与导航非当前项；与 canvas 对比度 7.86:1。
- **faint** (`{colors.faint}` — #82858A): 占位、元数据与不可用状态；与 surface 对比度 4.52:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif`
- **Body / UI**: `Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 80px | 600 | 1.05 | 0.08em | 首屏/封面标题 |
| {typography.heading} | 50px | 700 | 1.12 | 0.08em | 章节标题 |
| {typography.title} | 32px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题像剧目名：大、居中或偏置，允许高对比。
- 正文 15–16px，行高 1.6。
- 场次、时间码使用等宽字。
- 用画框和台口建立观看距离。
- 高亮只落在当前场景。

### Note on Font Substitutes

展示字体首选 `Rajdhani`，回退链为 `Chakra Petch, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Chakra Petch`，回退链为 `Rajdhani, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 14px · `{spacing.md}` 20px · `{spacing.lg}` 28px · `{spacing.xl}` 40px · `{spacing.xxl}` 56px · `{spacing.xxxl}` 80px.

节目单区块 32–64px，幕间留白 96–160px；间距取本风格的 token 刻度。

### Grid & Container

以舞台台口/宽银幕为骨架：16:9 或 2.39:1 画框 + 12 栏；最大宽度 1440–1600px。

### Whitespace Philosophy

留白像暗场：让主体被追光看见，不要让节目单填满画面。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，画框改为竖幅，标题 36–44px |
| Tablet | 640–1023px | 双栏节目单，画框保持 16:9 |
| Laptop | 1024–1439px | 完整舞台画框 + 侧栏 |
| Desktop | ≥ 1440px | 内容锁定 1440px，暗场延伸 |

#### Touch Targets

触摸目标 44px；购票/播放按钮保持 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠演职员表，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

图像是剧照、分镜、舞台模型、服装与灯光特写；允许宽银幕、暗场和高对比。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 暗场、节目单 |
| 1 | 聚光灯式高亮 | 卡片、剧照 |
| Floating | 深阴影 + 光晕 | 模态、播放面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。暗场、节目单保持完全平面；只有模态、播放面板才使用深阴影 + 光晕。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是台口、画框、场次编号、追光和节目单线；不要用无意义的渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 4px | 按钮 |
| {rounded.md} | 8px | 输入框 |
| {rounded.lg} | 12px | 剧照卡 |
| {rounded.xl} | 18px | 大面板 |
| {rounded.card} | 14px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

剧照、舞台模型、服装与灯光特写；宽银幕、暗场、高对比、戏剧光。

## Components

### Buttons

`button-primary` — 主按钮是聚光灯色实色块；次级按钮是细线；图标按钮像舞台提示灯。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.sm}`。

### Navigation

`nav-bar` — 导航像节目单：场次编号、清晰分组、底部一条细线。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 40px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 8px 14px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 20px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.sm}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框深色底、细边、等宽场次字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 14px 20px, min-height 48px.

### Pills & Badges

`badge` — 标签像场次/角色牌：小、全大写、胶囊。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 4px 8px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 4px 8px。

### Cards & Containers

`card-base` — 卡片是剧照页：图像、场次、角色、时间码。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 28px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 40px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 80px 56px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.ink}`，字体 `{typography.caption}`，padding 80px 40px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 剧目首屏：宽银幕剧照 + 剧目名 + 购票按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 剧照卡：图像、场次、角色。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 节目单长文：剧情、演职员、引文。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 播放工具条：时间码 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.sm}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 做追光。
- 让剧照占据画框。
- 用场次和角色建立节目单层级。
- 保持暗场与高对比。
- 让标题有戏剧性但可读。
- 在移动端把画框改为竖幅。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用明亮糖果色填满画面。
- 不要让节目单压过剧照。
- 不要用过多发光。
- 不要用无意义的装饰字体排正文。
- 不要忽略场次和时间信息。
- 不要在暗场中使用低对比正文。
- 不要把 `{rounded.sm}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
