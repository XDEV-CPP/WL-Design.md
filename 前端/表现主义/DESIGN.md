---
version: 1.0
name: 表现主义-design-analysis
description: "表现张力语境下的 表现主义：用变形、粗笔触和高饱和色把内在焦虑推到表面，画面首先是情绪的强度。以主色 #C73E2E、辅色 #2D5F73 与 Oswald 建立界面骨架。"

colors:
  primary: "#C73E2E"
  secondary: "#2D5F73"
  on-primary: "#FFFFFF"
  canvas: "#EFE6D8"
  surface: "#F9F3EA"
  hairline: "#8B837B"
  ink: "#1C1714"
  muted: "#504A45"
  faint: "#6E6760"
  black: "#0B0908"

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
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  xl: 14px
  card: 12px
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
    rounded: "{rounded.sm}"
    padding: "20px 28px"
---

## Overview

表现主义 让情绪优先于再现：颜色、笔触和变形都服从内在强度。用变形、粗笔触和高饱和色把内在焦虑推到表面，画面首先是情绪的强度。

数字界面通过不对称构图、粗体标题、强对比色块和略显不安的节奏来实现；它允许冒犯，但必须保持可读。

**Key Characteristics:**
- 高饱和、强对比
- 粗体/压缩字体与夸张比例
- 不对称、倾斜、切割的构图
- 粗边界与可见笔触
- 情绪化色块与重复
- 强烈但可控的信息层级
- 代表色：主色 `{colors.primary}`（#C73E2E），辅色 `{colors.secondary}`（#2D5F73）。
- 标题使用 `{typography.display}`，正文使用 `{typography.body}`。

## Colors

本页为示意性风格分析：色值与字体由公开风格特征重建，不引用具体作品、品牌规范或外部来源。

### Brand & Accent

- **主色** (`{colors.primary}` — #C73E2E): `{colors.primary}` 是情绪最响的一声，`{colors.secondary}` 是对抗色或阴影色。强调色可以大面积出现，但每屏只允许一个主情绪。
- **辅色** (`{colors.secondary}` — #2D5F73): 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文。
- **反差文字** (`{colors.on-primary}` — #FFFFFF): 用于主色底上的文字与图标；对比度 5.05:1，满足 WCAG 正文 4.5:1 阈值。

### Surface

- **canvas** (`{colors.canvas}` — #EFE6D8): `{colors.canvas}` 是纸/画布色，`{colors.surface}` 是略亮的色块；`{colors.black}` 用于重压区，`{colors.hairline}` 可以变粗、变黑。
- **surface** (`{colors.surface}` — #F9F3EA): 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层。
- **hairline** (`{colors.hairline}` — #8B837B): 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求。
- **black** (`{colors.black}` — #0B0908): 最深色，用于页脚、深色区块或焦墨式文字。

### Text

- **ink** (`{colors.ink}` — #1C1714): `{colors.ink}` 是深色文字，`{colors.muted}` 用于次级信息；在深色块上反转。文字必须清晰，不能被笔触吞没。 与 canvas 对比度 14.37:1。
- **muted** (`{colors.muted}` — #504A45): 次级说明、注释与导航非当前项；与 canvas 对比度 7.06:1。
- **faint** (`{colors.faint}` — #6E6760): 占位、元数据与不可用状态；与 surface 对比度 5.05:1。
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

- 标题可以超大、超粗或压缩。
- 正文保持 16px 以上和 1.6 行高。
- 字距可以紧，制造压迫；标签可以拉开。
- 强调用色块、下划线和粗体。
- 允许斜体、旋转和错位，但只在一处。

### Note on Font Substitutes

展示字体首选 `Oswald`，回退链为 `Arial Narrow, Noto Sans SC, PingFang SC, sans-serif`；正文/UI 首选 `Roboto Condensed`，回退链为 `Arial Narrow, Noto Sans SC, PingFang SC, sans-serif`。回退链已内置中文兜底（Noto Serif SC / Noto Sans SC / PingFang SC 等），无需再手动追加。若首选字体缺失，按 CSS font-family 顺序依次替换；替换时保持字距、字重与行高关系不变，避免只换字体而破坏节奏。展示行高下限为 1.05，防止中文大字被裁切。

## Layout

### Spacing System

Spacing base: 2px（由八个 spacing token 的最大公约数推导；不使用家族级固定基准）。
Tokens (front matter): `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 14px · `{spacing.md}` 20px · `{spacing.lg}` 28px · `{spacing.xl}` 40px · `{spacing.xxl}` 56px · `{spacing.xxxl}` 80px.

间距有节奏：紧—松—紧；卡片内边距 24–40px，章节间距 64–96px。

### Grid & Container

允许 12 栏网格被打破：元素越界、旋转 2–6°、重叠；最大宽度 1360–1440px。

### Whitespace Philosophy

留白不是均匀的，而是被色块和文字挤压出来的；允许一处大空白作为爆发前的停顿。

### Responsive Strategy

#### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | 单栏，旋转和重叠减少，标题 40–48px |
| Tablet | 640–1023px | 双栏错位，色块可以越界 |
| Laptop | 1024–1439px | 完整不对称构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

#### Touch Targets

触摸目标 48px；粗边框按钮需要更大的点击区域。 组件层以 `minHeight` / `minWidth` = 48px 明确落地，导航链接与图标按钮不再只靠内边距撑高。

#### Collapsing Strategy

先移除旋转和重叠，再折叠双栏，最后单列；导航收为粗体菜单。

#### Image Behavior

图像高对比、粗颗粒、局部裁切；允许重复、错位和色彩偏移；避免完美商业图。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面色块 + 粗边界 | 背景、海报 |
| 1 | 硬边阴影（无模糊） | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

**Shadow philosophy.** 阴影的目标不是“浮起来”，而是说明层级关系。背景、海报保持平面色块 + 粗边界；只有模态、重点元素才使用偏移硬阴影。投影颜色由 `{colors.ink}` 调配透明度，而不是纯黑，避免在 `{colors.canvas}` 上显脏。

### Decorative Depth

装饰是笔触、噪点、粗线和重复色块；允许不完美和手工感。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| {rounded.xs} | 2px | 小标签 |
| {rounded.sm} | 4px | 按钮 |
| {rounded.md} | 6px | 输入框 |
| {rounded.lg} | 10px | 卡片 |
| {rounded.xl} | 14px | 大面板 |
| {rounded.card} | 12px | 标准卡片 |
| {rounded.full} | 9999px | 刻度上限；本风格组件不使用整圆 |

### Photography Geometry

高对比、粗颗粒、局部特写；允许彩色滤光和动态模糊。

## Components

### Buttons

`button-primary` — 主按钮是大色块 + 粗体字；次级按钮是粗描边；幽灵按钮是下划线文字。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 48px.

`button-secondary` — 次级操作，保留边界但不与主按钮争夺注意力。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 48px.

`button-ghost` — 低优先级操作，只保留文字与状态。
Background transparent, text `{colors.ink}`, type `{typography.ui}`, rounded `{rounded.sm}`, padding 14px 28px, min-height/min-width 48px.

`icon-button` — 图标操作，48px×48pxpx，背景 `{colors.surface}`，图标 `{colors.ink}`，rounded `{rounded.sm}`。

### Navigation

`nav-bar` — 导航粗体、紧凑，当前页用色块标记。
Background `{colors.canvas}`, text `{colors.ink}`, padding 0 40px, height 64px, with a `{colors.hairline}` base edge.

`nav-link` — 非当前项使用 `{colors.muted}`，当前项使用 `{colors.ink}` 与字重变化；padding 8px 14px，min-height/min-width 48px。

### Section Header & Accent

`section-header` — 章节标题带，背景 `{colors.canvas}`，文字 `{colors.ink}`，字体 `{typography.heading}`，底部边界 `{colors.hairline}`，上下内边距 20px，min-height 48px。

`accent-strip` — 辅色强调条，背景 `{colors.secondary}`，高度 4px，rounded `{rounded.sm}`；只作图形层，不在其上排正文。

### Inputs & Forms

`input-field` — 输入框粗边、实色底，聚焦时边框变色。
Background `{colors.surface}`, text `{colors.ink}`, placeholder `{colors.faint}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.md}`, padding 14px 20px, min-height 48px.

### Pills & Badges

`badge` — 标签是粗体小色块，允许倾斜。
Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.caption}`, rounded `{rounded.xs}`, padding 4px 8px.

`tag` — 低对比标签。Background `{colors.surface}`, text `{colors.muted}`, border `{colors.hairline}`, type `{typography.caption}`, rounded `{rounded.sm}`, padding 4px 8px。

### Cards & Containers

`card-base` — 卡片是色块拼贴：粗边、硬阴影、图文错位。
Background `{colors.surface}`, text `{colors.ink}`, border `{colors.hairline}`, type `{typography.body}`, rounded `{rounded.card}`, padding 28px.

`card-feature` — 重点卡片，背景 `{colors.canvas}`，标题 `{typography.title}`，rounded `{rounded.card}`，padding 40px。

`hero-panel` — 首屏/章节主面板，背景 `{colors.canvas}`，标题 `{typography.display}`，rounded `{rounded.lg}`，padding 80px 56px。

### Footer & Dividers

`footer` — 页脚，背景 `{colors.black}`，文字 `{colors.canvas}`，字体 `{typography.caption}`，padding 80px 40px。

`divider` — 1px 分隔线，背景 `{colors.hairline}`，不承担装饰。

### Examples (illustrative)

Kit-mirror demonstration surfaces. Each `ex-*` entry references the brand-native primitives above so downstream consumers re-skin the same illustrative surfaces consistently.

`ex-hero-stage` — 爆发式首屏：超大标题、倾斜色块。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.lg}`, `{spacing.xxl}`.

`ex-gallery-card` — 拼贴卡：图像、粗标题、色块标签。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.card}`, `{spacing.lg}`.

`ex-editorial-spread` — 错位长文：窄栏 + 越界引文。
Properties: `{colors.canvas}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.md}`, `{spacing.xl}`.

`ex-control-strip` — 粗体工具条 + 大按钮。
Properties: `{colors.surface}`, `{colors.ink}`, `{colors.hairline}`, `{rounded.sm}`, `{spacing.md} {spacing.lg}`.

## Do's and Don'ts

### Do
- 用 `{colors.primary}` 制造一个明确的情绪爆点。
- 标题使用 `{typography.display}` 的粗体/压缩形态。
- 用硬边阴影和粗边界代替柔和阴影。
- 允许一处旋转或错位。
- 保持正文可读。
- 用色块建立层级。
- 可交互元素统一使用 48px 的最小高度与最小宽度。
- 用 `{colors.hairline}` 的 3:1 边界表达层级，再辅以 `{colors.surface}` 与 `{colors.canvas}` 的轻微明度差。

### Don't
- 不要让每屏都有三个以上爆点。
- 不要用柔和、低对比的阴影。
- 不要让正文被色块吞没。
- 不要用过多装饰字体。
- 不要让旋转影响阅读。
- 不要把所有元素都做得同样响。
- 不要把 `{rounded.sm}` 换成与该风格形状体系冲突的胶囊或直角。
- 不要在 `{colors.secondary}` 强调条上直接排正文；强调条只承担图形层。
