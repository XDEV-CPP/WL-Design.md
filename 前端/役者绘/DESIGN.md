---
version: 1.0
name: 役者绘-design-analysis
description: "役者绘：浅色界面，画布 #F1E6D0，主色 #1F3A63，正文色 #1B1A18，标题字体 Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif，卡片圆角 10px。"

colors:
  primary: "#1F3A63"
  secondary: "#C74A32"
  on-primary: "#FFFFFF"
  canvas: "#F1E6D0"
  surface: "#FBF3E5"
  hairline: "#8A8478"
  ink: "#1B1A18"
  muted: "#4F4B44"
  faint: "#6C675E"
  black: "#0B0A0A"

typography:
  display:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0.04em
  heading:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.04em
  title:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif"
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
    textColor: "{colors.canvas}"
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

# 役者绘 · 役者绘-design-analysis

**定位**：宣纸/绢本底色；墨分五色的灰阶层级；朱砂、石青、石绿等矿物点缀

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F3A63 | #1F3A63 是墨色，承担正文与骨架；#C74A32… |
| secondary | #C74A32 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 11.39:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1E6D0 | #F1E6D0 是宣纸/绢本底色，#FBF3E5… |
| surface | #FBF3E5 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8A8478 | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #1B1A18 | #1B1A18 是浓墨正文，#4F4B44 是淡墨注释，#6C675E… |
| muted | #4F4B44 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1 |
| faint | #6C675E | 占位、元数据与不可用状态；与 surface 对比度 5.10:1 |
| black | #0B0A0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Noto Sans JP, Hiragino Sans, Noto Serif SC, Songti SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 64px | 600 | 1.1 | 0.04em | 首屏/封面标题 |
| heading | 40px | 700 | 1.12 | 0.04em | 章节标题 |
| title | 26px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.8 | 0.01em | 正文段落 |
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
| md | 6px | 输入框 |
| lg | 10px | 册页、卡片 |
| xl | 14px | 大面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面，靠墨色层次 | 正文、背景 |
| 1 | 极淡的纸面阴影 | 册页、浮层 |
| Floating | 柔和的装裱阴影 | 模态、卷轴展开 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1F3A63 | #FFFFFF | 14px | 4px | 8px 16px |  |  |
| button-secondary | #FBF3E5 | #1B1A18 | 14px | 4px | 8px 16px |  |  |
| button-ghost | transparent | #1B1A18 | 14px | 4px | 8px 16px |  |  |
| icon-button | #FBF3E5 | #1B1A18 |  | 4px |  |  |  |
| nav-bar | #F1E6D0 | #1B1A18 | 14px |  | 0 24px |  |  |
| nav-link | transparent | #4F4B44 | 14px |  | 4px 8px |  |  |
| section-header | #F1E6D0 | #1B1A18 | 40px |  | 12px 0 |  |  |
| accent-strip | #C74A32 |  |  | 4px | 4px |  |  |
| input-field | #FBF3E5 | #1B1A18 | 17px | 6px | 8px 12px |  |  |
| badge | #1F3A63 | #FFFFFF | 12px | 2px | 2px 4px |  |  |
| tag | #FBF3E5 | #4F4B44 | 12px | 4px | 2px 4px |  |  |
| card-base | #FBF3E5 | #1B1A18 | 17px | 12px | 16px |  |  |
| card-feature | #F1E6D0 | #1B1A18 | 26px | 12px | 24px |  |  |
| hero-panel | #F1E6D0 | #1B1A18 | 64px | 10px | 48px 32px |  |  |
| footer | #0B0A0A | #F1E6D0 | 12px |  | 48px 24px |  |  |
| divider | #8A8478 |  |  |  | 1px |  |  |
| ex-hero-stage | #F1E6D0 | #1B1A18 |  | 10px | 32px |  |  |
| ex-gallery-card | #FBF3E5 | #1B1A18 |  | 12px | 16px |  |  |
| ex-editorial-spread | #F1E6D0 | #1B1A18 |  | 6px | 24px |  |  |
| ex-control-strip | #FBF3E5 | #1B1A18 |  | 4px | 12px 16px |  |  |

## 必须

- 用 #F1E6D0 的纸色建立温度
- 用墨色浓淡建立层级
- 标题保留书法性或题款感
- 朱砂只用于一处点睛
- 让留白占画面的一半
- 使用细界格和印章建立秩序
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8A8478 的 3:1 边界表达层级，再辅以 #FBF3E5 与 #F1E6D0 的轻微明度差

## 禁止

- 不要用高饱和霓虹色
- 不要让正文使用书法字体
- 不要填满画面
- 不要在每张卡片上盖印章
- 不要用现代硬阴影破坏纸感
- 不要把水墨做成灰色渐变背景
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C74A32 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，竖排改为横排，标题降至 40px |
| Tablet | 640–1023px | 图像与题款上下错落 |
| Laptop | 1024–1439px | 卷轴式横向布局 |
| Desktop | ≥ 1440px | 内容锁定 1200px，两侧留白如装裱 |

## 其他参数

- 间距像画卷：段落 24–32px，章节 80–128px
- 以纵向立轴或横向卷轴为骨架，最大宽度 1080–1280px
- 触摸目标 44px
