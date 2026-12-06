---
version: "alpha"
name: "Vectordelia"
description: "矢量迷幻：浅色界面，画布 #eaf6ff，主色 #0ea5e9，正文色 #0b2545，标题字体 'Trebuchet MS', 'Segoe UI', sans-serif，卡片圆角 22px。"
colors:
  primary: "#0ea5e9"
  background: "#eaf6ff"
  surface: "#ffffff"
  text: "#0b2545"
  accent: "#ec4899"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Trebuchet MS', 'Segoe UI', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Myriad Pro', 'Segoe UI', -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Myriad Pro', 'Segoe UI', -apple-system, sans-serif"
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

# 矢量迷幻 · Vectordelia

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0ea5e9 |  |
| background | #eaf6ff |  |
| surface | #ffffff |  |
| text | #0b2545 |  |
| accent | #ec4899 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Trebuchet MS', 'Segoe UI', sans-serif、'Myriad Pro', 'Segoe UI', -apple-system, sans-serif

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
| button-primary | #0ea5e9 | #000000 |  | 14px | 16px |  |  |
| button-secondary | #ec4899 | #000000 |  | 14px | 16px |  |  |
| card | #ffffff | #000000 |  | 22px | 24px |  |  |
| page | #eaf6ff | #0b2545 |  |  | 16px |  |  |
