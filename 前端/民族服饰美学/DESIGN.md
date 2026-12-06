---
version: 1.0
name: 民族服饰美学-design-analysis
description: "民族服饰美学：浅色界面，画布 #F4ECD8，主色 #2F4F7C，正文色 #1E1C18，标题字体 Playfair Display, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#2F4F7C"
  secondary: "#B04A2E"
  on-primary: "#FFFFFF"
  canvas: "#F4ECD8"
  surface: "#FDF9F0"
  hairline: "#8D887C"
  ink: "#1E1C18"
  muted: "#524E47"
  faint: "#6F6B61"
  black: "#0C0B0A"

typography:
  display:
    fontFamily: "Playfair Display, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 76px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.01em
  heading:
    fontFamily: "Playfair Display, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 47px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.01em
  title:
    fontFamily: "Playfair Display, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.01em
  ui:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Lora, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 2px
  sm: 6px
  md: 10px
  lg: 16px
  xl: 24px
  card: 20px
  full: 9999px

spacing:
  xxs: 6px
  xs: 10px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  xxl: 64px
  xxxl: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "16px 32px"
    minHeight: 44px
    minWidth: 44px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    size: 44px
    minHeight: 44px
    minWidth: 44px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    height: 64px
    padding: "0 48px"
  nav-link:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.ui}"
    padding: "10px 16px"
    minHeight: 44px
    minWidth: 44px
  section-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.heading}"
    padding: "24px 0"
    minHeight: 44px
  accent-strip:
    backgroundColor: "{colors.secondary}"
    height: 4px
    rounded: "{rounded.md}"
  input-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    placeholderColor: "{colors.faint}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "16px 24px"
    minHeight: 44px
  badge:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "6px 10px"
  tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    borderColor: "{colors.hairline}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "6px 10px"
  card-base:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.card}"
    padding: 32px
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.title}"
    rounded: "{rounded.card}"
    padding: 48px
  hero-panel:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.lg}"
    padding: "96px 64px"
  footer:
    backgroundColor: "{colors.black}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption}"
    padding: "96px 48px"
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
    padding: 64px
  ex-gallery-card:
    description: "画廊卡：图像、标题与元数据。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: 32px
  ex-editorial-spread:
    description: "编辑长文块：窄栏正文与注释。"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: 48px
  ex-control-strip:
    description: "悬浮控制条：少量操作与主按钮。"
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "24px 32px"
---

# 民族服饰美学 · 民族服饰美学-design-analysis

**定位**：平面剪裁与层叠结构；织物纹理与手工细节；传统色与身份符号

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2F4F7C | #2F4F7C 是服饰的主色或身份色，#B04A2E… |
| secondary | #B04A2E | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 8.30:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #F4ECD8 | #F4ECD8 是纸/绢/织物底，#FDF9F0… |
| surface | #FDF9F0 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #8D887C | 分隔线、边框与结构线；与 surface 对比度 3.36:1，满足 3:1 非文本边界要求 |
| ink | #1E1C18 | #1E1C18 是主文字，#524E47 是说明，#6F6B61… |
| muted | #524E47 | 次级说明、注释与导航非当前项；与 canvas 对比度 7.02:1 |
| faint | #6F6B61 | 占位、元数据与不可用状态；与 surface 对比度 5.06:1 |
| black | #0C0B0A | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Playfair Display, Georgia, Noto Serif SC, Songti SC, serif、Lora, Georgia, Noto Serif SC, Songti SC, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 76px | 600 | 1.05 | -0.01em | 首屏/封面标题 |
| heading | 47px | 700 | 1.12 | -0.01em | 章节标题 |
| title | 30px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 17px | 400 | 1.7 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 6px | 按钮 |
| md | 10px | 输入框 |
| lg | 16px | 册页、卡片 |
| xl | 24px | 大面板 |
| card | 20px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面，靠织物层次 | 册页、背景 |
| 1 | 极淡纸面阴影 | 卡片、浮层 |
| Floating | 柔和装裱阴影 | 模态、展开页 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #2F4F7C | #FFFFFF | 14px | 10px | 16px 32px |  |  |
| button-secondary | #FDF9F0 | #1E1C18 | 14px | 10px | 16px 32px |  |  |
| button-ghost | transparent | #1E1C18 | 14px | 10px | 16px 32px |  |  |
| icon-button | #FDF9F0 | #1E1C18 |  | 10px |  |  |  |
| nav-bar | #F4ECD8 | #1E1C18 | 14px |  | 0 48px |  |  |
| nav-link | transparent | #524E47 | 14px |  | 10px 16px |  |  |
| section-header | #F4ECD8 | #1E1C18 | 47px |  | 24px 0 |  |  |
| accent-strip | #B04A2E |  |  | 10px | 4px |  |  |
| input-field | #FDF9F0 | #1E1C18 | 17px | 10px | 16px 24px |  |  |
| badge | #2F4F7C | #FFFFFF | 12px | 6px | 6px 10px |  |  |
| tag | #FDF9F0 | #524E47 | 12px | 6px | 6px 10px |  |  |
| card-base | #FDF9F0 | #1E1C18 | 17px | 20px | 32px |  |  |
| card-feature | #F4ECD8 | #1E1C18 | 30px | 20px | 48px |  |  |
| hero-panel | #F4ECD8 | #1E1C18 | 76px | 16px | 96px 64px |  |  |
| footer | #0C0B0A | #F4ECD8 | 12px |  | 96px 48px |  |  |
| divider | #8D887C |  |  |  | 1px |  |  |
| ex-hero-stage | #F4ECD8 | #1E1C18 |  | 16px | 64px |  |  |
| ex-gallery-card | #FDF9F0 | #1E1C18 |  | 20px | 32px |  |  |
| ex-editorial-spread | #F4ECD8 | #1E1C18 |  | 10px | 48px |  |  |
| ex-control-strip | #FDF9F0 | #1E1C18 |  | 10px | 24px 32px |  |  |

## 必须

- 用 #F4ECD8 的纸/绢色建立温度
- 让织物纹理和层次可见
- 标题使用宽字距或竖排
- 用传统色和身份符号
- 保持图注可追溯
- 让留白成为展台
- 可交互元素统一使用 44px 的最小高度与最小宽度
- 用 #8D887C 的 3:1 边界表达层级，再辅以 #FDF9F0 与 #F4ECD8 的轻微明度差

## 禁止

- 不要用霓虹色和塑料质感
- 不要让纹样压过文字
- 不要把所有图像裁成同一比例
- 不要用过多字体
- 不要省略材质和场合信息
- 不要用快时尚式的密集促销
- 不要把 10px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B04A2E 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单栏，竖排改横排，标题 40px |
| Tablet | 640–1023px | 图文上下错落 |
| Laptop | 1024–1439px | 册页式多栏 |
| Desktop | ≥ 1440px | 内容锁定 1200px，两侧留白如装裱 |

## 其他参数

- 正文 16–18px，行高 1.75
- 间距偏松：图注与图像 16–24px，章节 80–112px
- 以立轴/册页/图谱为骨架，最大宽度 1080–1280px
