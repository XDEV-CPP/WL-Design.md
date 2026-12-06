---
version: "alpha"
name: "Psychedelic Art"
description: "迷幻艺术：浅色界面，画布 #ff5f9e，主色 #00c2a8，正文色 #1a0b2e，标题字体 'Cooper Black', 'Baloo 2', cursive，卡片圆角 16px。"
colors:
  primary: "#00c2a8"
  background: "#ff5f9e"
  surface: "#ffe14d"
  text: "#1a0b2e"
  accent: "#6a1fd0"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Cooper Black', 'Baloo 2', cursive"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Cooper Black', 'Baloo 2', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Cooper Black', 'Baloo 2', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "12px"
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

# 迷幻艺术 · Psychedelic Art

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00c2a8 |  |
| background | #ff5f9e |  |
| surface | #ffe14d |  |
| text | #1a0b2e |  |
| accent | #6a1fd0 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Cooper Black', 'Baloo 2', cursive、'Cooper Black', 'Baloo 2', system-ui, sans-serif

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
| sm | 12px |  |
| md | 8px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #00c2a8 | #000000 |  | 8px | 16px |  |  |
| button-secondary | #6a1fd0 | #FFFFFF |  | 8px | 16px |  |  |
| card | #ffe14d | #000000 |  | 16px | 24px |  |  |
| page | #ff5f9e | #1a0b2e |  |  | 16px |  |  |

## 其他参数

- Radius scale: 12px, 40% 60% 55% 45% / 50% 40% 60% 50%, 60% 40% 30% 70% / 60% 30% 70% 40%.
