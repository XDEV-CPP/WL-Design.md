---
version: "alpha"
name: "Goth / Gothic"
description: "哥特暗黑：深色界面，画布 #0a0508，主色 #7a1128，正文色 #ece3e6，标题字体 'UnifrakturCook', 'Pirata One', 'Cinzel Decorative', serif，卡片圆角 6px。"
colors:
  primary: "#7a1128"
  background: "#0a0508"
  surface: "#150c11"
  text: "#ece3e6"
  accent: "#9c6b3f"
  on-primary: "#FFFFFF"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'UnifrakturCook', 'Pirata One', 'Cinzel Decorative', serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Cormorant Garamond', 'EB Garamond', Georgia, serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Cormorant Garamond', 'EB Garamond', Georgia, serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "4px"
  lg: "6px"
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

# 哥特暗黑 · Goth / Gothic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #7a1128 |  |
| background | #0a0508 |  |
| surface | #150c11 |  |
| text | #ece3e6 |  |
| accent | #9c6b3f |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'UnifrakturCook', 'Pirata One', 'Cinzel Decorative', serif、'Cormorant Garamond', 'EB Garamond', Georgia, serif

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
| lg | 6px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #7a1128 | #FFFFFF |  | 4px | 16px |  |  |
| button-secondary | #9c6b3f | #000000 |  | 4px | 16px |  |  |
| card | #150c11 | #FFFFFF |  | 6px | 24px |  |  |
| page | #0a0508 | #ece3e6 |  |  | 16px |  |  |
