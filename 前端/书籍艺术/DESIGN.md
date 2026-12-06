---
version: 1.0
name: 书籍艺术-design-analysis
description: "书籍艺术：浅色界面，画布 #EDE9E1，主色 #B03A2E，正文色 #1F1D1A，标题字体 Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 10px。"

colors:
  primary: "#B03A2E"
  secondary: "#1F3A5F"
  on-primary: "#FFFFFF"
  canvas: "#EDE9E1"
  surface: "#FCF9F2"
  hairline: "#898580"
  ink: "#1F1D1A"
  muted: "#4F4C48"
  faint: "#6C6965"
  black: "#0C0C0A"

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

# 书籍艺术 · 书籍艺术-design-analysis

**定位**：大地色与天然材料色；可见的纹理与手工痕迹；不对称、重复、拼贴

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #B03A2E | #B03A2E 是陶土、靛蓝、赭石或植物染，#1F3A5F… |
| secondary | #1F3A5F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 6.02:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EDE9E1 | #EDE9E1 是纸、布、陶土或木色，#FCF9F2… |
| surface | #FCF9F2 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.15:1 的视觉分层 |
| hairline | #898580 | 分隔线、边框与结构线；与 surface 对比度 3.49:1，满足 3:1 非文本边界要求 |
| ink | #1F1D1A | #1F1D1A 是深色文字，#4F4C48 是注释；文字像标签或刻字，保持温度与清晰 |
| muted | #4F4C48 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #6C6965 | 占位、元数据与不可用状态；与 surface 对比度 5.19:1 |
| black | #0C0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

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

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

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
| button-primary | #B03A2E | #FFFFFF | 14px | 4px | 14px 28px |  |  |
| button-secondary | #FCF9F2 | #1F1D1A | 14px | 4px | 14px 28px |  |  |
| button-ghost | transparent | #1F1D1A | 14px | 4px | 14px 28px |  |  |
| icon-button | #FCF9F2 | #1F1D1A |  | 4px |  |  |  |
| nav-bar | #EDE9E1 | #1F1D1A | 14px |  | 0 40px |  |  |
| nav-link | transparent | #4F4C48 | 14px |  | 8px 14px |  |  |
| section-header | #EDE9E1 | #1F1D1A | 42px |  | 20px 0 |  |  |
| accent-strip | #1F3A5F |  |  | 4px | 4px |  |  |
| input-field | #FCF9F2 | #1F1D1A | 17px | 6px | 14px 20px |  |  |
| badge | #B03A2E | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #FCF9F2 | #4F4C48 | 12px | 4px | 4px 8px |  |  |
| card-base | #FCF9F2 | #1F1D1A | 17px | 12px | 28px |  |  |
| card-feature | #EDE9E1 | #1F1D1A | 27px | 12px | 40px |  |  |
| hero-panel | #EDE9E1 | #1F1D1A | 68px | 10px | 80px 56px |  |  |
| footer | #0C0C0A | #EDE9E1 | 12px |  | 80px 40px |  |  |
| divider | #898580 |  |  |  | 1px |  |  |
| ex-hero-stage | #EDE9E1 | #1F1D1A |  | 10px | 56px |  |  |
| ex-gallery-card | #FCF9F2 | #1F1D1A |  | 12px | 28px |  |  |
| ex-editorial-spread | #EDE9E1 | #1F1D1A |  | 6px | 40px |  |  |
| ex-control-strip | #FCF9F2 | #1F1D1A |  | 4px | 20px 28px |  |  |

## 必须

- 用 #EDE9E1 的材料色建立温度
- 让纹理和手工痕迹可见
- 标题可以使用有机衬线或手写
- 用 #B03A2E 做染料式强调
- 保持器物之间的留白
- 用编号和标签建立工艺档案感
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #898580 的 3:1 边界表达层级，再辅以 #FCF9F2 与 #EDE9E1 的轻微明度差

## 禁止

- 不要用无瑕的塑料渐变
- 不要让纹理压过文字
- 不要用过多高饱和色
- 不要把所有圆角都做成同一尺寸
- 不要隐藏材料信息
- 不要用冷硬的科技蓝作为主色
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #1F3A5F 强调条上直接排正文；强调条只承担图形层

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
