---
version: "alpha"
name: "Silkpunk"
description: "丝绸朋克：浅色界面，画布 #f3ead9，主色 #a3282c，正文色 #2b241c，标题字体 'Noto Serif SC', 'Songti SC', Georgia, serif，卡片圆角 16px。"
colors:
  primary: "#a3282c"
  background: "#f3ead9"
  surface: "#faf6ec"
  text: "#2b241c"
  accent: "#4f7a67"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Noto Serif SC', 'Songti SC', Georgia, serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Noto Sans SC', 'Noto Sans', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Noto Sans SC', 'Noto Sans', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "14px"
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

# 丝绸朋克 · Silkpunk

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #a3282c |  |
| background | #f3ead9 |  |
| surface | #faf6ec |  |
| text | #2b241c |  |
| accent | #4f7a67 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Noto Serif SC', 'Songti SC', Georgia, serif、'Noto Sans SC', 'Noto Sans', system-ui, sans-serif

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
| md | 14px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #a3282c | #FFFFFF |  | 14px | 16px |  |  |
| button-secondary | #4f7a67 | #FFFFFF |  | 14px | 16px |  |  |
| card | #faf6ec | #000000 |  | 16px | 24px |  |  |
| page | #f3ead9 | #2b241c |  |  | 16px |  |  |
