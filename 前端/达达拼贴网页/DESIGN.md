---
version: "alpha"
name: "Dadaist / Collage Web"
description: "达达拼贴网页：浅色界面，画布 #fff6ea，主色 #ff3b30，正文色 #101010，标题字体 'Times New Roman', 'Georgia', serif，卡片圆角 3px。"
colors:
  primary: "#ff3b30"
  background: "#fff6ea"
  surface: "#ffffff"
  text: "#101010"
  accent: "#0043ff"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Times New Roman', 'Georgia', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "2px"
  lg: "3px"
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

# 达达拼贴网页 · Dadaist / Collage Web

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff3b30 |  |
| background | #fff6ea |  |
| surface | #ffffff |  |
| text | #101010 |  |
| accent | #0043ff |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Times New Roman', 'Georgia', serif、'Helvetica Neue', Arial, sans-serif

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
| lg | 3px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff3b30 | #000000 |  | 2px | 16px |  |  |
| button-secondary | #0043ff | #FFFFFF |  | 2px | 16px |  |  |
| card | #ffffff | #000000 |  | 3px | 24px |  |  |
| page | #fff6ea | #101010 |  |  | 16px |  |  |
