---
version: "alpha"
name: "Apple Premium Cinematic"
description: "苹果高端电影感：深色界面，画布 #0066cc，主色 #000000，标题字体 SF Pro Display，卡片圆角 2940px。"
colors:
  primary: "#000000"
  secondary: "#f5f5f7"
  tertiary: "#1d1d1f"
  neutral: "#0071e3"
  surface: "#0066cc"
  accent: "#2997ff"
typography:
  h1:
    fontFamily: SF Pro Display
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: SF Pro Display
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: SF Pro Display
    fontSize: 0.75rem
    fontWeight: 500
rounded:
  sm: 980px
  md: 1960px
  lg: 2940px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.sm}"
    padding: 12px
---

# 苹果高端电影感 · Apple Premium Cinematic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| secondary | #f5f5f7 |  |
| tertiary | #1d1d1f |  |
| neutral | #0071e3 |  |
| surface | #0066cc |  |
| accent | #2997ff |  |

## 字体

字体族：SF Pro Display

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

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| sm | 980px |  |
| md | 1960px |  |
| lg | 2940px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #0071e3 |  | 980px | 12px |  |  |

## 其他参数

- readable at 200px headlines and 14px body alike.
- UI Labels / Captions: SF Pro Display — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Navbar translúcida com backdrop-filter: saturate(180%) blur(20px) sobre rgba(0,0,0,0.8).
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Primary Button: Pill-shaped (9999px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Pill-shaped (9999px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
- Do Headlines SF Pro 56px weight 600 line-height 1.07
