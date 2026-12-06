---
version: "alpha"
name: "Neobrutalismo Ousado"
description: "大胆新粗野主义：浅色界面，画布 #00BFFF，主色 #000000，标题字体 Impact。"
colors:
  primary: "#000000"
  secondary: "#FFD700"
  tertiary: "#FF0000"
  neutral: "#FFFFFF"
  surface: "#00BFFF"
  accent: "#32CD32"
typography:
  h1:
    fontFamily: Impact
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Impact
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 大胆新粗野主义 · Neobrutalismo Ousado

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| secondary | #FFD700 |  |
| tertiary | #FF0000 |  |
| neutral | #FFFFFF |  |
| surface | #00BFFF |  |
| accent | #32CD32 |  |

## 字体

字体族：Impact

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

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
| button-primary | #000000 | #FFFFFF |  |  | 12px |  |  |

## 其他参数

- every portfolio site that wanted to scream "we're not like them" had a formula: 4px borders,
- UI Labels / Captions: Impact — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
