---
version: "alpha"
name: "Daguerreotype"
description: "达盖尔银版：浅色界面，画布 #d9d2c4，主色 #4a4238，正文色 #2b2621，标题字体 'Playfair Display', 'Cormorant', serif，卡片圆角 40px。"
colors:
  primary: "#4a4238"
  background: "#d9d2c4"
  surface: "#eae5da"
  text: "#2b2621"
  accent: "#8a6d3a"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Playfair Display', 'Cormorant', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Cormorant', 'EB Garamond', serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Cormorant', 'EB Garamond', serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "10px"
  lg: "40px"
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

# 达盖尔银版 · Daguerreotype

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #4a4238 |  |
| background | #d9d2c4 |  |
| surface | #eae5da |  |
| text | #2b2621 |  |
| accent | #8a6d3a |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Playfair Display', 'Cormorant', serif、'Cormorant', 'EB Garamond', serif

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
| md | 10px |  |
| lg | 40px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #4a4238 | #FFFFFF |  | 10px | 16px |  |  |
| button-secondary | #8a6d3a | #FFFFFF |  | 10px | 16px |  |  |
| card | #eae5da | #000000 |  | 40px | 24px |  |  |
| page | #d9d2c4 | #2b2621 |  |  | 16px |  |  |
