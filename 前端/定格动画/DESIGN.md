---
version: 1.0
name: 定格动画-design-analysis
description: "定格动画：浅色界面，画布 #EFE4D0，主色 #8A4B2A，正文色 #241F18，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#8A4B2A"
  secondary: "#2F6B6B"
  on-primary: "#FFFFFF"
  canvas: "#EFE4D0"
  surface: "#F9F2E3"
  hairline: "#8B8275"
  ink: "#241F18"
  muted: "#504940"
  faint: "#6D665B"
  black: "#0E0C0A"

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

# 定格动画 · 定格动画-design-analysis

**定位**：清晰轮廓与平涂色块；分镜格与对话气泡；夸张字形与拟声词

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8A4B2A | #8A4B2A 是主角色，#2F6B6B… |
| secondary | #2F6B6B | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 6.73:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #EFE4D0 | #EFE4D0 是纸色或画格底色，#F9F2E3… |
| surface | #F9F2E3 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.13:1 的视觉分层 |
| hairline | #8B8275 | 分隔线、边框与结构线；与 surface 对比度 3.40:1，满足 3:1 非文本边界要求 |
| ink | #241F18 | #241F18 是正文与对白，#504940 是旁白；文字必须高对比、易读，不能被网点吞没 |
| muted | #504940 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.04:1 |
| faint | #6D665B | 占位、元数据与不可用状态；与 surface 对比度 5.09:1 |
| black | #0E0C0A | 最深色，用于页脚、深色区块或焦墨式文字 |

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
| md | 12px | 气泡 |
| lg | 16px | 面板 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 圆形图标按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 平面 + 粗轮廓 | 分镜、背景 |
| 1 | 硬边阴影 | 气泡、面板 |
| Floating | 偏移硬阴影 | 模态、重点面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8A4B2A | #FFFFFF | 14px | 9999px | 8px 16px |  |  |
| button-secondary | #F9F2E3 | #241F18 | 14px | 9999px | 8px 16px |  |  |
| button-ghost | transparent | #241F18 | 14px | 9999px | 8px 16px |  |  |
| icon-button | #F9F2E3 | #241F18 |  | 9999px |  |  |  |
| nav-bar | #EFE4D0 | #241F18 | 14px |  | 0 24px |  |  |
| nav-link | transparent | #504940 | 14px |  | 4px 8px |  |  |
| section-header | #EFE4D0 | #241F18 | 47px |  | 12px 0 |  |  |
| accent-strip | #2F6B6B |  |  | 9999px | 4px |  |  |
| input-field | #F9F2E3 | #241F18 | 17px | 12px | 8px 12px |  |  |
| badge | #8A4B2A | #FFFFFF | 12px | 9999px | 2px 4px |  |  |
| tag | #F9F2E3 | #504940 | 12px | 8px | 2px 4px |  |  |
| card-base | #F9F2E3 | #241F18 | 17px | 18px | 16px |  |  |
| card-feature | #EFE4D0 | #241F18 | 30px | 18px | 24px |  |  |
| hero-panel | #EFE4D0 | #241F18 | 76px | 16px | 48px 32px |  |  |
| footer | #0E0C0A | #EFE4D0 | 12px |  | 48px 24px |  |  |
| divider | #8B8275 |  |  |  | 1px |  |  |
| ex-hero-stage | #EFE4D0 | #241F18 |  | 16px | 32px |  |  |
| ex-gallery-card | #F9F2E3 | #241F18 |  | 18px | 16px |  |  |
| ex-editorial-spread | #EFE4D0 | #241F18 |  | 12px | 24px |  |  |
| ex-control-strip | #F9F2E3 | #241F18 |  | 9999px | 12px 16px |  |  |

## 必须

- 用 #241F18 或 #0E0C0A 统一轮廓
- 标题使用 76px 的夸张形态
- 用气泡区分对白与旁白
- 保持阅读顺序清晰
- 用平涂色块建立角色识别
- 让网点/速度线服务于动作
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #8B8275 的 3:1 边界表达层级，再辅以 #F9F2E3 与 #EFE4D0 的轻微明度差

## 禁止

- 不要让正文使用描边字体
- 不要用柔和渐变替代平涂
- 不要让分镜顺序含糊
- 不要让气泡遮住关键画面
- 不要用过多字体
- 不要把每个面板都做得同样满
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #2F6B6B 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列分镜，气泡缩小，标题 36–44px |
| Tablet | 640–1023px | 两列分镜，保持阅读顺序 |
| Laptop | 1024–1439px | 多格分镜与跨页 |
| Desktop | ≥ 1440px | 内容锁定 1440px |
