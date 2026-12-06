---
version: "alpha"
name: "McBling"
description: "千禧闪耀风：深色界面，画布 #2a0a1f，主色 #ff2ea6，正文色 #fff2fa，标题字体 'Curlz MT', 'Brush Script MT', cursive，卡片圆角 28px。"
colors:
  primary: "#ff2ea6"
  background: "#2a0a1f"
  surface: "#3d0f2c"
  text: "#fff2fa"
  accent: "#ffd23f"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Curlz MT', 'Brush Script MT', cursive"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Comic Sans MS', 'Chalkboard SE', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Comic Sans MS', 'Chalkboard SE', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "16px"
  lg: "28px"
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

# 千禧闪耀风 · McBling

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff2ea6 |  |
| background | #2a0a1f |  |
| surface | #3d0f2c |  |
| text | #fff2fa |  |
| accent | #ffd23f |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Curlz MT', 'Brush Script MT', cursive、'Comic Sans MS', 'Chalkboard SE', system-ui, sans-serif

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
| md | 16px |  |
| lg | 28px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff2ea6 | #000000 |  | 16px | 16px |  |  |
| button-secondary | #ffd23f | #000000 |  | 16px | 16px |  |  |
| card | #3d0f2c | #FFFFFF |  | 28px | 24px |  |  |
| page | #2a0a1f | #fff2fa |  |  | 16px |  |  |
