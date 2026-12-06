---
version: "alpha"
name: "Terracota Mediterrâneo"
description: "地中海陶土：浅色界面，画布 #FFF8F0，主色 #C2452D，标题字体 DM Serif Display。"
colors:
  primary: "#C2452D"
  secondary: "#1565C0"
  tertiary: "#E8D5B7"
  neutral: "#6B7F3B"
  surface: "#FFF8F0"
  accent: "#D4956B"
typography:
  h1:
    fontFamily: DM Serif Display
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: DM Serif Display
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: DM Serif Display
    fontSize: 0.75rem
    fontWeight: 500
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 地中海陶土 · Terracota Mediterrâneo

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #C2452D |  |
| secondary | #1565C0 |  |
| tertiary | #E8D5B7 |  |
| neutral | #6B7F3B |  |
| surface | #FFF8F0 |  |
| accent | #D4956B |  |

## 字体

字体族：DM Serif Display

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

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #C2452D | #6B7F3B |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: DM Serif Display — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Base corner radius: 9999px.
- Primary Button: Rounded (50% 50% 0 0) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile
- 1.5px border in muted color.
- Cards: Rounded (50% 50% 0 0) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
