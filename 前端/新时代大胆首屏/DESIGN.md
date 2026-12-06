---
version: "alpha"
name: "New Era Bold Hero"
description: "新时代大胆首屏：深色界面，画布 #2A4080，主色 #21346e，标题字体 Rubik。"
colors:
  primary: "#21346e"
  secondary: "#FFFFFF"
  tertiary: "#161a20"
  neutral: "#1A1A1A"
  surface: "#2A4080"
  accent: "#CCCCCC"
typography:
  h1:
    fontFamily: Rubik
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: Rubik
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 新时代大胆首屏 · New Era Bold Hero

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #21346e |  |
| secondary | #FFFFFF |  |
| tertiary | #161a20 |  |
| neutral | #1A1A1A |  |
| surface | #2A4080 |  |
| accent | #CCCCCC |  |

## 字体

字体族：Rubik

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
| button-primary | #21346e | #1A1A1A |  |  | 12px |  |  |

## 其他参数

- UI Labels / Captions: Rubik — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- tipografia massiva uppercase (text-6xl a text-[100px]) com line-height 0.98 e letter-spacing negativo (-2px a -4px),
- Entry animations: Fade + translate-Y (16px → 0) over 540ms ease-out. Staggered cascades for lists: 120ms between items.
- Hover states: Scale(1.03) + shadow lift over 200ms.
- Page transitions: Fade + slide (300ms).
- Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- No oversaturated accent colors (saturation cap: 80%)
