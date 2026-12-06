---
version: 1.0
name: 低模风-design-analysis
description: "低模风：浅色界面，画布 #EEEAE1，主色 #4F7F9E，正文色 #222222，标题字体 Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#4F7F9E"
  secondary: "#D98B4A"
  on-primary: "#000000"
  canvas: "#EEEAE1"
  surface: "#FBF8F1"
  hairline: "#898682"
  ink: "#222222"
  muted: "#4E4D4C"
  faint: "#6B6A67"
  black: "#0E0E0E"

typography:
  display:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.03em
  heading:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.03em
  title:
    fontFamily: "Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 26px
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
    minHeight: 56px
    minWidth: 56px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 56px
    minWidth: 56px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 56px
    minWidth: 56px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    size: 56px
    minHeight: 56px
    minWidth: 56px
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
    minHeight: 56px
    minWidth: 56px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "10px 0"
    minHeight: 56px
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
    minHeight: 56px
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

# 低模风 · 低模风-design-analysis

**定位**：强轮廓与可读剪影；深色 HUD + 发光强调；模块化面板与快捷槽

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #4F7F9E | #4F7F9E 是能量/交互色，#D98B4A… |
| secondary | #D98B4A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 4.86:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EEEAE1 | #EEEAE1 是场景暗底，#FBF8F1 是 HUD… |
| surface | #FBF8F1 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #898682 | 分隔线、边框与结构线；与 surface 对比度 3.42:1，满足 3:1 非文本边界要求 |
| ink | #222222 | #222222 是 HUD 主文字，#4E4D4C 是次级信息，#6B6A67… |
| muted | #4E4D4C | 次级说明、注释与导航非当前项；与 canvas 对比度 7.03:1 |
| faint | #6B6A67 | 占位、元数据与不可用状态；与 surface 对比度 5.10:1 |
| black | #0E0E0E | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Inter, Helvetica Neue, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 64px | 600 | 1.05 | -0.03em | 首屏/封面标题 |
| heading | 40px | 700 | 1.12 | -0.03em | 章节标题 |
| title | 26px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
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
| lg | 10px | 面板 |
| xl | 14px | 大面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 HUD + 边框 | 场景、背景 |
| 1 | 内发光/外发光 | 面板、按钮 |
| Floating | 强发光 + 深色阴影 | 模态、警告 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #4F7F9E | #000000 | 14px | 4px | 6px 14px |  |  |
| button-secondary | #FBF8F1 | #222222 | 14px | 4px | 6px 14px |  |  |
| button-ghost | transparent | #222222 | 14px | 4px | 6px 14px |  |  |
| icon-button | #FBF8F1 | #222222 |  | 4px |  |  |  |
| nav-bar | #EEEAE1 | #222222 | 14px |  | 0 20px |  |  |
| nav-link | transparent | #4E4D4C | 14px |  | 4px 6px |  |  |
| section-header | #EEEAE1 | #222222 | 40px |  | 10px 0 |  |  |
| accent-strip | #D98B4A |  |  | 4px | 4px |  |  |
| input-field | #FBF8F1 | #222222 | 16px | 6px | 6px 10px |  |  |
| badge | #4F7F9E | #000000 | 12px | 2px | 2px 4px |  |  |
| tag | #FBF8F1 | #4E4D4C | 12px | 4px | 2px 4px |  |  |
| card-base | #FBF8F1 | #222222 | 16px | 12px | 14px |  |  |
| card-feature | #EEEAE1 | #222222 | 26px | 12px | 20px |  |  |
| hero-panel | #EEEAE1 | #222222 | 64px | 10px | 40px 28px |  |  |
| footer | #0E0E0E | #EEEAE1 | 12px |  | 40px 20px |  |  |
| divider | #898682 |  |  |  | 1px |  |  |
| ex-hero-stage | #EEEAE1 | #222222 |  | 10px | 28px |  |  |
| ex-gallery-card | #FBF8F1 | #222222 |  | 12px | 14px |  |  |
| ex-editorial-spread | #EEEAE1 | #222222 |  | 6px | 20px |  |  |
| ex-control-strip | #FBF8F1 | #222222 |  | 4px | 10px 14px |  |  |

## 必须

- 用 #4F7F9E 标记可交互与能量
- 保持 HUD 字号和对比度
- 用轮廓和剪影保证可读性
- 让发光只出现在关键状态
- 用等宽字体显示数字
- 保持移动端操作按钮足够大
- 可交互元素统一使用 56px 的最小高度与最小宽度
- 用 #898682 的 3:1 边界表达层级，再辅以 #FBF8F1 与 #EEEAE1 的轻微明度差

## 禁止

- 不要让 HUD 遮挡场景中心
- 不要用低对比的灰色文字
- 不要给所有元素加发光
- 不要用过多字体
- 不要让像素风使用抗锯齿柔边
- 不要忽略移动端触控
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #D98B4A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列 HUD，快捷槽缩减，标题 32–40px |
| Tablet | 640–1023px | 双栏 HUD，触控按钮放大 |
| Laptop | 1024–1439px | 完整 HUD 与安全区 |
| Desktop | ≥ 1440px | 内容锁定 1440px，场景全屏 |

## 其他参数

- HUD 内边距 8–16px，面板间距 16–24px，取本风格的 token 刻度
- 最大宽度 1440–1920px，支持全屏
- 触摸目标 48px
