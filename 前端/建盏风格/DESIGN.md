---
version: 1.0
name: 建盏风格-design-analysis
description: "建盏风格：浅色界面，画布 #F0E6D2，主色 #1A1A1A，正文色 #141414，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#1A1A1A"
  secondary: "#B03A2E"
  on-primary: "#FFFFFF"
  canvas: "#F0E6D2"
  surface: "#F9F3E6"
  hairline: "#898479"
  ink: "#141414"
  muted: "#4E4B46"
  faint: "#6B6760"
  black: "#080808"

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

# 建盏风格 · 建盏风格-design-analysis

**定位**：大地色与天然材料色；可见的纹理与手工痕迹；不对称、重复、拼贴

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1A1A1A | #1A1A1A 是陶土、靛蓝、赭石或植物染，#B03A2E… |
| secondary | #B03A2E | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 17.40:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F0E6D2 | #F0E6D2 是纸、布、陶土或木色，#F9F3E6… |
| surface | #F9F3E6 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #898479 | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #141414 | #141414 是深色文字，#4E4B46 是注释；文字像标签或刻字，保持温度与清晰 |
| muted | #4E4B46 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1 |
| faint | #6B6760 | 占位、元数据与不可用状态；与 surface 对比度 5.09:1 |
| black | #080808 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif、Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 47px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 30px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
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
| lg | 16px | 卡片、图像框 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形按钮、印章 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面，靠纹理和颜色 | 背景、正文 |
| 1 | 柔和阴影 + 纸/布纹理 | 卡片、浮层 |
| Floating | 手工感偏移阴影 | 模态、重点器物 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1A1A1A | #FFFFFF | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #F9F3E6 | #141414 | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #141414 | 14px | 9999px | 16px 32px |  |  |
| icon-button | #F9F3E6 | #141414 |  | 9999px |  |  |  |
| nav-bar | #F0E6D2 | #141414 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #4E4B46 | 14px |  | 10px 16px |  |  |
| section-header | #F0E6D2 | #141414 | 47px |  | 24px 0 |  |  |
| accent-strip | #B03A2E |  |  | 9999px | 4px |  |  |
| input-field | #F9F3E6 | #141414 | 18px | 12px | 16px 24px |  |  |
| badge | #1A1A1A | #FFFFFF | 12px | 9999px | 6px 10px |  |  |
| tag | #F9F3E6 | #4E4B46 | 12px | 8px | 6px 10px |  |  |
| card-base | #F9F3E6 | #141414 | 18px | 18px | 32px |  |  |
| card-feature | #F0E6D2 | #141414 | 30px | 18px | 48px |  |  |
| hero-panel | #F0E6D2 | #141414 | 76px | 16px | 96px 64px |  |  |
| footer | #080808 | #F0E6D2 | 12px |  | 96px 48px |  |  |
| divider | #898479 |  |  |  | 1px |  |  |
| ex-hero-stage | #F0E6D2 | #141414 |  | 16px | 64px |  |  |
| ex-gallery-card | #F9F3E6 | #141414 |  | 18px | 32px |  |  |
| ex-editorial-spread | #F0E6D2 | #141414 |  | 12px | 48px |  |  |
| ex-control-strip | #F9F3E6 | #141414 |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #F0E6D2 的材料色建立温度
- 让纹理和手工痕迹可见
- 标题可以使用有机衬线或手写
- 用 #1A1A1A 做染料式强调
- 保持器物之间的留白
- 用编号和标签建立工艺档案感
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #898479 的 3:1 边界表达层级，再辅以 #F9F3E6 与 #F0E6D2 的轻微明度差

## 禁止

- 不要用无瑕的塑料渐变
- 不要让纹理压过文字
- 不要用过多高饱和色
- 不要把所有圆角都做成同一尺寸
- 不要隐藏材料信息
- 不要用冷硬的科技蓝作为主色
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B03A2E 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，纹理简化，标题 36–44px |
| Tablet | 640–1023px | 双栏错落，图像比例不一 |
| Laptop | 1024–1439px | 完整网格与自由比例混排 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 间距偏松：卡片内边距 24–40px，章节 64–112px
