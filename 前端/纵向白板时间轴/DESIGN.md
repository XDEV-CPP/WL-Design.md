---
version: "alpha"
name: "Vertical Whiteboard Timeline"
description: "纵向白板时间轴：浅色界面，画布 #A5D8FF，主色 #F9FAFB，标题字体 Permanent Marker。"
colors:
  primary: "#F9FAFB"
  secondary: "#1A1A1A"
  tertiary: "#B8BBBE"
  neutral: "#E8E9EB"
  surface: "#A5D8FF"
  accent: "#FFF9E6"
typography:
  h1:
    fontFamily: Permanent Marker
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Permanent Marker
    fontSize: 1rem
    fontWeight: 400
spacing:
  sm: 5.0rem
  md: 10.0rem
  lg: 20.0rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 纵向白板时间轴 · Vertical Whiteboard Timeline

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F9FAFB |  |
| secondary | #1A1A1A |  |
| tertiary | #B8BBBE |  |
| neutral | #E8E9EB |  |
| surface | #A5D8FF |  |
| accent | #FFF9E6 |  |

## 字体

字体族：Permanent Marker

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| h1 | 2.5rem | 700 |  |  |  |
| body-md | 1rem | 400 |  |  |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：5.0rem / 10.0rem / 20.0rem

- Grid: CSS Grid primary. Max-width containment: 1280px centered with 1.5rem side padding.
- Spacing rhythm: Balanced. Base unit: 0.5rem (8px).
- Section vertical gaps: clamp(4rem, 8vw, 8rem).
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #F9FAFB | #E8E9EB |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Permanent Marker — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- | TIMELINE VERTICAL: Linha tracejada ou solida preta irregular descendo do lado esquerdo (30-40% largura),
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Primary Button: Moderately rounded (0.75rem) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate
- 1.5px border in muted color.
- Cards: Moderately rounded (0.75rem) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
- Do Sombras hard 4-6px offset sem blur em todos os elementos
