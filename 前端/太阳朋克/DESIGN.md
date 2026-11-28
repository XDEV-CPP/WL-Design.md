---
version: 1.0
name: 太阳朋克-design-analysis
description: "朋克未来语境下的 太阳朋克：相信技术可以与生态共生，用太阳能、绿植、手工艺和社区描绘乐观的未来。以主色 #3F8F5A、辅色 #D9A441 与 Fraunces 建立界面骨架。"

colors:
  primary: "#3F8F5A"
  secondary: "#D9A441"
  on-primary: "#000000"
  canvas: "#EAE7DB"
  surface: "#FBF8EE"
  hairline: "#82867C"
  ink: "#1F2A22"
  muted: "#454D45"
  faint: "#636A60"
  black: "#0C110E"

typography:
  display:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 76px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 47px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.72
    letterSpacing: 0.01em
  ui:
    fontFamily: "Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif"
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
    minHeight: 56px
    minWidth: 56px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 56px
    minWidth: 56px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 56px
    minWidth: 56px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    size: 56px
    minHeight: 56px
    minWidth: 56px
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
    minHeight: 56px
    minWidth: 56px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "24px 0"
    minHeight: 56px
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
    minHeight: 56px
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

太阳朋克 把技术、反叛与世界观缝合在一起：金属、霓虹、锈迹、植物或合成材料都可能成为叙事道具。相信技术可以与生态共生，用太阳能、绿植、手工艺和社区描绘乐观的未来。

数字界面通过强烈的世界观配色、材质纹理、工业/复古/未来符号和层叠信息来实现；它首先是一个可进入的世界，其次才是 UI。

**Key Characteristics:**
- 强烈的世界观配色
- 材质纹理（金属/锈/霓虹/植物）
- 工业或复古符号
- 层叠面板与仪表
- 高对比 + 局部发光
- 叙事性细节
- 代表色：主色 `{colors.primary}`（#3F8F5A），辅色 `{colors.secondary}`（#D9A441）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #3F8F5A): `{colors.primary}` 是世界观的核心材质色，`{colors.secondary}` 是辅助/对抗色；发光或金属只用于关键状态。
- **辅色** (`{colors.secondary}` — #D9A441): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #000000): 用于主色底上的文字与图标；对比度 5.29:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EAE7DB): `{colors.canvas}` 是环境底，`{colors.surface}` 是仪表/面板；`{colors.hairline}` 是刻线/接缝，`{colors.black}` 是阴影与机械深处。
- **surface** (`{colors.surface}` — #FBF8EE): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.17:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #82867C): 分隔线、边框与结构线；与 surface 对比度 3.50:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0C110E): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1F2A22): `{colors.ink}` 是主文字，`{colors.muted}` 是说明，`{colors.faint}` 是仪表刻度。文字必须有工业标签的清晰度。 与 canvas 对比度 12.00:1。
- **muted** (`{colors.muted}` — #454D45): 次级说明、注释与导航非当前项；与 canvas 对比度 7.06:1。
- **faint** (`{colors.faint}` — #636A60): 占位、元数据与不可用状态；与 surface 对比度 5.25:1。
- **对比度说明**: WCAG 1.4.11 的 3:1 用于控件边界与状态指示；surface/canvas 的装饰性底色分层通过 3:1 的 hairline 边界表达，而不是把卡片底压成中灰。

## Typography

### Font Family

- **Display**: `Fraunces, Georgia, Noto Serif SC, Songti SC, serif`
- **Body / UI**: `Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif`
- **OpenType features**: 数字使用表格数字或等宽数字；小号全大写标签启用字距展开。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| {typography.display} | 76px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| {typography.heading} | 47px | 600 | 1.12 | 0.01em | 章节标题 |
| {typography.title} | 30px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| {typography.body} | 17px | 400 | 1.72 | 0.01em | 正文段落 |
| {typography.ui} | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| {typography.caption} | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

### Principles

- 标题可以使用工业/装饰字体，字距略开。
- 正文保持 15–17px 和 1.6 行高。
- 数据使用等宽字体。
- 标签像铭牌：全大写、宽字距。
- 允许一处做旧或发光，但不要泛滥。

### Note on Font Substitutes

展示字体首选 `Fraunces`，回退链为 `Georgia, Noto Serif SC, Songti SC, serif`；正文/UI 首选 `Nunito Sans`，回退链为 `system-ui, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 6px · `{spacing.xs}` 10px · `{spacing.sm}` 16px · `{spacing.md}` 24px · `{spacing.lg}` 32px · `{spacing.xl}` 48px · `{spacing.xxl}` 64px · `{spacing.xxxl}` 96px.

面板内边距 16–24px，仪表间距 8–16px；间距取本风格的 token 刻度。

### Grid & Container

以仪表盘/驾驶舱为骨架：12 栏 + 模块化面板；最大宽度 1440–1600px。

### Whitespace Philosophy

留白是机械间隙：紧凑但不混乱，关键仪表周围留出可读空间。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单列仪表，减少装饰，标题 32–40px |
| Tablet | 640–1023px | 双栏面板，仪表简化 |
| Laptop | 1024–1439px | 完整驾驶舱布局 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

#### Touch Targets

触摸目标 48px；机械按钮保持 48–56px。 组件层以 `minHeight` / `minWidth` = 56px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先收起次要仪表，再折叠面板，最后保留核心操作；导航收为机械菜单。

#### Image Behavior

图像是概念设定、机械/材质特写、环境渲染；允许锈迹、烟尘、霓虹和戏剧光。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 刻线 | 背景、仪表底 |
| 1 | 内阴影 + 金属边 | 面板、按钮 |
| Floating | 深阴影 + 局部发光 | 模态、警报 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、仪表底保持平面 + 刻线；只有模态、警报才使用深阴影 + 局部发光。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是铆钉、齿轮、刻度、铭牌、霓虹管和做旧边缘；不要用干净的糖果渐变。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 4px | 小标签 |
| {rounded.sm} | 8px | 按钮 |
| {rounded.md} | 12px | 输入框 |
| {rounded.lg} | 16px | 面板 |
| {rounded.xl} | 24px | 大面板 |
| {rounded.card} | 18px | 标准卡片 |
| {rounded.full} | 9999px | 圆形仪表按钮 |

### Photography Geometry

以概念设定、机械特写、环境渲染为主；强调材质、光照和世界观细节。

## Components

### Buttons

`button-primary` — 主按钮像机械开关或发光按键；次级按钮是金属描边；图标按钮是圆形仪表。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 56px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 56px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.full}`, padding 16px 32px, min-height/min-width 56px.

`icon-button` — 图标操作，56px×56pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.full}`。

### Navigation

`nav-bar` — 导航像驾驶舱控制条：深色底、刻度、亮色当前项。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 48px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 10px 16px，min-height/min-width 56px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 24px，min-height 56px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.full}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框像终端/仪表输入：深色底、等宽字、金属边。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 16px 24px, min-height 56px.

### Pills & Badges

`badge` — 标签是铭牌：小、全大写、金属或霓虹底。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.full}`, padding 6px 10px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 6px 10px。

### Cards & Containers

`card-base` — 卡片是仪表面板：边框、刻度、标题、状态灯。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 32px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 48px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 96px 64px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 96px 48px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 世界观首屏：环境图 + 大标题 + 进入按钮。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 装备卡：图像、属性、稀有度。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 档案长文：日志、地图、注释。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 驾驶舱工具条：仪表 + 主按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.full}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 建立世界观材质。
- 让纹理和做旧细节可见。
- 用等宽字体显示数据。
- 让发光只出现在关键状态。
- 保持仪表之间的机械间隙。
- 用铭牌式标签建立秩序。
- 可交互元素统一使用 56px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要让做旧纹理压过文字。
- 不要用过多发光色。
- 不要让所有面板都同样复杂。
- 不要用干净的科技渐变替代材质。
- 不要忽略移动端可读性。
- 不要把世界观细节做成无意义噪声。
- 不要把 `{rounded.full}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
