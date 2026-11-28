---
version: 1.0
name: 太空时代风格-design-analysis
description: "复古未来语境下的 太空时代风格：以白色、银色、圆角和漂浮感想象太空舱生活，技术显得干净而乐观。以主色 #8A6A3F、辅色 #2F4858 与 Poiret One 建立界面骨架。"

colors:
  primary: "#8A6A3F"
  secondary: "#2F4858"
  on-primary: "#FFFFFF"
  canvas: "#EFEAE0"
  surface: "#FBF8F0"
  hairline: "#8B867F"
  ink: "#241F1A"
  muted: "#514C46"
  faint: "#6E6963"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.14em
  heading:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 45px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.14em
  title:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 29px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 6px
  sm: 10px
  md: 14px
  lg: 20px
  xl: 28px
  card: 24px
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
    rounded: "{rounded.full}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
    padding: "20px 28px"
---

## Overview

太空时代风格 从过去的未来想象中取材：铬合金、霓虹或象牙白、网格、日落、原子纹样和太空舱曲线共同构成一个乐观或怀旧的平行时代。以白色、银色、圆角和漂浮感想象太空舱生活，技术显得干净而乐观。

数字界面通过高饱和粉紫/青蓝或象牙白/铬银、深色或明亮底色、透视网格、圆润的太空时代造型和复古排版来实现；它既怀旧，又故意显得“过时”。

**Key Characteristics:**
- 霓虹或铬银
- 深色或明亮底色
- 透视网格与日落
- 圆润的太空时代造型
- 复古排版与全大写
- 扫描线/噪点/怀旧滤镜
- 代表色：主色 `{colors.primary}`（#8A6A3F），辅色 `{colors.secondary}`（#2F4858）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #8A6A3F): `{colors.primary}` 是霓虹粉、日落橙或金属金，`{colors.secondary}` 是青蓝、铬银或深蓝；两色并置制造复古未来的电子感。
- **辅色** (`{colors.secondary}` — #2F4858): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 4.98:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFEAE0): `{colors.canvas}` 是深色夜空或象牙白底，`{colors.surface}` 是铬面或半透明面板；`{colors.hairline}` 是网格线，`{colors.black}` 是阴影与深空。
- **surface** (`{colors.surface}` — #FBF8F0): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8B867F): 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0E0C0A): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #241F1A): `{colors.ink}` 是主文字，`{colors.muted}` 是说明，`{colors.faint}` 是坐标与扫描线。标题可以发光，正文必须清晰。 与 canvas 对比度 13.62:1。
- **muted** (`{colors.muted}` — #514C46): 次级说明、注释与导航非当前项；与 canvas 对比度 7.09:1。
- **faint** (`{colors.faint}` — #6E6963): 占位、元数据与不可用状态；与 surface 对比度 5.12:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif`
- **Body / UI**: `Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 72px | 400 | 1.05 | 0.14em | 首屏/封面标题 |
| {typography.heading} | 45px | 500 | 1.12 | 0.14em | 章节标题 |
| {typography.title} | 29px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题宽、亮，可以带轻微发光。
- 正文 15–16px，行高 1.6。
- 全大写标签拉开字距。
- 网格和坐标用于建立空间。
- 发光只用于关键状态。

### Note on Font Substitutes

展示字体首选 `Poiret One`，回退链为 `Futura, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Futura`，回退链为 `Century Gothic, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 14px · `{spacing.md}` 20px · `{spacing.lg}` 28px · `{spacing.xl}` 40px · `{spacing.xxl}` 56px · `{spacing.xxxl}` 80px.

面板内边距 16–32px，章节 80–128px，留出“地平线”；间距取本风格的 token 刻度。

### Grid & Container

以透视网格/日落为骨架：12 栏 + 中央舞台；最大宽度 1280–1600px。

### Whitespace Philosophy

留白像夜空：让霓虹和主体发光，不要用元素填满。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列，关闭透视网格，标题 36–44px |
| Tablet | 640–1023px | 双栏舞台，网格简化 |
| Laptop | 1024–1439px | 完整透视舞台 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景延伸 |

#### Touch Targets

触摸目标 44px；霓虹按钮保持 48px。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先关闭透视装饰，再折叠双栏，最后单列；导航收为简洁菜单。

#### Image Behavior

图像是合成波日落、铬面物体、罗马柱、棕榈、太空舱与复古科技；允许噪点和扫描线。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 网格 | 背景、舞台 |
| 1 | 霓虹边 + 轻微发光 | 卡片、面板 |
| Floating | 强发光 + 深阴影 | 模态、重点元素 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、舞台保持平面 + 网格；只有模态、重点元素才使用强发光 + 深阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是透视网格、日落圆盘、棕榈剪影、罗马柱、扫描线、原子星爆和铬色高光；不要用写实金属做旧。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 6px | 小标签 |
| {rounded.sm} | 10px | 按钮 |
| {rounded.md} | 14px | 输入框 |
| {rounded.lg} | 20px | 卡片 |
| {rounded.xl} | 28px | 大面板 |
| {rounded.card} | 24px | 标准卡片 |
| {rounded.full} | 9999px | 胶囊按钮 |

### Photography Geometry

合成波/复古未来/太空时代摄影：霓虹、铬面、烟雾、夕阳、复古科技或白色太空舱；高饱和、强对比。

## Components

### Buttons

`button-primary` — 主按钮是霓虹实色或铬色胶囊；次级按钮是细线描边；图标按钮是圆形发光键。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 14px 28px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 14px 28px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 14px 28px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像复古控制台：全大写、宽字距、一条霓虹底线。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 40px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 8px 14px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 20px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框深色底、霓虹边、等宽字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 14px 20px, min-height 48px.

### Pills & Badges

`badge` — 标签是全大写霓虹小块。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 4px 8px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 4px 8px。

### Cards & Containers

`card-base` — 卡片是舞台面板：图像、标题、坐标、状态灯。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 28px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 40px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 80px 56px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 80px 40px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 日落舞台：透视网格 + 大标题 + 霓虹按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 舞台卡：图像、坐标、标题。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 复古长文：宽栏、扫描线、引文。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 控制台工具条：霓虹状态 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 制造霓虹或金属焦点。
- 让网格和天际线建立空间。
- 保持底色与金属/霓虹的对比。
- 用全大写和宽字距建立复古感。
- 让发光只出现在关键状态。
- 在移动端关闭透视装饰。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用写实金属锈迹。
- 不要让霓虹铺满整个页面。
- 不要用过多字体。
- 不要让正文发光或降低可读性。
- 不要用写实风景替代合成波符号。
- 不要忽略移动端性能。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
