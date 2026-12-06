---
version: "alpha"
name: "MiniMax Colorful Cards"
description: "多彩卡片：浅色界面，画布 #3b82f6，主色 #ffffff，标题字体 DM Sans，卡片圆角 60px。"
colors:
  primary: "#ffffff"
  secondary: "#222222"
  tertiary: "#1456f0"
  neutral: "#ea5ec1"
  surface: "#3b82f6"
  accent: "#181e25"
typography:
  h1:
    fontFamily: DM Sans
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: DM Sans
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 20px
  md: 40px
  lg: 60px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 多彩卡片 · MiniMax Colorful Cards

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffffff |  |
| secondary | #222222 |  |
| tertiary | #1456f0 |  |
| neutral | #ea5ec1 |  |
| surface | #3b82f6 |  |
| accent | #181e25 |  |

## 字体

字体族：DM Sans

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
| sm | 20px |  |
| md | 40px |  |
| lg | 60px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ffffff | #ea5ec1 |  | 20px | 12px |  |  |

## 其他参数

- UI Labels / Captions: DM Sans — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Pill nav (9999px) para navegação e toggles. Cards generosamente arredondados (20-24px). Hero 80px weight 500
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Pill-shaped (9999px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Pill-shaped (9999px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
