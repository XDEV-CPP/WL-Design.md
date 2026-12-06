---
version: "alpha"
name: "Dark Botanical"
description: "暗色植物学：浅色界面，画布 #e8b4b8，主色 #0f0f0f，标题字体 Cormorant。"
colors:
  primary: "#0f0f0f"
  secondary: "#e8e4df"
  tertiary: "#9a9590"
  neutral: "#d4a574"
  surface: "#e8b4b8"
  accent: "#c9b896"
typography:
  h1:
    fontFamily: Cormorant
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Cormorant
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 暗色植物学 · Dark Botanical

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0f0f0f |  |
| secondary | #e8e4df |  |
| tertiary | #9a9590 |  |
| neutral | #d4a574 |  |
| surface | #e8b4b8 |  |
| accent | #c9b896 |  |

## 字体

字体族：Cormorant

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
| button-primary | #0f0f0f | #d4a574 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Cormorant — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- smooth transitions 350ms
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Base corner radius: 9999px.
- Primary Button: Rounded (50%) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Rounded (50%) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
