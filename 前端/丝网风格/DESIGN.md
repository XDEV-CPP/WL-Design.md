---
version: 1.0
name: 丝网风格-design-analysis
description: "丝网风格：浅色界面，画布 #F1ECE0，主色 #E63946，正文色 #161616，标题字体 Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#E63946"
  secondary: "#F1C40F"
  on-primary: "#000000"
  canvas: "#F1ECE0"
  surface: "#FFFBF2"
  hairline: "#8B8881"
  ink: "#161616"
  muted: "#504E4B"
  faint: "#6D6B67"
  black: "#090909"

typography:
  display:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 84px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.04em
  heading:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.04em
  title:
    fontFamily: "Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 34px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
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
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  xl: 14px
  card: 12px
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
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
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
    padding: "0 24px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 8px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "12px 0"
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
    padding: "8px 12px"
    minHeight: 48px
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
    rounded: "{rounded.sm}"
    padding: "12px 16px"
---

# 丝网风格 · 丝网风格-design-analysis

**定位**：大地色与天然材料色；可见的纹理与手工痕迹；不对称、重复、拼贴

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E63946 | #E63946 是陶土、靛蓝、赭石或植物染，#F1C40F… |
| secondary | #F1C40F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 5.04:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1ECE0 | #F1ECE0 是纸、布、陶土或木色，#FFFBF2… |
| surface | #FFFBF2 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.14:1 的视觉分层 |
| hairline | #8B8881 | 分隔线、边框与结构线；与 surface 对比度 3.43:1，满足 3:1 非文本边界要求 |
| ink | #161616 | #161616 是深色文字，#504E4B 是注释；文字像标签或刻字，保持温度与清晰 |
| muted | #504E4B | 次级说明、注释与导航非当前项；与 canvas 对比度 7.03:1 |
| faint | #6D6B67 | 占位、元数据与不可用状态；与 surface 对比度 5.15:1 |
| black | #090909 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter Tight, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif、Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 700 | 1.05 | -0.04em | 首屏/封面标题 |
| heading | 52px | 800 | 1.12 | -0.04em | 章节标题 |
| title | 34px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.6 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 4px | 按钮 |
| md | 6px | 输入框 |
| lg | 10px | 卡片、图像框 |
| xl | 14px | 大面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面，靠纹理和颜色 | 背景、正文 |
| 1 | 柔和阴影 + 纸/布纹理 | 卡片、浮层 |
| Floating | 手工感偏移阴影 | 模态、重点器物 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E63946 | #000000 | 14px | 4px | 8px 16px |  |  |
| button-secondary | #FFFBF2 | #161616 | 14px | 4px | 8px 16px |  |  |
| button-ghost | transparent | #161616 | 14px | 4px | 8px 16px |  |  |
| icon-button | #FFFBF2 | #161616 |  | 4px |  |  |  |
| nav-bar | #F1ECE0 | #161616 | 14px |  | 0 24px |  |  |
| nav-link | transparent | #504E4B | 14px |  | 4px 8px |  |  |
| section-header | #F1ECE0 | #161616 | 52px |  | 12px 0 |  |  |
| accent-strip | #F1C40F |  |  | 4px | 4px |  |  |
| input-field | #FFFBF2 | #161616 | 16px | 6px | 8px 12px |  |  |
| badge | #E63946 | #000000 | 12px | 2px | 2px 4px |  |  |
| tag | #FFFBF2 | #504E4B | 12px | 4px | 2px 4px |  |  |
| card-base | #FFFBF2 | #161616 | 16px | 12px | 16px |  |  |
| card-feature | #F1ECE0 | #161616 | 34px | 12px | 24px |  |  |
| hero-panel | #F1ECE0 | #161616 | 84px | 10px | 48px 32px |  |  |
| footer | #090909 | #F1ECE0 | 12px |  | 48px 24px |  |  |
| divider | #8B8881 |  |  |  | 1px |  |  |
| ex-hero-stage | #F1ECE0 | #161616 |  | 10px | 32px |  |  |
| ex-gallery-card | #FFFBF2 | #161616 |  | 12px | 16px |  |  |
| ex-editorial-spread | #F1ECE0 | #161616 |  | 6px | 24px |  |  |
| ex-control-strip | #FFFBF2 | #161616 |  | 4px | 12px 16px |  |  |

## 必须

- 用 #F1ECE0 的材料色建立温度
- 让纹理和手工痕迹可见
- 标题可以使用有机衬线或手写
- 用 #E63946 做染料式强调
- 保持器物之间的留白
- 用编号和标签建立工艺档案感
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B8881 的 3:1 边界表达层级，再辅以 #FFFBF2 与 #F1ECE0 的轻微明度差

## 禁止

- 不要用无瑕的塑料渐变
- 不要让纹理压过文字
- 不要用过多高饱和色
- 不要把所有圆角都做成同一尺寸
- 不要隐藏材料信息
- 不要用冷硬的科技蓝作为主色
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #F1C40F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，纹理简化，标题 36–44px |
| Tablet | 640–1023px | 双栏错落，图像比例不一 |
| Laptop | 1024–1439px | 完整网格与自由比例混排 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

## 其他参数

- 正文保持 16–18px 和 1.7 行高
- 间距偏松：卡片内边距 24–40px，章节 64–112px
