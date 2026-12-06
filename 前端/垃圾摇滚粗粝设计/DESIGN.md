---
version: "alpha"
name: "Grunge Design"
description: "垃圾摇滚粗粝设计：深色界面，画布 #1a1815，主色 #c1391f，正文色 #ece6d8，标题字体 'Oswald', 'Impact', 'Arial Narrow', sans-serif，卡片圆角 0px。"
colors:
  primary: "#c1391f"
  background: "#1a1815"
  surface: "#24211c"
  text: "#ece6d8"
  accent: "#d9b23c"
  on-primary: "#FFFFFF"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Oswald', 'Impact', 'Arial Narrow', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Courier New', 'Special Elite', monospace"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Courier New', 'Special Elite', monospace"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "2px"
  lg: "0px"
spacing:
  sm: "7px"
  md: "15px"
  lg: "30px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "15px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "15px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "22px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "15px"
---

# 垃圾摇滚粗粝设计 · Grunge Design

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #c1391f |  |
| background | #1a1815 |  |
| surface | #24211c |  |
| text | #ece6d8 |  |
| accent | #d9b23c |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Oswald', 'Impact', 'Arial Narrow', sans-serif、'Courier New', 'Special Elite', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：7px / 15px / 30px

- Collapse columns below 768px without horizontal overflow.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 0px |  |
| md | 2px |  |
| lg | 0px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #c1391f | #FFFFFF |  | 2px | 15px |  |  |
| button-secondary | #d9b23c | #000000 |  | 2px | 15px |  |  |
| card | #24211c | #FFFFFF |  | 0px | 22px |  |  |
| page | #1a1815 | #ece6d8 |  |  | 15px |  |  |
