---
version: "alpha"
name: "Googie"
description: "古奇未来建筑风：浅色界面，画布 #f5ede0，主色 #ff6b3d，正文色 #1f2a44，标题字体 'Broadway', 'Cooper Black', 'Futura', sans-serif，卡片圆角 16px。"
colors:
  primary: "#ff6b3d"
  background: "#f5ede0"
  surface: "#ffffff"
  text: "#1f2a44"
  accent: "#1fb6b0"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Broadway', 'Cooper Black', 'Futura', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Century Gothic', 'Avant Garde', 'Futura', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Century Gothic', 'Avant Garde', 'Futura', sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "8px"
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

# 古奇未来建筑风 · Googie

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff6b3d |  |
| background | #f5ede0 |  |
| surface | #ffffff |  |
| text | #1f2a44 |  |
| accent | #1fb6b0 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Broadway', 'Cooper Black', 'Futura', sans-serif、'Century Gothic', 'Avant Garde', 'Futura', sans-serif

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
| md | 8px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff6b3d | #000000 |  | 8px | 16px |  |  |
| button-secondary | #1fb6b0 | #000000 |  | 8px | 16px |  |  |
| card | #ffffff | #000000 |  | 16px | 24px |  |  |
| page | #f5ede0 | #1f2a44 |  |  | 16px |  |  |

## 其他参数

- Radius scale: 4px, 4px 24px 4px 24px, 8px 48px 8px 48px.
