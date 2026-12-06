---
version: "alpha"
name: "Resend Frost Cinematic"
description: "霜冻电影感：浅色界面，画布 #ff801f，主色 #000000，标题字体 Georgia for hero，卡片圆角 29997px。"
colors:
  primary: "#000000"
  secondary: "#f0f0f0"
  tertiary: "#ffffff"
  neutral: "#a1a4a5"
  surface: "#ff801f"
  accent: "#22ff99"
typography:
  h1:
    fontFamily: Georgia for hero
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: Georgia for hero
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: Georgia for hero
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 9999px
  md: 19998px
  lg: 29997px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 霜冻电影感 · Resend Frost Cinematic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| secondary | #f0f0f0 |  |
| tertiary | #ffffff |  |
| neutral | #a1a4a5 |  |
| surface | #ff801f |  |
| accent | #22ff99 |  |

## 字体

字体族：Georgia for hero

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 9999px |  |
| md | 19998px |  |
| lg | 29997px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #a1a4a5 |  | 9999px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Georgia for hero — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Hierarquia de três fontes: serif para hero (96px weight 400 line-height 1.00),
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
