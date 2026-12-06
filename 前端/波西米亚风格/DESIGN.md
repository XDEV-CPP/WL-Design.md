---
version: 1.0
name: 波西米亚风格-design-analysis
description: "波西米亚风格：浅色界面，画布 #F4EAD8，主色 #1F5F7A，正文色 #20201A，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#1F5F7A"
  secondary: "#C46B2A"
  on-primary: "#FFFFFF"
  canvas: "#F4EAD8"
  surface: "#FDF8EF"
  hairline: "#8C877B"
  ink: "#20201A"
  muted: "#504D45"
  faint: "#6E6A60"
  black: "#0D0D0A"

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

# 波西米亚风格 · 波西米亚风格-design-analysis

**定位**：温暖中性色与天然材质；宽松留白与柔和阴影；生活方式摄影

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F5F7A | #1F5F7A 是木材、陶土、植物或纺织品的颜色，#C46B2A… |
| secondary | #C46B2A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 7.06:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F4EAD8 | #F4EAD8 是墙面/纸色，#FDF8EF… |
| surface | #FDF8EF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8C877B | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #20201A | #20201A 是深色文字，#504D45 是说明，#6E6A60… |
| muted | #504D45 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.08:1 |
| faint | #6E6A60 | 占位、元数据与不可用状态；与 surface 对比度 5.10:1 |
| black | #0D0D0A | 最深色，用于页脚、深色区块或焦墨式文字 |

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
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 卡片、图像框 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠材质和色差 | 墙面、背景 |
| 1 | 柔和暖阴影 | 卡片、家具块 |
| Floating | 较大扩散阴影 | 模态、悬浮面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1F5F7A | #FFFFFF | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #FDF8EF | #20201A | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #20201A | 14px | 9999px | 16px 32px |  |  |
| icon-button | #FDF8EF | #20201A |  | 9999px |  |  |  |
| nav-bar | #F4EAD8 | #20201A | 14px |  | 0 48px |  |  |
| nav-link | transparent | #504D45 | 14px |  | 10px 16px |  |  |
| section-header | #F4EAD8 | #20201A | 47px |  | 24px 0 |  |  |
| accent-strip | #C46B2A |  |  | 9999px | 4px |  |  |
| input-field | #FDF8EF | #20201A | 17px | 12px | 16px 24px |  |  |
| badge | #1F5F7A | #FFFFFF | 12px | 9999px | 6px 10px |  |  |
| tag | #FDF8EF | #504D45 | 12px | 8px | 6px 10px |  |  |
| card-base | #FDF8EF | #20201A | 17px | 18px | 32px |  |  |
| card-feature | #F4EAD8 | #20201A | 30px | 18px | 48px |  |  |
| hero-panel | #F4EAD8 | #20201A | 76px | 16px | 96px 64px |  |  |
| footer | #0D0D0A | #F4EAD8 | 12px |  | 96px 48px |  |  |
| divider | #8C877B |  |  |  | 1px |  |  |
| ex-hero-stage | #F4EAD8 | #20201A |  | 16px | 64px |  |  |
| ex-gallery-card | #FDF8EF | #20201A |  | 18px | 32px |  |  |
| ex-editorial-spread | #F4EAD8 | #20201A |  | 12px | 48px |  |  |
| ex-control-strip | #FDF8EF | #20201A |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #F4EAD8 的暖中性色建立空间
- 保持宽松留白和柔和阴影
- 标题使用温和衬线或温暖无衬线
- 让摄影承担氛围
- 用 #1F5F7A 做材质式强调
- 保持移动端触控舒适
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8C877B 的 3:1 边界表达层级，再辅以 #FDF8EF 与 #F4EAD8 的轻微明度差

## 禁止

- 不要用冷硬的霓虹色
- 不要让阴影过重
- 不要用密集网格填满空间
- 不要用过多字体
- 不要让装饰压过摄影
- 不要用过度滤镜制造假生活
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C46B2A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，图像全宽，标题 36–44px |
| Tablet | 640–1023px | 双栏，图像与文字错落 |
| Laptop | 1024–1439px | 完整空间布局 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 宽松：卡片内边距 24–40px，章节 80–128px
