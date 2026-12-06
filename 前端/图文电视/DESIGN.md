---
version: "alpha"
name: "Teletext"
description: "图文电视：深色界面，画布 #000000，主色 #00ff00，正文色 #ffffff，标题字体 'Bedstead', 'Courier New', monospace，卡片圆角 0px。"
colors:
  primary: "#00ff00"
  background: "#000000"
  surface: "#000000"
  text: "#ffffff"
  accent: "#00ff00"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Bedstead', 'Courier New', monospace"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Bedstead', 'Courier New', monospace"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Bedstead', 'Courier New', monospace"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
spacing:
  sm: "16px"
  md: "24px"
  lg: "40px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "24px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "24px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "32px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "24px"
---

# 图文电视 · Teletext

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00ff00 |  |
| background | #000000 |  |
| surface | #000000 |  |
| text | #ffffff |  |
| accent | #00ff00 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Bedstead', 'Courier New', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：16px / 24px / 40px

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
| button-primary | #00ff00 | #000000 |  | 0px | 24px |  |  |
| button-secondary | #00ff00 | #000000 |  | 0px | 24px |  |  |
| card | #000000 | #FFFFFF |  | 0px | 32px |  |  |
| page | #000000 | #ffffff |  |  | 24px |  |  |
