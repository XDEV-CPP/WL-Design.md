---
version: "alpha"
name: "Film Grain / Noise"
description: "胶片颗粒噪点：深色界面，画布 #211d1a，主色 #d98c4a，正文色 #f2ece2，标题字体 'Canela', 'Georgia', serif，卡片圆角 14px。"
colors:
  primary: "#d98c4a"
  background: "#211d1a"
  surface: "#2b2622"
  text: "#f2ece2"
  accent: "#7fa08f"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Canela', 'Georgia', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Suisse Int\\'l', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Suisse Int\\'l', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "8px"
  lg: "14px"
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

# 胶片颗粒噪点 · Film Grain / Noise

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #d98c4a |  |
| background | #211d1a |  |
| surface | #2b2622 |  |
| text | #f2ece2 |  |
| accent | #7fa08f |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Canela', 'Georgia', serif、'Suisse Int\\'l', 'Helvetica Neue', Arial, sans-serif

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
| lg | 14px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #d98c4a | #000000 |  | 8px | 16px |  |  |
| button-secondary | #7fa08f | #000000 |  | 8px | 16px |  |  |
| card | #2b2622 | #FFFFFF |  | 14px | 24px |  |  |
| page | #211d1a | #f2ece2 |  |  | 16px |  |  |
