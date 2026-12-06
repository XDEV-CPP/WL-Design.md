---
version: 1.0
name: 全息艺术-design-analysis
description: "全息艺术：深色界面，画布 #140A2B，主色 #FF2E88，正文色 #F5E9FF，标题字体 Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 16px。"

colors:
  primary: "#FF2E88"
  secondary: "#00D9FF"
  on-primary: "#000000"
  canvas: "#140A2B"
  surface: "#2F1E4A"
  hairline: "#766B87"
  ink: "#F5E9FF"
  muted: "#B9ADC6"
  faint: "#9489A3"
  black: "#000000"

typography:
  display:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 76px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: 0.08em
  heading:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 47px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.08em
  title:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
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
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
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
    padding: "0 24px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 8px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "12px 0"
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
    padding: "8px 12px"
    minHeight: 48px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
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
    padding: 16px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 24px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "48px 32px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    padding: "48px 24px"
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
    padding: 32px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 16px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 24px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    padding: "12px 16px"
---

# 全息艺术 · 全息艺术-design-analysis

**定位**：暗场与发光/投影；声音、光、空间作为材料；时间轴与坐标

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FF2E88 | #FF2E88 是光/信号/生物色，#00D9FF… |
| secondary | #00D9FF | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 6.00:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #140A2B | #140A2B 是暗场/展厅底，#2F1E4A… |
| surface | #2F1E4A | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.27:1 的视觉分层 |
| hairline | #766B87 | 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求 |
| ink | #F5E9FF | #F5E9FF 是主文字与作品名，#B9ADC6 是说明，#9489A3… |
| muted | #B9ADC6 | 次级说明、注释与导航非当前项；与 canvas 对比度 8.89:1 |
| faint | #9489A3 | 占位、元数据与不可用状态；与 surface 对比度 4.53:1 |
| black | #000000 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif、Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 600 | 1.05 | 0.08em | 首屏/封面标题 |
| heading | 47px | 700 | 1.12 | 0.08em | 章节标题 |
| title | 30px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 作品卡 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 暗场、时间线 |
| 1 | 光晕/投影边 | 面板、作品卡 |
| Floating | 强光晕 + 深阴影 | 模态、播放面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FF2E88 | #000000 | 14px | 9999px | 8px 16px |  |  |
| button-secondary | #2F1E4A | #F5E9FF | 14px | 9999px | 8px 16px |  |  |
| button-ghost | transparent | #F5E9FF | 14px | 9999px | 8px 16px |  |  |
| icon-button | #2F1E4A | #F5E9FF |  | 9999px |  |  |  |
| nav-bar | #140A2B | #F5E9FF | 14px |  | 0 24px |  |  |
| nav-link | transparent | #B9ADC6 | 14px |  | 4px 8px |  |  |
| section-header | #140A2B | #F5E9FF | 47px |  | 12px 0 |  |  |
| accent-strip | #00D9FF |  |  | 9999px | 4px |  |  |
| input-field | #2F1E4A | #F5E9FF | 16px | 12px | 8px 12px |  |  |
| badge | #FF2E88 | #000000 | 12px | 9999px | 2px 4px |  |  |
| tag | #2F1E4A | #B9ADC6 | 12px | 8px | 2px 4px |  |  |
| card-base | #2F1E4A | #F5E9FF | 16px | 18px | 16px |  |  |
| card-feature | #140A2B | #F5E9FF | 30px | 18px | 24px |  |  |
| hero-panel | #140A2B | #F5E9FF | 76px | 16px | 48px 32px |  |  |
| footer | #000000 | #F5E9FF | 12px |  | 48px 24px |  |  |
| divider | #766B87 |  |  |  | 1px |  |  |
| ex-hero-stage | #140A2B | #F5E9FF |  | 16px | 32px |  |  |
| ex-gallery-card | #2F1E4A | #F5E9FF |  | 18px | 16px |  |  |
| ex-editorial-spread | #140A2B | #F5E9FF |  | 12px | 24px |  |  |
| ex-control-strip | #2F1E4A | #F5E9FF |  | 9999px | 12px 16px |  |  |

## 必须

- 用 #FF2E88 标记光/信号/交互
- 让暗场和光建立焦点
- 用时间码和坐标建立现场感
- 保持正文在暗场中的对比度
- 让强调色只出现在关键状态
- 为移动端关闭装饰性光晕
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #766B87 的 3:1 边界表达层级，再辅以 #2F1E4A 与 #140A2B 的轻微明度差

## 禁止

- 不要用明亮糖果色填满暗场
- 不要让光晕覆盖正文
- 不要用过多字体
- 不要忽略时间/媒介信息
- 不要用无意义的装饰渐变
- 不要让界面压过现场图像
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #00D9FF 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，关闭装饰性光晕，标题 32–40px |
| Tablet | 640–1023px | 双栏展签，时间线简化 |
| Laptop | 1024–1439px | 完整时间线与空间图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，暗场延伸 |

## 其他参数

- 最大宽度 1440–1600px
- 触摸目标 44px
