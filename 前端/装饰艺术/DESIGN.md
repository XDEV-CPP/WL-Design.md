---
version: "alpha"
name: "Art Deco"
description: "装饰艺术：深色界面，画布 #046307，主色 #0A0A0A，标题字体 Poiret One。"
colors:
  primary: "#0A0A0A"
  secondary: "#D4AF37"
  tertiary: "#1B2838"
  neutral: "#FFFFF0"
  surface: "#046307"
  accent: "#9B111E"
typography:
  h1:
    fontFamily: Poiret One
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Poiret One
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

# 装饰艺术 · Art Deco

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0A0A0A |  |
| secondary | #D4AF37 |  |
| tertiary | #1B2838 |  |
| neutral | #FFFFF0 |  |
| surface | #046307 |  |
| accent | #9B111E |  |

## 字体

字体族：Poiret One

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
| button-primary | #0A0A0A | #FFFFF0 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Poiret One — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- elegant fade transitions (400ms)
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
