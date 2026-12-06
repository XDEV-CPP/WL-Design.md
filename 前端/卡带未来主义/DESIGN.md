---
version: "alpha"
name: "Cassette Futurism"
description: "卡带未来主义：深色界面，画布 #CC0000，主色 #33FF00，标题字体 VT323。"
colors:
  primary: "#33FF00"
  secondary: "#D2B48C"
  tertiary: "#333333"
  neutral: "#FFB000"
  surface: "#CC0000"
  accent: "#999999"
typography:
  h1:
    fontFamily: VT323
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: VT323
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 4.0px
  md: 8.0px
  lg: 16.0px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 卡带未来主义 · Cassette Futurism

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #33FF00 |  |
| secondary | #D2B48C |  |
| tertiary | #333333 |  |
| neutral | #FFB000 |  |
| surface | #CC0000 |  |
| accent | #999999 |  |

## 字体

字体族：VT323

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4.0px / 8.0px / 16.0px

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #33FF00 | #FFB000 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: VT323 — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
