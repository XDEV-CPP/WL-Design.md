---
version: "alpha"
name: "macOS Vibrancy / Translucency"
description: "macOS半透明活力：浅色界面，画布 #dfe6ee，主色 #007aff，正文色 #1d1d1f，标题字体 -apple-system, 'SF Pro Display', system-ui, sans-serif，卡片圆角 14px。"
colors:
  primary: "#007aff"
  background: "#dfe6ee"
  surface: "#dfe6ee"
  text: "#1d1d1f"
  accent: "#ff9f0a"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "-apple-system, 'SF Pro Display', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "10px"
  lg: "14px"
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

# macOS半透明活力 · macOS Vibrancy / Translucency

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #007aff |  |
| background | #dfe6ee |  |
| surface | #dfe6ee |  |
| text | #1d1d1f |  |
| accent | #ff9f0a |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：-apple-system, 'SF Pro Display', system-ui, sans-serif、-apple-system, 'SF Pro Text', 'Helvetica Neue', system-ui, sans-serif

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
| md | 10px |  |
| lg | 14px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #007aff | #000000 |  | 10px | 16px |  |  |
| button-secondary | #ff9f0a | #000000 |  | 10px | 16px |  |  |
| card | #dfe6ee | #000000 |  | 14px | 24px |  |  |
| page | #dfe6ee | #1d1d1f |  |  | 16px |  |  |
