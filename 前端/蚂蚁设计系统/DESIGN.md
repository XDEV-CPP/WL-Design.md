---
version: "alpha"
name: "Ant Design"
description: "蚂蚁设计系统：浅色界面，画布 #f5f5f5，主色 #1677ff，正文色 #1f1f1f，标题字体 -apple-system, 'Segoe UI', sans-serif，卡片圆角 8px。"
colors:
  primary: "#1677ff"
  background: "#f5f5f5"
  surface: "#ffffff"
  text: "#1f1f1f"
  accent: "#13c2c2"
  on-primary: "#000000"
  on-surface: "#000000"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "-apple-system, 'Segoe UI', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif"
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
  lg: "24px"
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

# 蚂蚁设计系统 · Ant Design

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1677ff |  |
| background | #f5f5f5 |  |
| surface | #ffffff |  |
| text | #1f1f1f |  |
| accent | #13c2c2 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #000000 | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：-apple-system, 'Segoe UI', sans-serif、-apple-system, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 4rem | 700 | 1.05 |  |  |
| body-md | 1rem | 400 | 1.6 |  |  |
| label-caps | 0.75rem | 600 |  | 0.06em |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 16px / 24px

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
| button-primary | #1677ff | #000000 |  | 6px | 16px |  |  |
| button-secondary | #13c2c2 | #000000 |  | 6px | 16px |  |  |
| card | #ffffff | #000000 |  | 8px | 20px |  |  |
| page | #f5f5f5 | #1f1f1f |  |  | 16px |  |  |
