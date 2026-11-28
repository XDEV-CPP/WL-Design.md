---
version: 1.0
name: 圆山四条派-design-analysis
description: "水墨文脉语境下的 圆山四条派：融合写生与装饰，以柔和的晕染和亲切的自然题材形成温润的画风。以主色 #3F6B4F、辅色 #B08D3F 与 Noto Serif JP 建立界面骨架。"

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
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.1em
  heading:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 45px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.1em
  title:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 29px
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

圆山四条派 让墨、水与纸互相渗透：一笔之中同时有骨、肉、气与空。融合写生与装饰，以柔和的晕染和亲切的自然题材形成温润的画风。

数字界面通过宣纸底色、墨色层级、朱砂/石青/石绿点缀、书法性标题和大量留白来实现；它强调气韵与呼吸，而不是填满。

**Key Characteristics:**
- 宣纸/绢本底色
- 墨分五色的灰阶层级
- 朱砂、石青、石绿等矿物点缀
- 书法性标题与印章
- 大量留白与虚实相生
- 横向卷轴或纵向立轴的构图
- 代表色：主色 `{colors.primary}`（#3F6B4F），辅色 `{colors.secondary}`（#B08D3F）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #3F6B4F): `{colors.primary}` 是墨色，承担正文与骨架；`{colors.secondary}` 是朱砂、石青或石绿，用于印章、重点与少量标记。强调色永远少而准。
- **辅色** (`{colors.secondary}` — #B08D3F): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 6.13:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFECDF): `{colors.canvas}` 是宣纸/绢本底色，`{colors.surface}` 是更亮的装裱面；`{colors.hairline}` 是极淡的界格线，`{colors.black}` 是焦墨。
- **surface** (`{colors.surface}` — #FBF9EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #85897F): 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0C110E): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1F2A22): `{colors.ink}` 是浓墨正文，`{colors.muted}` 是淡墨注释，`{colors.faint}` 是几乎消失的远山。文字层级靠墨色浓淡，而不是字号堆叠。 与 canvas 对比度 12.55:1。
- **muted** (`{colors.muted}` — #485048): 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1。
- **faint** (`{colors.faint}` — #666D63): 占位、元数据与不可用状态；与 surface 对比度 5.06:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif`
- **Body / UI**: `Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 72px | 500 | 1.05 | 0.1em | 首屏/封面标题 |
| {typography.heading} | 45px | 600 | 1.12 | 0.1em | 章节标题 |
| {typography.title} | 29px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.8 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题像题款：可以竖排、错落、留白。
- 正文行高偏松，字距略开。
- 使用墨色浓淡建立层级，而不是粗体。
- 朱砂只用于印章、关键词和一点睛。
- 允许竖排与横排混用，但保持阅读方向清晰。

### Note on Font Substitutes

展示字体首选 `Noto Serif JP`，回退链为 `Yu Mincho, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Noto Serif JP`，回退链为 `Yu Mincho, Noto Serif SC, Songti SC, serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

间距像画卷：段落 24–32px，章节 80–128px；留白可以占到画面的一半。

### Grid & Container

以纵向立轴或横向卷轴为骨架，最大宽度 1080–1280px；正文窄栏，图像可以全幅。

### Whitespace Philosophy

留白是“气口”，不是剩余空间。标题、图像和正文之间必须能呼吸。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，竖排改为横排，标题降至 40px |
| Tablet | 640–1023px | 图像与题款上下错落 |
| Laptop | 1024–1439px | 卷轴式横向布局 |
| Desktop | ≥ 1440px | 内容锁定 1200px，两侧留白如装裱 |

#### Touch Targets

触摸目标 44px；印章式按钮保持 48px 的可点击区域。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先折叠题款侧栏，再折叠图像与正文，最后单列；导航收为简洁菜单。

#### Image Behavior

图像像卷轴、册页或扇面：宣纸纹理、墨色晕染、局部留白；允许竖幅和横幅切换。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面，靠墨色层次 | 正文、背景 |
| 1 | 极淡的纸面阴影 | 册页、浮层 |
| Floating | 柔和的装裱阴影 | 模态、卷轴展开 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。正文、背景保持完全平面，靠墨色层次；只有模态、卷轴展开才使用柔和的装裱阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是印章、题款、界格、装裱边和一处飞白；不要用现代渐变和霓虹。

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

摄影以静物、山水、器物、纸张纹理为主；低饱和、柔光、留白；允许黑白和墨色处理。

## Components

### Buttons

`button-primary` — 主按钮像印章：实色、方或圆、少量文字；次级按钮是细线或纯文字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像卷轴的天头：安静、横向、少量链接，底部一条细线。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像界格：浅纸底、细线、墨色文字。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 48px.

### Pills & Badges

`badge` — 标签像小印：方形或圆形、朱砂底、白字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是册页：纸底、图像、题款、印章。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 卷轴首屏：大幅留白 + 题款 + 一处朱砂。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 册页卡：图像、题款、印章。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 长卷长文：窄栏 + 注释 + 界格。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 底部工具条：墨色图标 + 印章按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.canvas}` 的纸色建立温度。
- 用墨色浓淡建立层级。
- 标题保留书法性或题款感。
- 朱砂只用于一处点睛。
- 让留白占画面的一半。
- 使用细界格和印章建立秩序。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要用高饱和霓虹色。
- 不要让正文使用书法字体。
- 不要填满画面。
- 不要在每张卡片上盖印章。
- 不要用现代硬阴影破坏纸感。
- 不要把水墨做成灰色渐变背景。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
