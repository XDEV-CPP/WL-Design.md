---
version: 1.0
name: 魔幻现实主义-design-analysis
description: "魔幻现实主义：浅色界面，画布 #E9DFC9，主色 #A63A2A，正文色 #241C14，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#A63A2A"
  secondary: "#2F5D4A"
  on-primary: "#FFFFFF"
  canvas: "#E9DFC9"
  surface: "#F5ECDB"
  hairline: "#887E6F"
  ink: "#241C14"
  muted: "#4E463B"
  faint: "#6B6255"
  black: "#0E0B08"

typography:
  display:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 76px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 47px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.72
    letterSpacing: 0.01em
  ui:
    fontFamily: "Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif"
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
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "14px 28px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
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

# 魔幻现实主义 · 魔幻现实主义-design-analysis

**定位**：观念优先于形式；挪用、拼贴、反讽；文字作为图像

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #A63A2A | #A63A2A 可以是一个“被挪用的品牌色”，#2F5D4A… |
| secondary | #2F5D4A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 6.44:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #E9DFC9 | #E9DFC9 是纸/屏幕底，#F5ECDB… |
| surface | #F5ECDB | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #887E6F | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #241C14 | #241C14 是正文与标语，#4E463B 是注释；文字经常被放大、裁切或重复，成为图像本身 |
| muted | #4E463B | 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1 |
| faint | #6B6255 | 占位、元数据与不可用状态；与 surface 对比度 5.11:1 |
| black | #0E0B08 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Fraunces, Georgia, Noto Serif SC, Songti SC, serif、Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 47px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 30px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.72 | 0.01em | 正文段落 |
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
| lg | 16px | 卡片 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 背景、文字 |
| 1 | 硬边阴影或扫描线 | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #A63A2A | #FFFFFF | 14px | 9999px | 14px 28px |  |  |
| button-secondary | #F5ECDB | #241C14 | 14px | 9999px | 14px 28px |  |  |
| button-ghost | transparent | #241C14 | 14px | 9999px | 14px 28px |  |  |
| icon-button | #F5ECDB | #241C14 |  | 9999px |  |  |  |
| nav-bar | #E9DFC9 | #241C14 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #4E463B | 14px |  | 8px 14px |  |  |
| section-header | #E9DFC9 | #241C14 | 47px |  | 20px 0 |  |  |
| accent-strip | #2F5D4A |  |  | 9999px | 4px |  |  |
| input-field | #F5ECDB | #241C14 | 17px | 12px | 14px 20px |  |  |
| badge | #A63A2A | #FFFFFF | 12px | 9999px | 4px 8px |  |  |
| tag | #F5ECDB | #4E463B | 12px | 8px | 4px 8px |  |  |
| card-base | #F5ECDB | #241C14 | 17px | 18px | 28px |  |  |
| card-feature | #E9DFC9 | #241C14 | 30px | 18px | 40px |  |  |
| hero-panel | #E9DFC9 | #241C14 | 76px | 16px | 80px 56px |  |  |
| footer | #0E0B08 | #E9DFC9 | 12px |  | 80px 40px |  |  |
| divider | #887E6F |  |  |  | 1px |  |  |
| ex-hero-stage | #E9DFC9 | #241C14 |  | 16px | 56px |  |  |
| ex-gallery-card | #F5ECDB | #241C14 |  | 18px | 28px |  |  |
| ex-editorial-spread | #E9DFC9 | #241C14 |  | 12px | 40px |  |  |
| ex-control-strip | #F5ECDB | #241C14 |  | 9999px | 20px 28px |  |  |

## 必须

- 用 #A63A2A 制造一个有意图的冲突
- 把文字当作图像来处理
- 用等宽字体标注元信息
- 允许一处刻意的错位或裁切
- 保持正文的底线可读性
- 让留白或密度成为论点
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #887E6F 的 3:1 边界表达层级，再辅以 #F5ECDB 与 #E9DFC9 的轻微明度差

## 禁止

- 不要为了“酷”而失去信息层级
- 不要用无意义的装饰性渐变
- 不要让所有元素都错位
- 不要用过多字体家族
- 不要隐藏来源和注释
- 不要用柔和的糖果色削弱锋芒
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2F5D4A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，裁切和重叠减少，标语保持大号 |
| Tablet | 640–1023px | 双栏错位，图像与文字互相侵入 |
| Laptop | 1024–1439px | 完整反网格构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，背景继续延伸 |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 间距可以是断奏式的：0、4、16、48px 交替； 卡片内边距 16–32px
