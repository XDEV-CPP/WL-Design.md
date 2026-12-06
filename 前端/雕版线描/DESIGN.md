---
version: "alpha"
name: "Engraving / Line Art"
description: "雕版线描：浅色界面，画布 #f2ead9，主色 #5a2e12，正文色 #1c140b，标题字体 'Playfair Display', 'Didot', 'Georgia', serif，卡片圆角 3px。"
colors:
  primary: "#5a2e12"
  background: "#f2ead9"
  surface: "#ece1cb"
  text: "#1c140b"
  accent: "#8a6d3b"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Playfair Display', 'Didot', 'Georgia', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Freight Text', 'Georgia', 'Iowan Old Style', serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Freight Text', 'Georgia', 'Iowan Old Style', serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "2px"
  lg: "3px"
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

# 雕版线描 · Engraving / Line Art

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #5a2e12 |  |
| background | #f2ead9 |  |
| surface | #ece1cb |  |
| text | #1c140b |  |
| accent | #8a6d3b |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Playfair Display', 'Didot', 'Georgia', serif、'Freight Text', 'Georgia', 'Iowan Old Style', serif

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
| sm | 2px |  |
| md | 2px |  |
| lg | 3px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #5a2e12 | #FFFFFF |  | 2px | 16px |  |  |
| button-secondary | #8a6d3b | #FFFFFF |  | 2px | 16px |  |  |
| card | #ece1cb | #000000 |  | 3px | 24px |  |  |
| page | #f2ead9 | #1c140b |  |  | 16px |  |  |
