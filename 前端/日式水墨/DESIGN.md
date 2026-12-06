---
version: "alpha"
name: "Sumi-e (Japanese Ink Wash)"
description: "日式水墨：浅色界面，画布 #f4efe4，主色 #232323，正文色 #1c1c1c，标题字体 'Zen Old Mincho', 'Shippori Mincho', serif，卡片圆角 14px。"
colors:
  primary: "#232323"
  background: "#f4efe4"
  surface: "#faf6ec"
  text: "#1c1c1c"
  accent: "#b13d2c"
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
    fontFamily: "'Shippori Mincho', 'Noto Serif JP', 'Zen Old Mincho', serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Shippori Mincho', 'Noto Serif JP', 'Zen Old Mincho', serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "6px"
  lg: "14px"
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

# 日式水墨 · Sumi-e (Japanese Ink Wash)

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #232323 |  |
| background | #f4efe4 |  |
| surface | #faf6ec |  |
| text | #1c1c1c |  |
| accent | #b13d2c |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Zen Old Mincho', 'Shippori Mincho', serif、'Shippori Mincho', 'Noto Serif JP', 'Zen Old Mincho', serif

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
| sm | 2px |  |
| md | 6px |  |
| lg | 14px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #232323 | #FFFFFF |  | 6px | 16px |  |  |
| button-secondary | #b13d2c | #FFFFFF |  | 6px | 16px |  |  |
| card | #faf6ec | #000000 |  | 14px | 24px |  |  |
| page | #f4efe4 | #1c1c1c |  |  | 16px |  |  |
