---
version: "alpha"
name: "Winamp Skin"
description: "Winamp皮肤：深色界面，画布 #0c0d10，主色 #39ff6a，正文色 #d8dde3，标题字体 'Arial Narrow', 'Tahoma', sans-serif，卡片圆角 6px。"
colors:
  primary: "#39ff6a"
  background: "#0c0d10"
  surface: "#26292e"
  text: "#d8dde3"
  accent: "#ffb347"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Arial Narrow', 'Tahoma', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Arial', 'Tahoma', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Arial', 'Tahoma', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "3px"
  lg: "6px"
spacing:
  sm: "4px"
  md: "10px"
  lg: "22px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "10px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "10px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "16px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "10px"
---

# Winamp皮肤 · Winamp Skin

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #39ff6a |  |
| background | #0c0d10 |  |
| surface | #26292e |  |
| text | #d8dde3 |  |
| accent | #ffb347 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Arial Narrow', 'Tahoma', sans-serif、'Arial', 'Tahoma', sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 10px / 22px

- Collapse columns below 768px without horizontal overflow.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 2px |  |
| md | 3px |  |
| lg | 6px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #39ff6a | #000000 |  | 3px | 10px |  |  |
| button-secondary | #ffb347 | #000000 |  | 3px | 10px |  |  |
| card | #26292e | #FFFFFF |  | 6px | 16px |  |  |
| page | #0c0d10 | #d8dde3 |  |  | 10px |  |  |
