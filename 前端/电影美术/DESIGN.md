---
version: 1.0
name: 电影美术-design-analysis
description: "电影美术：深色界面，画布 #0F1218，主色 #1F3A5F，正文色 #EEF0F5，标题字体 Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif，卡片圆角 12px。"

colors:
  primary: "#1F3A5F"
  secondary: "#B07A3F"
  on-primary: "#FFFFFF"
  canvas: "#0F1218"
  surface: "#181E28"
  hairline: "#66686E"
  ink: "#EEF0F5"
  muted: "#A5A8AD"
  faint: "#82858A"
  black: "#000000"

typography:
  display:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: 0.08em
  heading:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: 0.08em
  title:
    fontFamily: "Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: 0.01em
  body:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0.01em
  ui:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption:
    fontFamily: "Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.04em

rounded:
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 18px
  card: 14px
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
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "14px 28px"
    minHeight: 48px
    minWidth: 48px
  icon-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.sm}"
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
    rounded: "{rounded.sm}"
    padding: "20px 28px"
---

# 电影美术 · 电影美术-design-analysis

**定位**：深色底与聚光灯；宽银幕/舞台画框；戏剧性标题

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1F3A5F | #1F3A5F 是聚光灯色或主视觉色，#B07A3F… |
| secondary | #B07A3F | 用于次级结构、强调条与对比块面，保持与主色同一温度体系；只作图形层，不承载正文 |
| on-primary | #FFFFFF | 用于主色底上的文字与图标；对比度 11.48:1，满足 WCAG 正文 4.5:1 阈值 |
| canvas | #0F1218 | #0F1218 是观众席/暗场，#181E28… |
| surface | #181E28 | 抬起一层的卡片、面板与输入框底色；与 canvas 保持 1.12:1 的视觉分层 |
| hairline | #66686E | 分隔线、边框与结构线；与 surface 对比度 3.00:1，满足 3:1 非文本边界要求 |
| ink | #EEF0F5 | #EEF0F5 是主文字与剧目名，#A5A8AD 是演职员与说明，#82858A… |
| muted | #A5A8AD | 次级说明、注释与导航非当前项；与 canvas 对比度 7.86:1 |
| faint | #82858A | 占位、元数据与不可用状态；与 surface 对比度 4.52:1 |
| black | #000000 | 最深色，用于页脚、深色区块或焦墨式文字 |

## 字体

字体族：Rajdhani, Chakra Petch, Noto Sans SC, PingFang SC, sans-serif、Chakra Petch, Rajdhani, Noto Sans SC, PingFang SC, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 80px | 600 | 1.05 | 0.08em | 首屏/封面标题 |
| heading | 50px | 700 | 1.12 | 0.08em | 章节标题 |
| title | 32px | 700 | 1.22 | 0.01em | 卡片/区块标题 |
| body | 16px | 400 | 1.65 | 0.01em | 正文段落 |
| ui | 14px | 600 | 1.2 | 0.08em | 按钮、导航与标签 |
| caption | 12px | 400 | 1.45 | 0.04em | 注释、图注与元数据 |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 14px / 20px / 28px / 40px / 56px / 80px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | 小标签 |
| sm | 4px | 按钮 |
| md | 8px | 输入框 |
| lg | 12px | 剧照卡 |
| xl | 18px | 大面板 |
| card | 14px | 标准卡片 |
| full | 9999px | 刻度上限；本风格组件不使用整圆 |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | 完全平面 | 暗场、节目单 |
| 1 | 聚光灯式高亮 | 卡片、剧照 |
| Floating | 深阴影 + 光晕 | 模态、播放面板 |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1F3A5F | #FFFFFF | 14px | 4px | 14px 28px |  |  |
| button-secondary | #181E28 | #EEF0F5 | 14px | 4px | 14px 28px |  |  |
| button-ghost | transparent | #EEF0F5 | 14px | 4px | 14px 28px |  |  |
| icon-button | #181E28 | #EEF0F5 |  | 4px |  |  |  |
| nav-bar | #0F1218 | #EEF0F5 | 14px |  | 0 40px |  |  |
| nav-link | transparent | #A5A8AD | 14px |  | 8px 14px |  |  |
| section-header | #0F1218 | #EEF0F5 | 50px |  | 20px 0 |  |  |
| accent-strip | #B07A3F |  |  | 4px | 4px |  |  |
| input-field | #181E28 | #EEF0F5 | 16px | 8px | 14px 20px |  |  |
| badge | #1F3A5F | #FFFFFF | 12px | 2px | 4px 8px |  |  |
| tag | #181E28 | #A5A8AD | 12px | 4px | 4px 8px |  |  |
| card-base | #181E28 | #EEF0F5 | 16px | 14px | 28px |  |  |
| card-feature | #0F1218 | #EEF0F5 | 32px | 14px | 40px |  |  |
| hero-panel | #0F1218 | #EEF0F5 | 80px | 12px | 80px 56px |  |  |
| footer | #000000 | #EEF0F5 | 12px |  | 80px 40px |  |  |
| divider | #66686E |  |  |  | 1px |  |  |
| ex-hero-stage | #0F1218 | #EEF0F5 |  | 12px | 56px |  |  |
| ex-gallery-card | #181E28 | #EEF0F5 |  | 14px | 28px |  |  |
| ex-editorial-spread | #0F1218 | #EEF0F5 |  | 8px | 40px |  |  |
| ex-control-strip | #181E28 | #EEF0F5 |  | 4px | 20px 28px |  |  |

## 必须

- 用 #1F3A5F 做追光
- 让剧照占据画框
- 用场次和角色建立节目单层级
- 保持暗场与高对比
- 让标题有戏剧性但可读
- 在移动端把画框改为竖幅
- 可交互元素统一使用 48px 的最小高度与最小宽度
- 用 #66686E 的 3:1 边界表达层级，再辅以 #181E28 与 #0F1218 的轻微明度差

## 禁止

- 不要用明亮糖果色填满画面
- 不要让节目单压过剧照
- 不要用过多发光
- 不要用无意义的装饰字体排正文
- 不要忽略场次和时间信息
- 不要在暗场中使用低对比正文
- 不要把 4px 换成与该风格形状体系冲突的胶囊或直角
- 不要在 #B07A3F 强调条上直接排正文；强调条只承担图形层

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | 单列，画框改为竖幅，标题 36–44px |
| Tablet | 640–1023px | 双栏节目单，画框保持 16:9 |
| Laptop | 1024–1439px | 完整舞台画框 + 侧栏 |
| Desktop | ≥ 1440px | 内容锁定 1440px，暗场延伸 |

## 其他参数

- 节目单区块 32–64px，幕间留白 96–160px
- 最大宽度 1440–1600px
