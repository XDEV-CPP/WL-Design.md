---
version: "alpha"
name: "Clockpunk"
description: "发条朋克：深色界面，画布 #3b2b1a，主色 #b08d4f，正文色 #f2e6cc，标题字体 'Cormorant Garamond', 'Trajan Pro', Georgia, serif，卡片圆角 12px。"
colors:
  primary: "#b08d4f"
  background: "#3b2b1a"
  surface: "#4f3a24"
  text: "#f2e6cc"
  accent: "#7a9e7e"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Cormorant Garamond', 'Trajan Pro', Georgia, serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Cormorant Garamond', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Cormorant Garamond', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "6px"
  lg: "12px"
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

# 发条朋克 · Clockpunk

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #b08d4f |  |
| background | #3b2b1a |  |
| surface | #4f3a24 |  |
| text | #f2e6cc |  |
| accent | #7a9e7e |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Cormorant Garamond', 'Trajan Pro', Georgia, serif、'Cormorant Garamond', Georgia, serif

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
| md | 6px |  |
| lg | 12px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #b08d4f | #000000 |  | 6px | 16px |  |  |
| button-secondary | #7a9e7e | #000000 |  | 6px | 16px |  |  |
| card | #4f3a24 | #FFFFFF |  | 12px | 24px |  |  |
| page | #3b2b1a | #f2e6cc |  |  | 16px |  |  |
