---
version: "alpha"
name: "VoltAgent Terminal Emerald"
description: "终端祖母绿：浅色界面，画布 #2fd6a1，主色 #050507，标题字体 system-ui for headings，卡片圆角 24px。"
colors:
  primary: "#050507"
  secondary: "#101010"
  tertiary: "#00d992"
  neutral: "#f2f2f2"
  surface: "#2fd6a1"
  accent: "#3d3a39"
typography:
  h1:
    fontFamily: system-ui for headings
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: system-ui for headings
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: system-ui for headings
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 8px
  md: 16px
  lg: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 终端祖母绿 · VoltAgent Terminal Emerald

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #050507 |  |
| secondary | #101010 |  |
| tertiary | #00d992 |  |
| neutral | #f2f2f2 |  |
| surface | #2fd6a1 |  |
| accent | #3d3a39 |  |

## 字体

字体族：system-ui for headings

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
| sm | 8px |  |
| md | 16px |  |
| lg | 24px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #050507 | #f2f2f2 |  | 8px | 12px |  |  |

## 其他参数

- UI Labels / Captions: system-ui for headings — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Efeitos de glow via drop-shadow pulsante (0 0 2px → 0 0 8px #00d992). Sombra dramática profunda (rgba(0,
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
