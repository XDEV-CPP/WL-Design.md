---
version: 1.0
name: 极简珠宝-design-analysis
description: "极简珠宝：浅色界面，画布 #F0F0F0，主色 #1A1A1A，正文色 #1A1A1A，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#1A1A1A"
  secondary: "#6B6B6B"
  on-primary: "#FFFFFF"
  canvas: "#F0F0F0"
  surface: "#FFFFFF"
  hairline: "#8A8A8A"
  ink: "#1A1A1A"
  muted: "#505050"
  faint: "#6D6D6D"
  black: "#0A0A0A"

typography:
  display:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 72px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.03em
  heading:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 45px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.03em
  title:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 29px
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
  xxs: 8px
  xs: 12px
  sm: 20px
  md: 28px
  lg: 40px
  xl: 56px
  xxl: 80px
  xxxl: 112px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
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
    padding: "0 56px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "12px 20px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "28px 0"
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
    padding: "20px 28px"
    minHeight: 48px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "8px 12px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 40px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 56px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "112px 80px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "112px 56px"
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
    padding: 80px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 40px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 56px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "28px 40px"
---

# 极简珠宝 · 极简珠宝-design-analysis

**定位**：高对比黑白 + 金属/宝石色；超大衬线或细体标题；宽字距与全大写标签

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1A1A1A | #1A1A1A 是黑色、金属或宝石色，#6B6B6B… |
| secondary | #6B6B6B | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 17.40:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F0F0F0 | #F0F0F0 是纸/肌肤/石材底，#FFFFFF… |
| surface | #FFFFFF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.14:1 的视觉分层 |
| hairline | #8A8A8A | 分隔线、边框与结构线；与 surface 对比度 3.45:1，满足 3:1 非文本边界要求 |
| ink | #1A1A1A | #1A1A1A 是主文字，#505050 是说明，#6D6D6D… |
| muted | #505050 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.08:1 |
| faint | #6D6D6D | 占位、元数据与不可用状态；与 surface 对比度 5.17:1 |
| black | #0A0A0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 72px | 600 | 1.05 | -0.03em | 首屏/封面标题 |
| heading | 45px | 700 | 1.12 | -0.03em | 章节标题 |
| title | 29px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 12px / 20px / 28px / 40px / 56px / 80px / 112px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 2px | 按钮 |
| md | 4px | 输入框 |
| lg | 6px | 产品卡 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 封面、正文 |
| 1 | 极浅阴影 | 产品卡、浮层 |
| Floating | 柔和深阴影 | 模态、购物袋 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1A1A1A | #FFFFFF | 14px | 0px | 20px 40px |  |  |
| button-secondary | #FFFFFF | #1A1A1A | 14px | 0px | 20px 40px |  |  |
| button-ghost | transparent | #1A1A1A | 14px | 0px | 20px 40px |  |  |
| icon-button | #FFFFFF | #1A1A1A |  | 0px |  |  |  |
| nav-bar | #F0F0F0 | #1A1A1A | 14px |  | 0 56px |  |  |
| nav-link | transparent | #505050 | 14px |  | 12px 20px |  |  |
| section-header | #F0F0F0 | #1A1A1A | 45px |  | 28px 0 |  |  |
| accent-strip | #6B6B6B |  |  | 0px | 4px |  |  |
| input-field | #FFFFFF | #1A1A1A | 16px | 4px | 20px 28px |  |  |
| badge | #1A1A1A | #FFFFFF | 12px | 0px | 8px 12px |  |  |
| tag | #FFFFFF | #505050 | 12px | 2px | 8px 12px |  |  |
| card-base | #FFFFFF | #1A1A1A | 16px | 6px | 40px |  |  |
| card-feature | #F0F0F0 | #1A1A1A | 29px | 6px | 56px |  |  |
| hero-panel | #F0F0F0 | #1A1A1A | 72px | 6px | 112px 80px |  |  |
| footer | #0A0A0A | #F0F0F0 | 12px |  | 112px 56px |  |  |
| divider | #8A8A8A |  |  |  | 1px |  |  |
| ex-hero-stage | #F0F0F0 | #1A1A1A |  | 6px | 80px |  |  |
| ex-gallery-card | #FFFFFF | #1A1A1A |  | 6px | 40px |  |  |
| ex-editorial-spread | #F0F0F0 | #1A1A1A |  | 4px | 56px |  |  |
| ex-control-strip | #FFFFFF | #1A1A1A |  | 0px | 28px 40px |  |  |

## 必须

- 用 #1A1A1A 做昂贵的强调
- 标题使用超大衬线/细体
- 保持宽字距和全大写标签
- 让摄影成为主角
- 使用大面积留白
- 保持移动端购物按钮清晰
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8A8A8A 的 3:1 边界表达层级，再辅以 #FFFFFF 与 #F0F0F0 的轻微明度差

## 禁止

- 不要用廉价的高饱和渐变
- 不要给产品图加强滤镜
- 不要用过多字体
- 不要让 UI 抢过产品
- 不要用卡通圆角
- 不要隐藏材质和尺码信息
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #6B6B6B 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 40–52px，图像全宽 |
| Tablet | 640–1023px | 双栏，图像错落 |
| Laptop | 1024–1439px | 杂志式多栏 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 正文 15–17px，行高 1.7
- 宽松：卡片内边距 24–48px，章节 96–160px
- 触摸目标 44px
