---
version: "alpha"
name: "Lunarpunk"
description: "月球朋克：深色界面，画布 #0a0e1a，主色 #2dd4bf，正文色 #e8ecf7，标题字体 'Cormorant Garamond', 'Spectral', serif，卡片圆角 28px。"
colors:
  primary: "#2dd4bf"
  background: "#0a0e1a"
  surface: "#12182b"
  text: "#e8ecf7"
  accent: "#a78bfa"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Cormorant Garamond', 'Spectral', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Spectral', 'Cormorant Garamond', system-ui, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Spectral', 'Cormorant Garamond', system-ui, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "16px"
  lg: "28px"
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

# 月球朋克 · Lunarpunk

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2dd4bf |  |
| background | #0a0e1a |  |
| surface | #12182b |  |
| text | #e8ecf7 |  |
| accent | #a78bfa |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Cormorant Garamond', 'Spectral', serif、'Spectral', 'Cormorant Garamond', system-ui, serif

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
| sm | 8px |  |
| md | 16px |  |
| lg | 28px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #2dd4bf | #000000 |  | 16px | 16px |  |  |
| button-secondary | #a78bfa | #000000 |  | 16px | 16px |  |  |
| card | #12182b | #FFFFFF |  | 28px | 24px |  |  |
| page | #0a0e1a | #e8ecf7 |  |  | 16px |  |  |
