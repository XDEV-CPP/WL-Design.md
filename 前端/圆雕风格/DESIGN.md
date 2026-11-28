---
version: 1.0
name: 圆雕风格-design-analysis
description: "材料工艺语境下的 圆雕风格：以完整三维形体占据空间，让观者绕行观看，光线随角度变化。以主色 #6B6459、辅色 #A89A82 与 Cormorant Garamond 建立界面骨架。"

colors:
  primary: "#6B6459"
  secondary: "#A89A82"
  on-primary: "#FFFFFF"
  canvas: "#EFEAE0"
  surface: "#FAF8F2"
  hairline: "#8A867F"
  ink: "#26231E"
  muted: "#504D47"
  faint: "#6D6A63"
  black: "#0F0E0C"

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

圆雕风格 让材料说话：纤维、陶土、木纹、金属、颜料和手工痕迹共同构成视觉。以完整三维形体占据空间，让观者绕行观看，光线随角度变化。

数字界面通过大地色、材料纹理、不对称的手工边缘、装饰性几何和温暖的触感来实现；它拒绝无瑕的工业平滑。

**Key Characteristics:**
- 大地色与天然材料色
- 可见的纹理与手工痕迹
- 不对称、重复、拼贴
- 装饰性几何与符号
- 温暖的触感与厚度
- 器物/织物/雕塑式的构图
- 代表色：主色 `{colors.primary}`（#6B6459），辅色 `{colors.secondary}`（#A89A82）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #6B6459): `{colors.primary}` 是陶土、靛蓝、赭石或植物染，`{colors.secondary}` 是矿物或金属色。强调色来自材料本身，不来自屏幕荧光。
- **辅色** (`{colors.secondary}` — #A89A82): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 5.85:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFEAE0): `{colors.canvas}` 是纸、布、陶土或木色，`{colors.surface}` 是更亮的器物面；`{colors.hairline}` 是缝线或刻线，`{colors.black}` 是烧制/染色的最深色。
- **surface** (`{colors.surface}` — #FAF8F2): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8A867F): 分隔线、边框与结构线；与 surface 对比度 3.41:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0F0E0C): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #26231E): `{colors.ink}` 是深色文字，`{colors.muted}` 是注释；文字像标签或刻字，保持温度与清晰。 与 canvas 对比度 13.06:1。
- **muted** (`{colors.muted}` — #504D47): 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1。
- **faint** (`{colors.faint}` — #6D6A63): 占位、元数据与不可用状态；与 surface 对比度 5.08:1。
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

- 标题可以有机、手写或带装饰。
- 正文保持 16–18px 和 1.7 行高。
- 字距略开，像织物上的标签。
- 强调用颜色、纹理和图形，不用霓虹。
- 允许编号、符号和手工标记。

### Note on Font Substitutes

展示字体首选 `Cormorant Garamond`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Source Serif 4`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

间距偏松：卡片内边距 24–40px，章节 64–112px；元素之间像器物摆放一样留出空间。

### Grid & Container

12 栏网格，允许模块尺寸不一；最大宽度 1200–1360px；图像可以自由比例。

### Whitespace Philosophy

留白像桌面：器物之间需要距离，但不能空到失去温度。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，纹理简化，标题 36–44px |
| Tablet | 640–1023px | 双栏错落，图像比例不一 |
| Laptop | 1024–1439px | 完整网格与自由比例混排 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

#### Touch Targets

触摸目标 44px；手工感按钮保持 48px 的可点击区域。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先减少装饰纹理，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

图像是材料特写：纤维、陶土、木纹、金属、织物；允许自然光和真实瑕疵。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面，靠纹理和颜色 | 背景、正文 |
| 1 | 柔和阴影 + 纸/布纹理 | 卡片、浮层 |
| Floating | 手工感偏移阴影 | 模态、重点器物 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、正文保持平面，靠纹理和颜色；只有模态、重点器物才使用手工感偏移阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是缝线、刻线、编织纹、印染纹和手工符号；不要用光滑的科技渐变。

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
| {rounded.full} | 9999px | 圆形按钮、印章 |

### Photography Geometry

自然光、材料特写、工作台场景；允许颗粒、手纹和不完美。

## Components

### Buttons

`button-primary` — 主按钮像染色的布块或陶片：实色、柔和圆角；次级按钮是缝线描边。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像工作台边缘：温暖底色、少量链接、细线分隔。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像标签纸：浅色底、细边、温暖文字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 48px.

### Pills & Badges

`badge` — 标签像织唛：小、圆角、低饱和。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片像器物托盘：大图、材料说明、手工标记。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 材料首屏：大幅特写 + 手写标题。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 器物卡：图像、材质、尺寸。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 工艺长文：步骤图 + 窄栏说明。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 工作台工具条：图标 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的材料色建立温度。
- 让纹理和手工痕迹可见。
- 标题可以使用有机衬线或手写。
- 用 `{colors.primary}` 做染料式强调。
- 保持器物之间的留白。
- 用编号和标签建立工艺档案感。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用无瑕的塑料渐变。
- 不要让纹理压过文字。
- 不要用过多高饱和色。
- 不要把所有圆角都做成同一尺寸。
- 不要隐藏材料信息。
- 不要用冷硬的科技蓝作为主色。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
