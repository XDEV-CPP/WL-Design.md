---
version: "alpha"
name: "Laserwave / Darksynth"
description: "暗黑合成器激光波：深色界面，画布 #0a0014，主色 #ff2b53，正文色 #f5e9ff，标题字体 'Orbitron', 'Rajdhani', system-ui, sans-serif，卡片圆角 8px。"
colors:
  primary: "#ff2b53"
  background: "#0a0014"
  surface: "#170a2e"
  text: "#f5e9ff"
  accent: "#9b30ff"
  on-primary: "#000000"
  on-surface: "#FFFFFF"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: "'Orbitron', 'Rajdhani', system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: "700"
    lineHeight: "1.05"
  body-md:
    fontFamily: "'Rajdhani', 'Barlow Condensed', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: "400"
    lineHeight: "1.6"
  label-caps:
    fontFamily: "'Rajdhani', 'Barlow Condensed', system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: "600"
    letterSpacing: "0.06em"
rounded:
  sm: "2px"
  md: "4px"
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

# 暗黑合成器激光波 · Laserwave / Darksynth

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff2b53 |  |
| background | #0a0014 |  |
| surface | #170a2e |  |
| text | #f5e9ff |  |
| accent | #9b30ff |  |
| on-primary | #000000 | primary 上的文字 |
| on-surface | #FFFFFF | surface 上的文字 |
| on-accent | #FFFFFF | accent 上的文字 |

## 字体

字体族：'Orbitron', 'Rajdhani', system-ui, sans-serif、'Rajdhani', 'Barlow Condensed', system-ui, sans-serif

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
| sm | 2px |  |
| md | 4px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff2b53 | #000000 |  | 4px | 16px |  |  |
| button-secondary | #9b30ff | #FFFFFF |  | 4px | 16px |  |  |
| card | #170a2e | #FFFFFF |  | 8px | 24px |  |  |
| page | #0a0014 | #f5e9ff |  |  | 16px |  |  |
