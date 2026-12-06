---
version: 1.0
name: 洛丽塔风格-design-analysis
description: "洛丽塔风格：浅色界面，画布 #F1E8EA，主色 #C98FA8，正文色 #2A1B22，标题字体 Playfair Display, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#C98FA8"
  secondary: "#6B2D4F"
  on-primary: "#000000"
  canvas: "#F1E8EA"
  surface: "#FFF8FA"
  hairline: "#8F8388"
  ink: "#2A1B22"
  muted: "#57494F"
  faint: "#73666C"
  black: "#110B0E"

typography:
  display:
    fontFamily: "Playfair Display, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 72px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.01em
  heading:
    fontFamily: "Playfair Display, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 45px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.01em
  title:
    fontFamily: "Playfair Display, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 29px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 2px
  sm: 6px
  md: 10px
  lg: 16px
  xl: 24px
  card: 20px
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
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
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
    rounded: "{rounded.md}"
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
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.md}"
    padding: "24px 32px"
---

# 洛丽塔风格 · 洛丽塔风格-design-analysis

**定位**：高对比黑白 + 金属/宝石色；超大衬线或细体标题；宽字距与全大写标签

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #C98FA8 | #C98FA8 是黑色、金属或宝石色，#6B2D4F… |
| secondary | #6B2D4F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 7.98:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1E8EA | #F1E8EA 是纸/肌肤/石材底，#FFF8FA… |
| surface | #FFF8FA | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.15:1 的视觉分层 |
| hairline | #8F8388 | 分隔线、边框与结构线；与 surface 对比度 3.48:1，满足 3:1 非文本边界要求 |
| ink | #2A1B22 | #2A1B22 是主文字，#57494F 是说明，#73666C… |
| muted | #57494F | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #73666C | 占位、元数据与不可用状态；与 surface 对比度 5.22:1 |
| black | #110B0E | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Playfair Display, Georgia, Noto Serif SC, Songti SC, serif、Lora, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 72px | 600 | 1.05 | -0.01em | 首屏/封面标题 |
| heading | 45px | 700 | 1.12 | -0.01em | 章节标题 |
| title | 29px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 6px | 按钮 |
| md | 10px | 输入框 |
| lg | 16px | 产品卡 |
| xl | 24px | 大面板 |
| card | 20px | 标准卡片 |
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
| button-primary | #C98FA8 | #000000 | 14px | 10px | 16px 32px |  |  |
| button-secondary | #FFF8FA | #2A1B22 | 14px | 10px | 16px 32px |  |  |
| button-ghost | transparent | #2A1B22 | 14px | 10px | 16px 32px |  |  |
| icon-button | #FFF8FA | #2A1B22 |  | 10px |  |  |  |
| nav-bar | #F1E8EA | #2A1B22 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #57494F | 14px |  | 10px 16px |  |  |
| section-header | #F1E8EA | #2A1B22 | 45px |  | 24px 0 |  |  |
| accent-strip | #6B2D4F |  |  | 10px | 4px |  |  |
| input-field | #FFF8FA | #2A1B22 | 17px | 10px | 16px 24px |  |  |
| badge | #C98FA8 | #000000 | 12px | 6px | 6px 10px |  |  |
| tag | #FFF8FA | #57494F | 12px | 6px | 6px 10px |  |  |
| card-base | #FFF8FA | #2A1B22 | 17px | 20px | 32px |  |  |
| card-feature | #F1E8EA | #2A1B22 | 29px | 20px | 48px |  |  |
| hero-panel | #F1E8EA | #2A1B22 | 72px | 16px | 96px 64px |  |  |
| footer | #110B0E | #F1E8EA | 12px |  | 96px 48px |  |  |
| divider | #8F8388 |  |  |  | 1px |  |  |
| ex-hero-stage | #F1E8EA | #2A1B22 |  | 16px | 64px |  |  |
| ex-gallery-card | #FFF8FA | #2A1B22 |  | 20px | 32px |  |  |
| ex-editorial-spread | #F1E8EA | #2A1B22 |  | 10px | 48px |  |  |
| ex-control-strip | #FFF8FA | #2A1B22 |  | 10px | 24px 32px |  |  |

## 必须

- 用 #C98FA8 做昂贵的强调
- 标题使用超大衬线/细体
- 保持宽字距和全大写标签
- 让摄影成为主角
- 使用大面积留白
- 保持移动端购物按钮清晰
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8F8388 的 3:1 边界表达层级，再辅以 #FFF8FA 与 #F1E8EA 的轻微明度差

## 禁止

- 不要用廉价的高饱和渐变
- 不要给产品图加强滤镜
- 不要用过多字体
- 不要让 UI 抢过产品
- 不要用卡通圆角
- 不要隐藏材质和尺码信息
- 不要把 10px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #6B2D4F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 40–52px，图像全宽 |
| Tablet | 640–1023px | 双栏，图像错落 |
| Laptop | 1024–1439px | 杂志式多栏 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 宽松：卡片内边距 24–48px，章节 96–160px
- 触摸目标 44px
