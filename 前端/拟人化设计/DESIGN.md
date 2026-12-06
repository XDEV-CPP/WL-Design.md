---
version: "alpha"
name: "Anthropomorphic"
description: "拟人化设计：浅色界面，画布 #F5C6C6，主色 #E8A840，标题字体 Nunito，卡片圆角 72px。"
colors:
  primary: "#E8A840"
  secondary: "#FFF5E1"
  tertiary: "#5C3D2E"
  neutral: "#87CEEB"
  surface: "#F5C6C6"
  accent: "#6B8E4E"
typography:
  h1:
    fontFamily: Nunito
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Nunito
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 24px
  md: 48px
  lg: 72px
spacing:
  sm: 1.5rem
  md: 3.0rem
  lg: 6.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 拟人化设计 · Anthropomorphic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #E8A840 |  |
| secondary | #FFF5E1 |  |
| tertiary | #5C3D2E |  |
| neutral | #87CEEB |  |
| surface | #F5C6C6 |  |
| accent | #6B8E4E |  |

## 字体

字体族：Nunito

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1.5rem / 3.0rem / 6.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Zig-zag alternating text+image rows. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 24px |  |
| md | 48px |  |
| lg | 72px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #E8A840 | #87CEEB |  | 24px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Nunito — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- rounded playful shapes (20-30px radius),
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
