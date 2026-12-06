---
version: "alpha"
name: "Woodcut / Linocut"
description: "木刻与麻胶版：浅色界面，画布 #f2e8d3，主色 #1c1712，正文色 #1c1712，标题字体 'Bebas Neue', 'Anton', 'Arial Black', sans-serif，卡片圆角 4px。"
colors:
  primary: "#1c1712"
  background: "#f2e8d3"
  surface: "#f8f1e0"
  text: "#1c1712"
  accent: "#a4271f"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Bebas Neue', 'Anton', 'Arial Black', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Space Grotesk', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Space Grotesk', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "2px"
  lg: "4px"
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

# 木刻与麻胶版 · Woodcut / Linocut

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1c1712 |  |
| background | #f2e8d3 |  |
| surface | #f8f1e0 |  |
| text | #1c1712 |  |
| accent | #a4271f |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Bebas Neue', 'Anton', 'Arial Black', sans-serif、'Space Grotesk', 'Helvetica Neue', system-ui, sans-serif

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
| sm | 0px |  |
| md | 2px |  |
| lg | 4px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1c1712 | #FFFFFF |  | 2px | 16px |  |  |
| button-secondary | #a4271f | #FFFFFF |  | 2px | 16px |  |  |
| card | #f8f1e0 | #000000 |  | 4px | 24px |  |  |
| page | #f2e8d3 | #1c1712 |  |  | 16px |  |  |
