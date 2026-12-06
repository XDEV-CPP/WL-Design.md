---
version: "alpha"
name: "Scene / Emo"
description: "情绪摇滚场景：深色界面，画布 #0a0a0c，主色 #ff2fb0，正文色 #f5f2fa，标题字体 'Jokerman', 'Impact', 'Trebuchet MS', sans-serif，卡片圆角 18px。"
colors:
  primary: "#ff2fb0"
  background: "#0a0a0c"
  surface: "#17151c"
  text: "#f5f2fa"
  accent: "#ccff00"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Jokerman', 'Impact', 'Trebuchet MS', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Comic Sans MS', 'Chalkboard SE', 'Trebuchet MS', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Comic Sans MS', 'Chalkboard SE', 'Trebuchet MS', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "10px"
  lg: "18px"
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

# 情绪摇滚场景 · Scene / Emo

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff2fb0 |  |
| background | #0a0a0c |  |
| surface | #17151c |  |
| text | #f5f2fa |  |
| accent | #ccff00 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Jokerman', 'Impact', 'Trebuchet MS', sans-serif、'Comic Sans MS', 'Chalkboard SE', 'Trebuchet MS', sans-serif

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
| md | 10px |  |
| lg | 18px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff2fb0 | #000000 |  | 10px | 16px |  |  |
| button-secondary | #ccff00 | #000000 |  | 10px | 16px |  |  |
| card | #17151c | #FFFFFF |  | 18px | 24px |  |  |
| page | #0a0a0c | #f5f2fa |  |  | 16px |  |  |
