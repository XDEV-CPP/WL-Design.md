---
version: 1.0
name: 水彩刺青-design-analysis
description: "水彩刺青：浅色界面，画布 #ECEAE4，主色 #6D8FB8，正文色 #2A3038，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#6D8FB8"
  secondary: "#C98B9A"
  on-primary: "#000000"
  canvas: "#ECEAE4"
  surface: "#FCFBF7"
  hairline: "#858788"
  ink: "#2A3038"
  muted: "#494D53"
  faint: "#676A6E"
  black: "#111316"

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
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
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
    rounded: "{rounded.full}"
    padding: "12px 16px"
---

# 水彩刺青 · 水彩刺青-design-analysis

**定位**：近黑与肌肤中性色；粗线、黑灰渐变或点刺；身体曲线与留白

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6D8FB8 | #6D8FB8 是墨色或主图腾色，#C98B9A… |
| secondary | #C98B9A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 6.27:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #ECEAE4 | #ECEAE4 是纸/肌肤底色，#FCFBF7… |
| surface | #FCFBF7 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.16:1 的视觉分层 |
| hairline | #858788 | 分隔线、边框与结构线；与 surface 对比度 3.49:1，满足 3:1 非文本边界要求 |
| ink | #2A3038 | #2A3038 是主文字与标题，#494D53 是说明，#676A6E… |
| muted | #494D53 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.07:1 |
| faint | #676A6E | 占位、元数据与不可用状态；与 surface 对比度 5.25:1 |
| black | #111316 | 最深色，用于页脚、深色区块或焦墨式文字 |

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

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | 小标签 |
| sm | 8px | 按钮 |
| md | 12px | 输入框 |
| lg | 16px | 图稿卡 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 图稿、背景 |
| 1 | 极浅纸面阴影 | 图稿卡、浮层 |
| Floating | 柔和深阴影 | 模态、预约面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #6D8FB8 | #000000 | 14px | 9999px | 8px 16px |  |  |
| button-secondary | #FCFBF7 | #2A3038 | 14px | 9999px | 8px 16px |  |  |
| button-ghost | transparent | #2A3038 | 14px | 9999px | 8px 16px |  |  |
| icon-button | #FCFBF7 | #2A3038 |  | 9999px |  |  |  |
| nav-bar | #ECEAE4 | #2A3038 | 14px |  | 0 24px |  |  |
| nav-link | transparent | #494D53 | 14px |  | 4px 8px |  |  |
| section-header | #ECEAE4 | #2A3038 | 47px |  | 12px 0 |  |  |
| accent-strip | #C98B9A |  |  | 9999px | 4px |  |  |
| input-field | #FCFBF7 | #2A3038 | 17px | 12px | 8px 12px |  |  |
| badge | #6D8FB8 | #000000 | 12px | 9999px | 2px 4px |  |  |
| tag | #FCFBF7 | #494D53 | 12px | 8px | 2px 4px |  |  |
| card-base | #FCFBF7 | #2A3038 | 17px | 18px | 16px |  |  |
| card-feature | #ECEAE4 | #2A3038 | 30px | 18px | 24px |  |  |
| hero-panel | #ECEAE4 | #2A3038 | 76px | 16px | 48px 32px |  |  |
| footer | #111316 | #ECEAE4 | 12px |  | 48px 24px |  |  |
| divider | #858788 |  |  |  | 1px |  |  |
| ex-hero-stage | #ECEAE4 | #2A3038 |  | 16px | 32px |  |  |
| ex-gallery-card | #FCFBF7 | #2A3038 |  | 18px | 16px |  |  |
| ex-editorial-spread | #ECEAE4 | #2A3038 |  | 12px | 24px |  |  |
| ex-control-strip | #FCFBF7 | #2A3038 |  | 9999px | 12px 16px |  |  |

## 必须

- 用 #6D8FB8 作为墨色骨架
- 让刺青特写成为主角
- 用编号和尺寸标注建立图稿感
- 保持黑白/肌肤色的克制
- 强调色只用于一处
- 让图稿周围留出安全距离
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #858788 的 3:1 边界表达层级，再辅以 #FCFBF7 与 #ECEAE4 的轻微明度差

## 禁止

- 不要用彩色糖果渐变
- 不要把图稿做成电商产品卡
- 不要给刺青照片加强滤镜
- 不要用过多字体
- 不要让装饰压过图像
- 不要隐藏风格、尺寸和预约信息
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #C98B9A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，图稿全宽，标题降至 32–40px |
| Tablet | 640–1023px | 双栏图稿，说明置于图下 |
| Laptop | 1024–1439px | 三栏图稿墙 |
| Desktop | ≥ 1440px | 内容锁定 1440px，两侧留白 |

## 其他参数

- 章节之间 64–96px，让图稿呼吸
- 触摸目标 44px
