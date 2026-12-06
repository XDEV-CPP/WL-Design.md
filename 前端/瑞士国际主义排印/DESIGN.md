---
version: "alpha"
name: "Swiss / International Typographic Style"
description: "瑞士国际主义排印：浅色界面，画布 #ffffff，主色 #e2001a，正文色 #111111，标题字体 'Helvetica Neue', Arial, sans-serif，卡片圆角 0px。"
colors:
  primary: "#e2001a"
  background: "#ffffff"
  surface: "#ffffff"
  text: "#111111"
  accent: "#000000"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Helvetica Neue', Arial, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Helvetica Neue', 'Akzidenz-Grotesk', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Helvetica Neue', 'Akzidenz-Grotesk', Arial, sans-serif"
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

# 瑞士国际主义排印 · Swiss / International Typographic Style

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e2001a |  |
| background | #ffffff |  |
| surface | #ffffff |  |
| text | #111111 |  |
| accent | #000000 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Helvetica Neue', Arial, sans-serif、'Helvetica Neue', 'Akzidenz-Grotesk', Arial, sans-serif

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
| button-primary | #e2001a | #FFFFFF |  | 0px | 32px |  |  |
| button-secondary | #000000 | #FFFFFF |  | 0px | 32px |  |  |
| card | #ffffff | #000000 |  | 0px | 48px |  |  |
| page | #ffffff | #111111 |  |  | 32px |  |  |
