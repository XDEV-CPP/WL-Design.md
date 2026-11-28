---
version: 1.0
name: 多瑙河画派-design-analysis
description: "历史秩序语境下的 多瑙河画派：以多瑙河沿岸的风景、植物和光线为题材，在文艺复兴中保留一种抒情的自然观。以主色 #3F6B4F、辅色 #B08D3F 与 Cormorant Garamond 建立界面骨架。"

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

多瑙河画派 把界面视为一座可被测量的建筑：轴线、比例、层级与留白先于装饰。以多瑙河沿岸的风景、植物和光线为题材，在文艺复兴中保留一种抒情的自然观。

它的权威来自稳定的网格、克制的色彩与清晰的衬线字形，而不是高饱和刺激。数字界面通常以纸色或石色大底、深墨标题、细线分隔和少量主色强调构成，交互元素像铭文一样被安放在秩序之中。

**Key Characteristics:**
- 轴线对称与可读的比例系统
- 纸色/石色大底配深墨文字
- 衬线标题，字距略开
- 细线、浅浮雕与低对比边界
- 强调色只用于铭刻式重点
- 留白被视为结构而非空白
- 代表色：主色 `{colors.primary}`（#3F6B4F），辅色 `{colors.secondary}`（#B08D3F）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #3F6B4F): 主色 `{colors.primary}` 承担铭文、按钮与重点标记；辅色 `{colors.secondary}` 用于次级结构、链接或深色块面。两者服从具体时代与材质，允许矿物色、金属色或宗教色形成高饱和瞬间，但整体仍以秩序和比例为先。
- **辅色** (`{colors.secondary}` — #B08D3F): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 6.13:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFECDF): `{colors.canvas}` 是纸/石质感的页面底色，`{colors.surface}` 是抬起一层的卡片与面板；`{colors.hairline}` 只画结构线，`{colors.black}` 用于最深处的标题带或页脚。
- **surface** (`{colors.surface}` — #FBF9EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #85897F): 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0C110E): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1F2A22): `{colors.ink}` 是主体文字，`{colors.muted}` 承担注释与次级信息，`{colors.faint}` 用于占位与不可用状态。文字对比始终优先于装饰。 与 canvas 对比度 12.55:1。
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

- 标题与正文分工明确：衬线标题负责仪式感，正文负责可读性。
- 标题字距略开（0.01–0.03em），避免现代无衬线的紧缩感。
- 行高偏松，长文保持 1.7 左右。
- 小型全大写标签使用 `{typography.ui}`，字距拉开，像建筑铭牌。
- 不超过三种字重；强调依靠字号与留白，而不是加粗。

### Note on Font Substitutes

展示字体首选 `Cormorant Garamond`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Source Serif 4`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

结构间距按本风格的 token 刻度取用，卡片内边距落在 24–32px，章节之间使用 64–96px 的呼吸。

### Grid & Container

12 栏网格，最大内容宽度 1200–1280px；正文栏控制在 680–760px，图像与注释可以使用更宽的侧栏。

### Whitespace Philosophy

留白是主角。标题上方至少保留一个完整段落的空白，图像与文字之间保持 32px 以上距离。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，标题降至 40–48px，边距 20px |
| Tablet | 640–1023px | 两栏辅助网格，图像与正文上下堆叠 |
| Laptop | 1024–1439px | 12 栏完整网格，侧栏出现 |
| Desktop | ≥ 1440px | 内容锁定 1280px，外侧留白吸收剩余宽度 |

#### Touch Targets

最小触摸目标 44×44px；文本链接通过增加上下内边距达到 44px 高度。 组件层以 `minHeight` / `minWidth` = 44px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠侧栏，再折叠多栏卡片，最后将标题与正文压成单列；导航在 834px 以下收为菜单按钮。

#### Image Behavior

图像以矩形或轻微圆角的画框呈现，保持 4:3 / 3:2 的经典比例；允许纸张纹理和轻微暗角，避免大面积滤镜。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，仅用 `{colors.hairline}` 分隔 | 页面、长文、页脚 |
| 1 | 1px 细线 + 极浅暖灰阴影 | 卡片、浮层、下拉 |
| Floating | 较大扩散的柔和阴影 | 模态、悬浮工具条 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。页面、长文、页脚保持无阴影，仅用 `{colors.hairline}` 分隔；只有模态、悬浮工具条才使用较大扩散的柔和阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰只出现在边界：细线、双线、浅浮雕、角落纹样。不要用渐变或霓虹光晕破坏材料的静穆。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签、输入框内元素 |
| {rounded.sm} | 8px | 次级按钮、标签 |
| {rounded.md} | 12px | 输入框、紧凑卡片 |
| {rounded.lg} | 16px | 内容卡片、图像框 |
| {rounded.xl} | 24px | 大型面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 圆形图标按钮、胶囊标签 |

### Photography Geometry

摄影以正面、均匀、低对比的光线为主，背景是纸、石、亚麻或深色墙面；产品与器物居中，保留材质纹理。

## Components

### Buttons

`button-primary` — 主按钮像一枚被安放的铭牌：实色底、清晰文字、胶囊或小圆角。次级按钮用细线描边，幽灵按钮只保留文字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 44px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 44px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 44px.

`icon-button` — 图标操作，44px×44pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航是一条安静的水平线：左侧品牌，右侧少量链接，底部以 `{colors.hairline}` 收边。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 44px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 44px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像纸面上的表格线：浅色底、1px 边界、深墨文字，聚焦时只加深边界，不发光。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 44px.

### Pills & Badges

`badge` — 标签是小型的铭文块：全大写、拉开字距、低饱和底。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是纸页或石板：大内边距、细边界、无重阴影；图像与文字之间保持清晰层级。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 对称式首屏：中央标题、两侧留白、底部一条细线。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 画框式作品卡：图像、标题、年代、一条细线。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 长文跨页：窄正文栏 + 宽注释栏。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 底部工具条：少量图标按钮与一个主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的大面积留白建立秩序。
- 标题使用 `{typography.display}` 或 `{typography.heading}`，并保留衬线笔锋。
- 用 `{colors.hairline}` 画结构线，不用重阴影。
- 强调色只出现在一个层级：主按钮、关键数字或一条铭文线。
- 图像使用经典比例与低对比光线。
- 保持 12 栏网格与统一的间距刻度。
- 可交互元素统一使用 44px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用高饱和霓虹色或大面积渐变。
- 不要给每张卡片都加阴影；边界优先于阴影。
- 不要用过粗的无衬线标题破坏比例。
- 不要让强调色出现在三个以上位置。
- 不要压缩正文行高到 1.5 以下。
- 不要用圆润的卡通圆角覆盖古典结构。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
