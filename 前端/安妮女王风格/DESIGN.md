---
version: 1.0
name: 安妮女王风格-design-analysis
description: "安妮女王风格：浅色界面，画布 #EFE7D8，主色 #1F3D2B，正文色 #1B1915，标题字体 Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 16px。"

colors:
  primary: "#1F3D2B"
  secondary: "#6E2B2B"
  on-primary: "#FFFFFF"
  canvas: "#EFE7D8"
  surface: "#F9F4EB"
  hairline: "#8A847B"
  ink: "#1B1915"
  muted: "#4F4B45"
  faint: "#6C6860"
  black: "#0B0A08"

typography:
  display:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 76px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.14em
  heading:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 47px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.14em
  title:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 30px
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
  xs: 2px
  sm: 6px
  md: 10px
  lg: 16px
  xl: 24px
  card: 20px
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
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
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
    rounded: "{rounded.md}"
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
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.md}"
    padding: "24px 32px"
---

# 安妮女王风格 · 安妮女王风格-design-analysis

**定位**：混凝土/石材/玻璃色；严格模块与结构线；巨型标题与工程图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F3D2B | #1F3D2B 是结构材料色或信号色，#6E2B2B… |
| secondary | #6E2B2B | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 11.93:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE7D8 | #EFE7D8 是混凝土/纸色，#F9F4EB… |
| surface | #F9F4EB | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8A847B | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #1B1915 | #1B1915 是主文字，#4F4B45 是注释，#6C6860… |
| muted | #4F4B45 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #6C6860 | 占位、元数据与不可用状态；与 surface 对比度 5.06:1 |
| black | #0B0A08 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif、Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 400 | 1.05 | 0.14em | 首屏/封面标题 |
| heading | 47px | 500 | 1.12 | 0.14em | 章节标题 |
| title | 30px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 6px | 按钮 |
| md | 10px | 输入框 |
| lg | 16px | 面板 |
| xl | 24px | 大面板 |
| card | 20px | 标准卡片 |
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
| button-primary | #1F3D2B | #FFFFFF | 14px | 10px | 16px 32px |  |  |
| button-secondary | #F9F4EB | #1B1915 | 14px | 10px | 16px 32px |  |  |
| button-ghost | transparent | #1B1915 | 14px | 10px | 16px 32px |  |  |
| icon-button | #F9F4EB | #1B1915 |  | 10px |  |  |  |
| nav-bar | #EFE7D8 | #1B1915 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #4F4B45 | 14px |  | 10px 16px |  |  |
| section-header | #EFE7D8 | #1B1915 | 47px |  | 24px 0 |  |  |
| accent-strip | #6E2B2B |  |  | 10px | 4px |  |  |
| input-field | #F9F4EB | #1B1915 | 16px | 10px | 16px 24px |  |  |
| badge | #1F3D2B | #FFFFFF | 12px | 6px | 6px 10px |  |  |
| tag | #F9F4EB | #4F4B45 | 12px | 6px | 6px 10px |  |  |
| card-base | #F9F4EB | #1B1915 | 16px | 20px | 32px |  |  |
| card-feature | #EFE7D8 | #1B1915 | 30px | 20px | 48px |  |  |
| hero-panel | #EFE7D8 | #1B1915 | 76px | 16px | 96px 64px |  |  |
| footer | #0B0A08 | #EFE7D8 | 12px |  | 96px 48px |  |  |
| divider | #8A847B |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE7D8 | #1B1915 |  | 16px | 64px |  |  |
| ex-gallery-card | #F9F4EB | #1B1915 |  | 20px | 32px |  |  |
| ex-editorial-spread | #EFE7D8 | #1B1915 |  | 10px | 48px |  |  |
| ex-control-strip | #F9F4EB | #1B1915 |  | 10px | 24px 32px |  |  |

## 必须

- 用 #EFE7D8 的材料色建立尺度
- 保持结构线和模块精确
- 标题可以使用巨型无衬线
- 用等宽字体标注尺寸
- 让摄影和图纸承担细节
- 保持移动端可读性
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8A847B 的 3:1 边界表达层级，再辅以 #F9F4EB 与 #EFE7D8 的轻微明度差

## 禁止

- 不要用无意义的装饰曲线
- 不要给结构线加阴影
- 不要用过多颜色
- 不要让标题压过图像
- 不要忽略节点和材料信息
- 不要用卡通圆角破坏结构
- 不要把 10px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #6E2B2B 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，标题 40–52px，结构线简化 |
| Tablet | 640–1023px | 双栏模块，图像跨栏 |
| Laptop | 1024–1439px | 完整柱网与节点 |
| Desktop | ≥ 1440px | 内容锁定 1600px |

## 其他参数

- 正文 16–17px，行高 1.6–1.7
- 模块间距 16/24/32px，章节 80–128px
- 触摸目标 44px
