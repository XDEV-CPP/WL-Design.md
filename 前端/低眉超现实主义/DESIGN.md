---
version: "alpha"
name: "Lowbrow / Pop Surrealism"
description: "低眉超现实主义：深色界面，画布 #17151f，主色 #ff5fa2，正文色 #f4eefc，标题字体 'Bungee', 'Baloo 2', 'Arial Rounded MT Bold', sans-serif，卡片圆角 32px。"
colors:
  primary: "#ff5fa2"
  background: "#17151f"
  surface: "#201c2c"
  text: "#f4eefc"
  accent: "#4fd8e0"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#000000"
typography:
  h1:
    fontFamily: "'Bungee', 'Baloo 2', 'Arial Rounded MT Bold', sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Baloo 2', 'Nunito', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Baloo 2', 'Nunito', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "6px"
  md: "16px"
  lg: "32px"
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

# 低眉超现实主义 · Lowbrow / Pop Surrealism

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff5fa2 |  |
| background | #17151f |  |
| surface | #201c2c |  |
| text | #f4eefc |  |
| accent | #4fd8e0 |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #000000 | accent 上的文字 |

## 字体

字体族：'Bungee', 'Baloo 2', 'Arial Rounded MT Bold', sans-serif、'Baloo 2', 'Nunito', system-ui, sans-serif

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
| sm | 6px |  |
| md | 16px |  |
| lg | 32px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff5fa2 | #000000 |  | 16px | 16px |  |  |
| button-secondary | #4fd8e0 | #000000 |  | 16px | 16px |  |  |
| card | #201c2c | #FFFFFF |  | 32px | 24px |  |  |
| page | #17151f | #f4eefc |  |  | 16px |  |  |
