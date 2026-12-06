---
version: "alpha"
name: "Ethereal"
description: "空灵：浅色界面，画布 #C9A0A0，主色 #F8E8E0，标题字体 Cormorant Garamond。"
colors:
  primary: "#F8E8E0"
  secondary: "#F0F0F5"
  tertiary: "#E6E0F3"
  neutral: "#D8D8E0"
  surface: "#C9A0A0"
  accent: "#D4C5A0"
typography:
  h1:
    fontFamily: Cormorant Garamond
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Cormorant Garamond
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 空灵 · Ethereal

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F8E8E0 |  |
| secondary | #F0F0F5 |  |
| tertiary | #E6E0F3 |  |
| neutral | #D8D8E0 |  |
| surface | #C9A0A0 |  |
| accent | #D4C5A0 |  |

## 字体

字体族：Cormorant Garamond

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #F8E8E0 | #D8D8E0 |  |  | 12px |  |  |

## 其他参数

- grain textures at 3-5% opacity,
- UI Labels / Captions: Cormorant Garamond — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- soft gaussian blur backgrounds (5-10px),
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Moderately rounded (0.75rem) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate
- 1.5px border in muted color.
- Cards: Moderately rounded (0.75rem) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
