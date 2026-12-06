---
version: "alpha"
name: "8-Bit Orbit"
description: "8位像素轨道：深色界面，画布 #0A0E27，主色 #F0A6CA，标题字体 Tektur。"
colors:
  primary: "#F0A6CA"
  secondary: "#5EDCF4"
  tertiary: "#F4D03F"
  neutral: "#0F1B3D"
  surface: "#0A0E27"
  accent: "#E2D5F2"
typography:
  h1:
    fontFamily: Tektur
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Tektur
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

# 8位像素轨道 · 8-Bit Orbit

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F0A6CA |  |
| secondary | #5EDCF4 |  |
| tertiary | #F4D03F |  |
| neutral | #0F1B3D |  |
| surface | #0A0E27 |  |
| accent | #E2D5F2 |  |

## 字体

字体族：Tektur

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
| button-primary | #F0A6CA | #0F1B3D |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Chakra Petch — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- bold hover color shift (150ms),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: 0px border-radius. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: 0px corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
