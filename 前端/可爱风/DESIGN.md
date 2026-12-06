---
version: "alpha"
name: "Kawaii"
description: "可爱风：浅色界面，画布 #B2F2BB，主色 #FFB6C1，标题字体 Quicksand，卡片圆角 84px。"
colors:
  primary: "#FFB6C1"
  secondary: "#ADD8E6"
  tertiary: "#FFFACD"
  neutral: "#FFF5F5"
  surface: "#B2F2BB"
  accent: "#D8B4FE"
typography:
  h1:
    fontFamily: Quicksand
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Quicksand
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 28px
  md: 56px
  lg: 84px
spacing:
  sm: 1.5rem
  md: 3.0rem
  lg: 6.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 可爱风 · Kawaii

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFB6C1 |  |
| secondary | #ADD8E6 |  |
| tertiary | #FFFACD |  |
| neutral | #FFF5F5 |  |
| surface | #B2F2BB |  |
| accent | #D8B4FE |  |

## 字体

字体族：Quicksand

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
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 28px |  |
| md | 56px |  |
| lg | 84px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FFB6C1 | #FFF5F5 |  | 28px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Quicksand — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Very rounded shapes (24-32px radius),
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
