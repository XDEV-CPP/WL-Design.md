---
version: "alpha"
name: "Estilo de Elegância Espacial"
description: "空间优雅风格：浅色界面，画布 #F0EAD6，主色 #1C1C1E，标题字体 -apple-system，卡片圆角 36px。"
colors:
  primary: "#1C1C1E"
  secondary: "#E0E0E0"
  tertiary: "#FFFFFF"
  neutral: "#000080"
  surface: "#F0EAD6"
  accent: "#E8C3BA"
typography:
  h1:
    fontFamily: "-apple-system"
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: "-apple-system"
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 12px
  md: 24px
  lg: 36px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 空间优雅风格 · Estilo de Elegância Espacial

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1C1C1E |  |
| secondary | #E0E0E0 |  |
| tertiary | #FFFFFF |  |
| neutral | #000080 |  |
| surface | #F0EAD6 |  |
| accent | #E8C3BA |  |

## 字体

字体族：-apple-system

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 12px |  |
| md | 24px |  |
| lg | 36px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1C1C1E | #000080 |  | 12px | 12px |  |  |

## 其他参数

- UI Labels / Captions: -apple-system — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
