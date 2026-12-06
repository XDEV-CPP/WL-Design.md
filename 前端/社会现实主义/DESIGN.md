---
version: 1.0
name: 社会现实主义-design-analysis
description: "社会现实主义：浅色界面，画布 #F2EDE4，主色 #6B5B45，正文色 #241F1A，标题字体 Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 10px。"

colors:
  primary: "#6B5B45"
  secondary: "#8A3B2A"
  on-primary: "#FFFFFF"
  canvas: "#F2EDE4"
  surface: "#FDFBF7"
  hairline: "#8D8881"
  ink: "#241F1A"
  muted: "#534E49"
  faint: "#706B65"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 68px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  heading:
    fontFamily: "Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 42px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.02em
  title:
    fontFamily: "Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 27px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.75
    letterSpacing: 0.01em
  ui:
    fontFamily: "Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif"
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
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  xxxl: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 32px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 12px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "16px 0"
    minHeight: 44px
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
    padding: "12px 16px"
    minHeight: 44px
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
    padding: 24px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 32px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "64px 48px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "64px 32px"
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
    padding: 48px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 24px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 32px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "16px 24px"
---

# 社会现实主义 · 社会现实主义-design-analysis

**定位**：中性、土质、低饱和的色彩；纪实图像与真实材质；清晰的表格、标签与注释

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6B5B45 | #6B5B45 是赭石、铁锈或深绿，#8A3B2A… |
| secondary | #8A3B2A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 6.55:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F2EDE4 | #F2EDE4 是纸/布/水泥色，#FDFBF7… |
| surface | #FDFBF7 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8D8881 | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #241F1A | #241F1A 是高对比正文，#534E49 是注释，#706B65… |
| muted | #534E49 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #706B65 | 占位、元数据与不可用状态；与 surface 对比度 5.11:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif、Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 68px | 700 | 1.1 | -0.02em | 首屏/封面标题 |
| heading | 42px | 800 | 1.12 | -0.02em | 章节标题 |
| title | 27px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.75 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 4px | 按钮、标签 |
| md | 6px | 输入框、表格容器 |
| lg | 10px | 卡片、图像框 |
| xl | 14px | 大型面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠边界和底色 | 正文、表格 |
| 1 | 1px 边界 + 极浅阴影 | 卡片、浮层 |
| Floating | 中等扩散阴影 | 模态、悬浮工具 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #6B5B45 | #FFFFFF | 14px | 4px | 12px 24px |  |  |
| button-secondary | #FDFBF7 | #241F1A | 14px | 4px | 12px 24px |  |  |
| button-ghost | transparent | #241F1A | 14px | 4px | 12px 24px |  |  |
| icon-button | #FDFBF7 | #241F1A |  | 4px |  |  |  |
| nav-bar | #F2EDE4 | #241F1A | 14px |  | 0 32px |  |  |
| nav-link | transparent | #534E49 | 14px |  | 8px 12px |  |  |
| section-header | #F2EDE4 | #241F1A | 42px |  | 16px 0 |  |  |
| accent-strip | #8A3B2A |  |  | 4px | 4px |  |  |
| input-field | #FDFBF7 | #241F1A | 17px | 6px | 12px 16px |  |  |
| badge | #6B5B45 | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #FDFBF7 | #534E49 | 12px | 4px | 4px 8px |  |  |
| card-base | #FDFBF7 | #241F1A | 17px | 12px | 24px |  |  |
| card-feature | #F2EDE4 | #241F1A | 27px | 12px | 32px |  |  |
| hero-panel | #F2EDE4 | #241F1A | 68px | 10px | 64px 48px |  |  |
| footer | #0E0C0A | #F2EDE4 | 12px |  | 64px 32px |  |  |
| divider | #8D8881 |  |  |  | 1px |  |  |
| ex-hero-stage | #F2EDE4 | #241F1A |  | 10px | 48px |  |  |
| ex-gallery-card | #FDFBF7 | #241F1A |  | 12px | 24px |  |  |
| ex-editorial-spread | #F2EDE4 | #241F1A |  | 6px | 32px |  |  |
| ex-control-strip | #FDFBF7 | #241F1A |  | 4px | 16px 24px |  |  |

## 必须

- 用 #F2EDE4 与真实图像建立可信度
- 保持表格线和注释清晰
- 用 #6B5B45 标记链接与关键数据
- 正文保持 1.7 行高
- 图像使用真实比例和自然光
- 让内容而不是装饰成为主角
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8D8881 的 3:1 边界表达层级，再辅以 #FDFBF7 与 #F2EDE4 的轻微明度差

## 禁止

- 不要用高饱和渐变或霓虹色
- 不要给数据表加过多圆角和阴影
- 不要用装饰性字体排正文
- 不要隐藏注释和来源
- 不要让卡片阴影压过图像
- 不要用过度滤镜美化现实
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #8A3B2A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，表格横向滚动，标题降至 36–40px |
| Tablet | 640–1023px | 双栏卡片，表格保留最小宽度 |
| Laptop | 1024–1439px | 12 栏完整布局 |
| Desktop | ≥ 1440px | 内容锁定 1280px |

## 其他参数

- 正文 16–18px，行高 1.65–1.75
- 表格行高 40–48px，卡片内边距 24–32px，章节间距 64–80px
- 正文栏 680–760px，数据表可以全宽
