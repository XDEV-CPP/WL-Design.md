---
version: 1.0
name: 太阳朋克-design-analysis
description: "太阳朋克：浅色界面，画布 #EAE7DB，主色 #3F8F5A，正文色 #1F2A22，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#3F8F5A"
  secondary: "#D9A441"
  on-primary: "#000000"
  canvas: "#EAE7DB"
  surface: "#FBF8EE"
  hairline: "#82867C"
  ink: "#1F2A22"
  muted: "#454D45"
  faint: "#636A60"
  black: "#0C110E"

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
    minHeight: 56px
    minWidth: 56px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 56px
    minWidth: 56px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "16px 32px"
    minHeight: 56px
    minWidth: 56px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    size: 56px
    minHeight: 56px
    minWidth: 56px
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
    minHeight: 56px
    minWidth: 56px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "24px 0"
    minHeight: 56px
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
    minHeight: 56px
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

# 太阳朋克 · 太阳朋克-design-analysis

**定位**：强烈的世界观配色；材质纹理（金属/锈/霓虹/植物）；工业或复古符号

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #3F8F5A | #3F8F5A 是世界观的核心材质色，#D9A441… |
| secondary | #D9A441 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 5.29:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EAE7DB | #EAE7DB 是环境底，#FBF8EE 是仪表/面板；#82867C… |
| surface | #FBF8EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.17:1 的视觉分层 |
| hairline | #82867C | 分隔线、边框与结构线；与 surface 对比度 3.50:1，满足 3:1 非文本边界要求 |
| ink | #1F2A22 | #1F2A22 是主文字，#454D45 是说明，#636A60… |
| muted | #454D45 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.06:1 |
| faint | #636A60 | 占位、元数据与不可用状态；与 surface 对比度 5.25:1 |
| black | #0C110E | 最深色，用于页脚、深色区块或焦墨式文字 |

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
| lg | 16px | 面板 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形仪表按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 刻线 | 背景、仪表底 |
| 1 | 内阴影 + 金属边 | 面板、按钮 |
| Floating | 深阴影 + 局部发光 | 模态、警报 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #3F8F5A | #000000 | 14px | 9999px | 16px 32px |  |  |
| button-secondary | #FBF8EE | #1F2A22 | 14px | 9999px | 16px 32px |  |  |
| button-ghost | transparent | #1F2A22 | 14px | 9999px | 16px 32px |  |  |
| icon-button | #FBF8EE | #1F2A22 |  | 9999px |  |  |  |
| nav-bar | #EAE7DB | #1F2A22 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #454D45 | 14px |  | 10px 16px |  |  |
| section-header | #EAE7DB | #1F2A22 | 47px |  | 24px 0 |  |  |
| accent-strip | #D9A441 |  |  | 9999px | 4px |  |  |
| input-field | #FBF8EE | #1F2A22 | 17px | 12px | 16px 24px |  |  |
| badge | #3F8F5A | #000000 | 12px | 9999px | 6px 10px |  |  |
| tag | #FBF8EE | #454D45 | 12px | 8px | 6px 10px |  |  |
| card-base | #FBF8EE | #1F2A22 | 17px | 18px | 32px |  |  |
| card-feature | #EAE7DB | #1F2A22 | 30px | 18px | 48px |  |  |
| hero-panel | #EAE7DB | #1F2A22 | 76px | 16px | 96px 64px |  |  |
| footer | #0C110E | #EAE7DB | 12px |  | 96px 48px |  |  |
| divider | #82867C |  |  |  | 1px |  |  |
| ex-hero-stage | #EAE7DB | #1F2A22 |  | 16px | 64px |  |  |
| ex-gallery-card | #FBF8EE | #1F2A22 |  | 18px | 32px |  |  |
| ex-editorial-spread | #EAE7DB | #1F2A22 |  | 12px | 48px |  |  |
| ex-control-strip | #FBF8EE | #1F2A22 |  | 9999px | 24px 32px |  |  |

## 必须

- 用 #3F8F5A 建立世界观材质
- 让纹理和做旧细节可见
- 用等宽字体显示数据
- 让发光只出现在关键状态
- 保持仪表之间的机械间隙
- 用铭牌式标签建立秩序
- 可交互元素统一使用 56px 的最小高度与最小宽度
- 用 #82867C 的 3:1 边界表达层级，再辅以 #FBF8EE 与 #EAE7DB 的轻微明度差

## 禁止

- 不要让做旧纹理压过文字
- 不要用过多发光色
- 不要让所有面板都同样复杂
- 不要用干净的科技渐变替代材质
- 不要忽略移动端可读性
- 不要把世界观细节做成无意义噪声
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #D9A441 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列仪表，减少装饰，标题 32–40px |
| Tablet | 640–1023px | 双栏面板，仪表简化 |
| Laptop | 1024–1439px | 完整驾驶舱布局 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 最大宽度 1440–1600px
