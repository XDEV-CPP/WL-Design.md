---
version: 1.0
name: 社会主义现实主义-design-analysis
description: "社会主义现实主义：浅色界面，画布 #EFE9DC，主色 #D12F26，正文色 #141414，标题字体 Archivo Black, Arial Black, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 10px。"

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
  sm: 6px
  md: 10px
  lg: 14px
  xl: 20px
  xxl: 28px
  xxxl: 40px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "6px 14px"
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
    padding: "0 20px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "4px 6px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "10px 0"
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
    padding: "6px 10px"
    minHeight: 44px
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
    padding: 14px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 20px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "40px 28px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "40px 20px"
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
    padding: 28px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 14px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 20px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
---

# 社会主义现实主义 · 社会主义现实主义-design-analysis

**定位**：中性、土质、低饱和的色彩；纪实图像与真实材质；清晰的表格、标签与注释

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #D12F26 | #D12F26 是赭石、铁锈或深绿，#111111… |
| secondary | #111111 | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 5.07:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE9DC | #EFE9DC 是纸/布/水泥色，#FAF6EE… |
| surface | #FAF6EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #89867F | 分隔线、边框与结构线；与 surface 对比度 3.37:1，满足 3:1 非文本边界要求 |
| ink | #141414 | #141414 是高对比正文，#4E4C49 是注释，#6C6964… |
| muted | #4E4C49 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #6C6964 | 占位、元数据与不可用状态；与 surface 对比度 5.07:1 |
| black | #080808 | 最深色，用于页脚、深色区块或焦墨式文字 |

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

间距阶梯：2px / 4px / 6px / 10px / 14px / 20px / 28px / 40px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 4px | 按钮、标签 |
| md | 6px | 输入框、表格容器 |
| lg | 10px | 卡片、图像框 |
| xl | 14px | 大型面板 |
| card | 12px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 无阴影，靠边界和底色 | 正文、表格 |
| 1 | 1px 边界 + 极浅阴影 | 卡片、浮层 |
| Floating | 中等扩散阴影 | 模态、悬浮工具 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #D12F26 | #FFFFFF | 14px | 4px | 6px 14px |  |  |
| button-secondary | #FAF6EE | #141414 | 14px | 4px | 6px 14px |  |  |
| button-ghost | transparent | #141414 | 14px | 4px | 6px 14px |  |  |
| icon-button | #FAF6EE | #141414 |  | 4px |  |  |  |
| nav-bar | #EFE9DC | #141414 | 14px |  | 0 20px |  |  |
| nav-link | transparent | #4E4C49 | 14px |  | 4px 6px |  |  |
| section-header | #EFE9DC | #141414 | 50px |  | 10px 0 |  |  |
| accent-strip | #111111 |  |  | 4px | 4px |  |  |
| input-field | #FAF6EE | #141414 | 17px | 6px | 6px 10px |  |  |
| badge | #D12F26 | #FFFFFF | 12px | 2px | 2px 4px |  |  |
| tag | #FAF6EE | #4E4C49 | 12px | 4px | 2px 4px |  |  |
| card-base | #FAF6EE | #141414 | 17px | 12px | 14px |  |  |
| card-feature | #EFE9DC | #141414 | 32px | 12px | 20px |  |  |
| hero-panel | #EFE9DC | #141414 | 80px | 10px | 40px 28px |  |  |
| footer | #080808 | #EFE9DC | 12px |  | 40px 20px |  |  |
| divider | #89867F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE9DC | #141414 |  | 10px | 28px |  |  |
| ex-gallery-card | #FAF6EE | #141414 |  | 12px | 14px |  |  |
| ex-editorial-spread | #EFE9DC | #141414 |  | 6px | 20px |  |  |
| ex-control-strip | #FAF6EE | #141414 |  | 4px | 10px 14px |  |  |

## 必须

- 用 #EFE9DC 与真实图像建立可信度
- 保持表格线和注释清晰
- 用 #D12F26 标记链接与关键数据
- 正文保持 1.7 行高
- 图像使用真实比例和自然光
- 让内容而不是装饰成为主角
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #89867F 的 3:1 边界表达层级，再辅以 #FAF6EE 与 #EFE9DC 的轻微明度差

## 禁止

- 不要用高饱和渐变或霓虹色
- 不要给数据表加过多圆角和阴影
- 不要用装饰性字体排正文
- 不要隐藏注释和来源
- 不要让卡片阴影压过图像
- 不要用过度滤镜美化现实
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #111111 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，表格横向滚动，标题降至 36–40px |
| Tablet | 640–1023px | 双栏卡片，表格保留最小宽度 |
| Laptop | 1024–1439px | 12 栏完整布局 |
| Desktop | ≥ 1440px | 内容锁定 1280px |

## 其他参数

- 正文 16–18px，行高 1.65–1.75
- 表格行高 40–48px，卡片内边距 24–32px，章节间距 64–80px
- 正文栏 680–760px，数据表可以全宽
