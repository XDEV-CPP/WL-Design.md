---
version: 1.0
name: 德国文艺复兴-design-analysis
description: "德国文艺复兴：浅色界面，画布 #F1E7D4，主色 #B5532F，正文色 #241E18，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 10px。"

colors:
  primary: "#B5532F"
  secondary: "#2C4F7C"
  on-primary: "#FFFFFF"
  canvas: "#F1E7D4"
  surface: "#FAF5E9"
  hairline: "#8D8478"
  ink: "#241E18"
  muted: "#524B42"
  faint: "#6F675D"
  black: "#0E0C0A"

typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 76px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 47px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif"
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
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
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
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "20px 0"
    minHeight: 44px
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
    padding: "14px 20px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.sm}"
    padding: "20px 28px"
---

# 德国文艺复兴 · 德国文艺复兴-design-analysis

**定位**：轴线对称与可读的比例系统；纸色/石色大底配深墨文字；衬线标题，字距略开

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #B5532F | 主色 #B5532F 承担铭文、按钮与重点标记；辅色 #2C4F7C… |
| secondary | #2C4F7C | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 4.95:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F1E7D4 | #F1E7D4 是纸/石质感的页面底色，#FAF5E9… |
| surface | #FAF5E9 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8D8478 | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #241E18 | #241E18 是主体文字，#524B42 承担注释与次级信息，#6F675D… |
| muted | #524B42 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1 |
| faint | #6F675D | 占位、元数据与不可用状态；与 surface 对比度 5.11:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif、Source Serif 4, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 47px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 30px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 18px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签、输入框内元素 |
| sm | 4px | 次级按钮、标签 |
| md | 6px | 输入框、紧凑卡片 |
| lg | 10px | 内容卡片、图像框 |
| xl | 14px | 大型面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，仅用 `#8D8478` 分隔 | 页面、长文、页脚 |
| 1 | 1px 细线 + 极浅暖灰阴影 | 卡片、浮层、下拉 |
| Floating | 较大扩散的柔和阴影 | 模态、悬浮工具条 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #B5532F | #FFFFFF | 14px | 4px | 14px 28px |  |  |
| button-secondary | #FAF5E9 | #241E18 | 14px | 4px | 14px 28px |  |  |
| button-ghost | transparent | #241E18 | 14px | 4px | 14px 28px |  |  |
| icon-button | #FAF5E9 | #241E18 |  | 4px |  |  |  |
| nav-bar | #F1E7D4 | #241E18 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #524B42 | 14px |  | 8px 14px |  |  |
| section-header | #F1E7D4 | #241E18 | 47px |  | 20px 0 |  |  |
| accent-strip | #2C4F7C |  |  | 4px | 4px |  |  |
| input-field | #FAF5E9 | #241E18 | 18px | 6px | 14px 20px |  |  |
| badge | #B5532F | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #FAF5E9 | #524B42 | 12px | 4px | 4px 8px |  |  |
| card-base | #FAF5E9 | #241E18 | 18px | 12px | 28px |  |  |
| card-feature | #F1E7D4 | #241E18 | 30px | 12px | 40px |  |  |
| hero-panel | #F1E7D4 | #241E18 | 76px | 10px | 80px 56px |  |  |
| footer | #0E0C0A | #F1E7D4 | 12px |  | 80px 40px |  |  |
| divider | #8D8478 |  |  |  | 1px |  |  |
| ex-hero-stage | #F1E7D4 | #241E18 |  | 10px | 56px |  |  |
| ex-gallery-card | #FAF5E9 | #241E18 |  | 12px | 28px |  |  |
| ex-editorial-spread | #F1E7D4 | #241E18 |  | 6px | 40px |  |  |
| ex-control-strip | #FAF5E9 | #241E18 |  | 4px | 20px 28px |  |  |

## 必须

- 用 #F1E7D4 的大面积留白建立秩序
- 标题使用 76px 或 47px，并保留衬线笔锋
- 用 #8D8478 画结构线，不用重阴影
- 强调色只出现在一个层级：主按钮、关键数字或一条铭文线
- 图像使用经典比例与低对比光线
- 保持 12 栏网格与统一的间距刻度
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8D8478 的 3:1 边界表达层级，再辅以 #FAF5E9 与 #F1E7D4 的轻微明度差

## 禁止

- 不要用高饱和霓虹色或大面积渐变
- 不要给每张卡片都加阴影；边界优先于阴影
- 不要用过粗的无衬线标题破坏比例
- 不要让强调色出现在三个以上位置
- 不要压缩正文行高到 1.5 以下
- 不要用圆润的卡通圆角覆盖古典结构
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2C4F7C 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，标题降至 40–48px，边距 20px |
| Tablet | 640–1023px | 两栏辅助网格，图像与正文上下堆叠 |
| Laptop | 1024–1439px | 12 栏完整网格，侧栏出现 |
| Desktop | ≥ 1440px | 内容锁定 1280px，外侧留白吸收剩余宽度 |

## 其他参数

- 标题字距略开（0.01–0.03em），避免现代无衬线的紧缩感
- 结构间距按本风格的 token 刻度取用，卡片内边距落在 24–32px，章节之间使用 64–96px 的呼吸
- 正文栏控制在 680–760px，图像与注释可以使用更宽的侧栏
- 导航在 834px 以下收为菜单按钮
