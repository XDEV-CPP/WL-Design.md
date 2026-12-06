---
version: "alpha"
name: "Taskora SaaS Hero"
description: "任务SaaS首屏：浅色界面，画布 #F9F9FA，主色 #050505，标题字体 Manrope。"
colors:
  primary: "#050505"
  secondary: "#FFFFFF"
  tertiary: "#9CA3AF"
  neutral: "#3B82F6"
  surface: "#F9F9FA"
  accent: "#22C55E"
typography:
  h1:
    fontFamily: Manrope
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Manrope
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 任务SaaS首屏 · Taskora SaaS Hero

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #050505 |  |
| secondary | #FFFFFF |  |
| tertiary | #9CA3AF |  |
| neutral | #3B82F6 |  |
| surface | #F9F9FA |  |
| accent | #22C55E |  |

## 字体

字体族：Manrope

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
| button-primary | #050505 | #3B82F6 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Manrope — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Exibido com opacity 50% e gradient overlay (black/60 para #050505) que funde suavemente o vídeo no fundo escuro da
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
