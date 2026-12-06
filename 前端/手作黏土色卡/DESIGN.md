---
version: "alpha"
name: "Clay Artisanal Swatch"
description: "手作黏土色卡：浅色界面，画布 #84e7a5，主色 #faf9f7，标题字体 system-ui，卡片圆角 72px。"
colors:
  primary: "#faf9f7"
  secondary: "#000000"
  tertiary: "#ffffff"
  neutral: "#dad4c8"
  surface: "#84e7a5"
  accent: "#3bd3fd"
typography:
  h1:
    fontFamily: system-ui
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: system-ui
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: system-ui
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 24px
  md: 48px
  lg: 72px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 手作黏土色卡 · Clay Artisanal Swatch

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #faf9f7 |  |
| secondary | #000000 |  |
| tertiary | #ffffff |  |
| neutral | #dad4c8 |  |
| surface | #84e7a5 |  |
| accent | #3bd3fd |  |

## 字体

字体族：system-ui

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
| sm | 24px |  |
| md | 48px |  |
| lg | 72px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #faf9f7 | #dad4c8 |  | 24px | 12px |  |  |

## 其他参数

- UI Labels / Captions: system-ui — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Hover playful: rotateZ(-8deg) + translateY(-80%) + hard offset shadow (-7px). Radius generoso: 24px cards,
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Pill-shaped (9999px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Pill-shaped (9999px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- Do Radius generoso 24-40px
