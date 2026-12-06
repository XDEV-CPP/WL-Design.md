---
version: "alpha"
name: "Origami Geométrico"
description: "几何折纸：浅色界面，画布 #87CEEB，主色 #FAFAFA，标题字体 Poppins。"
colors:
  primary: "#FAFAFA"
  secondary: "#B0B0B0"
  tertiary: "#1A1A1A"
  neutral: "#FF6B6B"
  surface: "#87CEEB"
  accent: "#A8D5BA"
typography:
  h1:
    fontFamily: Poppins
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Poppins
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 几何折纸 · Origami Geométrico

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FAFAFA |  |
| secondary | #B0B0B0 |  |
| tertiary | #1A1A1A |  |
| neutral | #FF6B6B |  |
| surface | #87CEEB |  |
| accent | #A8D5BA |  |

## 字体

字体族：Poppins

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FAFAFA | #FF6B6B |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Poppins — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Sharp edges (0px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
