---
version: 1.0
name: 编织风格-design-analysis
description: "编织风格：浅色界面，画布 #F4ECD8，主色 #2F4F7C，正文色 #1E1C18，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 28px。"

colors:
  primary: "#2F4F7C"
  secondary: "#B04A2E"
  on-primary: "#FFFFFF"
  canvas: "#F4ECD8"
  surface: "#FDF9F0"
  hairline: "#8D887C"
  ink: "#1E1C18"
  muted: "#524E47"
  faint: "#6F6B61"
  black: "#0C0B0A"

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
  xs: 8px
  sm: 12px
  md: 18px
  lg: 28px
  xl: 40px
  card: 32px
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

# 编织风格 · 编织风格-design-analysis

**定位**：大地色与天然材料色；可见的纹理与手工痕迹；不对称、重复、拼贴

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2F4F7C | #2F4F7C 是陶土、靛蓝、赭石或植物染，#B04A2E… |
| secondary | #B04A2E | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 8.30:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F4ECD8 | #F4ECD8 是纸、布、陶土或木色，#FDF9F0… |
| surface | #FDF9F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8D887C | 分隔线、边框与结构线；与 surface 对比度 3.36:1，满足 3:1 非文本边界要求 |
| ink | #1E1C18 | #1E1C18 是深色文字，#524E47 是注释；文字像标签或刻字，保持温度与清晰 |
| muted | #524E47 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1 |
| faint | #6F6B61 | 占位、元数据与不可用状态；与 surface 对比度 5.06:1 |
| black | #0C0B0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Fraunces, Georgia, Noto Serif SC, Songti SC, serif、Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 47px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 30px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.72 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 8px | 小标签 |
| sm | 12px | 按钮 |
| md | 18px | 输入框 |
| lg | 28px | 卡片、图像框 |
| xl | 40px | 大面板 |
| card | 32px | 标准卡片 |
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
| button-primary | #2F4F7C | #FFFFFF | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #FDF9F0 | #1E1C18 | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #1E1C18 | 14px | 9999px | 16px 32px |  |  |
| icon-button | #FDF9F0 | #1E1C18 |  | 9999px |  |  |  |
| nav-bar | #F4ECD8 | #1E1C18 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #524E47 | 14px |  | 10px 16px |  |  |
| section-header | #F4ECD8 | #1E1C18 | 47px |  | 24px 0 |  |  |
| accent-strip | #B04A2E |  |  | 9999px | 4px |  |  |
| input-field | #FDF9F0 | #1E1C18 | 17px | 18px | 16px 24px |  |  |
| badge | #2F4F7C | #FFFFFF | 12px | 9999px | 6px 10px |  |  |
| tag | #FDF9F0 | #524E47 | 12px | 12px | 6px 10px |  |  |
| card-base | #FDF9F0 | #1E1C18 | 17px | 32px | 32px |  |  |
| card-feature | #F4ECD8 | #1E1C18 | 30px | 32px | 48px |  |  |
| hero-panel | #F4ECD8 | #1E1C18 | 76px | 28px | 96px 64px |  |  |
| footer | #0C0B0A | #F4ECD8 | 12px |  | 96px 48px |  |  |
| divider | #8D887C |  |  |  | 1px |  |  |
| ex-hero-stage | #F4ECD8 | #1E1C18 |  | 28px | 64px |  |  |
| ex-gallery-card | #FDF9F0 | #1E1C18 |  | 32px | 32px |  |  |
| ex-editorial-spread | #F4ECD8 | #1E1C18 |  | 18px | 48px |  |  |
| ex-control-strip | #FDF9F0 | #1E1C18 |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #F4ECD8 的材料色建立温度
- 让纹理和手工痕迹可见
- 标题可以使用有机衬线或手写
- 用 #2F4F7C 做染料式强调
- 保持器物之间的留白
- 用编号和标签建立工艺档案感
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8D887C 的 3:1 边界表达层级，再辅以 #FDF9F0 与 #F4ECD8 的轻微明度差

## 禁止

- 不要用无瑕的塑料渐变
- 不要让纹理压过文字
- 不要用过多高饱和色
- 不要把所有圆角都做成同一尺寸
- 不要隐藏材料信息
- 不要用冷硬的科技蓝作为主色
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B04A2E 强调条上直接排正文；强调条只承担图形层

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
