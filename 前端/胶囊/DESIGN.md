---
version: "alpha"
name: "Capsule"
description: "胶囊：浅色界面，画布 #C5B5E0，主色 #F5F5F0，标题字体 Bodoni Moda，卡片圆角 2997px。"
colors:
  primary: "#F5F5F0"
  secondary: "#1A1A1A"
  tertiary: "#E85D4E"
  neutral: "#C4D94E"
  surface: "#C5B5E0"
  accent: "#8BB4F7"
typography:
  h1:
    fontFamily: Bodoni Moda
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Bodoni Moda
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 999px
  md: 1998px
  lg: 2997px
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

# 胶囊 · Capsule

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F5F5F0 |  |
| secondary | #1A1A1A |  |
| tertiary | #E85D4E |  |
| neutral | #C4D94E |  |
| surface | #C5B5E0 |  |
| accent | #8BB4F7 |  |

## 字体

字体族：Bodoni Moda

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 999px |  |
| md | 1998px |  |
| lg | 2997px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #F5F5F0 | #C4D94E |  | 999px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Space Grotesk — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- smooth hover transitions (200-250ms),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
