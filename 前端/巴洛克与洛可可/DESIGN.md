---
version: "alpha"
name: "Baroque / Rococo"
description: "巴洛克与洛可可：深色界面，画布 #2a1116，主色 #8c1c2b，正文色 #f3e6d0，标题字体 'Cinzel Decorative', 'Playfair Display', Georgia, serif，卡片圆角 16px。"
colors:
  primary: "#8c1c2b"
  background: "#2a1116"
  surface: "#3a1a20"
  text: "#f3e6d0"
  accent: "#c9a24b"
  on-primary: "#FFFFFF"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Cinzel Decorative', 'Playfair Display', Georgia, serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Cormorant Garamond', 'EB Garamond', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Cormorant Garamond', 'EB Garamond', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "6px"
  md: "14px"
  lg: "16px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "32px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "16px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "16px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "24px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "16px"
---

# 巴洛克与洛可可 · Baroque / Rococo

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8c1c2b |  |
| background | #2a1116 |  |
| surface | #3a1a20 |  |
| text | #f3e6d0 |  |
| accent | #c9a24b |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Cinzel Decorative', 'Playfair Display', Georgia, serif、'Cormorant Garamond', 'EB Garamond', Georgia, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 16px / 32px

- Collapse columns below 768px without horizontal overflow.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 6px |  |
| md | 14px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8c1c2b | #FFFFFF |  | 14px | 16px |  |  |
| button-secondary | #c9a24b | #000000 |  | 14px | 16px |  |  |
| card | #3a1a20 | #FFFFFF |  | 16px | 24px |  |  |
| page | #2a1116 | #f3e6d0 |  |  | 16px |  |  |

## 其他参数

- Radius scale: 6px, 14px, 34px 8px 34px 8px.
