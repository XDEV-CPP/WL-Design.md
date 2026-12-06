---
version: "alpha"
name: "WPA / Vintage Poster"
description: "WPA复古海报：浅色界面，画布 #e8d9b5，主色 #c1502e，正文色 #1c1c1c，标题字体 'Bebas Neue', 'Futura', sans-serif，卡片圆角 0px。"
colors:
  primary: "#c1502e"
  background: "#e8d9b5"
  surface: "#f0e6c8"
  text: "#1c1c1c"
  accent: "#1c3d5a"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Bebas Neue', 'Futura', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Futura', 'Century Gothic', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Futura', 'Century Gothic', sans-serif"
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

# WPA复古海报 · WPA / Vintage Poster

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #c1502e |  |
| background | #e8d9b5 |  |
| surface | #f0e6c8 |  |
| text | #1c1c1c |  |
| accent | #1c3d5a |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Bebas Neue', 'Futura', sans-serif、'Futura', 'Century Gothic', sans-serif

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
| button-primary | #c1502e | #FFFFFF |  | 0px | 16px |  |  |
| button-secondary | #1c3d5a | #FFFFFF |  | 0px | 16px |  |  |
| card | #f0e6c8 | #000000 |  | 0px | 24px |  |  |
| page | #e8d9b5 | #1c1c1c |  |  | 16px |  |  |
