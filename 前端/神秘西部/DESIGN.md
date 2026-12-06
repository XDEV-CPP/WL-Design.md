---
version: "alpha"
name: "Mystical Western"
description: "神秘西部：深色界面，画布 #5F7A4A，主色 #C2A878，标题字体 Rye，卡片圆角 8px。"
colors:
  primary: "#C2A878"
  secondary: "#191970"
  tertiary: "#E97451"
  neutral: "#FFD700"
  surface: "#5F7A4A"
  accent: "#C4C4D4"
typography:
  h1:
    fontFamily: Rye
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Rye
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 2px
  md: 4px
  lg: 8px
spacing:
  sm: 2.0rem
  md: 4.0rem
  lg: 8.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 神秘西部 · Mystical Western

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #C2A878 |  |
| secondary | #191970 |  |
| tertiary | #E97451 |  |
| neutral | #FFD700 |  |
| surface | #5F7A4A |  |
| accent | #C4C4D4 |  |

## 字体

字体族：Rye

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2.0rem / 4.0rem / 8.0rem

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
| button-primary | #C2A878 | #FFD700 |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Rye — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
