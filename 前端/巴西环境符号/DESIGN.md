---
version: "alpha"
name: "Símbolos Ambientais Brasileiros"
description: "巴西环境符号：浅色界面，画布 #FFD700，主色 #228B22，标题字体 Open Sans。"
colors:
  primary: "#228B22"
  secondary: "#4682B4"
  tertiary: "#8B4513"
  neutral: "#FFFFFF"
  surface: "#FFD700"
  accent: "#CC5500"
typography:
  h1:
    fontFamily: Open Sans
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Open Sans
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 巴西环境符号 · Símbolos Ambientais Brasileiros

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #228B22 |  |
| secondary | #4682B4 |  |
| tertiary | #8B4513 |  |
| neutral | #FFFFFF |  |
| surface | #FFD700 |  |
| accent | #CC5500 |  |

## 字体

字体族：Open Sans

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
| button-primary | #228B22 | #FFFFFF |  |  | 12px |  |  |

## 其他参数

- the Atlantic Forest's remaining 12%,
- UI Labels / Captions: Open Sans — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
