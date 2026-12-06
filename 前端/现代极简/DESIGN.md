---
version: "alpha"
name: "Modern Minimalist"
description: "现代极简：，主色 #FFFFFF，标题字体 Inter。"
colors:
  primary: "#FFFFFF"
  secondary: "#DFE6E9"
  tertiary: "#2D3436"
typography:
  h1:
    fontFamily: Inter
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    padding: 12px
---

# 现代极简 · Modern Minimalist

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFFFFF |  |
| secondary | #DFE6E9 |  |
| tertiary | #2D3436 |  |

## 字体

字体族：Inter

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
| button-primary | #FFFFFF |  |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Inter — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- 10%: Accent Gold #D3B037 para CTAs, ícones-chave e microdetalhes
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Moderately rounded (0.75rem) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate
- 1.5px border in muted color.
- Cards: Moderately rounded (0.75rem) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
