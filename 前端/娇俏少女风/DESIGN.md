---
version: "alpha"
name: "Coquette"
description: "娇俏少女风：浅色界面，画布 #D8C4E8，主色 #FFD6E0，标题字体 Cormorant Garamond，卡片圆角 36px。"
colors:
  primary: "#FFD6E0"
  secondary: "#FFF8F0"
  tertiary: "#D4A0A0"
  neutral: "#F8F0F0"
  surface: "#D8C4E8"
  accent: "#D4C090"
typography:
  h1:
    fontFamily: Cormorant Garamond
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Cormorant Garamond
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 12px
  md: 24px
  lg: 36px
spacing:
  sm: 2.0rem
  md: 4.0rem
  lg: 8.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 娇俏少女风 · Coquette

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFD6E0 |  |
| secondary | #FFF8F0 |  |
| tertiary | #D4A0A0 |  |
| neutral | #F8F0F0 |  |
| surface | #D8C4E8 |  |
| accent | #D4C090 |  |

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 12px |  |
| md | 24px |  |
| lg | 36px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FFD6E0 | #F8F0F0 |  | 12px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Cormorant Garamond — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
