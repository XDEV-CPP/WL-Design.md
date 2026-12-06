---
version: 1.0
name: 洋风画-design-analysis
description: "洋风画：浅色界面，画布 #F1E9D8，主色 #8A6A3F，正文色 #241F1A，标题字体 Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#8A6A3F"
  secondary: "#4F5D63"
  on-primary: "#FFFFFF"
  canvas: "#F1E9D8"
  surface: "#FBF6EB"
  hairline: "#8C857A"
  ink: "#241F1A"
  muted: "#524C45"
  faint: "#6F695F"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.1em
  heading:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 45px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.1em
  title:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 29px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.8
    letterSpacing: 0.01em
  ui:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif"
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

# 洋风画 · 洋风画-design-analysis

**定位**：宣纸/绢本底色；墨分五色的灰阶层级；朱砂、石青、石绿等矿物点缀

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8A6A3F | #8A6A3F 是墨色，承担正文与骨架；#4F5D63… |
| secondary | #4F5D63 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 4.98:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1E9D8 | #F1E9D8 是宣纸/绢本底色，#FBF6EB… |
| surface | #FBF6EB | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8C857A | 分隔线、边框与结构线；与 surface 对比度 3.39:1，满足 3:1 非文本边界要求 |
| ink | #241F1A | #241F1A 是浓墨正文，#524C45 是淡墨注释，#6F695F… |
| muted | #524C45 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1 |
| faint | #6F695F | 占位、元数据与不可用状态；与 surface 对比度 5.05:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Noto Serif JP, Yu Mincho, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 72px | 500 | 1.05 | 0.1em | 首屏/封面标题 |
| heading | 45px | 600 | 1.12 | 0.1em | 章节标题 |
| title | 29px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.8 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 册页、卡片 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形印章按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面，靠墨色层次 | 正文、背景 |
| 1 | 极淡的纸面阴影 | 册页、浮层 |
| Floating | 柔和的装裱阴影 | 模态、卷轴展开 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8A6A3F | #FFFFFF | 14px | 9999px | 14px 28px |  |  |
| button-secondary | #FBF6EB | #241F1A | 14px | 9999px | 14px 28px |  |  |
| button-ghost | transparent | #241F1A | 14px | 9999px | 14px 28px |  |  |
| icon-button | #FBF6EB | #241F1A |  | 9999px |  |  |  |
| nav-bar | #F1E9D8 | #241F1A | 14px |  | 0 40px |  |  |
| nav-link | transparent | #524C45 | 14px |  | 8px 14px |  |  |
| section-header | #F1E9D8 | #241F1A | 45px |  | 20px 0 |  |  |
| accent-strip | #4F5D63 |  |  | 9999px | 4px |  |  |
| input-field | #FBF6EB | #241F1A | 17px | 12px | 14px 20px |  |  |
| badge | #8A6A3F | #FFFFFF | 12px | 9999px | 4px 8px |  |  |
| tag | #FBF6EB | #524C45 | 12px | 8px | 4px 8px |  |  |
| card-base | #FBF6EB | #241F1A | 17px | 18px | 28px |  |  |
| card-feature | #F1E9D8 | #241F1A | 29px | 18px | 40px |  |  |
| hero-panel | #F1E9D8 | #241F1A | 72px | 16px | 80px 56px |  |  |
| footer | #0E0C0A | #F1E9D8 | 12px |  | 80px 40px |  |  |
| divider | #8C857A |  |  |  | 1px |  |  |
| ex-hero-stage | #F1E9D8 | #241F1A |  | 16px | 56px |  |  |
| ex-gallery-card | #FBF6EB | #241F1A |  | 18px | 28px |  |  |
| ex-editorial-spread | #F1E9D8 | #241F1A |  | 12px | 40px |  |  |
| ex-control-strip | #FBF6EB | #241F1A |  | 9999px | 20px 28px |  |  |

## 必须

- 用 #F1E9D8 的纸色建立温度
- 用墨色浓淡建立层级
- 标题保留书法性或题款感
- 朱砂只用于一处点睛
- 让留白占画面的一半
- 使用细界格和印章建立秩序
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8C857A 的 3:1 边界表达层级，再辅以 #FBF6EB 与 #F1E9D8 的轻微明度差

## 禁止

- 不要用高饱和霓虹色
- 不要让正文使用书法字体
- 不要填满画面
- 不要在每张卡片上盖印章
- 不要用现代硬阴影破坏纸感
- 不要把水墨做成灰色渐变背景
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #4F5D63 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，竖排改为横排，标题降至 40px |
| Tablet | 640–1023px | 图像与题款上下错落 |
| Laptop | 1024–1439px | 卷轴式横向布局 |
| Desktop | ≥ 1440px | 内容锁定 1200px，两侧留白如装裱 |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 间距像画卷：段落 24–32px，章节 80–128px
- 以纵向立轴或横向卷轴为骨架，最大宽度 1080–1280px
- 触摸目标 44px
