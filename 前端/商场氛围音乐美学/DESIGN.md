---
version: "alpha"
name: "Mallsoft"
description: "商场氛围音乐美学：深色界面，画布 #2f3b3a，主色 #d98fae，正文色 #f1ead9，标题字体 'Copperplate', 'Trebuchet MS', serif，卡片圆角 10px。"
colors:
  primary: "#d98fae"
  background: "#2f3b3a"
  surface: "#3d4c48"
  text: "#f1ead9"
  accent: "#6fb8ae"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Copperplate', 'Trebuchet MS', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Century Gothic', 'Trebuchet MS', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Century Gothic', 'Trebuchet MS', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "6px"
  lg: "10px"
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

# 商场氛围音乐美学 · Mallsoft

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #d98fae |  |
| background | #2f3b3a |  |
| surface | #3d4c48 |  |
| text | #f1ead9 |  |
| accent | #6fb8ae |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Copperplate', 'Trebuchet MS', serif、'Century Gothic', 'Trebuchet MS', system-ui, sans-serif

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
| md | 6px |  |
| lg | 10px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #d98fae | #000000 |  | 6px | 16px |  |  |
| button-secondary | #6fb8ae | #000000 |  | 6px | 16px |  |  |
| card | #3d4c48 | #FFFFFF |  | 10px | 24px |  |  |
| page | #2f3b3a | #f1ead9 |  |  | 16px |  |  |
