---
version: "alpha"
name: "Nostalgiacore"
description: "怀旧核：浅色界面，画布 #e8dcc8，主色 #c17a4e，正文色 #4a3d2c，标题字体 'Courier New', 'Trebuchet MS', monospace，卡片圆角 10px。"
colors:
  primary: "#c17a4e"
  background: "#e8dcc8"
  surface: "#f2e9d8"
  text: "#4a3d2c"
  accent: "#8a9a6b"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Courier New', 'Trebuchet MS', monospace"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Century Gothic', 'Trebuchet MS', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Century Gothic', 'Trebuchet MS', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "6px"
  lg: "10px"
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

# 怀旧核 · Nostalgiacore

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #c17a4e |  |
| background | #e8dcc8 |  |
| surface | #f2e9d8 |  |
| text | #4a3d2c |  |
| accent | #8a9a6b |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Courier New', 'Trebuchet MS', monospace、'Century Gothic', 'Trebuchet MS', system-ui, sans-serif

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
| sm | 3px |  |
| md | 6px |  |
| lg | 10px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #c17a4e | #000000 |  | 6px | 16px |  |  |
| button-secondary | #8a9a6b | #000000 |  | 6px | 16px |  |  |
| card | #f2e9d8 | #000000 |  | 10px | 24px |  |  |
| page | #e8dcc8 | #4a3d2c |  |  | 16px |  |  |
