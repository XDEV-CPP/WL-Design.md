---
version: "alpha"
name: "Hyperpop Visuals"
description: "超流行视觉：深色界面，画布 #0d0018，主色 #ff2fd0，正文色 #fbf3ff，标题字体 'Rubik', 'Chrome Bold', 'Arial Black', sans-serif，卡片圆角 18px。"
colors:
  primary: "#ff2fd0"
  background: "#0d0018"
  surface: "#1a0330"
  text: "#fbf3ff"
  accent: "#2ff3ff"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Rubik', 'Chrome Bold', 'Arial Black', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Space Grotesk', 'Arial', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Space Grotesk', 'Arial', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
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

# 超流行视觉 · Hyperpop Visuals

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff2fd0 |  |
| background | #0d0018 |  |
| surface | #1a0330 |  |
| text | #fbf3ff |  |
| accent | #2ff3ff |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Rubik', 'Chrome Bold', 'Arial Black', sans-serif、'Space Grotesk', 'Arial', sans-serif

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
| lg | 18px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff2fd0 | #000000 |  | 10px | 16px |  |  |
| button-secondary | #2ff3ff | #000000 |  | 10px | 16px |  |  |
| card | #1a0330 | #FFFFFF |  | 18px | 24px |  |  |
| page | #0d0018 | #fbf3ff |  |  | 16px |  |  |
