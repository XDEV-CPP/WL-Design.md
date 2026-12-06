---
version: "alpha"
name: "Acanthus"
description: "茛苕叶纹饰：浅色界面，画布 #C67A4B，主色 #8C8C7A，标题字体 Cinzel，卡片圆角 8px。"
colors:
  primary: "#8C8C7A"
  secondary: "#A08C3A"
  tertiary: "#F2E8D0"
  neutral: "#2D3A2D"
  surface: "#C67A4B"
  accent: "#8B7355"
typography:
  h1:
    fontFamily: Cinzel
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Cinzel
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 2px
  md: 4px
  lg: 8px
spacing:
  sm: 2.5rem
  md: 5.0rem
  lg: 10.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 茛苕叶纹饰 · Acanthus

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8C8C7A |  |
| secondary | #A08C3A |  |
| tertiary | #F2E8D0 |  |
| neutral | #2D3A2D |  |
| surface | #C67A4B |  |
| accent | #8B7355 |  |

## 字体

字体族：Cinzel

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2.5rem / 5.0rem / 10.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 2px |  |
| md | 4px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8C8C7A | #2D3A2D |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Cinzel — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- smooth transitions (350ms)
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
