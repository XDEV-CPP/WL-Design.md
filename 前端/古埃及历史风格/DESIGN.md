---
version: "alpha"
name: "Ancient Egyptian / Historical"
description: "古埃及历史风格：浅色界面，画布 #8B7355，主色 #FDF6E3，标题字体 serif for headings。"
colors:
  primary: "#FDF6E3"
  secondary: "#2B2118"
  tertiary: "#C17817"
  neutral: "#B55A2F"
  surface: "#8B7355"
  accent: "#D4A574"
typography:
  h1:
    fontFamily: serif for headings
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: serif for headings
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: serif for headings
    fontSize: 0.75rem
    fontWeight: 500
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 古埃及历史风格 · Ancient Egyptian / Historical

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FDF6E3 |  |
| secondary | #2B2118 |  |
| tertiary | #C17817 |  |
| neutral | #B55A2F |  |
| surface | #8B7355 |  |
| accent | #D4A574 |  |

## 字体

字体族：serif for headings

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

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FDF6E3 | #B55A2F |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: serif for headings — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
