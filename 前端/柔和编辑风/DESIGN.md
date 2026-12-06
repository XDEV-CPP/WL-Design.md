---
version: "alpha"
name: "Soft Editorial"
description: "柔和编辑风：浅色界面，画布 #E8C9B6，主色 #F2EEDF，标题字体 Cormorant Garamond。"
colors:
  primary: "#F2EEDF"
  secondary: "#2A241B"
  tertiary: "#E1A4C2"
  neutral: "#D6DD63"
  surface: "#E8C9B6"
  accent: "#B7C7A8"
typography:
  h1:
    fontFamily: Cormorant Garamond
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Cormorant Garamond
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 2.0rem
  md: 4.0rem
  lg: 8.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 柔和编辑风 · Soft Editorial

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F2EEDF |  |
| secondary | #2A241B |  |
| tertiary | #E1A4C2 |  |
| neutral | #D6DD63 |  |
| surface | #E8C9B6 |  |
| accent | #B7C7A8 |  |

## 字体

字体族：Cormorant Garamond

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2.0rem / 4.0rem / 8.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #F2EEDF | #D6DD63 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Work Sans — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- 200ms),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Primary Button: 4px border-radius. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: 4px corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
- Do Whitespace generous — section gaps ≥ 5rem
