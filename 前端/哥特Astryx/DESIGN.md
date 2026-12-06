---
version: "alpha"
name: "Astryx Gothic"
description: "哥特Astryx：深色界面，画布 #141A22，主色 #5A7A9A，标题字体 Gothic Display，卡片圆角 16px。"
colors:
  primary: "#5A7A9A"
  secondary: "#3A4A5C"
  tertiary: "#1E2830"
  neutral: "#C8CDD3"
  surface: "#141A22"
typography:
  h1:
    fontFamily: Gothic Display
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: Inter
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 8px
  md: 12px
  lg: 16px
spacing:
  sm: 1.0rem
  md: 1.5rem
  lg: 2.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: 12px
---

# 哥特Astryx · Astryx Gothic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #5A7A9A |  |
| secondary | #3A4A5C |  |
| tertiary | #1E2830 |  |
| neutral | #C8CDD3 |  |
| surface | #141A22 |  |

## 字体

字体族：Gothic Display、Inter

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.25rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |
| label-caps | 0.75rem | 500 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1.0rem / 1.5rem / 2.0rem

- Spacing scale: 0/2/4/6/8/12/16/20/24/28/32/36/40/44/48 px
- Radius: inner 8px, element 12px, container 16px, page 32px
- Element sizes: sm 28px, md 32px, lg 36px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 8px |  |
| md | 12px |  |
| lg | 16px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #5A7A9A | #C8CDD3 |  | 12px | 12px |  |  |

## 其他参数

- Scale: base 14px (0.875rem), ratio 1.2
