---
version: "alpha"
name: "Pixel Art 8-bit"
description: "8位像素艺术：浅色界面，画布 #F8D800，主色 #0D0D0D，标题字体 Press Start 2P，卡片圆角 8px。"
colors:
  primary: "#0D0D0D"
  secondary: "#00A800"
  tertiary: "#E40058"
  neutral: "#0058F8"
  surface: "#F8D800"
  accent: "#00E8D8"
typography:
  h1:
    fontFamily: Press Start 2P
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Press Start 2P
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 2px
  md: 4px
  lg: 8px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 8位像素艺术 · Pixel Art 8-bit

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0D0D0D |  |
| secondary | #00A800 |  |
| tertiary | #E40058 |  |
| neutral | #0058F8 |  |
| surface | #F8D800 |  |
| accent | #00E8D8 |  |

## 字体

字体族：Press Start 2P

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 2px |  |
| md | 4px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0D0D0D | #0058F8 |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Press Start 2P — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
