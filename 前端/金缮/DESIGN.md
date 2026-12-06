---
version: "alpha"
name: "Kintsugi"
description: "金缮：深色界面，画布 #1c1a18，主色 #d4a53d，正文色 #f0e6d2，标题字体 Shippori Mincho, Noto Serif JP, serif，卡片圆角 18px。"
colors:
  primary: "#d4a53d"
  background: "#1c1a18"
  surface: "#262320"
  text: "#f0e6d2"
  accent: "#8a6a3a"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "Shippori Mincho, Noto Serif JP, serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "Noto Serif JP, Shippori Mincho, Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "Noto Serif JP, Shippori Mincho, Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "10px"
  lg: "18px"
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

# 金缮 · Kintsugi

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #d4a53d |  |
| background | #1c1a18 |  |
| surface | #262320 |  |
| text | #f0e6d2 |  |
| accent | #8a6a3a |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：Shippori Mincho, Noto Serif JP, serif、Noto Serif JP, Shippori Mincho, Georgia, serif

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
| md | 10px |  |
| lg | 18px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #d4a53d | #000000 |  | 10px | 16px |  |  |
| button-secondary | #8a6a3a | #FFFFFF |  | 10px | 16px |  |  |
| card | #262320 | #FFFFFF |  | 18px | 24px |  |  |
| page | #1c1a18 | #f0e6d2 |  |  | 16px |  |  |
