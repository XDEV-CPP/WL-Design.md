---
version: 1.0
name: 时尚插画-design-analysis
description: "时尚插画：浅色界面，画布 #F0EDE8，主色 #1A1A1A，正文色 #1A1A1A，标题字体 Didot, Bodoni 72, Noto Serif SC, Songti SC, serif，卡片圆角 6px。"

colors:
  primary: "#1A1A1A"
  secondary: "#C9A227"
  on-primary: "#FFFFFF"
  canvas: "#F0EDE8"
  surface: "#FFFFFF"
  hairline: "#8A8886"
  ink: "#1A1A1A"
  muted: "#4F4F4D"
  faint: "#6D6B6A"
  black: "#0A0A0A"

typography:
  display:
    fontFamily: "Didot, Bodoni 72, Noto Serif SC, Songti SC, serif"
    fontSize: 84px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.12em
  heading:
    fontFamily: "Didot, Bodoni 72, Noto Serif SC, Songti SC, serif"
    fontSize: 52px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.12em
  title:
    fontFamily: "Didot, Bodoni 72, Noto Serif SC, Songti SC, serif"
    fontSize: 34px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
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
    rounded: "{rounded.xs}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
    padding: "24px 32px"
---

# 时尚插画 · 时尚插画-design-analysis

**定位**：纸色或中性底；精确线稿与柔和上色；图注/编号/比例尺

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1A1A1A | #1A1A1A 是主视觉色或墨水色，#C9A227… |
| secondary | #C9A227 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 17.40:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F0EDE8 | #F0EDE8 是纸/画布底，#FFFFFF… |
| surface | #FFFFFF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.17:1 的视觉分层 |
| hairline | #8A8886 | 分隔线、边框与结构线；与 surface 对比度 3.53:1，满足 3:1 非文本边界要求 |
| ink | #1A1A1A | #1A1A1A 是标题与图注，#4F4F4D 是说明，#6D6B6A… |
| muted | #4F4F4D | 次级说明、注释与导航非当前项；与 canvas 对比度 7.03:1 |
| faint | #6D6B6A | 占位、元数据与不可用状态；与 surface 对比度 5.30:1 |
| black | #0A0A0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Didot, Bodoni 72, Noto Serif SC, Songti SC, serif、Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 400 | 1.05 | 0.12em | 首屏/封面标题 |
| heading | 52px | 500 | 1.12 | 0.12em | 章节标题 |
| title | 34px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 2px | 按钮 |
| md | 4px | 输入框 |
| lg | 6px | 图版卡 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 图版、纸面 |
| 1 | 极浅纸面阴影 | 图版卡、浮层 |
| Floating | 柔和阴影 | 模态、放大视图 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1A1A1A | #FFFFFF | 14px | 0px | 16px 32px |  |  |
| button-secondary | #FFFFFF | #1A1A1A | 14px | 0px | 16px 32px |  |  |
| button-ghost | transparent | #1A1A1A | 14px | 0px | 16px 32px |  |  |
| icon-button | #FFFFFF | #1A1A1A |  | 0px |  |  |  |
| nav-bar | #F0EDE8 | #1A1A1A | 14px |  | 0 48px |  |  |
| nav-link | transparent | #4F4F4D | 14px |  | 10px 16px |  |  |
| section-header | #F0EDE8 | #1A1A1A | 52px |  | 24px 0 |  |  |
| accent-strip | #C9A227 |  |  | 0px | 4px |  |  |
| input-field | #FFFFFF | #1A1A1A | 16px | 4px | 16px 24px |  |  |
| badge | #1A1A1A | #FFFFFF | 12px | 0px | 6px 10px |  |  |
| tag | #FFFFFF | #4F4F4D | 12px | 2px | 6px 10px |  |  |
| card-base | #FFFFFF | #1A1A1A | 16px | 6px | 32px |  |  |
| card-feature | #F0EDE8 | #1A1A1A | 34px | 6px | 48px |  |  |
| hero-panel | #F0EDE8 | #1A1A1A | 84px | 6px | 96px 64px |  |  |
| footer | #0A0A0A | #F0EDE8 | 12px |  | 96px 48px |  |  |
| divider | #8A8886 |  |  |  | 1px |  |  |
| ex-hero-stage | #F0EDE8 | #1A1A1A |  | 6px | 64px |  |  |
| ex-gallery-card | #FFFFFF | #1A1A1A |  | 6px | 32px |  |  |
| ex-editorial-spread | #F0EDE8 | #1A1A1A |  | 4px | 48px |  |  |
| ex-control-strip | #FFFFFF | #1A1A1A |  | 0px | 24px 32px |  |  |

## 必须

- 用 #1A1A1A 作为主视觉或墨水色
- 让图像与图注成组
- 用编号和比例尺建立图鉴感
- 保持纸色与自然色的克制
- 让强调色服务于分类
- 为图版留出足够留白
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8A8886 的 3:1 边界表达层级，再辅以 #FFFFFF 与 #F0EDE8 的轻微明度差

## 禁止

- 不要用对话气泡和分镜格
- 不要用夸张拟声词
- 不要让高饱和色压过图像
- 不要用过多字体
- 不要忽略图注和比例信息
- 不要把图版做成漫画封面
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C9A227 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列图版，图注置于图下，标题 32–40px |
| Tablet | 640–1023px | 双栏图版，保持图注与图像同组 |
| Laptop | 1024–1439px | 多栏图鉴布局 |
| Desktop | ≥ 1440px | 内容锁定 1440px，图版可全出血 |

## 其他参数

- 触摸目标 44px
