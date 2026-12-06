---
version: "alpha"
name: "U.S. Web Design System"
description: "美国政府网页设计体系：浅色界面，画布 #ffffff，主色 #005ea2，正文色 #1b1b1b，标题字体 'Public Sans', system-ui, sans-serif，卡片圆角 8px。"
colors:
  primary: "#005ea2"
  background: "#ffffff"
  surface: "#f0f0f0"
  text: "#1b1b1b"
  accent: "#b50909"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Public Sans', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Public Sans', system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Public Sans', system-ui, -apple-system, sans-serif"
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

# 美国政府网页设计体系 · U.S. Web Design System

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #005ea2 |  |
| background | #ffffff |  |
| surface | #f0f0f0 |  |
| text | #1b1b1b |  |
| accent | #b50909 |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Public Sans', system-ui, sans-serif、'Public Sans', system-ui, -apple-system, sans-serif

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
| button-primary | #005ea2 | #FFFFFF |  | 6px | 16px |  |  |
| button-secondary | #b50909 | #FFFFFF |  | 6px | 16px |  |  |
| card | #f0f0f0 | #000000 |  | 8px | 24px |  |  |
| page | #ffffff | #1b1b1b |  |  | 16px |  |  |
