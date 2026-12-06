---
version: "alpha"
name: "Typography-Driven"
description: "字体驱动：浅色界面，画布 #f4f4f0，主色 #0f0f0f，正文色 #0f0f0f，标题字体 'Söhne', 'Neue Haas Grotesk Display', 'Helvetica Neue', sans-serif，卡片圆角 0px。"
colors:
  primary: "#0f0f0f"
  background: "#f4f4f0"
  surface: "#ffffff"
  text: "#0f0f0f"
  accent: "#ff3d00"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Söhne', 'Neue Haas Grotesk Display', 'Helvetica Neue', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Neue Haas Grotesk', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Neue Haas Grotesk', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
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

# 字体驱动 · Typography-Driven

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0f0f0f |  |
| background | #f4f4f0 |  |
| surface | #ffffff |  |
| text | #0f0f0f |  |
| accent | #ff3d00 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Söhne', 'Neue Haas Grotesk Display', 'Helvetica Neue', sans-serif、'Neue Haas Grotesk', 'Helvetica Neue', Arial, sans-serif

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
| md | 0px |  |
| lg | 0px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0f0f0f | #FFFFFF |  | 0px | 16px |  |  |
| button-secondary | #ff3d00 | #000000 |  | 0px | 16px |  |  |
| card | #ffffff | #000000 |  | 0px | 24px |  |  |
| page | #f4f4f0 | #0f0f0f |  |  | 16px |  |  |
