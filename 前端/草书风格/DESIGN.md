---
version: 1.0
name: 草书风格-design-analysis
description: "草书风格：浅色界面，画布 #EFEADE，主色 #1C1C1A，正文色 #1C1C1A，标题字体 Ma Shan Zheng, STKaiti, KaiTi, serif，卡片圆角 6px。"

colors:
  primary: "#1C1C1A"
  secondary: "#B03A2E"
  on-primary: "#FFFFFF"
  canvas: "#EFEADE"
  surface: "#FBF8F0"
  hairline: "#89867F"
  ink: "#1C1C1A"
  muted: "#4F4D49"
  faint: "#6C6A65"
  black: "#0B0B0A"

typography:
  display:
    fontFamily: "Ma Shan Zheng, STKaiti, KaiTi, serif"
    fontSize: 100px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.02em
  heading:
    fontFamily: "Ma Shan Zheng, STKaiti, KaiTi, serif"
    fontSize: 62px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.02em
  title:
    fontFamily: "Ma Shan Zheng, STKaiti, KaiTi, serif"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Serif SC, Songti SC, SimSun, serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Noto Serif SC, Songti SC, SimSun, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Noto Serif SC, Songti SC, SimSun, serif"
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
  xs: 12px
  sm: 20px
  md: 28px
  lg: 40px
  xl: 56px
  xxl: 80px
  xxxl: 112px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "20px 40px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 56px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "12px 20px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "28px 0"
    minHeight: 44px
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
    padding: "20px 28px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: "8px 12px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 40px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 56px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "112px 80px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "112px 56px"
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
    padding: 80px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 40px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 56px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: "28px 40px"
---

# 草书风格 · 草书风格-design-analysis

**定位**：文字作为主视觉；超大字标与极端字距；字体混排与字形裁切

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1C1C1A | #1C1C1A 是字形的强调色，#B03A2E… |
| secondary | #B03A2E | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 17.07:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFEADE | #EFEADE 是纸/屏幕底，#FBF8F0… |
| surface | #FBF8F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #89867F | 分隔线、边框与结构线；与 surface 对比度 3.42:1，满足 3:1 非文本边界要求 |
| ink | #1C1C1A | #1C1C1A 是主文字，#4F4D49 是注释，#6C6A65… |
| muted | #4F4D49 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.03:1 |
| faint | #6C6A65 | 占位、元数据与不可用状态；与 surface 对比度 5.09:1 |
| black | #0B0B0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Ma Shan Zheng, STKaiti, KaiTi, serif、Noto Serif SC, Songti SC, SimSun, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 100px | 400 | 1.05 | 0.02em | 首屏/封面标题 |
| heading | 62px | 500 | 1.12 | 0.02em | 章节标题 |
| title | 40px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 18px | 400 | 1.8 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 12px / 20px / 28px / 40px / 56px / 80px / 112px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 2px | 按钮 |
| md | 4px | 输入框 |
| lg | 6px | 字块 |
| xl | 8px | 大面板 |
| card | 6px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 文字、背景 |
| 1 | 无阴影，靠字重和色块 | 字块、浮层 |
| Floating | 硬边偏移阴影 | 模态、重点字块 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1C1C1A | #FFFFFF | 14px | 0px | 20px 40px |  |  |
| button-secondary | #FBF8F0 | #1C1C1A | 14px | 0px | 20px 40px |  |  |
| button-ghost | transparent | #1C1C1A | 14px | 0px | 20px 40px |  |  |
| icon-button | #FBF8F0 | #1C1C1A |  | 0px |  |  |  |
| nav-bar | #EFEADE | #1C1C1A | 14px |  | 0 56px |  |  |
| nav-link | transparent | #4F4D49 | 14px |  | 12px 20px |  |  |
| section-header | #EFEADE | #1C1C1A | 62px |  | 28px 0 |  |  |
| accent-strip | #B03A2E |  |  | 0px | 4px |  |  |
| input-field | #FBF8F0 | #1C1C1A | 18px | 4px | 20px 28px |  |  |
| badge | #1C1C1A | #FFFFFF | 12px | 0px | 8px 12px |  |  |
| tag | #FBF8F0 | #4F4D49 | 12px | 2px | 8px 12px |  |  |
| card-base | #FBF8F0 | #1C1C1A | 18px | 6px | 40px |  |  |
| card-feature | #EFEADE | #1C1C1A | 40px | 6px | 56px |  |  |
| hero-panel | #EFEADE | #1C1C1A | 100px | 6px | 112px 80px |  |  |
| footer | #0B0B0A | #EFEADE | 12px |  | 112px 56px |  |  |
| divider | #89867F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFEADE | #1C1C1A |  | 6px | 80px |  |  |
| ex-gallery-card | #FBF8F0 | #1C1C1A |  | 6px | 40px |  |  |
| ex-editorial-spread | #EFEADE | #1C1C1A |  | 4px | 56px |  |  |
| ex-control-strip | #FBF8F0 | #1C1C1A |  | 0px | 28px 40px |  |  |

## 必须

- 让文字成为主视觉
- 用字距和字重建立层级
- 保持基线网格
- 限制色彩，突出字形
- 为正文保留可读性
- 用编号和标点建立节奏
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #89867F 的 3:1 边界表达层级，再辅以 #FBF8F0 与 #EFEADE 的轻微明度差

## 禁止

- 不要让所有文字都超大
- 不要用过多字体家族
- 不要用低对比灰字排正文
- 不要让字距破坏可读性
- 不要用阴影替代字形对比
- 不要忽略移动端换行
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B03A2E 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题 44–56px，字距收紧 |
| Tablet | 640–1023px | 双栏，标题跨栏 |
| Laptop | 1024–1439px | 完整基线网格 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 正文保持 15–17px 和 1.6 行高
- 以基线网格为核心：行高 24/32px，栏间距 24–32px，章节 64–112px
