---
version: "alpha"
name: "Neoclassical Art"
description: "新古典艺术：深色界面，画布 #800020，主色 #FFFFF0，标题字体 Playfair Display，卡片圆角 8px。"
colors:
  primary: "#FFFFF0"
  secondary: "#CFB53B"
  tertiary: "#F5F5F0"
  neutral: "#1B1F3B"
  surface: "#800020"
  accent: "#556B2F"
typography:
  h1:
    fontFamily: Playfair Display
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: Playfair Display
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: Playfair Display
    fontSize: 0.75rem
    fontWeight: 500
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

# 新古典艺术 · Neoclassical Art

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFFFF0 |  |
| secondary | #CFB53B |  |
| tertiary | #F5F5F0 |  |
| neutral | #1B1F3B |  |
| surface | #800020 |  |
| accent | #556B2F |  |

## 字体

字体族：Playfair Display

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.25rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |
| label-caps | 0.75rem | 500 |  |  |  |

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
| button-primary | #FFFFF0 | #1B1F3B |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Playfair Display — 0.875rem, weight 500, slight letter-spacing
- smooth fade-in transitions (400ms)
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
