---
version: "alpha"
name: "GOV.UK Design System"
description: "英国政府设计系统：浅色界面，画布 #ffffff，主色 #00703c，正文色 #0b0c0c，标题字体 'GDS Transport', 'Helvetica Neue', Arial, sans-serif，卡片圆角 0px。"
colors:
  primary: "#00703c"
  background: "#ffffff"
  surface: "#f3f2f1"
  text: "#0b0c0c"
  accent: "#1d70b8"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'GDS Transport', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'GDS Transport', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'GDS Transport', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
spacing:
  sm: "10px"
  md: "20px"
  lg: "40px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "20px"
  button-secondary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: "20px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "30px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "20px"
---

# 英国政府设计系统 · GOV.UK Design System

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00703c |  |
| background | #ffffff |  |
| surface | #f3f2f1 |  |
| text | #0b0c0c |  |
| accent | #1d70b8 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'GDS Transport', 'Helvetica Neue', Arial, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：10px / 20px / 40px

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
| button-primary | #00703c | #FFFFFF |  | 0px | 20px |  |  |
| button-secondary | #1d70b8 | #FFFFFF |  | 0px | 20px |  |  |
| card | #f3f2f1 | #000000 |  | 0px | 30px |  |  |
| page | #ffffff | #0b0c0c |  |  | 20px |  |  |
