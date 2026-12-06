---
version: "alpha"
name: "Risograph / Retro-Pop"
description: "孔版复古波普：浅色界面，画布 #06A77D，主色 #FDF5E6，标题字体 System UI stack。"
colors:
  primary: "#FDF5E6"
  secondary: "#2B2D42"
  tertiary: "#EF476F"
  neutral: "#FFD166"
  surface: "#06A77D"
  accent: "#118AB2"
typography:
  h1:
    fontFamily: System UI stack
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: System UI stack
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: System UI stack
    fontSize: 0.75rem
    fontWeight: 500
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 孔版复古波普 · Risograph / Retro-Pop

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FDF5E6 |  |
| secondary | #2B2D42 |  |
| tertiary | #EF476F |  |
| neutral | #FFD166 |  |
| surface | #06A77D |  |
| accent | #118AB2 |  |

## 字体

字体族：System UI stack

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
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FDF5E6 | #FFD166 |  |  | 12px |  |  |

## 其他参数

- Body: System UI stack (-apple-system, sans-serif) — Weight 400, 16px/1.6 line-height, max 72ch per line
- UI Labels / Captions: System UI stack (-apple-system, sans-serif) — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- registration offset effect (2-3px misalignment),
- Hover states use color transitions only (150ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
