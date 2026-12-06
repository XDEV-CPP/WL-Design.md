---
version: 1.0
name: 后人类艺术-design-analysis
description: "后人类艺术：深色界面，画布 #0A1410，主色 #7FE06A，正文色 #E6FFE8，标题字体 Fraunces, Georgia, Noto Serif SC, Songti SC, serif，卡片圆角 16px。"

colors:
  primary: "#7FE06A"
  secondary: "#0E3B2E"
  on-primary: "#000000"
  canvas: "#0A1410"
  surface: "#12251D"
  hairline: "#5F6F63"
  ink: "#E6FFE8"
  muted: "#9DB1A0"
  faint: "#7B8C7E"
  black: "#000000"

typography:
  display:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 84px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: 0.01em
  heading:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: 0.01em
  title:
    fontFamily: "Fraunces, Georgia, Noto Serif SC, Songti SC, serif"
    fontSize: 34px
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
    textColor: "{colors.ink}"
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

# 后人类艺术 · 后人类艺术-design-analysis

**定位**：暗场与发光/投影；声音、光、空间作为材料；时间轴与坐标

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #7FE06A | #7FE06A 是光/信号/生物色，#0E3B2E… |
| secondary | #0E3B2E | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #000000 | 用于主色底上的文字与图标；对比度 12.77:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #0A1410 | #0A1410 是暗场/展厅底，#12251D… |
| surface | #12251D | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.17:1 的视觉分层 |
| hairline | #5F6F63 | 分隔线、边框与结构线；与 surface 对比度 3.01:1，满足 3:1 非文本边界要求 |
| ink | #E6FFE8 | #E6FFE8 是主文字与作品名，#9DB1A0 是说明，#7B8C7E… |
| muted | #9DB1A0 | 次级说明、注释与导航非当前项；与 canvas 对比度 8.24:1 |
| faint | #7B8C7E | 占位、元数据与不可用状态；与 surface 对比度 4.51:1 |
| black | #000000 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Fraunces, Georgia, Noto Serif SC, Songti SC, serif、Nunito Sans, system-ui, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 84px | 500 | 1.05 | 0.01em | 首屏/封面标题 |
| heading | 52px | 600 | 1.12 | 0.01em | 章节标题 |
| title | 34px | 600 | 1.22 | 0.01em | 卡片/区块标题 |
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
| lg | 16px | 作品卡 |
| xl | 24px | 大面板 |
| card | 18px | 标准卡片 |
| full | 9999px | 胶囊按钮 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 暗场、时间线 |
| 1 | 光晕/投影边 | 面板、作品卡 |
| Floating | 强光晕 + 深阴影 | 模态、播放面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #7FE06A | #000000 | 14px | 9999px | 14px 28px |  |  |
| button-secondary | #12251D | #E6FFE8 | 14px | 9999px | 14px 28px |  |  |
| button-ghost | transparent | #E6FFE8 | 14px | 9999px | 14px 28px |  |  |
| icon-button | #12251D | #E6FFE8 |  | 9999px |  |  |  |
| nav-bar | #0A1410 | #E6FFE8 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #9DB1A0 | 14px |  | 8px 14px |  |  |
| section-header | #0A1410 | #E6FFE8 | 52px |  | 20px 0 |  |  |
| accent-strip | #0E3B2E |  |  | 9999px | 4px |  |  |
| input-field | #12251D | #E6FFE8 | 17px | 12px | 14px 20px |  |  |
| badge | #7FE06A | #000000 | 12px | 9999px | 4px 8px |  |  |
| tag | #12251D | #9DB1A0 | 12px | 8px | 4px 8px |  |  |
| card-base | #12251D | #E6FFE8 | 17px | 18px | 28px |  |  |
| card-feature | #0A1410 | #E6FFE8 | 34px | 18px | 40px |  |  |
| hero-panel | #0A1410 | #E6FFE8 | 84px | 16px | 80px 56px |  |  |
| footer | #000000 | #E6FFE8 | 12px |  | 80px 40px |  |  |
| divider | #5F6F63 |  |  |  | 1px |  |  |
| ex-hero-stage | #0A1410 | #E6FFE8 |  | 16px | 56px |  |  |
| ex-gallery-card | #12251D | #E6FFE8 |  | 18px | 28px |  |  |
| ex-editorial-spread | #0A1410 | #E6FFE8 |  | 12px | 40px |  |  |
| ex-control-strip | #12251D | #E6FFE8 |  | 9999px | 20px 28px |  |  |

## 必须

- 用 #7FE06A 标记光/信号/交互
- 让暗场和光建立焦点
- 用时间码和坐标建立现场感
- 保持正文在暗场中的对比度
- 让强调色只出现在关键状态
- 为移动端关闭装饰性光晕
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #5F6F63 的 3:1 边界表达层级，再辅以 #12251D 与 #0A1410 的轻微明度差

## 禁止

- 不要用明亮糖果色填满暗场
- 不要让光晕覆盖正文
- 不要用过多字体
- 不要忽略时间/媒介信息
- 不要用无意义的装饰渐变
- 不要让界面压过现场图像
- 不要把 9999px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #0E3B2E 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，关闭装饰性光晕，标题 32–40px |
| Tablet | 640–1023px | 双栏展签，时间线简化 |
| Laptop | 1024–1439px | 完整时间线与空间图 |
| Desktop | ≥ 1440px | 内容锁定 1440px，暗场延伸 |

## 其他参数

- Spacing base: 2px（由八个 spacing token 的最大公约数推导
- 最大宽度 1440–1600px
- 触摸目标 44px
