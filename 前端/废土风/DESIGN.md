---
version: 1.0
name: 废土风-design-analysis
description: "废土风：浅色界面，画布 #E8DFC9，主色 #B35C2E，正文色 #241F18，标题字体 Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 0px。"

colors:
  primary: "#B35C2E"
  secondary: "#6B6B52"
  on-primary: "#FFFFFF"
  canvas: "#E8DFC9"
  surface: "#F4ECDB"
  hairline: "#857F70"
  ink: "#241F18"
  muted: "#4C463C"
  faint: "#696256"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 84px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 34px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif"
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
    rounded: "{rounded.xs}"
    padding: "6px 14px"
    minHeight: 56px
    minWidth: 56px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "6px 14px"
    minHeight: 56px
    minWidth: 56px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "6px 14px"
    minHeight: 56px
    minWidth: 56px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
    padding: "10px 14px"
---

# 废土风 · 废土风-design-analysis

**定位**：强烈的世界观配色；材质纹理（金属/锈/霓虹/植物）；工业或复古符号

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #B35C2E | #B35C2E 是世界观的核心材质色，#6B6B52… |
| secondary | #6B6B52 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 4.68:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #E8DFC9 | #E8DFC9 是环境底，#F4ECDB 是仪表/面板；#857F70… |
| surface | #F4ECDB | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #857F70 | 分隔线、边框与结构线；与 surface 对比度 3.39:1，满足 3:1 非文本边界要求 |
| ink | #241F18 | #241F18 是主文字，#4C463C 是说明，#696256… |
| muted | #4C463C | 次级说明、注释与导航非当前项；与 canvas 对比度 7.04:1 |
| faint | #696256 | 占位、元数据与不可用状态；与 surface 对比度 5.13:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif、Roboto Condensed, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 700 | 1.05 | 0.02em | 首屏/封面标题 |
| heading | 52px | 800 | 1.12 | 0.02em | 章节标题 |
| title | 34px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 6px / 10px / 14px / 20px / 28px / 40px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 0px | 按钮 |
| md | 0px | 输入框 |
| lg | 0px | 面板 |
| xl | 0px | 大面板 |
| card | 0px | 标准卡片 |
| full | 0px | 直角端点；该体系不使用任何圆角 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 刻线 | 背景、仪表底 |
| 1 | 内阴影 + 金属边 | 面板、按钮 |
| Floating | 深阴影 + 局部发光 | 模态、警报 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #B35C2E | #FFFFFF | 14px | 0px | 6px 14px |  |  |
| button-secondary | #F4ECDB | #241F18 | 14px | 0px | 6px 14px |  |  |
| button-ghost | transparent | #241F18 | 14px | 0px | 6px 14px |  |  |
| icon-button | #F4ECDB | #241F18 |  | 0px |  |  |  |
| nav-bar | #E8DFC9 | #241F18 | 14px |  | 0 20px |  |  |
| nav-link | transparent | #4C463C | 14px |  | 4px 6px |  |  |
| section-header | #E8DFC9 | #241F18 | 52px |  | 10px 0 |  |  |
| accent-strip | #6B6B52 |  |  | 0px | 4px |  |  |
| input-field | #F4ECDB | #241F18 | 17px | 0px | 6px 10px |  |  |
| badge | #B35C2E | #FFFFFF | 12px | 0px | 2px 4px |  |  |
| tag | #F4ECDB | #4C463C | 12px | 0px | 2px 4px |  |  |
| card-base | #F4ECDB | #241F18 | 17px | 0px | 14px |  |  |
| card-feature | #E8DFC9 | #241F18 | 34px | 0px | 20px |  |  |
| hero-panel | #E8DFC9 | #241F18 | 84px | 0px | 40px 28px |  |  |
| footer | #0E0C0A | #E8DFC9 | 12px |  | 40px 20px |  |  |
| divider | #857F70 |  |  |  | 1px |  |  |
| ex-hero-stage | #E8DFC9 | #241F18 |  | 0px | 28px |  |  |
| ex-gallery-card | #F4ECDB | #241F18 |  | 0px | 14px |  |  |
| ex-editorial-spread | #E8DFC9 | #241F18 |  | 0px | 20px |  |  |
| ex-control-strip | #F4ECDB | #241F18 |  | 0px | 10px 14px |  |  |

## 必须

- 用 #B35C2E 建立世界观材质
- 让纹理和做旧细节可见
- 用等宽字体显示数据
- 让发光只出现在关键状态
- 保持仪表之间的机械间隙
- 用铭牌式标签建立秩序
- 可交互元素统一使用 56px 的最小高度与最小宽度
- 用 #857F70 的 3:1 边界表达层级，再辅以 #F4ECDB 与 #E8DFC9 的轻微明度差

## 禁止

- 不要让做旧纹理压过文字
- 不要用过多发光色
- 不要让所有面板都同样复杂
- 不要用干净的科技渐变替代材质
- 不要忽略移动端可读性
- 不要把世界观细节做成无意义噪声
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #6B6B52 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列仪表，减少装饰，标题 32–40px |
| Tablet | 640–1023px | 双栏面板，仪表简化 |
| Laptop | 1024–1439px | 完整驾驶舱布局 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 面板内边距 16–24px，仪表间距 8–16px
- 最大宽度 1440–1600px
- 触摸目标 48px
