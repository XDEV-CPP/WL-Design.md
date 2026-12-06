---
version: 1.0
name: 机动艺术-design-analysis
description: "机动艺术：浅色界面，画布 #EFE9DC，主色 #D12F26，正文色 #141414，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#D12F26"
  secondary: "#111111"
  on-primary: "#FFFFFF"
  canvas: "#EFE9DC"
  surface: "#FAF6EE"
  hairline: "#89867F"
  ink: "#141414"
  muted: "#4E4C49"
  faint: "#6C6964"
  black: "#080808"

typography:
  display:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 68px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.03em
  heading:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.03em
  title:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 27px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 0px
  sm: 2px
  md: 4px
  lg: 6px
  xl: 8px
  card: 6px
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
    rounded: "{rounded.xs}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "8px 16px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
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
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "12px 0"
    minHeight: 44px
  accent-strip:
    backgroundColor: "{colors.secondary}"
    height: 4px
    rounded: "{rounded.xs}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.faint}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
    padding: "12px 16px"
---

# 机动艺术 · 机动艺术-design-analysis

**定位**：基本几何形与模块化网格；有限色板（2–4 色）；清晰边界与硬边

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #D12F26 | #D12F26 与 #111111… |
| secondary | #111111 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.07:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE9DC | #EFE9DC 是纸/画布底，#FAF6EE 是模块底；#89867F… |
| surface | #FAF6EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #89867F | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #141414 | #141414 是正文，#4E4C49 是注释；文字通常左对齐，避免居中造成的松散 |
| muted | #4E4C49 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #6C6964 | 占位、元数据与不可用状态；与 surface 对比度 5.07:1 |
| black | #080808 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 68px | 600 | 1.05 | -0.03em | 首屏/封面标题 |
| heading | 42px | 700 | 1.12 | -0.03em | 章节标题 |
| title | 27px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 2px | 按钮 |
| md | 4px | 输入框 |
| lg | 6px | 卡片 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠边界和色块 | 模块、背景 |
| 1 | 硬边偏移阴影 | 卡片、浮层 |
| Floating | 硬边大偏移阴影 | 模态、重点卡 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #D12F26 | #FFFFFF | 14px | 0px | 8px 16px |  |  |
| button-secondary | #FAF6EE | #141414 | 14px | 0px | 8px 16px |  |  |
| button-ghost | transparent | #141414 | 14px | 0px | 8px 16px |  |  |
| icon-button | #FAF6EE | #141414 |  | 0px |  |  |  |
| nav-bar | #EFE9DC | #141414 | 14px |  | 0 24px |  |  |
| nav-link | transparent | #4E4C49 | 14px |  | 4px 8px |  |  |
| section-header | #EFE9DC | #141414 | 42px |  | 12px 0 |  |  |
| accent-strip | #111111 |  |  | 0px | 4px |  |  |
| input-field | #FAF6EE | #141414 | 16px | 4px | 8px 12px |  |  |
| badge | #D12F26 | #FFFFFF | 12px | 0px | 2px 4px |  |  |
| tag | #FAF6EE | #4E4C49 | 12px | 2px | 2px 4px |  |  |
| card-base | #FAF6EE | #141414 | 16px | 6px | 16px |  |  |
| card-feature | #EFE9DC | #141414 | 27px | 6px | 24px |  |  |
| hero-panel | #EFE9DC | #141414 | 68px | 6px | 48px 32px |  |  |
| footer | #080808 | #EFE9DC | 12px |  | 48px 24px |  |  |
| divider | #89867F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE9DC | #141414 |  | 6px | 32px |  |  |
| ex-gallery-card | #FAF6EE | #141414 |  | 6px | 16px |  |  |
| ex-editorial-spread | #EFE9DC | #141414 |  | 4px | 24px |  |  |
| ex-control-strip | #FAF6EE | #141414 |  | 0px | 12px 16px |  |  |

## 必须

- 用 #D12F26 和 #111111 建立有限色板
- 保持统一间距刻度和模块比例
- 使用几何无衬线标题
- 用硬边和清晰边界
- 让留白可测量
- 用编号、网格和重复建立节奏
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #89867F 的 3:1 边界表达层级，再辅以 #FAF6EE 与 #EFE9DC 的轻微明度差

## 禁止

- 不要使用有机曲线和手绘纹理
- 不要引入超过四种主色
- 不要用柔和阴影和模糊边界
- 不要让文字居中失去轴线
- 不要用装饰性字体
- 不要随意打破网格而不说明原因
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #111111 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 4 栏模块，标题 36–44px |
| Tablet | 640–1023px | 8 栏，模块重排 |
| Laptop | 1024–1439px | 12 栏完整网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 模块间距 16/24/32px，章节 64–96px
