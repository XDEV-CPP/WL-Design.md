---
version: 1.0
name: 表现主义-design-analysis
description: "表现主义：浅色界面，画布 #EFE6D8，主色 #C73E2E，正文色 #1C1714，标题字体 Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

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

# 表现主义 · 表现主义-design-analysis

**定位**：高饱和、强对比；粗体/压缩字体与夸张比例；不对称、倾斜、切割的构图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #C73E2E | #C73E2E 是情绪最响的一声，#2D5F73… |
| secondary | #2D5F73 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.05:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE6D8 | #EFE6D8 是纸/画布色，#F9F3EA 是略亮的色块；#0B0908… |
| surface | #F9F3EA | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8B837B | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #1C1714 | #1C1714 是深色文字，#504A45 用于次级信息；在深色块上反转。文字必须清晰，不能被笔触吞没 |
| muted | #504A45 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.06:1 |
| faint | #6E6760 | 占位、元数据与不可用状态；与 surface 对比度 5.05:1 |
| black | #0B0908 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif、Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 700 | 1.05 | 0.02em | 首屏/封面标题 |
| heading | 52px | 800 | 1.12 | 0.02em | 章节标题 |
| title | 34px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 4px | 按钮 |
| md | 6px | 输入框 |
| lg | 10px | 卡片 |
| xl | 14px | 大面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面色块 + 粗边界 | 背景、海报 |
| 1 | 硬边阴影（无模糊） | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #C73E2E | #FFFFFF | 14px | 4px | 14px 28px |  |  |
| button-secondary | #F9F3EA | #1C1714 | 14px | 4px | 14px 28px |  |  |
| button-ghost | transparent | #1C1714 | 14px | 4px | 14px 28px |  |  |
| icon-button | #F9F3EA | #1C1714 |  | 4px |  |  |  |
| nav-bar | #EFE6D8 | #1C1714 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #504A45 | 14px |  | 8px 14px |  |  |
| section-header | #EFE6D8 | #1C1714 | 52px |  | 20px 0 |  |  |
| accent-strip | #2D5F73 |  |  | 4px | 4px |  |  |
| input-field | #F9F3EA | #1C1714 | 17px | 6px | 14px 20px |  |  |
| badge | #C73E2E | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #F9F3EA | #504A45 | 12px | 4px | 4px 8px |  |  |
| card-base | #F9F3EA | #1C1714 | 17px | 12px | 28px |  |  |
| card-feature | #EFE6D8 | #1C1714 | 34px | 12px | 40px |  |  |
| hero-panel | #EFE6D8 | #1C1714 | 84px | 10px | 80px 56px |  |  |
| footer | #0B0908 | #EFE6D8 | 12px |  | 80px 40px |  |  |
| divider | #8B837B |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE6D8 | #1C1714 |  | 10px | 56px |  |  |
| ex-gallery-card | #F9F3EA | #1C1714 |  | 12px | 28px |  |  |
| ex-editorial-spread | #EFE6D8 | #1C1714 |  | 6px | 40px |  |  |
| ex-control-strip | #F9F3EA | #1C1714 |  | 4px | 20px 28px |  |  |

## 必须

- 用 #C73E2E 制造一个明确的情绪爆点
- 标题使用 84px 的粗体/压缩形态
- 用硬边阴影和粗边界代替柔和阴影
- 允许一处旋转或错位
- 保持正文可读
- 用色块建立层级
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B837B 的 3:1 边界表达层级，再辅以 #F9F3EA 与 #EFE6D8 的轻微明度差

## 禁止

- 不要让每屏都有三个以上爆点
- 不要用柔和、低对比的阴影
- 不要让正文被色块吞没
- 不要用过多装饰字体
- 不要让旋转影响阅读
- 不要把所有元素都做得同样响
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2D5F73 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，旋转和重叠减少，标题 40–48px |
| Tablet | 640–1023px | 双栏错位，色块可以越界 |
| Laptop | 1024–1439px | 完整不对称构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 正文保持 16px 以上和 1.6 行高
- 卡片内边距 24–40px，章节间距 64–96px
- 允许 12 栏网格被打破：元素越界、旋转 2–6°、重叠
