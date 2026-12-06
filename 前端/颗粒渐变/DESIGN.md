---
version: "alpha"
name: "Grainy Gradient"
description: "颗粒渐变：深色界面，画布 #1c1626，主色 #ff8a5c，正文色 #f4f1f8，标题字体 'Söhne', 'Inter', system-ui, sans-serif，卡片圆角 22px。"
colors:
  primary: "#ff8a5c"
  background: "#1c1626"
  surface: "#241d31"
  text: "#f4f1f8"
  accent: "#7c6cf0"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Söhne', 'Inter', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Inter', system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Inter', system-ui, -apple-system, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "14px"
  lg: "22px"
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

# 颗粒渐变 · Grainy Gradient

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff8a5c |  |
| background | #1c1626 |  |
| surface | #241d31 |  |
| text | #f4f1f8 |  |
| accent | #7c6cf0 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Söhne', 'Inter', system-ui, sans-serif、'Inter', system-ui, -apple-system, sans-serif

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
| md | 14px |  |
| lg | 22px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff8a5c | #000000 |  | 14px | 16px |  |  |
| button-secondary | #7c6cf0 | #000000 |  | 14px | 16px |  |  |
| card | #241d31 | #FFFFFF |  | 22px | 24px |  |  |
| page | #1c1626 | #f4f1f8 |  |  | 16px |  |  |
