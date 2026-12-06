---
version: "alpha"
name: "Tiki / Tropical"
description: "提基热带：浅色界面，画布 #f2d9a8，主色 #e0631f，正文色 #2e1a0f，标题字体 'Bungee', 'Baloo 2', cursive，卡片圆角 20px。"
colors:
  primary: "#e0631f"
  background: "#f2d9a8"
  surface: "#f8e6c4"
  text: "#2e1a0f"
  accent: "#1f7a6c"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Bungee', 'Baloo 2', cursive"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Poppins', 'Futura', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Poppins', 'Futura', system-ui, sans-serif"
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

# 提基热带 · Tiki / Tropical

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e0631f |  |
| background | #f2d9a8 |  |
| surface | #f8e6c4 |  |
| text | #2e1a0f |  |
| accent | #1f7a6c |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Bungee', 'Baloo 2', cursive、'Poppins', 'Futura', system-ui, sans-serif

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
| button-primary | #e0631f | #000000 |  | 12px | 16px |  |  |
| button-secondary | #1f7a6c | #FFFFFF |  | 12px | 16px |  |  |
| card | #f8e6c4 | #000000 |  | 20px | 24px |  |  |
| page | #f2d9a8 | #2e1a0f |  |  | 16px |  |  |
