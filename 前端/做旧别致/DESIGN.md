---
version: "alpha"
name: "Shabby Chic"
description: "做旧别致：浅色界面，画布 #D8D0E0，主色 #E8C4C4，标题字体 Lora，卡片圆角 18px。"
colors:
  primary: "#E8C4C4"
  secondary: "#FAF0E6"
  tertiary: "#C5D5C5"
  neutral: "#A4B8C4"
  surface: "#D8D0E0"
  accent: "#F0E6D6"
typography:
  h1:
    fontFamily: Lora
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Lora
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 6px
  md: 12px
  lg: 18px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 做旧别致 · Shabby Chic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E8C4C4 |  |
| secondary | #FAF0E6 |  |
| tertiary | #C5D5C5 |  |
| neutral | #A4B8C4 |  |
| surface | #D8D0E0 |  |
| accent | #F0E6D6 |  |

## 字体

字体族：Lora

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 6px |  |
| md | 12px |  |
| lg | 18px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E8C4C4 | #A4B8C4 |  | 6px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Lora — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- gentle blur on background images (3px),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
