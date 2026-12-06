---
version: 1.0
name: 解构时装-design-analysis
description: "解构时装：浅色界面，画布 #E8E6E1，主色 #2B2B2B，正文色 #141414，标题字体 Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 0px。"

colors:
  primary: "#2B2B2B"
  secondary: "#B33A2A"
  on-primary: "#FFFFFF"
  canvas: "#E8E6E1"
  surface: "#F5F3EE"
  hairline: "#858381"
  ink: "#141414"
  muted: "#4B4B4A"
  faint: "#686766"
  black: "#080808"

typography:
  display:
    fontFamily: "Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 80px
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: -0.05em
  heading:
    fontFamily: "Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 50px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.05em
  title:
    fontFamily: "Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  ui:
    fontFamily: "Inter, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Inter, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 0px
  sm: 0px
  md: 0px
  lg: 0px
  xl: 0px
  card: 0px
  full: 0px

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
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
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
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
    padding: "20px 28px"
---

# 解构时装 · 解构时装-design-analysis

**定位**：高对比黑白 + 金属/宝石色；超大衬线或细体标题；宽字距与全大写标签

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2B2B2B | #2B2B2B 是黑色、金属或宝石色，#B33A2A… |
| secondary | #B33A2A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 14.16:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #E8E6E1 | #E8E6E1 是纸/肌肤/石材底，#F5F3EE… |
| surface | #F5F3EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #858381 | 分隔线、边框与结构线；与 surface 对比度 3.41:1，满足 3:1 非文本边界要求 |
| ink | #141414 | #141414 是主文字，#4B4B4A 是说明，#686766… |
| muted | #4B4B4A | 次级说明、注释与导航非当前项；与 canvas 对比度 7.00:1 |
| faint | #686766 | 占位、元数据与不可用状态；与 surface 对比度 5.09:1 |
| black | #080808 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif、Inter, Arial, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 80px | 800 | 1.05 | -0.05em | 首屏/封面标题 |
| heading | 50px | 800 | 1.12 | -0.05em | 章节标题 |
| title | 32px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.6 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 0px | 按钮 |
| md | 0px | 输入框 |
| lg | 0px | 产品卡 |
| xl | 0px | 大面板 |
| card | 0px | 标准卡片 |
| full | 0px | 直角端点；该体系不使用任何圆角 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 封面、正文 |
| 1 | 极浅阴影 | 产品卡、浮层 |
| Floating | 柔和深阴影 | 模态、购物袋 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #2B2B2B | #FFFFFF | 14px | 0px | 14px 28px |  |  |
| button-secondary | #F5F3EE | #141414 | 14px | 0px | 14px 28px |  |  |
| button-ghost | transparent | #141414 | 14px | 0px | 14px 28px |  |  |
| icon-button | #F5F3EE | #141414 |  | 0px |  |  |  |
| nav-bar | #E8E6E1 | #141414 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #4B4B4A | 14px |  | 8px 14px |  |  |
| section-header | #E8E6E1 | #141414 | 50px |  | 20px 0 |  |  |
| accent-strip | #B33A2A |  |  | 0px | 4px |  |  |
| input-field | #F5F3EE | #141414 | 17px | 0px | 14px 20px |  |  |
| badge | #2B2B2B | #FFFFFF | 12px | 0px | 4px 8px |  |  |
| tag | #F5F3EE | #4B4B4A | 12px | 0px | 4px 8px |  |  |
| card-base | #F5F3EE | #141414 | 17px | 0px | 28px |  |  |
| card-feature | #E8E6E1 | #141414 | 32px | 0px | 40px |  |  |
| hero-panel | #E8E6E1 | #141414 | 80px | 0px | 80px 56px |  |  |
| footer | #080808 | #E8E6E1 | 12px |  | 80px 40px |  |  |
| divider | #858381 |  |  |  | 1px |  |  |
| ex-hero-stage | #E8E6E1 | #141414 |  | 0px | 56px |  |  |
| ex-gallery-card | #F5F3EE | #141414 |  | 0px | 28px |  |  |
| ex-editorial-spread | #E8E6E1 | #141414 |  | 0px | 40px |  |  |
| ex-control-strip | #F5F3EE | #141414 |  | 0px | 20px 28px |  |  |

## 必须

- 用 #2B2B2B 做昂贵的强调
- 标题使用超大衬线/细体
- 保持宽字距和全大写标签
- 让摄影成为主角
- 使用大面积留白
- 保持移动端购物按钮清晰
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #858381 的 3:1 边界表达层级，再辅以 #F5F3EE 与 #E8E6E1 的轻微明度差

## 禁止

- 不要用廉价的高饱和渐变
- 不要给产品图加强滤镜
- 不要用过多字体
- 不要让 UI 抢过产品
- 不要用卡通圆角
- 不要隐藏材质和尺码信息
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B33A2A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 40–52px，图像全宽 |
| Tablet | 640–1023px | 双栏，图像错落 |
| Laptop | 1024–1439px | 杂志式多栏 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 宽松：卡片内边距 24–48px，章节 96–160px
- 触摸目标 44px
