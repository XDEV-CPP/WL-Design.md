---
version: 1.0
name: 热抽象-design-analysis
description: "热抽象：浅色界面，画布 #EEE5DA，主色 #E04B3A，正文色 #201A16，标题字体 Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 0px。"

colors:
  primary: "#E04B3A"
  secondary: "#2F8F6F"
  on-primary: "#000000"
  canvas: "#EEE5DA"
  surface: "#FDF7EE"
  hairline: "#8A837B"
  ink: "#201A16"
  muted: "#504A44"
  faint: "#6E6660"
  black: "#0D0A09"

typography:
  display:
    fontFamily: "Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 80px
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: -0.05em
  heading:
    fontFamily: "Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 50px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.05em
  title:
    fontFamily: "Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  ui:
    fontFamily: "Inter, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Inter, Arial, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 0px
  sm: 0px
  md: 0px
  lg: 0px
  xl: 0px
  card: 0px
  full: 0px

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
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xs}"
    padding: "14px 28px"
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
    rounded: "{rounded.xs}"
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
    rounded: "{rounded.xs}"
    padding: "20px 28px"
---

# 热抽象 · 热抽象-design-analysis

**定位**：高饱和、强对比；粗体/压缩字体与夸张比例；不对称、倾斜、切割的构图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E04B3A | #E04B3A 是情绪最响的一声，#2F8F6F… |
| secondary | #2F8F6F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 5.24:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EEE5DA | #EEE5DA 是纸/画布色，#FDF7EE 是略亮的色块；#0D0A09… |
| surface | #FDF7EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.17:1 的视觉分层 |
| hairline | #8A837B | 分隔线、边框与结构线；与 surface 对比度 3.51:1，满足 3:1 非文本边界要求 |
| ink | #201A16 | #201A16 是深色文字，#504A44 用于次级信息；在深色块上反转。文字必须清晰，不能被笔触吞没 |
| muted | #504A44 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.01:1 |
| faint | #6E6660 | 占位、元数据与不可用状态；与 surface 对比度 5.28:1 |
| black | #0D0A09 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif、Inter, Arial, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 80px | 800 | 1.05 | -0.05em | 首屏/封面标题 |
| heading | 50px | 800 | 1.12 | -0.05em | 章节标题 |
| title | 32px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.6 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 0px | 小标签 |
| sm | 0px | 按钮 |
| md | 0px | 输入框 |
| lg | 0px | 卡片 |
| xl | 0px | 大面板 |
| card | 0px | 标准卡片 |
| full | 0px | 直角端点；该体系不使用任何圆角 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面色块 + 粗边界 | 背景、海报 |
| 1 | 硬边阴影（无模糊） | 卡片、浮层 |
| Floating | 偏移硬阴影 | 模态、重点元素 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E04B3A | #000000 | 14px | 0px | 14px 28px |  |  |
| button-secondary | #FDF7EE | #201A16 | 14px | 0px | 14px 28px |  |  |
| button-ghost | transparent | #201A16 | 14px | 0px | 14px 28px |  |  |
| icon-button | #FDF7EE | #201A16 |  | 0px |  |  |  |
| nav-bar | #EEE5DA | #201A16 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #504A44 | 14px |  | 8px 14px |  |  |
| section-header | #EEE5DA | #201A16 | 50px |  | 20px 0 |  |  |
| accent-strip | #2F8F6F |  |  | 0px | 4px |  |  |
| input-field | #FDF7EE | #201A16 | 17px | 0px | 14px 20px |  |  |
| badge | #E04B3A | #000000 | 12px | 0px | 4px 8px |  |  |
| tag | #FDF7EE | #504A44 | 12px | 0px | 4px 8px |  |  |
| card-base | #FDF7EE | #201A16 | 17px | 0px | 28px |  |  |
| card-feature | #EEE5DA | #201A16 | 32px | 0px | 40px |  |  |
| hero-panel | #EEE5DA | #201A16 | 80px | 0px | 80px 56px |  |  |
| footer | #0D0A09 | #EEE5DA | 12px |  | 80px 40px |  |  |
| divider | #8A837B |  |  |  | 1px |  |  |
| ex-hero-stage | #EEE5DA | #201A16 |  | 0px | 56px |  |  |
| ex-gallery-card | #FDF7EE | #201A16 |  | 0px | 28px |  |  |
| ex-editorial-spread | #EEE5DA | #201A16 |  | 0px | 40px |  |  |
| ex-control-strip | #FDF7EE | #201A16 |  | 0px | 20px 28px |  |  |

## 必须

- 用 #E04B3A 制造一个明确的情绪爆点
- 标题使用 80px 的粗体/压缩形态
- 用硬边阴影和粗边界代替柔和阴影
- 允许一处旋转或错位
- 保持正文可读
- 用色块建立层级
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8A837B 的 3:1 边界表达层级，再辅以 #FDF7EE 与 #EEE5DA 的轻微明度差

## 禁止

- 不要让每屏都有三个以上爆点
- 不要用柔和、低对比的阴影
- 不要让正文被色块吞没
- 不要用过多装饰字体
- 不要让旋转影响阅读
- 不要把所有元素都做得同样响
- 不要把 0px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2F8F6F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，旋转和重叠减少，标题 40–48px |
| Tablet | 640–1023px | 双栏错位，色块可以越界 |
| Laptop | 1024–1439px | 完整不对称构图 |
| Desktop | ≥ 1440px | 内容锁定 1440px |

## 其他参数

- 正文保持 16px 以上和 1.6 行高
- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 卡片内边距 24–40px，章节间距 64–96px
- 允许 12 栏网格被打破：元素越界、旋转 2–6°、重叠
