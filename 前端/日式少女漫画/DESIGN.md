---
version: 1.0
name: 日式少女漫画-design-analysis
description: "漫画叙事语境下的 日式少女漫画：以细腻线条、大眼睛、花卉背景和情绪分镜表达少女的内心世界。以主色 #222222、辅色 #D64545 与 Noto Sans JP 建立界面骨架。"

colors:
  primary: "#222222"
  secondary: "#D64545"
  on-primary: "#FFFFFF"
  canvas: "#F1F0ED"
  surface: "#FFFFFF"
  hairline: "#8B8A89"
  ink: "#1A1A1A"
  muted: "#515050"
  faint: "#6E6D6C"
  black: "#0A0A0A"

typography:
  display:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0.02em
  heading:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 35px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 22px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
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
    rounded: "{rounded.full}"
    padding: "12px 16px"
---

## Overview

日式少女漫画 用线、色块和分镜讲故事：轮廓必须清楚，情绪必须立刻被读到。以细腻线条、大眼睛、花卉背景和情绪分镜表达少女的内心世界。

数字界面通过粗轮廓、平涂色块、对话气泡、分镜格和夸张字形来实现；它允许喧闹，但阅读顺序必须清晰。

**Key Characteristics:**
- 清晰轮廓与平涂色块
- 分镜格与对话气泡
- 夸张字形与拟声词
- 高饱和主色 + 黑色骨架
- 速度线、网点、排线
- 明确的阅读顺序
- 代表色：主色 `{colors.primary}`（#222222），辅色 `{colors.secondary}`（#D64545）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #222222): `{colors.primary}` 是主角色，`{colors.secondary}` 是对手/辅助色；黑色轮廓负责统一画面。强调色集中出现在动作和情绪爆点。
- **辅色** (`{colors.secondary}` — #D64545): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 15.91:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #F1F0ED): `{colors.canvas}` 是纸色或画格底色，`{colors.surface}` 是气泡/面板；`{colors.hairline}` 是分镜线，`{colors.black}` 是轮廓与文字。
- **surface** (`{colors.surface}` — #FFFFFF): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.14:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8B8A89): 分隔线、边框与结构线；与 surface 对比度 3.45:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0A0A0A): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1A1A1A): `{colors.ink}` 是正文与对白，`{colors.muted}` 是旁白；文字必须高对比、易读，不能被网点吞没。 与 canvas 对比度 15.27:1。
- **muted** (`{colors.muted}` — #515050): 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1。
- **faint** (`{colors.faint}` — #6E6D6C): 占位、元数据与不可用状态；与 surface 对比度 5.16:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`
- **Body / UI**: `Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 56px | 700 | 1.1 | 0.02em | 首屏/封面标题 |
| {typography.heading} | 35px | 800 | 1.12 | 0.02em | 章节标题 |
| {typography.title} | 22px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以手写、粗体、倾斜或带描边。
- 正文保持 15–17px 和 1.6 行高。
- 对白使用气泡，旁白使用方框。
- 拟声词作为图形元素，不参与正文。
- 阅读顺序从左到右或从右到左必须明确。

### Note on Font Substitutes

展示字体首选 `Noto Sans JP`，回退链为 `Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`；正文/UI 首选 `Noto Sans JP`，回退链为 `Hiragino Sans, Noto Serif SC, Songti SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 2px · `{spacing.xs}` 4px · `{spacing.sm}` 8px · `{spacing.md}` 12px · `{spacing.lg}` 16px · `{spacing.xl}` 24px · `{spacing.xxl}` 32px · `{spacing.xxxl}` 48px.

间距紧凑：分镜间距 8–16px，卡片内边距 16–24px，章节 48–64px。

### Grid & Container

以分镜格为骨架，允许 2/3/4 格排列；最大宽度 1200–1440px。

### Whitespace Philosophy

留白是分镜之间的呼吸，也是对话气泡周围的空白；不要用留白削弱叙事节奏。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列分镜，气泡缩小，标题 36–44px |
| Tablet | 640–1023px | 两列分镜，保持阅读顺序 |
| Laptop | 1024–1439px | 多格分镜与跨页 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

#### Touch Targets

触摸目标 44px；分镜翻页按钮保持 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先改为单列分镜，再移除跨页，最后将气泡叠加在图像上；导航收为菜单。

#### Image Behavior

图像是线稿、平涂、网点或赛璐璐；允许粗轮廓和高对比；保持角色与场景的可读性。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 粗轮廓 | 分镜、背景 |
| 1 | 硬边阴影 | 气泡、面板 |
| Floating | 偏移硬阴影 | 模态、重点面板 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。分镜、背景保持平面 + 粗轮廓；只有模态、重点面板才使用偏移硬阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是速度线、网点、排线、拟声词和分镜边框；不要用柔和渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签 |
| {rounded.sm} | 8px | 按钮 |
| {rounded.md} | 12px | 气泡 |
| {rounded.lg} | 16px | 面板 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 圆形图标按钮 |

### Photography Geometry

以插画/线稿为主；如果使用照片，做高对比、粗轮廓或半调处理。

## Components

### Buttons

`button-primary` — 主按钮是粗轮廓 + 平涂色；次级按钮是白底黑边；图标按钮是圆形。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 8px 16px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 8px 16px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 8px 16px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像漫画目录：粗体、分格、清晰的当前页标记。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 24px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 4px 8px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 12px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像对话框：白底、粗边、圆角。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 8px 12px, min-height 48px.

### Pills & Badges

`badge` — 标签像拟声词：粗体、倾斜、色块底。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 2px 4px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 2px 4px。

### Cards & Containers

`card-base` — 卡片是分镜格：粗边、图像、对白/旁白。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 16px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 24px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 48px 32px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 48px 24px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 封面式首屏：大标题 + 主角图像 + 速度线。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 分镜卡：图像、对白、页码。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 跨页漫画：多格叙事。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 翻页工具条：上一页/下一页/主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.ink}` 或 `{colors.black}` 统一轮廓。
- 标题使用 `{typography.display}` 的夸张形态。
- 用气泡区分对白与旁白。
- 保持阅读顺序清晰。
- 用平涂色块建立角色识别。
- 让网点/速度线服务于动作。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要让正文使用描边字体。
- 不要用柔和渐变替代平涂。
- 不要让分镜顺序含糊。
- 不要让气泡遮住关键画面。
- 不要用过多字体。
- 不要把每个面板都做得同样满。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
