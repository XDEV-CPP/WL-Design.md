---
version: "alpha"
name: "Bauhaus"
description: "包豪斯：深色界面，画布 #000000，主色 #E63946，标题字体 Josefin Sans，卡片圆角 8px。"
colors:
  primary: "#E63946"
  secondary: "#1D3557"
  tertiary: "#F4D35E"
  neutral: "#000000"
  surface: "#000000"
  accent: "#E8E8E8"
typography:
  h1:
    fontFamily: Josefin Sans
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Josefin Sans
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 2px
  md: 4px
  lg: 8px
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
  button-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 包豪斯 · Bauhaus

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E63946 |  |
| secondary | #1D3557 |  |
| tertiary | #F4D35E |  |
| neutral | #000000 |  |
| surface | #000000 |  |
| accent | #E8E8E8 |  |

## 字体

字体族：Josefin Sans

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
| sm | 2px |  |
| md | 4px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E63946 | #000000 |  | 2px | 12px |  |  |
| button-accent | #E8E8E8 | #000000 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Josefin Sans — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- clean sharp transitions (200ms),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
