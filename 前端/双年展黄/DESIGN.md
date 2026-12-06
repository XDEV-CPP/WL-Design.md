---
version: "alpha"
name: "Biennale Yellow"
description: "双年展黄：浅色界面，画布 #F0DA7C，主色 #E9E5DB，标题字体 Instrument Serif。"
colors:
  primary: "#E9E5DB"
  secondary: "#1B2566"
  tertiary: "#F1EE2E"
  neutral: "#E26B4A"
  surface: "#F0DA7C"
typography:
  h1:
    fontFamily: Instrument Serif
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Instrument Serif
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 1.5rem
  md: 3.0rem
  lg: 6.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 双年展黄 · Biennale Yellow

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E9E5DB |  |
| secondary | #1B2566 |  |
| tertiary | #F1EE2E |  |
| neutral | #E26B4A |  |
| surface | #F0DA7C |  |

## 字体

字体族：Instrument Serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1.5rem / 3.0rem / 6.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E9E5DB | #E26B4A |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Archivo — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- smooth hover transitions (200-250ms),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: 4px border-radius. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: 4px corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
- Do Whitespace generous — section gaps ≥ 5rem
