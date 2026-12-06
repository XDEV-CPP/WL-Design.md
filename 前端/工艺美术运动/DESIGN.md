---
version: "alpha"
name: "Arts & Crafts"
description: "工艺美术运动：浅色界面，画布 #ece2cd，主色 #7a2e2e，正文色 #2b2013，标题字体 'IM Fell English', 'Crimson Text', Georgia, serif，卡片圆角 6px。"
colors:
  primary: "#7a2e2e"
  background: "#ece2cd"
  surface: "#fbf5e6"
  text: "#2b2013"
  accent: "#4a6741"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'IM Fell English', 'Crimson Text', Georgia, serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Crimson Text', 'EB Garamond', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Crimson Text', 'EB Garamond', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "4px"
  lg: "6px"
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

# 工艺美术运动 · Arts & Crafts

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #7a2e2e |  |
| background | #ece2cd |  |
| surface | #fbf5e6 |  |
| text | #2b2013 |  |
| accent | #4a6741 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'IM Fell English', 'Crimson Text', Georgia, serif、'Crimson Text', 'EB Garamond', Georgia, serif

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
| sm | 3px |  |
| md | 4px |  |
| lg | 6px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #7a2e2e | #FFFFFF |  | 4px | 16px |  |  |
| button-secondary | #4a6741 | #FFFFFF |  | 4px | 16px |  |  |
| card | #fbf5e6 | #000000 |  | 6px | 24px |  |  |
| page | #ece2cd | #2b2013 |  |  | 16px |  |  |
