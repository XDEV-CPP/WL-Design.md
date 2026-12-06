---
version: "alpha"
name: "Ukiyo-e"
description: "浮世绘：浅色界面，画布 #eee3c8，主色 #1d4e89，正文色 #1c1a15，标题字体 'Zen Old Mincho', 'Shippori Mincho', serif，卡片圆角 2px。"
colors:
  primary: "#1d4e89"
  background: "#eee3c8"
  surface: "#f6ecd2"
  text: "#1c1a15"
  accent: "#b23a2e"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Zen Old Mincho', 'Shippori Mincho', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Zen Old Mincho', 'Noto Serif JP', 'Georgia', serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Zen Old Mincho', 'Noto Serif JP', 'Georgia', serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "2px"
  lg: "2px"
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

# 浮世绘 · Ukiyo-e

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1d4e89 |  |
| background | #eee3c8 |  |
| surface | #f6ecd2 |  |
| text | #1c1a15 |  |
| accent | #b23a2e |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Zen Old Mincho', 'Shippori Mincho', serif、'Zen Old Mincho', 'Noto Serif JP', 'Georgia', serif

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
| lg | 2px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1d4e89 | #FFFFFF |  | 2px | 16px |  |  |
| button-secondary | #b23a2e | #FFFFFF |  | 2px | 16px |  |  |
| card | #f6ecd2 | #000000 |  | 2px | 24px |  |  |
| page | #eee3c8 | #1c1a15 |  |  | 16px |  |  |
