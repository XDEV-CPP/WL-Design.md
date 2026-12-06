---
version: "alpha"
name: "Creative Voltage"
description: "创意电压：深色界面，画布 #333333，主色 #0066ff，标题字体 Syne，卡片圆角 12px。"
colors:
  primary: "#0066ff"
  secondary: "#1a1a2e"
  tertiary: "#d4ff00"
  neutral: "#ffffff"
  surface: "#333333"
  accent: "#3388ff"
typography:
  h1:
    fontFamily: Syne
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Syne
    fontSize: 1rem
    fontWeight: 400
rounded:
  sm: 4px
  md: 8px
  lg: 12px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 创意电压 · Creative Voltage

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0066ff |  |
| secondary | #1a1a2e |  |
| tertiary | #d4ff00 |  |
| neutral | #ffffff |  |
| surface | #333333 |  |
| accent | #3388ff |  |

## 字体

字体族：Syne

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 4px |  |
| md | 8px |  |
| lg | 12px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0066ff | #ffffff |  | 4px | 12px |  |  |

## 其他参数

- UI Labels / Captions: Syne — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- bold transitions 200ms
- Physics: Ease-out curves, 200-300ms duration.
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
