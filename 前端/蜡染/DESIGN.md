---
version: "alpha"
name: "Batik"
description: "蜡染：浅色界面，画布 #f3e6cd，主色 #2c4a6e，正文色 #2b1c12，标题字体 'Marcellus', 'Cormorant Garamond', serif，卡片圆角 26px。"
colors:
  primary: "#2c4a6e"
  background: "#f3e6cd"
  surface: "#faf1de"
  text: "#2b1c12"
  accent: "#b5501f"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Marcellus', 'Cormorant Garamond', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Cormorant Garamond', 'Marcellus', system-ui, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Cormorant Garamond', 'Marcellus', system-ui, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "6px"
  md: "14px"
  lg: "26px"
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

# 蜡染 · Batik

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2c4a6e |  |
| background | #f3e6cd |  |
| surface | #faf1de |  |
| text | #2b1c12 |  |
| accent | #b5501f |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Marcellus', 'Cormorant Garamond', serif、'Cormorant Garamond', 'Marcellus', system-ui, serif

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
| sm | 6px |  |
| md | 14px |  |
| lg | 26px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #2c4a6e | #FFFFFF |  | 14px | 16px |  |  |
| button-secondary | #b5501f | #FFFFFF |  | 14px | 16px |  |  |
| card | #faf1de | #000000 |  | 26px | 24px |  |  |
| page | #f3e6cd | #2b1c12 |  |  | 16px |  |  |
