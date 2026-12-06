---
version: 1.0
name: 联邦风格-design-analysis
description: "联邦风格：浅色界面，画布 #EFEAE0，主色 #8A6A3F，正文色 #241F1A，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 10px。"

colors:
  primary: "#8A6A3F"
  secondary: "#2F4858"
  on-primary: "#FFFFFF"
  canvas: "#EFEAE0"
  surface: "#FBF8F0"
  hairline: "#8B867F"
  ink: "#241F1A"
  muted: "#514C46"
  faint: "#6E6963"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 50px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 32px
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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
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
    padding: "0 32px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 12px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "16px 0"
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
    padding: "12px 16px"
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

# 联邦风格 · 联邦风格-design-analysis

**定位**：温暖中性色与天然材质；宽松留白与柔和阴影；生活方式摄影

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8A6A3F | #8A6A3F 是木材、陶土、植物或纺织品的颜色，#2F4858… |
| secondary | #2F4858 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 4.98:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFEAE0 | #EFEAE0 是墙面/纸色，#FBF8F0… |
| surface | #FBF8F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8B867F | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #241F1A | #241F1A 是深色文字，#514C46 是说明，#6E6963… |
| muted | #514C46 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.09:1 |
| faint | #6E6963 | 占位、元数据与不可用状态；与 surface 对比度 5.12:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif、Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 80px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 50px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 32px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 18px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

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
| button-primary | #8A6A3F | #FFFFFF | 14px | 4px | 12px 24px |  |  |
| button-secondary | #FBF8F0 | #241F1A | 14px | 4px | 12px 24px |  |  |
| button-ghost | transparent | #241F1A | 14px | 4px | 12px 24px |  |  |
| icon-button | #FBF8F0 | #241F1A |  | 4px |  |  |  |
| nav-bar | #EFEAE0 | #241F1A | 14px |  | 0 32px |  |  |
| nav-link | transparent | #514C46 | 14px |  | 8px 12px |  |  |
| section-header | #EFEAE0 | #241F1A | 50px |  | 16px 0 |  |  |
| accent-strip | #2F4858 |  |  | 4px | 4px |  |  |
| input-field | #FBF8F0 | #241F1A | 18px | 6px | 12px 16px |  |  |
| badge | #8A6A3F | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #FBF8F0 | #514C46 | 12px | 4px | 4px 8px |  |  |
| card-base | #FBF8F0 | #241F1A | 18px | 12px | 24px |  |  |
| card-feature | #EFEAE0 | #241F1A | 32px | 12px | 32px |  |  |
| hero-panel | #EFEAE0 | #241F1A | 80px | 10px | 64px 48px |  |  |
| footer | #0E0C0A | #EFEAE0 | 12px |  | 64px 32px |  |  |
| divider | #8B867F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFEAE0 | #241F1A |  | 10px | 48px |  |  |
| ex-gallery-card | #FBF8F0 | #241F1A |  | 12px | 24px |  |  |
| ex-editorial-spread | #EFEAE0 | #241F1A |  | 6px | 32px |  |  |
| ex-control-strip | #FBF8F0 | #241F1A |  | 4px | 16px 24px |  |  |

## 必须

- 用 #EFEAE0 的暖中性色建立空间
- 保持宽松留白和柔和阴影
- 标题使用温和衬线或温暖无衬线
- 让摄影承担氛围
- 用 #8A6A3F 做材质式强调
- 保持移动端触控舒适
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B867F 的 3:1 边界表达层级，再辅以 #FBF8F0 与 #EFEAE0 的轻微明度差

## 禁止

- 不要用冷硬的霓虹色
- 不要让阴影过重
- 不要用密集网格填满空间
- 不要用过多字体
- 不要让装饰压过摄影
- 不要用过度滤镜制造假生活
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2F4858 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，图像全宽，标题 36–44px |
| Tablet | 640–1023px | 双栏，图像与文字错落 |
| Laptop | 1024–1439px | 完整空间布局 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

## 其他参数

- 宽松：卡片内边距 24–40px，章节 80–128px
