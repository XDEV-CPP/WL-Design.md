---
version: "alpha"
name: "Engineering Blueprint Schematic"
description: "工程蓝图示意图：浅色界面，画布 #8b9bb4，主色 #0b1623，标题字体 JetBrains Mono。"
colors:
  primary: "#0b1623"
  secondary: "#f0f0f0"
  tertiary: "#ff9f30"
  neutral: "#1c2b3a"
  surface: "#8b9bb4"
  accent: "#00ff9d"
typography:
  h1:
    fontFamily: JetBrains Mono
    fontSize: 2.5rem
    fontWeight: 700
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 1rem
    fontWeight: 400
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    padding: 12px
---

# 工程蓝图示意图 · Engineering Blueprint Schematic

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0b1623 |  |
| secondary | #f0f0f0 |  |
| tertiary | #ff9f30 |  |
| neutral | #1c2b3a |  |
| surface | #8b9bb4 |  |
| accent | #00ff9d |  |

## 字体

字体族：JetBrains Mono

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
| button-primary | #0b1623 | #1c2b3a |  |  | 12px |  |  |

## 其他参数

- Body: JetBrains Mono — Weight 400, 16px/1.6 line-height, max 72ch per line
- UI Labels / Captions: JetBrains Mono — 0.875rem, weight 500, slight letter-spacing
- H1: 2.25rem
- Hover states use color transitions only (150ms).
- Primary Button: Sharp edges (0px) shape. Hover: 8% darken + subtle lift shadow. Active: -1px translate tactile press.
- 1.5px border in muted color.
- Cards: Sharp edges (0px) corners. Subtle shadow (0 2px 12px rgba(0,0,0,0.06)). 1px border stroke.
- No oversaturated accent colors (saturation cap: 80%)
