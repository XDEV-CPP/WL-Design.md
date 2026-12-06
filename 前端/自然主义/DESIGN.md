---
version: 1.0
name: 自然主义-design-analysis
description: "自然主义：浅色界面，画布 #EFECDF，主色 #3F6B4F，正文色 #1F2A22，标题字体 Cormorant Garamond, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#3F6B4F"
  secondary: "#B08D3F"
  on-primary: "#FFFFFF"
  canvas: "#EFECDF"
  surface: "#FBF9EE"
  hairline: "#85897F"
  ink: "#1F2A22"
  muted: "#485048"
  faint: "#666D63"
  black: "#0C110E"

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
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  xxxl: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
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
    padding: "0 32px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 12px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "16px 0"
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
    padding: "12px 16px"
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
    padding: 24px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 32px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "64px 48px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "64px 32px"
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
    padding: 48px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 24px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 32px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
    padding: "16px 24px"
---

# 自然主义 · 自然主义-design-analysis

**定位**：中性、土质、低饱和的色彩；纪实图像与真实材质；清晰的表格、标签与注释

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #3F6B4F | #3F6B4F 是赭石、铁锈或深绿，#B08D3F… |
| secondary | #B08D3F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 6.13:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFECDF | #EFECDF 是纸/布/水泥色，#FBF9EE… |
| surface | #FBF9EE | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #85897F | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #1F2A22 | #1F2A22 是高对比正文，#485048 是注释，#666D63… |
| muted | #485048 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.05:1 |
| faint | #666D63 | 占位、元数据与不可用状态；与 surface 对比度 5.06:1 |
| black | #0C110E | 最深色，用于页脚、深色区块或焦墨式文字 |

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

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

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
| button-primary | #3F6B4F | #FFFFFF | 14px | 9999px | 12px 24px |  |  |
| button-secondary | #FBF9EE | #1F2A22 | 14px | 9999px | 12px 24px |  |  |
| button-ghost | transparent | #1F2A22 | 14px | 9999px | 12px 24px |  |  |
| icon-button | #FBF9EE | #1F2A22 |  | 9999px |  |  |  |
| nav-bar | #EFECDF | #1F2A22 | 14px |  | 0 32px |  |  |
| nav-link | transparent | #485048 | 14px |  | 8px 12px |  |  |
| section-header | #EFECDF | #1F2A22 | 47px |  | 16px 0 |  |  |
| accent-strip | #B08D3F |  |  | 9999px | 4px |  |  |
| input-field | #FBF9EE | #1F2A22 | 18px | 12px | 12px 16px |  |  |
| badge | #3F6B4F | #FFFFFF | 12px | 9999px | 4px 8px |  |  |
| tag | #FBF9EE | #485048 | 12px | 8px | 4px 8px |  |  |
| card-base | #FBF9EE | #1F2A22 | 18px | 18px | 24px |  |  |
| card-feature | #EFECDF | #1F2A22 | 30px | 18px | 32px |  |  |
| hero-panel | #EFECDF | #1F2A22 | 76px | 16px | 64px 48px |  |  |
| footer | #0C110E | #EFECDF | 12px |  | 64px 32px |  |  |
| divider | #85897F |  |  |  | 1px |  |  |
| ex-hero-stage | #EFECDF | #1F2A22 |  | 16px | 48px |  |  |
| ex-gallery-card | #FBF9EE | #1F2A22 |  | 18px | 24px |  |  |
| ex-editorial-spread | #EFECDF | #1F2A22 |  | 12px | 32px |  |  |
| ex-control-strip | #FBF9EE | #1F2A22 |  | 9999px | 16px 24px |  |  |

## 必须

- 用 #EFECDF 与真实图像建立可信度
- 保持表格线和注释清晰
- 用 #3F6B4F 标记链接与关键数据
- 正文保持 1.7 行高
- 图像使用真实比例和自然光
- 让内容而不是装饰成为主角
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #85897F 的 3:1 边界表达层级，再辅以 #FBF9EE 与 #EFECDF 的轻微明度差

## 禁止

- 不要用高饱和渐变或霓虹色
- 不要给数据表加过多圆角和阴影
- 不要用装饰性字体排正文
- 不要隐藏注释和来源
- 不要让卡片阴影压过图像
- 不要用过度滤镜美化现实
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B08D3F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，表格横向滚动，标题降至 36–40px |
| Tablet | 640–1023px | 双栏卡片，表格保留最小宽度 |
| Laptop | 1024–1439px | 12 栏完整布局 |
| Desktop | ≥ 1440px | 内容锁定 1280px |

## 其他参数

- 表格行高 40–48px，卡片内边距 24–32px，章节间距 64–80px
- 正文栏 680–760px，数据表可以全宽
