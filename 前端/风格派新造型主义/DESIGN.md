---
version: "alpha"
name: "De Stijl / Neoplasticism"
description: "风格派新造型主义：浅色界面，画布 #f7f7f2，主色 #d40000，正文色 #0d0d0d，标题字体 'Archivo Black', 'Futura', sans-serif，卡片圆角 0px。"
colors:
  primary: "#d40000"
  background: "#f7f7f2"
  surface: "#ffffff"
  text: "#0d0d0d"
  accent: "#0000c8"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Archivo Black', 'Futura', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Futura', 'Century Gothic', 'Poppins', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Futura', 'Century Gothic', 'Poppins', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
spacing:
  sm: "16px"
  md: "32px"
  lg: "64px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "32px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "32px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "48px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "32px"
---

# 风格派新造型主义 · De Stijl / Neoplasticism

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #d40000 |  |
| background | #f7f7f2 |  |
| surface | #ffffff |  |
| text | #0d0d0d |  |
| accent | #0000c8 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Archivo Black', 'Futura', sans-serif、'Futura', 'Century Gothic', 'Poppins', sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：16px / 32px / 64px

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
| button-primary | #d40000 | #FFFFFF |  | 0px | 32px |  |  |
| button-secondary | #0000c8 | #FFFFFF |  | 0px | 32px |  |  |
| card | #ffffff | #000000 |  | 0px | 48px |  |  |
| page | #f7f7f2 | #0d0d0d |  |  | 32px |  |  |
