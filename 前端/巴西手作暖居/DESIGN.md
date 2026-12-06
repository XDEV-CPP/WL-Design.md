---
version: "alpha"
name: "Conforto Artesanal Brasileiro"
description: "巴西手作暖居：深色界面，画布 #CC5500，主色 #8B4513，标题字体 Playfair Display，卡片圆角 24px。"
colors:
  primary: "#8B4513"
  secondary: "#F5DEB3"
  tertiary: "#6B8E23"
  neutral: "#FFFFFF"
  surface: "#CC5500"
  accent: "#001F3F"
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
  sm: 8px
  md: 16px
  lg: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 巴西手作暖居 · Conforto Artesanal Brasileiro

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #8B4513 |  |
| secondary | #F5DEB3 |  |
| tertiary | #6B8E23 |  |
| neutral | #FFFFFF |  |
| surface | #CC5500 |  |
| accent | #001F3F |  |

## 字体

字体族：Playfair Display

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.25rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |
| label-caps | 0.75rem | 500 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 8px |  |
| md | 16px |  |
| lg | 24px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #8B4513 | #FFFFFF |  | 8px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Playfair Display — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
