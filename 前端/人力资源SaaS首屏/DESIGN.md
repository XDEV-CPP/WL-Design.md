---
version: "alpha"
name: "HR SaaS Hero"
description: "人力资源SaaS首屏：，主色 #FFFFFF，标题字体 Geist，卡片圆角 120px。"
colors:
  primary: "#FFFFFF"
  secondary: "#1A1A1A"
  tertiary: "#373a46"
  neutral: "#fcfcfc"
typography:
  h1:
    fontFamily: Geist
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Geist
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 40px
  md: 80px
  lg: 120px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 人力资源SaaS首屏 · HR SaaS Hero

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFFFFF |  |
| secondary | #1A1A1A |  |
| tertiary | #373a46 |  |
| neutral | #fcfcfc |  |

## 字体

字体族：Geist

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 40px |  |
| md | 80px |  |
| lg | 120px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FFFFFF | #fcfcfc |  | 40px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Geist — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Gradient overlay branco (from transparent at 26.4% to white at 66.9%) funde suavemente o vídeo no fundo branco da
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- Do Padding top 290px
- Do Headline 80px Geist + 100px Instrument Serif italic
- Do Descrição 18px opacity 80%
