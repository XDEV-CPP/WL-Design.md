---
version: "alpha"
name: "Kawaii / Sweet Pastel"
description: "甜美粉彩可爱风：浅色界面，画布 #B5EAD7，主色 #FFD1DC，标题字体 rounded playful，卡片圆角 72px。"
colors:
  primary: "#FFD1DC"
  secondary: "#E0BBE4"
  tertiary: "#C3E5F9"
  neutral: "#FFFACD"
  surface: "#B5EAD7"
  accent: "#FF9AA2"
typography:
  h1:
    fontFamily: rounded playful
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: rounded playful
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: rounded playful
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 24px
  md: 48px
  lg: 72px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 甜美粉彩可爱风 · Kawaii / Sweet Pastel

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFD1DC |  |
| secondary | #E0BBE4 |  |
| tertiary | #C3E5F9 |  |
| neutral | #FFFACD |  |
| surface | #B5EAD7 |  |
| accent | #FF9AA2 |  |

## 字体

字体族：rounded playful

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 24px |  |
| md | 48px |  |
| lg | 72px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FFD1DC | #FFFACD |  | 24px | 12px |  |  |

## 其他参数

- UI Labels / Captions: rounded playful — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
- Do Rounded corners 20px+
