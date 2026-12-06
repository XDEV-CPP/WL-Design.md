---
version: "alpha"
name: "Bento Grid"
description: "便当网格：浅色界面，画布 #E8E8ED，主色 #FFFFFF，标题字体 SF Pro，卡片圆角 60px。"
colors:
  primary: "#FFFFFF"
  secondary: "#F5F5F7"
  tertiary: "#1D1D1F"
  neutral: "#0071E3"
  surface: "#E8E8ED"
  accent: "#86868B"
typography:
  h1:
    fontFamily: SF Pro
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: SF Pro
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: SF Pro
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 20px
  md: 40px
  lg: 60px
spacing:
  sm: 16.0px
  md: 32.0px
  lg: 64.0px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 便当网格 · Bento Grid

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFFFFF |  |
| secondary | #F5F5F7 |  |
| tertiary | #1D1D1F |  |
| neutral | #0071E3 |  |
| surface | #E8E8ED |  |
| accent | #86868B |  |

## 字体

字体族：SF Pro

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.25rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |
| label-caps | 0.75rem | 500 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：16.0px / 32.0px / 64.0px

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 20px |  |
| md | 40px |  |
| lg | 60px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FFFFFF | #0071E3 |  | 20px | 12px |  |  |

## 其他参数

- UI Labels / Captions: SF Pro — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
