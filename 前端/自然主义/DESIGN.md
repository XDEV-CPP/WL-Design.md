---
version: 1.0
name: 自然主义-design-analysis
description: "现实观察语境下的 自然主义：以近乎科学的耐心观察自然，把植物、光线与生态关系转化为可阅读的细节。以主色 #3F6B4F、辅色 #B08D3F 与 Cormorant Garamond 建立界面骨架。"

colors:
  primary: "#3F6B4F"
  secondary: "#B08D3F"
  on-primary: "#FFFFFF"
  canvas: "#EFECDF"
  surface: "#FBF9EE"
  hairline: "#85897F"
  ink: "#1F2A22"
  muted: "#485048"
  faint: "#666D63"
  black: "#0C110E"

typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 76px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 47px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif"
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
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  xxxl: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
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
    padding: "0 32px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 12px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "16px 0"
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
    padding: "12px 16px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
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
    padding: 24px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 32px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "64px 48px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "64px 32px"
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
    padding: 48px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 24px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 32px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    padding: "16px 24px"
---

## Overview

自然主义 把目光投向可被验证的日常：材料、劳动、光线和具体的人。以近乎科学的耐心观察自然，把植物、光线与生态关系转化为可阅读的细节。

数字界面通常表现为中性色底、纪实图像、清晰表格与标签、少装饰的排版；它让内容自己说话。

**Key Characteristics:**
- 中性、土质、低饱和的色彩
- 纪实图像与真实材质
- 清晰的表格、标签与注释
- 高可读性的正文
- 少装饰、重内容
- 稳定网格与节奏
- 代表色：主色 `{colors.primary}`（#3F6B4F），辅色 `{colors.secondary}`（#B08D3F）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #3F6B4F): `{colors.primary}` 是赭石、铁锈或深绿，`{colors.secondary}` 是更深的土色。强调色用于链接、数据和关键标签，不用于装饰。
- **辅色** (`{colors.secondary}` — #B08D3F): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 6.13:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFECDF): `{colors.canvas}` 是纸/布/水泥色，`{colors.surface}` 是略亮的卡片；`{colors.hairline}` 是明确的表格线，`{colors.black}` 用于标题或页脚。
- **surface** (`{colors.surface}` — #FBF9EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #85897F): 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0C110E): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1F2A22): `{colors.ink}` 是高对比正文，`{colors.muted}` 是注释，`{colors.faint}` 是元数据。文字层级像一份被认真排版的报告。 与 canvas 对比度 12.55:1。
- **muted** (`{colors.muted}` — #485048): 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1。
- **faint** (`{colors.faint}` — #666D63): 占位、元数据与不可用状态；与 surface 对比度 5.06:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif`
- **Body / UI**: `Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 76px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| {typography.heading} | 47px | 600 | 1.12 | 0.01em | 章节标题 |
| {typography.title} | 30px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 18px | 400 | 1.7 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 正文 16–18px，行高 1.65–1.75。
- 标题不夸张字距，保持紧凑可信。
- 表格数字使用等宽或表格数字特性。
- 强调用字重和颜色，不用阴影。
- 注释与正文形成清晰但克制的大小对比。

### Note on Font Substitutes

展示字体首选 `Cormorant Garamond`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Source Serif 4`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 4px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 12px · `{spacing.md}` 16px · `{spacing.lg}` 24px · `{spacing.xl}` 32px · `{spacing.xxl}` 48px · `{spacing.xxxl}` 64px.

表格行高 40–48px，卡片内边距 24–32px，章节间距 64–80px；间距取本风格的 token 刻度。

### Grid & Container

12 栏网格，最大宽度 1200–1280px；正文栏 680–760px，数据表可以全宽。

### Whitespace Philosophy

留白服务于阅读：段落清晰分开，数据表不拥挤，图像与说明紧凑但不局促。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，表格横向滚动，标题降至 36–40px |
| Tablet | 640–1023px | 双栏卡片，表格保留最小宽度 |
| Laptop | 1024–1439px | 12 栏完整布局 |
| Desktop | ≥ 1440px | 内容锁定 1280px |

#### Touch Targets

触摸目标 44px；表格行与链接增加内边距。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠侧栏，再折叠双栏卡片，最后表格改为堆叠式；导航收为菜单。

#### Image Behavior

图像以纪实摄影、材料特写、工作场景为主；保持真实比例，不做过度滤镜；允许黑白或低饱和。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠边界和底色 | 正文、表格 |
| 1 | 1px 边界 + 极浅阴影 | 卡片、浮层 |
| Floating | 中等扩散阴影 | 模态、悬浮工具 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。正文、表格保持无阴影，靠边界和底色；只有模态、悬浮工具才使用中等扩散阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰极少：一条规则线、一个页码、一个图注。深度来自内容与材料，而不是视觉特效。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签 |
| {rounded.sm} | 8px | 按钮、标签 |
| {rounded.md} | 12px | 输入框、表格容器 |
| {rounded.lg} | 16px | 卡片、图像框 |
| {rounded.xl} | 24px | 大型面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 圆形图标按钮 |

### Photography Geometry

纪实、自然光、真实环境；允许颗粒和不完美；构图稳定，主体明确。

## Components

### Buttons

`button-primary` — 按钮像工具：实色主按钮、描边次按钮、纯文字链接；不做装饰性动效。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 12px 24px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 12px 24px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 12px 24px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航清晰、水平、低装饰；当前页用一条底线或字重标记。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 32px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 8px 12px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 16px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像表格单元格：明确边界、深色文字、清晰的聚焦状态。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 12px 16px, min-height 44px.

### Pills & Badges

`badge` — 标签是数据标记：小、清晰、低饱和。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 4px 8px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 4px 8px。

### Cards & Containers

`card-base` — 卡片是资料卡：图像、标题、元数据、一条分隔线。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 24px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 32px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 64px 48px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 64px 32px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 纪实首屏：大图 + 左下标题 + 元数据。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 资料卡：图像、标题、地点、年份。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 报告式长文：正文 + 侧栏注释。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 工具条：筛选、视图切换、主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 与真实图像建立可信度。
- 保持表格线和注释清晰。
- 用 `{colors.primary}` 标记链接与关键数据。
- 正文保持 1.7 行高。
- 图像使用真实比例和自然光。
- 让内容而不是装饰成为主角。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用高饱和渐变或霓虹色。
- 不要给数据表加过多圆角和阴影。
- 不要用装饰性字体排正文。
- 不要隐藏注释和来源。
- 不要让卡片阴影压过图像。
- 不要用过度滤镜美化现实。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
