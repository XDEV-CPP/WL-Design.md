---
version: "alpha"
name: "Split Pastel"
description: "分割粉彩：浅色界面，画布 #f0f0c8，主色 #f5e6dc，标题字体 Outfit，卡片圆角 60px。"
colors:
  primary: "#f5e6dc"
  secondary: "#e4dff0"
  tertiary: "#1a1a1a"
  neutral: "#c8f0d8"
  surface: "#f0f0c8"
  accent: "#f0d4e0"
typography:
  h1:
    fontFamily: Outfit
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Outfit
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 20px
  md: 40px
  lg: 60px
spacing:
  sm: 6.0px
  md: 12.0px
  lg: 24.0px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 分割粉彩 · Split Pastel

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #f5e6dc |  |
| secondary | #e4dff0 |  |
| tertiary | #1a1a1a |  |
| neutral | #c8f0d8 |  |
| surface | #f0f0c8 |  |
| accent | #f0d4e0 |  |

## 字体

字体族：Outfit

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：6.0px / 12.0px / 24.0px

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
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
| button-primary | #f5e6dc | #c8f0d8 |  | 20px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Outfit — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- smooth transitions 250ms
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Pill-shaped (9999px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Pill-shaped (9999px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
