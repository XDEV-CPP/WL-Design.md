---
version: "alpha"
name: "Light Academia"
description: "明亮学院派：浅色界面，画布 #f7f0e3，主色 #a97142，正文色 #3b3226，标题字体 'Playfair Display', 'Cormorant Garamond', serif，卡片圆角 8px。"
colors:
  primary: "#a97142"
  background: "#f7f0e3"
  surface: "#fffdf7"
  text: "#3b3226"
  accent: "#7c8b5f"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Playfair Display', 'Cormorant Garamond', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Lora', 'Cormorant Garamond', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Lora', 'Cormorant Garamond', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "4px"
  lg: "8px"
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

# 明亮学院派 · Light Academia

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #a97142 |  |
| background | #f7f0e3 |  |
| surface | #fffdf7 |  |
| text | #3b3226 |  |
| accent | #7c8b5f |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Playfair Display', 'Cormorant Garamond', serif、'Lora', 'Cormorant Garamond', Georgia, serif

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
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #a97142 | #000000 |  | 4px | 16px |  |  |
| button-secondary | #7c8b5f | #000000 |  | 4px | 16px |  |  |
| card | #fffdf7 | #000000 |  | 8px | 24px |  |  |
| page | #f7f0e3 | #3b3226 |  |  | 16px |  |  |
