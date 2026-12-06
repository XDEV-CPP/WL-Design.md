---
version: "alpha"
name: "Midnight Garden Premium"
description: "午夜花园高级感：深色界面，画布 #00804C，主色 #001F3F，标题字体 DM Serif Display，卡片圆角 30px。"
colors:
  primary: "#001F3F"
  secondary: "#74C365"
  tertiary: "#F6F7ED"
  neutral: "#DBE64C"
  surface: "#00804C"
  accent: "#1E488F"
typography:
  h1:
    fontFamily: DM Serif Display
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: DM Sans
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: DM Sans
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 10px
  md: 20px
  lg: 30px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 午夜花园高级感 · Midnight Garden Premium

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #001F3F |  |
| secondary | #74C365 |  |
| tertiary | #F6F7ED |  |
| neutral | #DBE64C |  |
| surface | #00804C |  |
| accent | #1E488F |  |

## 字体

字体族：DM Serif Display、DM Sans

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
- Feature sections: Asymmetric grid with varied card sizes. No 3-equal-columns.
- Mobile collapse: All multi-column layouts collapse below 768px. No horizontal overflow.
- z-index contract: base (0) / sticky-nav (100) / overlay (200) / modal (300) / toast (500).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 10px |  |
| md | 20px |  |
| lg | 30px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #001F3F | #DBE64C |  | 10px | 12px |  |  |

## 其他参数

- UI Labels / Captions: DM Serif Display — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- smooth 300ms transitions,
- Entry animations: Fade + translate-Y (16px → 0) over 420ms ease-out. Staggered cascades for lists: 80ms between items.
- Hover states: Subtle color shift + shadow adjustment over 200ms.
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
