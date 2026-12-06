---
version: 1.0
name: 复古工业风-design-analysis
description: "复古工业风：浅色界面，画布 #E8DFCF，主色 #C46B2A，正文色 #1C1B18，标题字体 Bebas Neue, Oswald, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#C46B2A"
  secondary: "#3A3F3A"
  on-primary: "#000000"
  canvas: "#E8DFCF"
  surface: "#F4EDDF"
  hairline: "#857F76"
  ink: "#1C1B18"
  muted: "#4A4741"
  faint: "#67635C"
  black: "#0B0B0A"

typography:
  display:
    fontFamily: "Bebas Neue, Oswald, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 88px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.06em
  heading:
    fontFamily: "Bebas Neue, Oswald, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 55px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.06em
  title:
    fontFamily: "Bebas Neue, Oswald, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 35px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Roboto Condensed, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  ui:
    fontFamily: "Roboto Condensed, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Roboto Condensed, Arial, Noto Sans SC, PingFang SC, sans-serif"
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
  sm: 6px
  md: 10px
  lg: 14px
  xl: 20px
  xxl: 28px
  xxxl: 40px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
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
    padding: "0 20px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 6px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "10px 0"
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
    padding: "6px 10px"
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
    padding: 14px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 20px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "40px 28px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "40px 20px"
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
    padding: 28px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 14px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 20px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
---

# 复古工业风 · 复古工业风-design-analysis

**定位**：温暖中性色与天然材质；宽松留白与柔和阴影；生活方式摄影

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #C46B2A | #C46B2A 是木材、陶土、植物或纺织品的颜色，#3A3F3A… |
| secondary | #3A3F3A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 5.48:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #E8DFCF | #E8DFCF 是墙面/纸色，#F4EDDF… |
| surface | #F4EDDF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #857F76 | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #1C1B18 | #1C1B18 是深色文字，#4A4741 是说明，#67635C… |
| muted | #4A4741 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.00:1 |
| faint | #67635C | 占位、元数据与不可用状态；与 surface 对比度 5.13:1 |
| black | #0B0B0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Bebas Neue, Oswald, Noto Sans SC, PingFang SC, sans-serif、Roboto Condensed, Arial, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 88px | 400 | 1.05 | 0.06em | 首屏/封面标题 |
| heading | 55px | 500 | 1.12 | 0.06em | 章节标题 |
| title | 35px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.6 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 6px / 10px / 14px / 20px / 28px / 40px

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
| 0 | 无阴影，靠材质和色差 | 墙面、背景 |
| 1 | 柔和暖阴影 | 卡片、家具块 |
| Floating | 较大扩散阴影 | 模态、悬浮面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #C46B2A | #000000 | 14px | 4px | 6px 14px |  |  |
| button-secondary | #F4EDDF | #1C1B18 | 14px | 4px | 6px 14px |  |  |
| button-ghost | transparent | #1C1B18 | 14px | 4px | 6px 14px |  |  |
| icon-button | #F4EDDF | #1C1B18 |  | 4px |  |  |  |
| nav-bar | #E8DFCF | #1C1B18 | 14px |  | 0 20px |  |  |
| nav-link | transparent | #4A4741 | 14px |  | 4px 6px |  |  |
| section-header | #E8DFCF | #1C1B18 | 55px |  | 10px 0 |  |  |
| accent-strip | #3A3F3A |  |  | 4px | 4px |  |  |
| input-field | #F4EDDF | #1C1B18 | 17px | 6px | 6px 10px |  |  |
| badge | #C46B2A | #000000 | 12px | 2px | 2px 4px |  |  |
| tag | #F4EDDF | #4A4741 | 12px | 4px | 2px 4px |  |  |
| card-base | #F4EDDF | #1C1B18 | 17px | 12px | 14px |  |  |
| card-feature | #E8DFCF | #1C1B18 | 35px | 12px | 20px |  |  |
| hero-panel | #E8DFCF | #1C1B18 | 88px | 10px | 40px 28px |  |  |
| footer | #0B0B0A | #E8DFCF | 12px |  | 40px 20px |  |  |
| divider | #857F76 |  |  |  | 1px |  |  |
| ex-hero-stage | #E8DFCF | #1C1B18 |  | 10px | 28px |  |  |
| ex-gallery-card | #F4EDDF | #1C1B18 |  | 12px | 14px |  |  |
| ex-editorial-spread | #E8DFCF | #1C1B18 |  | 6px | 20px |  |  |
| ex-control-strip | #F4EDDF | #1C1B18 |  | 4px | 10px 14px |  |  |

## 必须

- 用 #E8DFCF 的暖中性色建立空间
- 保持宽松留白和柔和阴影
- 标题使用温和衬线或温暖无衬线
- 让摄影承担氛围
- 用 #C46B2A 做材质式强调
- 保持移动端触控舒适
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #857F76 的 3:1 边界表达层级，再辅以 #F4EDDF 与 #E8DFCF 的轻微明度差

## 禁止

- 不要用冷硬的霓虹色
- 不要让阴影过重
- 不要用密集网格填满空间
- 不要用过多字体
- 不要让装饰压过摄影
- 不要用过度滤镜制造假生活
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #3A3F3A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，图像全宽，标题 36–44px |
| Tablet | 640–1023px | 双栏，图像与文字错落 |
| Laptop | 1024–1439px | 完整空间布局 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

## 其他参数

- 正文 16–18px，行高 1.7–1.8
- 宽松：卡片内边距 24–40px，章节 80–128px
