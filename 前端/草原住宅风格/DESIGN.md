---
version: 1.0
name: 草原住宅风格-design-analysis
description: "草原住宅风格：浅色界面，画布 #EFEBE1，主色 #6B7F5A，正文色 #24211B，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#6B7F5A"
  secondary: "#C98B6A"
  on-primary: "#000000"
  canvas: "#EFEBE1"
  surface: "#FBF8F0"
  hairline: "#8B877F"
  ink: "#24211B"
  muted: "#514D47"
  faint: "#6E6A63"
  black: "#0E0D0B"

typography:
  display:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 84px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 34px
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

# 草原住宅风格 · 草原住宅风格-design-analysis

**定位**：混凝土/石材/玻璃色；严格模块与结构线；巨型标题与工程图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6B7F5A | #6B7F5A 是结构材料色或信号色，#C98B6A… |
| secondary | #C98B6A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 4.81:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFEBE1 | #EFEBE1 是混凝土/纸色，#FBF8F0… |
| surface | #FBF8F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8B877F | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #24211B | #24211B 是主文字，#514D47 是注释，#6E6A63… |
| muted | #514D47 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #6E6A63 | 占位、元数据与不可用状态；与 surface 对比度 5.07:1 |
| black | #0E0D0B | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Fraunces, Georgia, Noto Serif SC, Songti SC, serif、Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 52px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 34px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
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
| lg | 16px | 面板 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形图标按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 结构线 | 图纸、背景 |
| 1 | 浅阴影 + 材料边 | 面板、卡片 |
| Floating | 深阴影 + 玻璃模糊 | 模态、悬浮面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #6B7F5A | #000000 | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #FBF8F0 | #24211B | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #24211B | 14px | 9999px | 16px 32px |  |  |
| icon-button | #FBF8F0 | #24211B |  | 9999px |  |  |  |
| nav-bar | #EFEBE1 | #24211B | 14px |  | 0 48px |  |  |
| nav-link | transparent | #514D47 | 14px |  | 10px 16px |  |  |
| section-header | #EFEBE1 | #24211B | 52px |  | 24px 0 |  |  |
| accent-strip | #C98B6A |  |  | 9999px | 4px |  |  |
| input-field | #FBF8F0 | #24211B | 17px | 12px | 16px 24px |  |  |
| badge | #6B7F5A | #000000 | 12px | 9999px | 6px 10px |  |  |
| tag | #FBF8F0 | #514D47 | 12px | 8px | 6px 10px |  |  |
| card-base | #FBF8F0 | #24211B | 17px | 18px | 32px |  |  |
| card-feature | #EFEBE1 | #24211B | 34px | 18px | 48px |  |  |
| hero-panel | #EFEBE1 | #24211B | 84px | 16px | 96px 64px |  |  |
| footer | #0E0D0B | #EFEBE1 | 12px |  | 96px 48px |  |  |
| divider | #8B877F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFEBE1 | #24211B |  | 16px | 64px |  |  |
| ex-gallery-card | #FBF8F0 | #24211B |  | 18px | 32px |  |  |
| ex-editorial-spread | #EFEBE1 | #24211B |  | 12px | 48px |  |  |
| ex-control-strip | #FBF8F0 | #24211B |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #EFEBE1 的材料色建立尺度
- 保持结构线和模块精确
- 标题可以使用巨型无衬线
- 用等宽字体标注尺寸
- 让摄影和图纸承担细节
- 保持移动端可读性
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B877F 的 3:1 边界表达层级，再辅以 #FBF8F0 与 #EFEBE1 的轻微明度差

## 禁止

- 不要用无意义的装饰曲线
- 不要给结构线加阴影
- 不要用过多颜色
- 不要让标题压过图像
- 不要忽略节点和材料信息
- 不要用卡通圆角破坏结构
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C98B6A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，标题 40–52px，结构线简化 |
| Tablet | 640–1023px | 双栏模块，图像跨栏 |
| Laptop | 1024–1439px | 完整柱网与节点 |
| Desktop | ≥ 1440px | 内容锁定 1600px |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 模块间距 16/24/32px，章节 80–128px
- 触摸目标 44px
