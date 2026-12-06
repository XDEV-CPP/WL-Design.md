---
version: 1.0
name: 非洲部落艺术-design-analysis
description: "非洲部落艺术：浅色界面，画布 #EFE3CD，主色 #B35C2E，正文色 #241C14，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 28px。"

colors:
  primary: "#B35C2E"
  secondary: "#2F6B4F"
  on-primary: "#FFFFFF"
  canvas: "#EFE3CD"
  surface: "#F9F0E0"
  hairline: "#8C8172"
  ink: "#241C14"
  muted: "#51483D"
  faint: "#6E6558"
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
  xs: 8px
  sm: 12px
  md: 18px
  lg: 28px
  xl: 40px
  card: 32px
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
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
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
    padding: "0 32px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "8px 12px"
    minHeight: 48px
    minWidth: 48px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "16px 0"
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
    padding: "12px 16px"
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

# 非洲部落艺术 · 非洲部落艺术-design-analysis

**定位**：大地色与天然材料色；可见的纹理与手工痕迹；不对称、重复、拼贴

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #B35C2E | #B35C2E 是陶土、靛蓝、赭石或植物染，#2F6B4F… |
| secondary | #2F6B4F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 4.68:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE3CD | #EFE3CD 是纸、布、陶土或木色，#F9F0E0… |
| surface | #F9F0E0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8C8172 | 分隔线、边框与结构线；与 surface 对比度 3.38:1，满足 3:1 非文本边界要求 |
| ink | #241C14 | #241C14 是深色文字，#51483D 是注释；文字像标签或刻字，保持温度与清晰 |
| muted | #51483D | 次级说明、注释与导航非当前项；与 canvas 对比度 7.06:1 |
| faint | #6E6558 | 占位、元数据与不可用状态；与 surface 对比度 5.07:1 |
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

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 8px | 小标签 |
| sm | 12px | 按钮 |
| md | 18px | 输入框 |
| lg | 28px | 卡片、图像框 |
| xl | 40px | 大面板 |
| card | 32px | 标准卡片 |
| full | 9999px | 圆形按钮、印章 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面，靠纹理和颜色 | 背景、正文 |
| 1 | 柔和阴影 + 纸/布纹理 | 卡片、浮层 |
| Floating | 手工感偏移阴影 | 模态、重点器物 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #B35C2E | #FFFFFF | 14px | 9999px | 12px 24px |  |  |
| button-secondary | #F9F0E0 | #241C14 | 14px | 9999px | 12px 24px |  |  |
| button-ghost | transparent | #241C14 | 14px | 9999px | 12px 24px |  |  |
| icon-button | #F9F0E0 | #241C14 |  | 9999px |  |  |  |
| nav-bar | #EFE3CD | #241C14 | 14px |  | 0 32px |  |  |
| nav-link | transparent | #51483D | 14px |  | 8px 12px |  |  |
| section-header | #EFE3CD | #241C14 | 47px |  | 16px 0 |  |  |
| accent-strip | #2F6B4F |  |  | 9999px | 4px |  |  |
| input-field | #F9F0E0 | #241C14 | 17px | 18px | 12px 16px |  |  |
| badge | #B35C2E | #FFFFFF | 12px | 9999px | 4px 8px |  |  |
| tag | #F9F0E0 | #51483D | 12px | 12px | 4px 8px |  |  |
| card-base | #F9F0E0 | #241C14 | 17px | 32px | 24px |  |  |
| card-feature | #EFE3CD | #241C14 | 30px | 32px | 32px |  |  |
| hero-panel | #EFE3CD | #241C14 | 76px | 28px | 64px 48px |  |  |
| footer | #0E0B08 | #EFE3CD | 12px |  | 64px 32px |  |  |
| divider | #8C8172 |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE3CD | #241C14 |  | 28px | 48px |  |  |
| ex-gallery-card | #F9F0E0 | #241C14 |  | 32px | 24px |  |  |
| ex-editorial-spread | #EFE3CD | #241C14 |  | 18px | 32px |  |  |
| ex-control-strip | #F9F0E0 | #241C14 |  | 9999px | 16px 24px |  |  |

## 必须

- 用 #EFE3CD 的材料色建立温度
- 让纹理和手工痕迹可见
- 标题可以使用有机衬线或手写
- 用 #B35C2E 做染料式强调
- 保持器物之间的留白
- 用编号和标签建立工艺档案感
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8C8172 的 3:1 边界表达层级，再辅以 #F9F0E0 与 #EFE3CD 的轻微明度差

## 禁止

- 不要用无瑕的塑料渐变
- 不要让纹理压过文字
- 不要用过多高饱和色
- 不要把所有圆角都做成同一尺寸
- 不要隐藏材料信息
- 不要用冷硬的科技蓝作为主色
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2F6B4F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，纹理简化，标题 36–44px |
| Tablet | 640–1023px | 双栏错落，图像比例不一 |
| Laptop | 1024–1439px | 完整网格与自由比例混排 |
| Desktop | ≥ 1440px | 内容锁定 1360px |

## 其他参数

- 间距偏松：卡片内边距 24–40px，章节 64–112px
