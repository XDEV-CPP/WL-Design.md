---
version: 1.0
name: 铅笔画风格-design-analysis
description: "铅笔画风格：浅色界面，画布 #F0EEE9，主色 #1F1F1F，正文色 #1F1F1F，标题字体 Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#1F1F1F"
  secondary: "#8A8A8A"
  on-primary: "#FFFFFF"
  canvas: "#F0EEE9"
  surface: "#FFFFFF"
  hairline: "#8B8987"
  ink: "#1F1F1F"
  muted: "#504F4E"
  faint: "#6D6C6B"
  black: "#0C0C0C"

typography:
  display:
    fontFamily: "Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  heading:
    fontFamily: "Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 40px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.02em
  title:
    fontFamily: "Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 26px
    fontWeight: 800
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.75
    letterSpacing: 0.01em
  ui:
    fontFamily: "Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif"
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

# 铅笔画风格 · 铅笔画风格-design-analysis

**定位**：中性、土质、低饱和的色彩；纪实图像与真实材质；清晰的表格、标签与注释

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F1F1F | #1F1F1F 是赭石、铁锈或深绿，#8A8A8A… |
| secondary | #8A8A8A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 16.48:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F0EEE9 | #F0EEE9 是纸/布/水泥色，#FFFFFF… |
| surface | #FFFFFF | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.16:1 的视觉分层 |
| hairline | #8B8987 | 分隔线、边框与结构线；与 surface 对比度 3.48:1，满足 3:1 非文本边界要求 |
| ink | #1F1F1F | #1F1F1F 是高对比正文，#504F4E 是注释，#6D6C6B… |
| muted | #504F4E | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #6D6C6B | 占位、元数据与不可用状态；与 surface 对比度 5.24:1 |
| black | #0C0C0C | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Libre Baskerville, Georgia, Noto Serif SC, Songti SC, serif、Inter, system-ui, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 64px | 700 | 1.1 | -0.02em | 首屏/封面标题 |
| heading | 40px | 800 | 1.12 | -0.02em | 章节标题 |
| title | 26px | 800 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.75 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮、标签 |
| md | 12px | 输入框、表格容器 |
| lg | 16px | 卡片、图像框 |
| xl | 24px | 大型面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形图标按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠边界和底色 | 正文、表格 |
| 1 | 1px 边界 + 极浅阴影 | 卡片、浮层 |
| Floating | 中等扩散阴影 | 模态、悬浮工具 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1F1F1F | #FFFFFF | 14px | 9999px | 14px 28px |  |  |
| button-secondary | #FFFFFF | #1F1F1F | 14px | 9999px | 14px 28px |  |  |
| button-ghost | transparent | #1F1F1F | 14px | 9999px | 14px 28px |  |  |
| icon-button | #FFFFFF | #1F1F1F |  | 9999px |  |  |  |
| nav-bar | #F0EEE9 | #1F1F1F | 14px |  | 0 40px |  |  |
| nav-link | transparent | #504F4E | 14px |  | 8px 14px |  |  |
| section-header | #F0EEE9 | #1F1F1F | 40px |  | 20px 0 |  |  |
| accent-strip | #8A8A8A |  |  | 9999px | 4px |  |  |
| input-field | #FFFFFF | #1F1F1F | 17px | 12px | 14px 20px |  |  |
| badge | #1F1F1F | #FFFFFF | 12px | 9999px | 4px 8px |  |  |
| tag | #FFFFFF | #504F4E | 12px | 8px | 4px 8px |  |  |
| card-base | #FFFFFF | #1F1F1F | 17px | 18px | 28px |  |  |
| card-feature | #F0EEE9 | #1F1F1F | 26px | 18px | 40px |  |  |
| hero-panel | #F0EEE9 | #1F1F1F | 64px | 16px | 80px 56px |  |  |
| footer | #0C0C0C | #F0EEE9 | 12px |  | 80px 40px |  |  |
| divider | #8B8987 |  |  |  | 1px |  |  |
| ex-hero-stage | #F0EEE9 | #1F1F1F |  | 16px | 56px |  |  |
| ex-gallery-card | #FFFFFF | #1F1F1F |  | 18px | 28px |  |  |
| ex-editorial-spread | #F0EEE9 | #1F1F1F |  | 12px | 40px |  |  |
| ex-control-strip | #FFFFFF | #1F1F1F |  | 9999px | 20px 28px |  |  |

## 必须

- 用 #F0EEE9 与真实图像建立可信度
- 保持表格线和注释清晰
- 用 #1F1F1F 标记链接与关键数据
- 正文保持 1.7 行高
- 图像使用真实比例和自然光
- 让内容而不是装饰成为主角
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8B8987 的 3:1 边界表达层级，再辅以 #FFFFFF 与 #F0EEE9 的轻微明度差

## 禁止

- 不要用高饱和渐变或霓虹色
- 不要给数据表加过多圆角和阴影
- 不要用装饰性字体排正文
- 不要隐藏注释和来源
- 不要让卡片阴影压过图像
- 不要用过度滤镜美化现实
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #8A8A8A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，表格横向滚动，标题降至 36–40px |
| Tablet | 640–1023px | 双栏卡片，表格保留最小宽度 |
| Laptop | 1024–1439px | 12 栏完整布局 |
| Desktop | ≥ 1440px | 内容锁定 1280px |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 表格行高 40–48px，卡片内边距 24–32px，章节间距 64–80px
- 正文栏 680–760px，数据表可以全宽
