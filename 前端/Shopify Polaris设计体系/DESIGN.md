---
version: "alpha"
name: "Shopify Polaris"
description: "Shopify Polaris设计体系：浅色界面，画布 #f1f2f4，主色 #008060，正文色 #1a1c1d，标题字体 -apple-system, 'Segoe UI', system-ui, sans-serif，卡片圆角 12px。"
colors:
  primary: "#008060"
  background: "#f1f2f4"
  surface: "#ffffff"
  text: "#1a1c1d"
  accent: "#2c6ecb"
  on-primary: "#FFFFFF"
  on-surface: "#000000"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "-apple-system, 'Segoe UI', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "-apple-system, 'Segoe UI', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "-apple-system, 'Segoe UI', 'Helvetica Neue', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "6px"
  md: "8px"
  lg: "12px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "28px"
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
    padding: "20px"
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    padding: "16px"
---

# Shopify Polaris设计体系 · Shopify Polaris

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #008060 |  |
| background | #f1f2f4 |  |
| surface | #ffffff |  |
| text | #1a1c1d |  |
| accent | #2c6ecb |  |
| on-primary | #FFFFFF | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：-apple-system, 'Segoe UI', system-ui, sans-serif、-apple-system, 'Segoe UI', 'Helvetica Neue', system-ui, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 16px / 28px

- Collapse columns below 768px without horizontal overflow.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 6px |  |
| md | 8px |  |
| lg | 12px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #008060 | #FFFFFF |  | 8px | 16px |  |  |
| button-secondary | #2c6ecb | #FFFFFF |  | 8px | 16px |  |  |
| card | #ffffff | #000000 |  | 12px | 20px |  |  |
| page | #f1f2f4 | #1a1c1d |  |  | 16px |  |  |
