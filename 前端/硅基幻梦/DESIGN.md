---
version: "alpha"
name: "Silicon Dreams"
description: "硅基幻梦：深色界面，画布 #050b14，主色 #2fb8ff，正文色 #eaf4ff，标题字体 'Frutiger', 'Eurostile', 'Segoe UI', sans-serif，卡片圆角 20px。"
colors:
  primary: "#2fb8ff"
  background: "#050b14"
  surface: "#0d1b2a"
  text: "#eaf4ff"
  accent: "#6ee7ff"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Frutiger', 'Eurostile', 'Segoe UI', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Frutiger', 'Segoe UI', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Frutiger', 'Segoe UI', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "6px"
  md: "12px"
  lg: "20px"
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

# 硅基幻梦 · Silicon Dreams

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2fb8ff |  |
| background | #050b14 |  |
| surface | #0d1b2a |  |
| text | #eaf4ff |  |
| accent | #6ee7ff |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Frutiger', 'Eurostile', 'Segoe UI', sans-serif、'Frutiger', 'Segoe UI', system-ui, sans-serif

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
| sm | 6px |  |
| md | 12px |  |
| lg | 20px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #2fb8ff | #000000 |  | 12px | 16px |  |  |
| button-secondary | #6ee7ff | #000000 |  | 12px | 16px |  |  |
| card | #0d1b2a | #FFFFFF |  | 20px | 24px |  |  |
| page | #050b14 | #eaf4ff |  |  | 16px |  |  |
