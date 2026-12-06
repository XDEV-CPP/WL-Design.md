---
version: "alpha"
name: "Android Holo"
description: "Android Holo界面：深色界面，画布 #000000，主色 #33b5e5，正文色 #e8f7fa，标题字体 'Roboto Condensed', 'Droid Sans', sans-serif，卡片圆角 2px。"
colors:
  primary: "#33b5e5"
  background: "#000000"
  surface: "#0c0f10"
  text: "#e8f7fa"
  accent: "#33b5e5"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Roboto Condensed', 'Droid Sans', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Roboto Condensed', 'Droid Sans', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Roboto Condensed', 'Droid Sans', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "2px"
  lg: "2px"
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

# Android Holo界面 · Android Holo

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #33b5e5 |  |
| background | #000000 |  |
| surface | #0c0f10 |  |
| text | #e8f7fa |  |
| accent | #33b5e5 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Roboto Condensed', 'Droid Sans', sans-serif、'Roboto Condensed', 'Droid Sans', 'Helvetica Neue', Arial, sans-serif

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
| sm | 0px |  |
| md | 2px |  |
| lg | 2px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #33b5e5 | #000000 |  | 2px | 16px |  |  |
| button-secondary | #33b5e5 | #000000 |  | 2px | 16px |  |  |
| card | #0c0f10 | #FFFFFF |  | 2px | 24px |  |  |
| page | #000000 | #e8f7fa |  |  | 16px |  |  |
