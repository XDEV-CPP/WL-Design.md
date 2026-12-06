---
version: "alpha"
name: "People's Platform (Block & Bold)"
description: "大众平台·粗块大胆：深色界面，画布 #0E0E14，主色 #2C2CDC，标题字体 Alfa Slab One。"
colors:
  primary: "#2C2CDC"
  secondary: "#F2A03A"
  tertiary: "#E83A2A"
  neutral: "#F4E9D6"
  surface: "#0E0E14"
typography:
  h1:
    fontFamily: Alfa Slab One
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Alfa Slab One
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 1.0rem
  md: 2.0rem
  lg: 4.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 大众平台·粗块大胆 · People's Platform (Block & Bold)

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2C2CDC |  |
| secondary | #F2A03A |  |
| tertiary | #E83A2A |  |
| neutral | #F4E9D6 |  |
| surface | #0E0E14 |  |

## 字体

字体族：Alfa Slab One

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1.0rem / 2.0rem / 4.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #2C2CDC | #F4E9D6 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: sans-serif — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- bold hover color shift (150ms),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: 0px border-radius. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: 0px corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
- Do Brutalist borders 2-3px solid applied
