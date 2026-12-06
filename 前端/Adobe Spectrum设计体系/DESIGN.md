---
version: "alpha"
name: "Adobe Spectrum"
description: "Adobe Spectrum设计体系：浅色界面，画布 #ffffff，主色 #1473e6，正文色 #1f1f1f，标题字体 'Adobe Clean', 'Source Sans Pro', system-ui, sans-serif，卡片圆角 16px。"
colors:
  primary: "#1473e6"
  background: "#ffffff"
  surface: "#f8f8f8"
  text: "#1f1f1f"
  accent: "#9256d9"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Adobe Clean', 'Source Sans Pro', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Adobe Clean', 'Source Sans Pro', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Adobe Clean', 'Source Sans Pro', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "8px"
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

# Adobe Spectrum设计体系 · Adobe Spectrum

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1473e6 |  |
| background | #ffffff |  |
| surface | #f8f8f8 |  |
| text | #1f1f1f |  |
| accent | #9256d9 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Adobe Clean', 'Source Sans Pro', system-ui, sans-serif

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
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1473e6 | #000000 |  | 8px | 16px |  |  |
| button-secondary | #9256d9 | #FFFFFF |  | 8px | 16px |  |  |
| card | #f8f8f8 | #000000 |  | 16px | 24px |  |  |
| page | #ffffff | #1f1f1f |  |  | 16px |  |  |
