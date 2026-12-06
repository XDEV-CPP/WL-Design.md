---
version: "alpha"
name: "Paper & Ink"
description: "纸与墨：深色界面，画布 #666666，主色 #faf9f7，标题字体 Cormorant Garamond。"
colors:
  primary: "#faf9f7"
  secondary: "#1a1a1a"
  tertiary: "#c41e3a"
  neutral: "#f5f3ef"
  surface: "#666666"
  accent: "#8b7355"
typography:
  h1:
    fontFamily: Cormorant Garamond
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Cormorant Garamond
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 纸与墨 · Paper & Ink

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #faf9f7 |  |
| secondary | #1a1a1a |  |
| tertiary | #c41e3a |  |
| neutral | #f5f3ef |  |
| surface | #666666 |  |
| accent | #8b7355 |  |

## 字体

字体族：Cormorant Garamond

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
| button-primary | #faf9f7 | #f5f3ef |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Cormorant Garamond — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- smooth page-like transitions 300ms
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
