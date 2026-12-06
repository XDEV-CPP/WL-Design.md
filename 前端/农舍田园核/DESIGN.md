---
version: "alpha"
name: "Farmhouse / Cottage Core"
description: "农舍田园核：浅色界面，画布 #DAA520，主色 #8B2500，标题字体 Merriweather，卡片圆角 12px。"
colors:
  primary: "#8B2500"
  secondary: "#FDF5E6"
  tertiary: "#8B6914"
  neutral: "#2E5A2E"
  surface: "#DAA520"
  accent: "#8E8E82"
typography:
  h1:
    fontFamily: Merriweather
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Merriweather
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 4px
  md: 8px
  lg: 12px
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

# 农舍田园核 · Farmhouse / Cottage Core

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8B2500 |  |
| secondary | #FDF5E6 |  |
| tertiary | #8B6914 |  |
| neutral | #2E5A2E |  |
| surface | #DAA520 |  |
| accent | #8E8E82 |  |

## 字体

字体族：Merriweather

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
| sm | 4px |  |
| md | 8px |  |
| lg | 12px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8B2500 | #2E5A2E |  | 4px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Merriweather — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- rustic thick borders (3px),
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
