---
version: "alpha"
name: "ANSI / BBS Art"
description: "ANSI字符与BBS艺术：深色界面，画布 #000000，主色 #ff5555，正文色 #c0c0c0，标题字体 'Perfect DOS VGA 437', 'Courier New', monospace，卡片圆角 0px。"
colors:
  primary: "#ff5555"
  background: "#000000"
  surface: "#0a0a0a"
  text: "#c0c0c0"
  accent: "#55ffff"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Perfect DOS VGA 437', 'Courier New', monospace"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Perfect DOS VGA 437', 'Courier New', monospace"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Perfect DOS VGA 437', 'Courier New', monospace"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
spacing:
  sm: "2ch"
  md: "4ch"
  lg: "8ch"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "4ch"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "4ch"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "6ch"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "4ch"
---

# ANSI字符与BBS艺术 · ANSI / BBS Art

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff5555 |  |
| background | #000000 |  |
| surface | #0a0a0a |  |
| text | #c0c0c0 |  |
| accent | #55ffff |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Perfect DOS VGA 437', 'Courier New', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2ch / 4ch / 8ch

- Collapse columns below 768px without horizontal overflow.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 0px |  |
| md | 0px |  |
| lg | 0px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff5555 | #000000 |  | 0px | 4ch |  |  |
| button-secondary | #55ffff | #000000 |  | 0px | 4ch |  |  |
| card | #0a0a0a | #FFFFFF |  | 0px | 6ch |  |  |
| page | #000000 | #c0c0c0 |  |  | 4ch |  |  |
