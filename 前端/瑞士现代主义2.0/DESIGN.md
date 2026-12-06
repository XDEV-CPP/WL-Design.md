---
version: "alpha"
name: "Swiss Modernism 2.0"
description: "瑞士现代主义2.0：，主色 #000000，标题字体 Inter/Helvetica。"
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  tertiary: "#F5F5F5"
typography:
  h1:
    fontFamily: Inter/Helvetica
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: Inter/Helvetica
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: Inter/Helvetica
    fontSize: 0.75rem
    fontWeight: 500
spacing:
  sm: 1.0rem
  md: 2.0rem
  lg: 4.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    padding: 12px
---

# 瑞士现代主义2.0 · Swiss Modernism 2.0

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| secondary | #FFFFFF |  |
| tertiary | #F5F5F5 |  |

## 字体

字体族：Inter/Helvetica

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.25rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |
| label-caps | 0.75rem | 500 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1.0rem / 2.0rem / 4.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 |  |  |  | 12px |  |  |

## 其他参数

- The 4px baseline grid.
- UI Labels / Captions: Inter/Helvetica — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
