---
version: 1.0
name: 植物插画-design-analysis
description: "植物插画：浅色界面，画布 #EFECDF，主色 #3F6B4F，正文色 #1F2A22，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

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
    fontSize: 84px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 34px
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

# 植物插画 · 植物插画-design-analysis

**定位**：纸色或中性底；精确线稿与柔和上色；图注/编号/比例尺

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #3F6B4F | #3F6B4F 是主视觉色或墨水色，#B08D3F… |
| secondary | #B08D3F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 6.13:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFECDF | #EFECDF 是纸/画布底，#FBF9EE… |
| surface | #FBF9EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #85897F | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #1F2A22 | #1F2A22 是标题与图注，#485048 是说明，#666D63… |
| muted | #485048 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #666D63 | 占位、元数据与不可用状态；与 surface 对比度 5.06:1 |
| black | #0C110E | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif、Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 52px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 34px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 18px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 图版卡 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 图版、纸面 |
| 1 | 极浅纸面阴影 | 图版卡、浮层 |
| Floating | 柔和阴影 | 模态、放大视图 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #3F6B4F | #FFFFFF | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #FBF9EE | #1F2A22 | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #1F2A22 | 14px | 9999px | 16px 32px |  |  |
| icon-button | #FBF9EE | #1F2A22 |  | 9999px |  |  |  |
| nav-bar | #EFECDF | #1F2A22 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #485048 | 14px |  | 10px 16px |  |  |
| section-header | #EFECDF | #1F2A22 | 52px |  | 24px 0 |  |  |
| accent-strip | #B08D3F |  |  | 9999px | 4px |  |  |
| input-field | #FBF9EE | #1F2A22 | 18px | 12px | 16px 24px |  |  |
| badge | #3F6B4F | #FFFFFF | 12px | 9999px | 6px 10px |  |  |
| tag | #FBF9EE | #485048 | 12px | 8px | 6px 10px |  |  |
| card-base | #FBF9EE | #1F2A22 | 18px | 18px | 32px |  |  |
| card-feature | #EFECDF | #1F2A22 | 34px | 18px | 48px |  |  |
| hero-panel | #EFECDF | #1F2A22 | 84px | 16px | 96px 64px |  |  |
| footer | #0C110E | #EFECDF | 12px |  | 96px 48px |  |  |
| divider | #85897F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFECDF | #1F2A22 |  | 16px | 64px |  |  |
| ex-gallery-card | #FBF9EE | #1F2A22 |  | 18px | 32px |  |  |
| ex-editorial-spread | #EFECDF | #1F2A22 |  | 12px | 48px |  |  |
| ex-control-strip | #FBF9EE | #1F2A22 |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #3F6B4F 作为主视觉或墨水色
- 让图像与图注成组
- 用编号和比例尺建立图鉴感
- 保持纸色与自然色的克制
- 让强调色服务于分类
- 为图版留出足够留白
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #85897F 的 3:1 边界表达层级，再辅以 #FBF9EE 与 #EFECDF 的轻微明度差

## 禁止

- 不要用对话气泡和分镜格
- 不要用夸张拟声词
- 不要让高饱和色压过图像
- 不要用过多字体
- 不要忽略图注和比例信息
- 不要把图版做成漫画封面
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B08D3F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列图版，图注置于图下，标题 32–40px |
| Tablet | 640–1023px | 双栏图版，保持图注与图像同组 |
| Laptop | 1024–1439px | 多栏图鉴布局 |
| Desktop | ≥ 1440px | 内容锁定 1440px，图版可全出血 |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 触摸目标 44px
