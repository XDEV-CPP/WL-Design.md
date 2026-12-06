---
version: 1.0
name: 未来主义建筑-design-analysis
description: "未来主义建筑：浅色界面，画布 #EFE9DC，主色 #D12F26，正文色 #141414，标题字体 Oswald, Arial Narrow, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 6px。"

colors:
  primary: "#D12F26"
  secondary: "#111111"
  on-primary: "#FFFFFF"
  canvas: "#EFE9DC"
  surface: "#FAF6EE"
  hairline: "#89867F"
  ink: "#141414"
  muted: "#4E4C49"
  faint: "#6C6964"
  black: "#080808"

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
  sm: 2px
  md: 4px
  lg: 6px
  xl: 8px
  card: 6px
  full: 9999px

spacing:
  xxs: 8px
  xs: 16px
  sm: 24px
  md: 32px
  lg: 48px
  xl: 72px
  xxl: 96px
  xxxl: 128px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "24px 48px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "24px 48px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "24px 48px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    size: 48px
    minHeight: 48px
    minWidth: 48px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 72px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "16px 24px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "32px 0"
    minHeight: 48px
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
    padding: "24px 32px"
    minHeight: 48px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "8px 16px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 48px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 72px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "128px 96px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "128px 72px"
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
    padding: 96px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 48px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 72px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "32px 48px"
---

# 未来主义建筑 · 未来主义建筑-design-analysis

**定位**：混凝土/石材/玻璃色；严格模块与结构线；巨型标题与工程图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #D12F26 | #D12F26 是结构材料色或信号色，#111111… |
| secondary | #111111 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.07:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE9DC | #EFE9DC 是混凝土/纸色，#FAF6EE… |
| surface | #FAF6EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #89867F | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #141414 | #141414 是主文字，#4E4C49 是注释，#6C6964… |
| muted | #4E4C49 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #6C6964 | 占位、元数据与不可用状态；与 surface 对比度 5.07:1 |
| black | #080808 | 最深色，用于页脚、深色区块或焦墨式文字 |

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

间距阶梯：8px / 16px / 24px / 32px / 48px / 72px / 96px / 128px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 2px | 按钮 |
| md | 4px | 输入框 |
| lg | 6px | 面板 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 结构线 | 图纸、背景 |
| 1 | 浅阴影 + 材料边 | 面板、卡片 |
| Floating | 深阴影 + 玻璃模糊 | 模态、悬浮面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #D12F26 | #FFFFFF | 14px | 0px | 24px 48px |  |  |
| button-secondary | #FAF6EE | #141414 | 14px | 0px | 24px 48px |  |  |
| button-ghost | transparent | #141414 | 14px | 0px | 24px 48px |  |  |
| icon-button | #FAF6EE | #141414 |  | 0px |  |  |  |
| nav-bar | #EFE9DC | #141414 | 14px |  | 0 72px |  |  |
| nav-link | transparent | #4E4C49 | 14px |  | 16px 24px |  |  |
| section-header | #EFE9DC | #141414 | 52px |  | 32px 0 |  |  |
| accent-strip | #111111 |  |  | 0px | 4px |  |  |
| input-field | #FAF6EE | #141414 | 17px | 4px | 24px 32px |  |  |
| badge | #D12F26 | #FFFFFF | 12px | 0px | 8px 16px |  |  |
| tag | #FAF6EE | #4E4C49 | 12px | 2px | 8px 16px |  |  |
| card-base | #FAF6EE | #141414 | 17px | 6px | 48px |  |  |
| card-feature | #EFE9DC | #141414 | 34px | 6px | 72px |  |  |
| hero-panel | #EFE9DC | #141414 | 84px | 6px | 128px 96px |  |  |
| footer | #080808 | #EFE9DC | 12px |  | 128px 72px |  |  |
| divider | #89867F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE9DC | #141414 |  | 6px | 96px |  |  |
| ex-gallery-card | #FAF6EE | #141414 |  | 6px | 48px |  |  |
| ex-editorial-spread | #EFE9DC | #141414 |  | 4px | 72px |  |  |
| ex-control-strip | #FAF6EE | #141414 |  | 0px | 32px 48px |  |  |

## 必须

- 用 #EFE9DC 的材料色建立尺度
- 保持结构线和模块精确
- 标题可以使用巨型无衬线
- 用等宽字体标注尺寸
- 让摄影和图纸承担细节
- 保持移动端可读性
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #89867F 的 3:1 边界表达层级，再辅以 #FAF6EE 与 #EFE9DC 的轻微明度差

## 禁止

- 不要用无意义的装饰曲线
- 不要给结构线加阴影
- 不要用过多颜色
- 不要让标题压过图像
- 不要忽略节点和材料信息
- 不要用卡通圆角破坏结构
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #111111 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，标题 40–52px，结构线简化 |
| Tablet | 640–1023px | 双栏模块，图像跨栏 |
| Laptop | 1024–1439px | 完整柱网与节点 |
| Desktop | ≥ 1440px | 内容锁定 1600px |

## 其他参数

- 触摸目标 44px
