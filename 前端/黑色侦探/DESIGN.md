---
version: "alpha"
name: "Noir Detetive"
description: "黑色侦探：深色界面，画布 #5C0A0A，主色 #0F0F0F，标题字体 Special Elite。"
colors:
  primary: "#0F0F0F"
  secondary: "#4A4A4A"
  tertiary: "#E8C547"
  neutral: "#D4D4D4"
  surface: "#5C0A0A"
  accent: "#FF2D2D"
typography:
  h1:
    fontFamily: Special Elite
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Special Elite
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 黑色侦探 · Noir Detetive

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0F0F0F |  |
| secondary | #4A4A4A |  |
| tertiary | #E8C547 |  |
| neutral | #D4D4D4 |  |
| surface | #5C0A0A |  |
| accent | #FF2D2D |  |

## 字体

字体族：Special Elite

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0F0F0F | #D4D4D4 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Special Elite — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
