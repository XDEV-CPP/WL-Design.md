---
version: "alpha"
name: "Pulp Magazine Cover Art"
description: "廉价杂志封面：深色界面，画布 #1a1210，主色 #d4361f，正文色 #f5e6d3，标题字体 'Anton', 'Oswald', 'Arial Black', sans-serif，卡片圆角 10px。"
colors:
  primary: "#d4361f"
  background: "#1a1210"
  surface: "#241a17"
  text: "#f5e6d3"
  accent: "#f2b705"
  on-primary: "#FFFFFF"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Anton', 'Oswald', 'Arial Black', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'PT Sans', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'PT Sans', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "4px"
  lg: "10px"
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

# 廉价杂志封面 · Pulp Magazine Cover Art

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #d4361f |  |
| background | #1a1210 |  |
| surface | #241a17 |  |
| text | #f5e6d3 |  |
| accent | #f2b705 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Anton', 'Oswald', 'Arial Black', sans-serif、'PT Sans', 'Helvetica Neue', system-ui, sans-serif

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
| md | 4px |  |
| lg | 10px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #d4361f | #FFFFFF |  | 4px | 16px |  |  |
| button-secondary | #f2b705 | #000000 |  | 4px | 16px |  |  |
| card | #241a17 | #FFFFFF |  | 10px | 24px |  |  |
| page | #1a1210 | #f5e6d3 |  |  | 16px |  |  |
