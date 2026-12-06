---
version: "alpha"
name: "Dieselpunk"
description: "柴油朋克：深色界面，画布 #23201a，主色 #b5461f，正文色 #ece3cf，标题字体 'Bebas Neue', 'Oswald', sans-serif，卡片圆角 4px。"
colors:
  primary: "#b5461f"
  background: "#23201a"
  surface: "#2e2a22"
  text: "#ece3cf"
  accent: "#8a9a5b"
  on-primary: "#FFFFFF"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Bebas Neue', 'Oswald', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Oswald', 'Bebas Neue', 'Arial Narrow', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Oswald', 'Bebas Neue', 'Arial Narrow', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "3px"
  lg: "4px"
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

# 柴油朋克 · Dieselpunk

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #b5461f |  |
| background | #23201a |  |
| surface | #2e2a22 |  |
| text | #ece3cf |  |
| accent | #8a9a5b |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Bebas Neue', 'Oswald', sans-serif、'Oswald', 'Bebas Neue', 'Arial Narrow', sans-serif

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
| md | 3px |  |
| lg | 4px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #b5461f | #FFFFFF |  | 3px | 16px |  |  |
| button-secondary | #8a9a5b | #000000 |  | 3px | 16px |  |  |
| card | #2e2a22 | #FFFFFF |  | 4px | 24px |  |  |
| page | #23201a | #ece3cf |  |  | 16px |  |  |
