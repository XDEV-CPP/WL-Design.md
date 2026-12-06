---
version: "alpha"
name: "Neon Cyber"
description: "霓虹赛博：深色界面，画布 #8b00ff，主色 #0a0f1c，标题字体 System UI stack。"
colors:
  primary: "#0a0f1c"
  secondary: "#00ffcc"
  tertiary: "#ff00aa"
  neutral: "#0d1a3a"
  surface: "#8b00ff"
  accent: "#0066ff"
typography:
  h1:
    fontFamily: System UI stack
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: System UI stack
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: System UI stack
    fontSize: 0.75rem
    fontWeight: 500
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 霓虹赛博 · Neon Cyber

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0a0f1c |  |
| secondary | #00ffcc |  |
| tertiary | #ff00aa |  |
| neutral | #0d1a3a |  |
| surface | #8b00ff |  |
| accent | #0066ff |  |

## 字体

字体族：System UI stack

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
| button-primary | #0a0f1c | #0d1a3a |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: System UI stack (-apple-system, sans-serif) — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- transitions 200ms
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Page transitions: Fade + slide (300ms).
- Base corner radius: 9999px.
- Primary Button: Rounded (50%) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Rounded (50%) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
