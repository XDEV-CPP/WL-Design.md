---
version: "alpha"
name: "Architectural Schematic"
description: "建筑示意图：浅色界面，画布 #808080，主色 #F9F9F9，标题字体 Helvetica Neue。"
colors:
  primary: "#F9F9F9"
  secondary: "#222222"
  tertiary: "#5B9BD5"
  neutral: "#4A90E2"
  surface: "#808080"
  accent: "#FCFCFC"
typography:
  h1:
    fontFamily: Helvetica Neue
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Helvetica Neue
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 建筑示意图 · Architectural Schematic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F9F9F9 |  |
| secondary | #222222 |  |
| tertiary | #5B9BD5 |  |
| neutral | #4A90E2 |  |
| surface | #808080 |  |
| accent | #FCFCFC |  |

## 字体

字体族：Helvetica Neue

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

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #F9F9F9 | #4A90E2 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Helvetica Neue — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Technical line art, dimension markers, architectural symbols, 1px-2px strokes, dashed logic flows.
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
