---
version: "alpha"
name: "Normcore"
description: "极简寻常风：浅色界面，画布 #e9e7e2，主色 #4a5568，正文色 #2f2e2b，标题字体 -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif，卡片圆角 8px。"
colors:
  primary: "#4a5568"
  background: "#e9e7e2"
  surface: "#f5f4f1"
  text: "#2f2e2b"
  accent: "#7c8a99"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "4px"
  md: "6px"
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

# 极简寻常风 · Normcore

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #4a5568 |  |
| background | #e9e7e2 |  |
| surface | #f5f4f1 |  |
| text | #2f2e2b |  |
| accent | #7c8a99 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif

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
| md | 6px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #4a5568 | #FFFFFF |  | 6px | 16px |  |  |
| button-secondary | #7c8a99 | #000000 |  | 6px | 16px |  |  |
| card | #f5f4f1 | #000000 |  | 8px | 24px |  |  |
| page | #e9e7e2 | #2f2e2b |  |  | 16px |  |  |
