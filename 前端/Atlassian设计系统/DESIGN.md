---
version: "alpha"
name: "Atlassian Design System"
description: "Atlassian设计系统：浅色界面，画布 #f7f8f9，主色 #0052cc，正文色 #172b4d，标题字体 'Charlie Sans', 'Segoe UI', system-ui, sans-serif，卡片圆角 10px。"
colors:
  primary: "#0052cc"
  background: "#f7f8f9"
  surface: "#ffffff"
  text: "#172b4d"
  accent: "#36b37e"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Charlie Sans', 'Segoe UI', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Charlie Sans', 'Segoe UI', system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Charlie Sans', 'Segoe UI', system-ui, -apple-system, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "3px"
  md: "6px"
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

# Atlassian设计系统 · Atlassian Design System

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0052cc |  |
| background | #f7f8f9 |  |
| surface | #ffffff |  |
| text | #172b4d |  |
| accent | #36b37e |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Charlie Sans', 'Segoe UI', system-ui, sans-serif、'Charlie Sans', 'Segoe UI', system-ui, -apple-system, sans-serif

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
| sm | 3px |  |
| md | 6px |  |
| lg | 10px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0052cc | #FFFFFF |  | 6px | 16px |  |  |
| button-secondary | #36b37e | #000000 |  | 6px | 16px |  |  |
| card | #ffffff | #000000 |  | 10px | 24px |  |  |
| page | #f7f8f9 | #172b4d |  |  | 16px |  |  |
