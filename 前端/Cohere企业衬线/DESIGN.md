---
version: "alpha"
name: "Cohere Enterprise Serif"
description: "Cohere企业衬线：深色界面，画布 #212121，主色 #000000，标题字体 Georgia，卡片圆角 66px。"
colors:
  primary: "#000000"
  secondary: "#ffffff"
  tertiary: "#1863dc"
  neutral: "#d9d9dd"
  surface: "#212121"
  accent: "#93939f"
typography:
  h1:
    fontFamily: Georgia
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Georgia
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 22px
  md: 44px
  lg: 66px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# Cohere企业衬线 · Cohere Enterprise Serif

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| secondary | #ffffff |  |
| tertiary | #1863dc |  |
| neutral | #d9d9dd |  |
| surface | #212121 |  |
| accent | #93939f |  |

## 字体

字体族：Georgia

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
| sm | 22px |  |
| md | 44px |  |
| lg | 66px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #d9d9dd |  | 22px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Georgia — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Serif display para headlines com tracking negativo (-1.44px em 72px).
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Pill-shaped (9999px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Pill-shaped (9999px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
