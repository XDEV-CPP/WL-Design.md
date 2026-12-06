---
version: "alpha"
name: "Zen / Wabi-Sabi / Ma"
description: "禅意侘寂与间：浅色界面，画布 #f2ede4，主色 #7a4f36，正文色 #33302a，标题字体 'Shippori Mincho', serif，卡片圆角 18px。"
colors:
  primary: "#7a4f36"
  background: "#f2ede4"
  surface: "#e9e1d2"
  text: "#33302a"
  accent: "#566349"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Shippori Mincho', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Shippori Mincho', 'Noto Serif JP', 'Iowan Old Style', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Shippori Mincho', 'Noto Serif JP', 'Iowan Old Style', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "10px"
  lg: "18px"
spacing:
  sm: "12px"
  md: "28px"
  lg: "56px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "28px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "28px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "40px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "28px"
---

# 禅意侘寂与间 · Zen / Wabi-Sabi / Ma

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #7a4f36 |  |
| background | #f2ede4 |  |
| surface | #e9e1d2 |  |
| text | #33302a |  |
| accent | #566349 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Shippori Mincho', serif、'Shippori Mincho', 'Noto Serif JP', 'Iowan Old Style', Georgia, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：12px / 28px / 56px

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
| button-primary | #7a4f36 | #FFFFFF |  | 10px | 28px |  |  |
| button-secondary | #566349 | #FFFFFF |  | 10px | 28px |  |  |
| card | #e9e1d2 | #000000 |  | 18px | 40px |  |  |
| page | #f2ede4 | #33302a |  |  | 28px |  |  |
