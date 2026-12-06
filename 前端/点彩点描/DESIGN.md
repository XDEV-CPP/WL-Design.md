---
version: "alpha"
name: "Pointillism / Stipple Art"
description: "点彩点描：浅色界面，画布 #27AE60，主色 #FAF8F0，标题字体 Source Serif Pro，卡片圆角 8px。"
colors:
  primary: "#FAF8F0"
  secondary: "#1A1A1A"
  tertiary: "#2E5090"
  neutral: "#C0392B"
  surface: "#27AE60"
  accent: "#F1C40F"
typography:
  h1:
    fontFamily: Source Serif Pro
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Source Serif Pro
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

# 点彩点描 · Pointillism / Stipple Art

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FAF8F0 |  |
| secondary | #1A1A1A |  |
| tertiary | #2E5090 |  |
| neutral | #C0392B |  |
| surface | #27AE60 |  |
| accent | #F1C40F |  |

## 字体

字体族：Source Serif Pro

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
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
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
| button-primary | #FAF8F0 | #C0392B |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Source Serif Pro — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
