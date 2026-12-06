---
version: "alpha"
name: "Raygun Gothic"
description: "射线枪哥特：深色界面，画布 #0b1e3d，主色 #ff5a36，正文色 #f2f6ff，标题字体 'Broadway', 'Futura', 'Arial Black', sans-serif，卡片圆角 999px。"
colors:
  primary: "#ff5a36"
  background: "#0b1e3d"
  surface: "#12315e"
  text: "#f2f6ff"
  accent: "#2ee6d0"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Broadway', 'Futura', 'Arial Black', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Century Gothic', 'Futura', 'Poppins', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Century Gothic', 'Futura', 'Poppins', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "12px"
  lg: "999px"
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

# 射线枪哥特 · Raygun Gothic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff5a36 |  |
| background | #0b1e3d |  |
| surface | #12315e |  |
| text | #f2f6ff |  |
| accent | #2ee6d0 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Broadway', 'Futura', 'Arial Black', sans-serif、'Century Gothic', 'Futura', 'Poppins', sans-serif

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
| sm | 4px |  |
| md | 12px |  |
| lg | 999px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff5a36 | #000000 |  | 12px | 16px |  |  |
| button-secondary | #2ee6d0 | #000000 |  | 12px | 16px |  |  |
| card | #12315e | #FFFFFF |  | 999px | 24px |  |  |
| page | #0b1e3d | #f2f6ff |  |  | 16px |  |  |
