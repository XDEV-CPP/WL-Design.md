---
version: "alpha"
name: "Swiss Design Gráfico"
description: "瑞士平面设计：深色界面，画布 #0033A0，主色 #D82C2C，标题字体 Helvetica Neue。"
colors:
  primary: "#D82C2C"
  secondary: "#1A1A1A"
  tertiary: "#FFFFFF"
  neutral: "#A9B2B1"
  surface: "#0033A0"
  accent: "#F2F2F2"
typography:
  h1:
    fontFamily: Helvetica Neue
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Helvetica Neue
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 20.0px
  md: 40.0px
  lg: 80.0px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 瑞士平面设计 · Swiss Design Gráfico

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #D82C2C |  |
| secondary | #1A1A1A |  |
| tertiary | #FFFFFF |  |
| neutral | #A9B2B1 |  |
| surface | #0033A0 |  |
| accent | #F2F2F2 |  |

## 字体

字体族：Helvetica Neue

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：20.0px / 40.0px / 80.0px

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #D82C2C | #A9B2B1 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Helvetica Neue — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
