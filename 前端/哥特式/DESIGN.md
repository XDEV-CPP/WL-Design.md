---
version: "alpha"
name: "Gothic"
description: "哥特式：深色界面，画布 #2D0A3E，主色 #0B0B0B，标题字体 UnifrakturMaguntia。"
colors:
  primary: "#0B0B0B"
  secondary: "#8B0000"
  tertiary: "#5A5A5A"
  neutral: "#E8E0D0"
  surface: "#2D0A3E"
  accent: "#0D1B2A"
typography:
  h1:
    fontFamily: UnifrakturMaguntia
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: UnifrakturMaguntia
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

# 哥特式 · Gothic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0B0B0B |  |
| secondary | #8B0000 |  |
| tertiary | #5A5A5A |  |
| neutral | #E8E0D0 |  |
| surface | #2D0A3E |  |
| accent | #0D1B2A |  |

## 字体

字体族：UnifrakturMaguntia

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
| button-primary | #0B0B0B | #E8E0D0 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: UnifrakturMaguntia — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- slow dramatic transitions (600ms)
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
