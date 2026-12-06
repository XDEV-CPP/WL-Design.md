---
version: "alpha"
name: "Cyberpunk Neon Noir"
description: "赛博霓虹黑色电影：深色界面，画布 #BC13FE，主色 #050512，标题字体 Orbitron。"
colors:
  primary: "#050512"
  secondary: "#FFFFFF"
  tertiary: "#00FFFF"
  neutral: "#FF00FF"
  surface: "#BC13FE"
  accent: "#020205"
typography:
  h1:
    fontFamily: Orbitron
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Orbitron
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 赛博霓虹黑色电影 · Cyberpunk Neon Noir

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #050512 |  |
| secondary | #FFFFFF |  |
| tertiary | #00FFFF |  |
| neutral | #FF00FF |  |
| surface | #BC13FE |  |
| accent | #020205 |  |

## 字体

字体族：Orbitron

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
| button-primary | #050512 | #FF00FF |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Orbitron — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
