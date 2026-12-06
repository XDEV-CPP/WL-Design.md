---
version: "alpha"
name: "Goblincore"
description: "小妖精核：深色界面，画布 #3a3222，主色 #7c9a4a，正文色 #f1ead2，标题字体 'Fredericka the Great', 'Amatic SC', 'Georgia', serif，卡片圆角 16px。"
colors:
  primary: "#7c9a4a"
  background: "#3a3222"
  surface: "#4a4128"
  text: "#f1ead2"
  accent: "#d4a72c"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Fredericka the Great', 'Amatic SC', 'Georgia', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Atkinson Hyperlegible', 'Nunito', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Atkinson Hyperlegible', 'Nunito', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "6px"
  md: "8px"
  lg: "16px"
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

# 小妖精核 · Goblincore

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #7c9a4a |  |
| background | #3a3222 |  |
| surface | #4a4128 |  |
| text | #f1ead2 |  |
| accent | #d4a72c |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Fredericka the Great', 'Amatic SC', 'Georgia', serif、'Atkinson Hyperlegible', 'Nunito', system-ui, sans-serif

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
| md | 8px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #7c9a4a | #000000 |  | 8px | 16px |  |  |
| button-secondary | #d4a72c | #000000 |  | 8px | 16px |  |  |
| card | #4a4128 | #FFFFFF |  | 16px | 24px |  |  |
| page | #3a3222 | #f1ead2 |  |  | 16px |  |  |

## 其他参数

- Radius scale: 6px, 40% 60% 55% 45% / 45% 40% 60% 55%, 55% 45% 40% 60% / 50% 55% 45% 50%.
