---
version: "alpha"
name: "Composio Cyber Nocturnal"
description: "暗夜赛博：浅色界面，画布 #00ffff，主色 #0f0f0f，标题字体 system-ui for body。"
colors:
  primary: "#0f0f0f"
  secondary: "#000000"
  tertiary: "#0007cd"
  neutral: "#ffffff"
  surface: "#00ffff"
  accent: "#0089ff"
typography:
  h1:
    fontFamily: system-ui for body
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: system-ui for body
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: system-ui for body
    fontSize: 0.75rem
    fontWeight: 500
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 暗夜赛博 · Composio Cyber Nocturnal

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0f0f0f |  |
| secondary | #000000 |  |
| tertiary | #0007cd |  |
| neutral | #ffffff |  |
| surface | #00ffff |  |
| accent | #0089ff |  |

## 字体

字体族：system-ui for body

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

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0f0f0f | #ffffff |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: system-ui for body — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Canvas pitch-black (#0f0f0f) com bordas near-invisible (rgba branco 4-12%). Sombras hard-offset brutalist (4px).
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Sharp edges (0px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
