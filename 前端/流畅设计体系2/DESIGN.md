---
version: "alpha"
name: "Fluent Design 2 (Fluent 2)"
description: "流畅设计体系2：浅色界面，画布 #f3f3f3，主色 #0f6cbd，正文色 #1b1b1b，标题字体 'Segoe UI Variable Display', 'Segoe UI', sans-serif，卡片圆角 12px。"
colors:
  primary: "#0f6cbd"
  background: "#f3f3f3"
  surface: "#f3f3f3"
  text: "#1b1b1b"
  accent: "#005fb8"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Segoe UI Variable Display', 'Segoe UI', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Segoe UI Variable', 'Segoe UI', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Segoe UI Variable', 'Segoe UI', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "8px"
  lg: "12px"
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

# 流畅设计体系2 · Fluent Design 2 (Fluent 2)

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0f6cbd |  |
| background | #f3f3f3 |  |
| surface | #f3f3f3 |  |
| text | #1b1b1b |  |
| accent | #005fb8 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Segoe UI Variable Display', 'Segoe UI', sans-serif、'Segoe UI Variable', 'Segoe UI', system-ui, sans-serif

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
| sm | 4px |  |
| md | 8px |  |
| lg | 12px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0f6cbd | #FFFFFF |  | 8px | 16px |  |  |
| button-secondary | #005fb8 | #FFFFFF |  | 8px | 16px |  |  |
| card | #f3f3f3 | #000000 |  | 12px | 24px |  |  |
| page | #f3f3f3 | #1b1b1b |  |  | 16px |  |  |
