---
version: "alpha"
name: "Synthwave"
description: "合成器浪潮：浅色界面，画布 #00FFFF，主色 #FF6B35，标题字体 Orbitron。"
colors:
  primary: "#FF6B35"
  secondary: "#FF1493"
  tertiary: "#2D1B69"
  neutral: "#1B1464"
  surface: "#00FFFF"
  accent: "#C0C0C0"
typography:
  h1:
    fontFamily: Orbitron
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Orbitron
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 2.0rem
  md: 4.0rem
  lg: 8.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 合成器浪潮 · Synthwave

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FF6B35 |  |
| secondary | #FF1493 |  |
| tertiary | #2D1B69 |  |
| neutral | #1B1464 |  |
| surface | #00FFFF |  |
| accent | #C0C0C0 |  |

## 字体

字体族：Orbitron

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

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FF6B35 | #1B1464 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Orbitron — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- neon monoline borders (1-2px with glow),
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
