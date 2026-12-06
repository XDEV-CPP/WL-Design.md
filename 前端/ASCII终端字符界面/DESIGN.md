---
version: "alpha"
name: "ASCII / Terminal / TUI"
description: "ASCII终端字符界面：深色界面，画布 #0a0e0a，主色 #33ff66，正文色 #33ff66，标题字体 'IBM Plex Mono', monospace，卡片圆角 0px。"
colors:
  primary: "#33ff66"
  background: "#0a0e0a"
  surface: "#0f150f"
  text: "#33ff66"
  accent: "#ffb000"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'IBM Plex Mono', monospace"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'IBM Plex Mono', 'Courier New', monospace"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'IBM Plex Mono', 'Courier New', monospace"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
spacing:
  sm: "1ch"
  md: "2ch"
  lg: "4ch"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "2ch"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "2ch"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "3ch"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "2ch"
---

# ASCII终端字符界面 · ASCII / Terminal / TUI

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #33ff66 |  |
| background | #0a0e0a |  |
| surface | #0f150f |  |
| text | #33ff66 |  |
| accent | #ffb000 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'IBM Plex Mono', monospace、'IBM Plex Mono', 'Courier New', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1ch / 2ch / 4ch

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
| button-primary | #33ff66 | #000000 |  | 0px | 2ch |  |  |
| button-secondary | #ffb000 | #000000 |  | 0px | 2ch |  |  |
| card | #0f150f | #FFFFFF |  | 0px | 3ch |  |  |
| page | #0a0e0a | #33ff66 |  |  | 2ch |  |  |
