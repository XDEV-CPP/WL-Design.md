---
version: "alpha"
name: "Material Design 3 / Material You"
description: "材质设计3：浅色界面，画布 #fef7ff，主色 #6750a4，正文色 #1d1b20，标题字体 'Roboto Flex', 'Roboto', system-ui, sans-serif，卡片圆角 16px。"
colors:
  primary: "#6750a4"
  background: "#fef7ff"
  surface: "#fef7ff"
  text: "#1d1b20"
  accent: "#6750a4"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Roboto Flex', 'Roboto', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Roboto', 'Roboto Flex', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Roboto', 'Roboto Flex', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "12px"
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

# 材质设计3 · Material Design 3 / Material You

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #6750a4 |  |
| background | #fef7ff |  |
| surface | #fef7ff |  |
| text | #1d1b20 |  |
| accent | #6750a4 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Roboto Flex', 'Roboto', system-ui, sans-serif、'Roboto', 'Roboto Flex', system-ui, sans-serif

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
| md | 12px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #6750a4 | #FFFFFF |  | 12px | 16px |  |  |
| button-secondary | #6750a4 | #FFFFFF |  | 12px | 16px |  |  |
| card | #fef7ff | #000000 |  | 16px | 24px |  |  |
| page | #fef7ff | #1d1b20 |  |  | 16px |  |  |
