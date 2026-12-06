---
version: "alpha"
name: "Stonepunk"
description: "石器朋克：浅色界面，画布 #d8c9a8，主色 #8a3b1f，正文色 #2c2013，标题字体 'Rock Salt', 'Kalam', 'Rockwell', serif，卡片圆角 9px。"
colors:
  primary: "#8a3b1f"
  background: "#d8c9a8"
  surface: "#cabb96"
  text: "#2c2013"
  accent: "#4a6b4a"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Rock Salt', 'Kalam', 'Rockwell', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Rockwell', 'Roboto Slab', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Rockwell', 'Roboto Slab', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "5px"
  lg: "9px"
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

# 石器朋克 · Stonepunk

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8a3b1f |  |
| background | #d8c9a8 |  |
| surface | #cabb96 |  |
| text | #2c2013 |  |
| accent | #4a6b4a |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Rock Salt', 'Kalam', 'Rockwell', serif、'Rockwell', 'Roboto Slab', Georgia, serif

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
| md | 5px |  |
| lg | 9px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8a3b1f | #FFFFFF |  | 5px | 16px |  |  |
| button-secondary | #4a6b4a | #FFFFFF |  | 5px | 16px |  |  |
| card | #cabb96 | #000000 |  | 9px | 24px |  |  |
| page | #d8c9a8 | #2c2013 |  |  | 16px |  |  |
