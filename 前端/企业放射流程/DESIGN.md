---
version: "alpha"
name: "Corporate Radial Process"
description: "企业放射流程：浅色界面，画布 #20B2AA，主色 #FFFFFF，标题字体 Open Sans。"
colors:
  primary: "#FFFFFF"
  secondary: "#333333"
  tertiary: "#008B8B"
  neutral: "#008B8B"
  surface: "#20B2AA"
  accent: "#48D1CC"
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

# 企业放射流程 · Corporate Radial Process

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFFFFF |  |
| secondary | #333333 |  |
| tertiary | #008B8B |  |
| neutral | #008B8B |  |
| surface | #20B2AA |  |
| accent | #48D1CC |  |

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
| button-primary | #FFFFFF | #008B8B |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Open Sans — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Base corner radius: 9999px.
- Primary Button: Rounded (50%) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Rounded (50%) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
