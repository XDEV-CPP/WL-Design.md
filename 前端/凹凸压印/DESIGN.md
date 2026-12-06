---
version: "alpha"
name: "Emboss / Deboss"
description: "凹凸压印：浅色界面，画布 #dbd6cb，主色 #7a5a3a，正文色 #4a4538，标题字体 'Caslon', 'Georgia', serif，卡片圆角 14px。"
colors:
  primary: "#7a5a3a"
  background: "#dbd6cb"
  surface: "#d3cebf"
  text: "#4a4538"
  accent: "#a8763f"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Caslon', 'Georgia', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Georgia', 'Iowan Old Style', serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Georgia', 'Iowan Old Style', serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "8px"
  lg: "14px"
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

# 凹凸压印 · Emboss / Deboss

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #7a5a3a |  |
| background | #dbd6cb |  |
| surface | #d3cebf |  |
| text | #4a4538 |  |
| accent | #a8763f |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Caslon', 'Georgia', serif、'Georgia', 'Iowan Old Style', serif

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
| sm | 4px |  |
| md | 8px |  |
| lg | 14px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #7a5a3a | #FFFFFF |  | 8px | 16px |  |  |
| button-secondary | #a8763f | #000000 |  | 8px | 16px |  |  |
| card | #d3cebf | #000000 |  | 14px | 24px |  |  |
| page | #dbd6cb | #4a4538 |  |  | 16px |  |  |

## 其他参数

- Subtle 1px light/dark text-shadow pair
