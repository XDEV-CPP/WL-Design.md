---
version: "alpha"
name: "Agency Viral Videos & Reels Hero"
description: "代理商爆款短视频首屏：，主色 #FFFFFF，标题字体 Barlow，卡片圆角 8px。"
colors:
  primary: "#FFFFFF"
  secondary: "#f8f8f8"
  tertiary: "#171717"
typography:
  h1:
    fontFamily: Barlow
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Barlow
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 2px
  md: 4px
  lg: 8px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 代理商爆款短视频首屏 · Agency Viral Videos & Reels Hero

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #FFFFFF |  |
| secondary | #f8f8f8 |  |
| tertiary | #171717 |  |

## 字体

字体族：Barlow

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
| sm | 2px |  |
| md | 4px |  |
| lg | 8px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #FFFFFF |  |  | 2px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Barlow — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- headline dinâmica com duas fontes (Barlow light 64px + Instrument Serif italic 64px),
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
- Do Quatro quadrados 7x7px brancos nos cantos do container
- Do 250px bottom padding no conteúdo
- Do Texto branco puro e branco 75% opacity
