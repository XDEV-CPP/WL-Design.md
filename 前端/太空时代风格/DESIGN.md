---
version: 1.0
name: 太空时代风格-design-analysis
description: "太空时代风格：浅色界面，画布 #EFEAE0，主色 #8A6A3F，正文色 #241F1A，标题字体 Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 20px。"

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
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.14em
  heading:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 45px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.14em
  title:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 29px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 6px
  sm: 10px
  md: 14px
  lg: 20px
  xl: 28px
  card: 24px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 14px
  md: 20px
  lg: 28px
  xl: 40px
  xxl: 56px
  xxxl: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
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
    padding: "0 40px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 14px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "20px 0"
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
    padding: "14px 20px"
    minHeight: 48px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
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
    padding: 28px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 40px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "80px 56px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "80px 40px"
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
    padding: 56px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 28px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 40px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    padding: "20px 28px"
---

# 太空时代风格 · 太空时代风格-design-analysis

**定位**：霓虹或铬银；深色或明亮底色；透视网格与日落

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8A6A3F | #8A6A3F 是霓虹粉、日落橙或金属金，#2F4858… |
| secondary | #2F4858 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 4.98:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFEAE0 | #EFEAE0 是深色夜空或象牙白底，#FBF8F0… |
| surface | #FBF8F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8B867F | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #241F1A | #241F1A 是主文字，#514C46 是说明，#6E6963… |
| muted | #514C46 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.09:1 |
| faint | #6E6963 | 占位、元数据与不可用状态；与 surface 对比度 5.12:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif、Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 72px | 400 | 1.05 | 0.14em | 首屏/封面标题 |
| heading | 45px | 500 | 1.12 | 0.14em | 章节标题 |
| title | 29px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 6px | 小标签 |
| sm | 10px | 按钮 |
| md | 14px | 输入框 |
| lg | 20px | 卡片 |
| xl | 28px | 大面板 |
| card | 24px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 网格 | 背景、舞台 |
| 1 | 霓虹边 + 轻微发光 | 卡片、面板 |
| Floating | 强发光 + 深阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8A6A3F | #FFFFFF | 14px | 9999px | 14px 28px |  |  |
| button-secondary | #FBF8F0 | #241F1A | 14px | 9999px | 14px 28px |  |  |
| button-ghost | transparent | #241F1A | 14px | 9999px | 14px 28px |  |  |
| icon-button | #FBF8F0 | #241F1A |  | 9999px |  |  |  |
| nav-bar | #EFEAE0 | #241F1A | 14px |  | 0 40px |  |  |
| nav-link | transparent | #514C46 | 14px |  | 8px 14px |  |  |
| section-header | #EFEAE0 | #241F1A | 45px |  | 20px 0 |  |  |
| accent-strip | #2F4858 |  |  | 9999px | 4px |  |  |
| input-field | #FBF8F0 | #241F1A | 16px | 14px | 14px 20px |  |  |
| badge | #8A6A3F | #FFFFFF | 12px | 9999px | 4px 8px |  |  |
| tag | #FBF8F0 | #514C46 | 12px | 10px | 4px 8px |  |  |
| card-base | #FBF8F0 | #241F1A | 16px | 24px | 28px |  |  |
| card-feature | #EFEAE0 | #241F1A | 29px | 24px | 40px |  |  |
| hero-panel | #EFEAE0 | #241F1A | 72px | 20px | 80px 56px |  |  |
| footer | #0E0C0A | #EFEAE0 | 12px |  | 80px 40px |  |  |
| divider | #8B867F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFEAE0 | #241F1A |  | 20px | 56px |  |  |
| ex-gallery-card | #FBF8F0 | #241F1A |  | 24px | 28px |  |  |
| ex-editorial-spread | #EFEAE0 | #241F1A |  | 14px | 40px |  |  |
| ex-control-strip | #FBF8F0 | #241F1A |  | 9999px | 20px 28px |  |  |

## 必须

- 用 #8A6A3F 制造霓虹或金属焦点
- 让网格和天际线建立空间
- 保持底色与金属/霓虹的对比
- 用全大写和宽字距建立复古感
- 让发光只出现在关键状态
- 在移动端关闭透视装饰
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B867F 的 3:1 边界表达层级，再辅以 #FBF8F0 与 #EFEAE0 的轻微明度差

## 禁止

- 不要用写实金属锈迹
- 不要让霓虹铺满整个页面
- 不要用过多字体
- 不要让正文发光或降低可读性
- 不要用写实风景替代合成波符号
- 不要忽略移动端性能
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2F4858 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，关闭透视网格，标题 36–44px |
| Tablet | 640–1023px | 双栏舞台，网格简化 |
| Laptop | 1024–1439px | 完整透视舞台 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景延伸 |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 面板内边距 16–32px，章节 80–128px，留出“地平线”
- 最大宽度 1280–1600px
