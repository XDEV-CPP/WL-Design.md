---
version: "alpha"
name: "Deconstructivism (Graphic)"
description: "解构主义平面：浅色界面，画布 #f0efe9，主色 #ff2d1f，正文色 #16151a，标题字体 'Univers', 'Franklin Gothic', system-ui, sans-serif，卡片圆角 0px。"
colors:
  primary: "#ff2d1f"
  background: "#f0efe9"
  surface: "#ffffff"
  text: "#16151a"
  accent: "#1c3fff"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Univers', 'Franklin Gothic', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Franklin Gothic', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Franklin Gothic', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "0px"
  md: "0px"
  lg: "0px"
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

# 解构主义平面 · Deconstructivism (Graphic)

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff2d1f |  |
| background | #f0efe9 |  |
| surface | #ffffff |  |
| text | #16151a |  |
| accent | #1c3fff |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Univers', 'Franklin Gothic', system-ui, sans-serif、'Franklin Gothic', 'Helvetica Neue', system-ui, sans-serif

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
| md | 0px |  |
| lg | 0px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff2d1f | #000000 |  | 0px | 16px |  |  |
| button-secondary | #1c3fff | #FFFFFF |  | 0px | 16px |  |  |
| card | #ffffff | #000000 |  | 0px | 24px |  |  |
| page | #f0efe9 | #16151a |  |  | 16px |  |  |
