---
version: "alpha"
name: "Soft 3D Illustration"
description: "柔和3D插画：浅色界面，画布 #eef1fb，主色 #6d5ae6，正文色 #2d2a45，标题字体 'Quicksand', 'Poppins', sans-serif，卡片圆角 32px。"
colors:
  primary: "#6d5ae6"
  background: "#eef1fb"
  surface: "#ffffff"
  text: "#2d2a45"
  accent: "#ff9e7d"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Quicksand', 'Poppins', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Inter', 'Quicksand', system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Inter', 'Quicksand', system-ui, -apple-system, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "16px"
  md: "24px"
  lg: "32px"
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

# 柔和3D插画 · Soft 3D Illustration

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6d5ae6 |  |
| background | #eef1fb |  |
| surface | #ffffff |  |
| text | #2d2a45 |  |
| accent | #ff9e7d |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Quicksand', 'Poppins', sans-serif、'Inter', 'Quicksand', system-ui, -apple-system, sans-serif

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
| sm | 16px |  |
| md | 24px |  |
| lg | 32px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #6d5ae6 | #FFFFFF |  | 24px | 16px |  |  |
| button-secondary | #ff9e7d | #000000 |  | 24px | 16px |  |  |
| card | #ffffff | #000000 |  | 32px | 24px |  |  |
| page | #eef1fb | #2d2a45 |  |  | 16px |  |  |
