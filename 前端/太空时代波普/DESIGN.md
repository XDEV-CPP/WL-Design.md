---
version: "alpha"
name: "Space Age Pop"
description: "太空时代波普：浅色界面，画布 #f4f2ec，主色 #e8542a，正文色 #1c1b17，标题字体 'Cooper Black', 'Baloo 2', 'Poppins', system-ui, sans-serif，卡片圆角 48px。"
colors:
  primary: "#e8542a"
  background: "#f4f2ec"
  surface: "#ffffff"
  text: "#1c1b17"
  accent: "#2f8fd4"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Cooper Black', 'Baloo 2', 'Poppins', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Century Gothic', 'Poppins', 'Futura', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Century Gothic', 'Poppins', 'Futura', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "12px"
  md: "24px"
  lg: "48px"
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

# 太空时代波普 · Space Age Pop

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e8542a |  |
| background | #f4f2ec |  |
| surface | #ffffff |  |
| text | #1c1b17 |  |
| accent | #2f8fd4 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Cooper Black', 'Baloo 2', 'Poppins', system-ui, sans-serif、'Century Gothic', 'Poppins', 'Futura', system-ui, sans-serif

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
| sm | 12px |  |
| md | 24px |  |
| lg | 48px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #e8542a | #000000 |  | 24px | 16px |  |  |
| button-secondary | #2f8fd4 | #000000 |  | 24px | 16px |  |  |
| card | #ffffff | #000000 |  | 48px | 24px |  |  |
| page | #f4f2ec | #1c1b17 |  |  | 16px |  |  |
