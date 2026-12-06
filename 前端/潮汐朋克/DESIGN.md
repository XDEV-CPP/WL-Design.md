---
version: "alpha"
name: "Tidalpunk"
description: "潮汐朋克：深色界面，画布 #0a3d3f，主色 #22b8a3，正文色 #e8f6f3，标题字体 'Space Grotesk', 'Poppins', sans-serif，卡片圆角 22px。"
colors:
  primary: "#22b8a3"
  background: "#0a3d3f"
  surface: "#0f4d4f"
  text: "#e8f6f3"
  accent: "#d9a441"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Space Grotesk', 'Poppins', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Space Grotesk', 'Inter', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Space Grotesk', 'Inter', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "14px"
  lg: "22px"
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

# 潮汐朋克 · Tidalpunk

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #22b8a3 |  |
| background | #0a3d3f |  |
| surface | #0f4d4f |  |
| text | #e8f6f3 |  |
| accent | #d9a441 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Space Grotesk', 'Poppins', sans-serif、'Space Grotesk', 'Inter', system-ui, sans-serif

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
| sm | 8px |  |
| md | 14px |  |
| lg | 22px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #22b8a3 | #000000 |  | 14px | 16px |  |  |
| button-secondary | #d9a441 | #000000 |  | 14px | 16px |  |  |
| card | #0f4d4f | #FFFFFF |  | 22px | 24px |  |  |
| page | #0a3d3f | #e8f6f3 |  |  | 16px |  |  |
