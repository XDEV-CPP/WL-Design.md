---
version: "alpha"
name: "Postmodern Graphic Design"
description: "后现代平面设计：浅色界面，画布 #efe9df，主色 #e0247a，正文色 #17171a，标题字体 Georgia, 'Times New Roman', serif，卡片圆角 16px。"
colors:
  primary: "#e0247a"
  background: "#efe9df"
  surface: "#ffffff"
  text: "#17171a"
  accent: "#2b6df0"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "Georgia, 'Times New Roman', serif"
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

# 后现代平面设计 · Postmodern Graphic Design

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e0247a |  |
| background | #efe9df |  |
| surface | #ffffff |  |
| text | #17171a |  |
| accent | #2b6df0 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：Georgia, 'Times New Roman', serif、'Helvetica Neue', Arial, sans-serif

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
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #e0247a | #000000 |  | 2px | 16px |  |  |
| button-secondary | #2b6df0 | #FFFFFF |  | 2px | 16px |  |  |
| card | #ffffff | #000000 |  | 16px | 24px |  |  |
| page | #efe9df | #17171a |  |  | 16px |  |  |

## 其他参数

- Radius scale: 0px, 2px, 999px 4px 999px 4px.
