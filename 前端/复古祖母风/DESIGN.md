---
version: "alpha"
name: "Grandmillennial"
description: "复古祖母风：浅色界面，画布 #faf3e8，主色 #b3435a，正文色 #3f2e22，标题字体 'Playfair Display', 'Cormorant Garamond', serif，卡片圆角 28px。"
colors:
  primary: "#b3435a"
  background: "#faf3e8"
  surface: "#fffaf1"
  text: "#3f2e22"
  accent: "#4f7a5c"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Playfair Display', 'Cormorant Garamond', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Libre Franklin', 'Century Gothic', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Libre Franklin', 'Century Gothic', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "16px"
  lg: "28px"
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

# 复古祖母风 · Grandmillennial

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #b3435a |  |
| background | #faf3e8 |  |
| surface | #fffaf1 |  |
| text | #3f2e22 |  |
| accent | #4f7a5c |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Playfair Display', 'Cormorant Garamond', serif、'Libre Franklin', 'Century Gothic', sans-serif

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
| md | 16px |  |
| lg | 28px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #b3435a | #FFFFFF |  | 16px | 16px |  |  |
| button-secondary | #4f7a5c | #FFFFFF |  | 16px | 16px |  |  |
| card | #fffaf1 | #000000 |  | 28px | 24px |  |  |
| page | #faf3e8 | #3f2e22 |  |  | 16px |  |  |
