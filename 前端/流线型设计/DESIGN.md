---
version: 1.0
name: 流线型设计-design-analysis
description: "流线型设计：浅色界面，画布 #F2EAD7，主色 #B08D3F，正文色 #141414，标题字体 Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 20px。"

colors:
  primary: "#B08D3F"
  secondary: "#1F5C4A"
  on-primary: "#000000"
  canvas: "#F2EAD7"
  surface: "#FBF7ED"
  hairline: "#8B867C"
  ink: "#141414"
  muted: "#504D48"
  faint: "#6D6A63"
  black: "#080808"

typography:
  display:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 76px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: 0.14em
  heading:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 47px
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: 0.14em
  title:
    fontFamily: "Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 6px
  sm: 10px
  md: 14px
  lg: 20px
  xl: 28px
  card: 24px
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

# 流线型设计 · 流线型设计-design-analysis

**定位**：混凝土/石材/玻璃色；严格模块与结构线；巨型标题与工程图

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #B08D3F | #B08D3F 是结构材料色或信号色，#1F5C4A… |
| secondary | #1F5C4A | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 6.73:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F2EAD7 | #F2EAD7 是混凝土/纸色，#FBF7ED… |
| surface | #FBF7ED | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8B867C | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #141414 | #141414 是主文字，#504D48 是注释，#6D6A63… |
| muted | #504D48 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1 |
| faint | #6D6A63 | 占位、元数据与不可用状态；与 surface 对比度 5.04:1 |
| black | #080808 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Poiret One, Futura, Noto Sans SC, PingFang SC, sans-serif、Futura, Century Gothic, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 400 | 1.05 | 0.14em | 首屏/封面标题 |
| heading | 47px | 500 | 1.12 | 0.14em | 章节标题 |
| title | 30px | 500 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 6px | 小标签 |
| sm | 10px | 按钮 |
| md | 14px | 输入框 |
| lg | 20px | 面板 |
| xl | 28px | 大面板 |
| card | 24px | 标准卡片 |
| full | 9999px | 圆形图标按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 结构线 | 图纸、背景 |
| 1 | 浅阴影 + 材料边 | 面板、卡片 |
| Floating | 深阴影 + 玻璃模糊 | 模态、悬浮面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #B08D3F | #000000 | 14px | 9999px | 14px 28px |  |  |
| button-secondary | #FBF7ED | #141414 | 14px | 9999px | 14px 28px |  |  |
| button-ghost | transparent | #141414 | 14px | 9999px | 14px 28px |  |  |
| icon-button | #FBF7ED | #141414 |  | 9999px |  |  |  |
| nav-bar | #F2EAD7 | #141414 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #504D48 | 14px |  | 8px 14px |  |  |
| section-header | #F2EAD7 | #141414 | 47px |  | 20px 0 |  |  |
| accent-strip | #1F5C4A |  |  | 9999px | 4px |  |  |
| input-field | #FBF7ED | #141414 | 16px | 14px | 14px 20px |  |  |
| badge | #B08D3F | #000000 | 12px | 9999px | 4px 8px |  |  |
| tag | #FBF7ED | #504D48 | 12px | 10px | 4px 8px |  |  |
| card-base | #FBF7ED | #141414 | 16px | 24px | 28px |  |  |
| card-feature | #F2EAD7 | #141414 | 30px | 24px | 40px |  |  |
| hero-panel | #F2EAD7 | #141414 | 76px | 20px | 80px 56px |  |  |
| footer | #080808 | #F2EAD7 | 12px |  | 80px 40px |  |  |
| divider | #8B867C |  |  |  | 1px |  |  |
| ex-hero-stage | #F2EAD7 | #141414 |  | 20px | 56px |  |  |
| ex-gallery-card | #FBF7ED | #141414 |  | 24px | 28px |  |  |
| ex-editorial-spread | #F2EAD7 | #141414 |  | 14px | 40px |  |  |
| ex-control-strip | #FBF7ED | #141414 |  | 9999px | 20px 28px |  |  |

## 必须

- 用 #F2EAD7 的材料色建立尺度
- 保持结构线和模块精确
- 标题可以使用巨型无衬线
- 用等宽字体标注尺寸
- 让摄影和图纸承担细节
- 保持移动端可读性
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B867C 的 3:1 边界表达层级，再辅以 #FBF7ED 与 #F2EAD7 的轻微明度差

## 禁止

- 不要用无意义的装饰曲线
- 不要给结构线加阴影
- 不要用过多颜色
- 不要让标题压过图像
- 不要忽略节点和材料信息
- 不要用卡通圆角破坏结构
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #1F5C4A 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，标题 40–52px，结构线简化 |
| Tablet | 640–1023px | 双栏模块，图像跨栏 |
| Laptop | 1024–1439px | 完整柱网与节点 |
| Desktop | ≥ 1440px | 内容锁定 1600px |

## 其他参数

- 正文 16–17px，行高 1.6–1.7
- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 模块间距 16/24/32px，章节 80–128px
- 触摸目标 44px
