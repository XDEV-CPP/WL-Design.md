---
version: "alpha"
name: "Vintage Lithograph / Victorian"
description: "维多利亚石版画：浅色界面，画布 #8B7355，主色 #F0E3CE，标题字体 ornate serif。"
colors:
  primary: "#F0E3CE"
  secondary: "#0D0D15"
  tertiary: "#E85D35"
  neutral: "#223A70"
  surface: "#8B7355"
  accent: "#D4A574"
typography:
  h1:
    fontFamily: ornate serif
    fontSize: 2.25rem
    fontWeight: 700
  body-md:
    fontFamily: ornate serif
    fontSize: 1rem
    fontWeight: 400
  label-caps:
    fontFamily: ornate serif
    fontSize: 0.75rem
    fontWeight: 500
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 维多利亚石版画 · Vintage Lithograph / Victorian

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #F0E3CE |  |
| secondary | #0D0D15 |  |
| tertiary | #E85D35 |  |
| neutral | #223A70 |  |
| surface | #8B7355 |  |
| accent | #D4A574 |  |

## 字体

字体族：ornate serif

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

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #F0E3CE | #223A70 |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: ornate serif — 0.875rem, weight 500, slight letter-spacing
- Hero: clamp(2.5rem, 5vw, 4rem)
- Entry animations: Fade + translate-Y (16px → 0) over 480ms ease-out. Staggered cascades for lists: 100ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
