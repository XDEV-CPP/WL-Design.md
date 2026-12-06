---
version: "alpha"
name: "Acubi"
description: "韩系极简阿库比：深色界面，画布 #121316，主色 #c7ccd4，正文色 #f2f3f5，标题字体 'Helvetica Neue', 'Pretendard', sans-serif，卡片圆角 8px。"
colors:
  primary: "#c7ccd4"
  background: "#121316"
  surface: "#1c1e22"
  text: "#f2f3f5"
  accent: "#7dd3fc"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Helvetica Neue', 'Pretendard', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Helvetica Neue', 'Pretendard', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Helvetica Neue', 'Pretendard', system-ui, sans-serif"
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

# 韩系极简阿库比 · Acubi

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #c7ccd4 |  |
| background | #121316 |  |
| surface | #1c1e22 |  |
| text | #f2f3f5 |  |
| accent | #7dd3fc |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Helvetica Neue', 'Pretendard', sans-serif、'Helvetica Neue', 'Pretendard', system-ui, sans-serif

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
| button-primary | #c7ccd4 | #000000 |  | 4px | 16px |  |  |
| button-secondary | #7dd3fc | #000000 |  | 4px | 16px |  |  |
| card | #1c1e22 | #FFFFFF |  | 8px | 24px |  |  |
| page | #121316 | #f2f3f5 |  |  | 16px |  |  |
