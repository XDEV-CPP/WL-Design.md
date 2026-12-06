---
version: 1.0
name: 合成器波-design-analysis
description: "合成器波：深色界面，画布 #140A2B，主色 #FF2E88，正文色 #F5E9FF，标题字体 Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 12px。"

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
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 18px
  card: 14px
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
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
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
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.sm}"
    padding: "12px 16px"
---

# 合成器波 · 合成器波-design-analysis

**定位**：霓虹或铬银；深色或明亮底色；透视网格与日落

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FF2E88 | #FF2E88 是霓虹粉、日落橙或金属金，#00D9FF… |
| secondary | #00D9FF | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 6.00:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #140A2B | #140A2B 是深色夜空或象牙白底，#2F1E4A… |
| surface | #2F1E4A | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.27:1 的视觉分层 |
| hairline | #766B87 | 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求 |
| ink | #F5E9FF | #F5E9FF 是主文字，#B9ADC6 是说明，#9489A3… |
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
| xs | 2px | 小标签 |
| sm | 4px | 按钮 |
| md | 8px | 输入框 |
| lg | 12px | 卡片 |
| xl | 18px | 大面板 |
| card | 14px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 网格 | 背景、舞台 |
| 1 | 霓虹边 + 轻微发光 | 卡片、面板 |
| Floating | 强发光 + 深阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FF2E88 | #000000 | 14px | 4px | 8px 16px |  |  |
| button-secondary | #2F1E4A | #F5E9FF | 14px | 4px | 8px 16px |  |  |
| button-ghost | transparent | #F5E9FF | 14px | 4px | 8px 16px |  |  |
| icon-button | #2F1E4A | #F5E9FF |  | 4px |  |  |  |
| nav-bar | #140A2B | #F5E9FF | 14px |  | 0 24px |  |  |
| nav-link | transparent | #B9ADC6 | 14px |  | 4px 8px |  |  |
| section-header | #140A2B | #F5E9FF | 47px |  | 12px 0 |  |  |
| accent-strip | #00D9FF |  |  | 4px | 4px |  |  |
| input-field | #2F1E4A | #F5E9FF | 16px | 8px | 8px 12px |  |  |
| badge | #FF2E88 | #000000 | 12px | 2px | 2px 4px |  |  |
| tag | #2F1E4A | #B9ADC6 | 12px | 4px | 2px 4px |  |  |
| card-base | #2F1E4A | #F5E9FF | 16px | 14px | 16px |  |  |
| card-feature | #140A2B | #F5E9FF | 30px | 14px | 24px |  |  |
| hero-panel | #140A2B | #F5E9FF | 76px | 12px | 48px 32px |  |  |
| footer | #000000 | #F5E9FF | 12px |  | 48px 24px |  |  |
| divider | #766B87 |  |  |  | 1px |  |  |
| ex-hero-stage | #140A2B | #F5E9FF |  | 12px | 32px |  |  |
| ex-gallery-card | #2F1E4A | #F5E9FF |  | 14px | 16px |  |  |
| ex-editorial-spread | #140A2B | #F5E9FF |  | 8px | 24px |  |  |
| ex-control-strip | #2F1E4A | #F5E9FF |  | 4px | 12px 16px |  |  |

## 必须

- 用 #FF2E88 制造霓虹或金属焦点
- 让网格和天际线建立空间
- 保持底色与金属/霓虹的对比
- 用全大写和宽字距建立复古感
- 让发光只出现在关键状态
- 在移动端关闭透视装饰
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #766B87 的 3:1 边界表达层级，再辅以 #2F1E4A 与 #140A2B 的轻微明度差

## 禁止

- 不要用写实金属锈迹
- 不要让霓虹铺满整个页面
- 不要用过多字体
- 不要让正文发光或降低可读性
- 不要用写实风景替代合成波符号
- 不要忽略移动端性能
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #00D9FF 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，关闭透视网格，标题 36–44px |
| Tablet | 640–1023px | 双栏舞台，网格简化 |
| Laptop | 1024–1439px | 完整透视舞台 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景延伸 |

## 其他参数

- 面板内边距 16–32px，章节 80–128px，留出“地平线”
- 最大宽度 1280–1600px
