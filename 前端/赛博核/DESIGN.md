---
version: "alpha"
name: "Cyber Core"
description: "赛博核：深色界面，画布 #FF00FF，主色 #00FFFF，标题字体 Share Tech Mono，卡片圆角 8px。"
colors:
  primary: "#00FFFF"
  secondary: "#00FF41"
  tertiary: "#0A0A0A"
  neutral: "#C0C0C0"
  surface: "#FF00FF"
  accent: "#0066FF"
typography:
  h1:
    fontFamily: Share Tech Mono
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Share Tech Mono
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 2px
  md: 4px
  lg: 8px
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

# 赛博核 · Cyber Core

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00FFFF |  |
| secondary | #00FF41 |  |
| tertiary | #0A0A0A |  |
| neutral | #C0C0C0 |  |
| surface | #FF00FF |  |
| accent | #0066FF |  |

## 字体

字体族：Share Tech Mono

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
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 2px |  |
| md | 4px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #00FFFF | #C0C0C0 |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Share Tech Mono — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Neon glow borders (box-shadow: 0 0 15px),
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
