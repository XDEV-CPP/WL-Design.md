---
version: alpha
name: NVIDIA-design-analysis
description: "硬核计算风：浅色界面，画布 #ffffff，主色 #76b900，正文色 #000000，标题字体 NVIDIA-EMEA。"

colors:
  primary: "#76b900"
  on-primary: "#000000"
  primary-dark: "#5a8d00"
  ink: "#000000"
  canvas: "#ffffff"
  surface-dark: "#000000"
  surface-soft: "#f7f7f7"
  surface-elevated: "#1a1a1a"
  hairline: "#cccccc"
  hairline-strong: "#5e5e5e"
  body: "#1a1a1a"
  mute: "#757575"
  stone: "#898989"
  ash: "#a7a7a7"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.7)"
  link-blue: "#0046a4"
  blue-700: "#0046a4"
  error: "#e52020"
  error-deep: "#650b0b"
  warning: "#df6500"
  warning-bright: "#ef9100"
  success-deep: "#3f8500"
  accent-yellow-pale: "#feeeb2"
  accent-purple: "#952fc6"
  accent-purple-deep: "#4d1368"
  accent-purple-pale: "#f9d4ff"
  accent-green-pale: "#bff230"

typography:
  display-xl:
    fontFamily: NVIDIA-EMEA
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  display-lg:
    fontFamily: NVIDIA-EMEA
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  heading-xl:
    fontFamily: NVIDIA-EMEA
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  heading-lg:
    fontFamily: NVIDIA-EMEA
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.75
    letterSpacing: 0
  heading-md:
    fontFamily: NVIDIA-EMEA
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  heading-sm:
    fontFamily: NVIDIA-EMEA
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  card-title:
    fontFamily: NVIDIA-EMEA
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1.47
    letterSpacing: 0
  body-md:
    fontFamily: NVIDIA-EMEA
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: NVIDIA-EMEA
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: NVIDIA-EMEA
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.67
    letterSpacing: 0
  button-lg:
    fontFamily: NVIDIA-EMEA
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  button-md:
    fontFamily: NVIDIA-EMEA
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  button-sm:
    fontFamily: NVIDIA-EMEA
    fontSize: 14.4px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.144px
  link-md:
    fontFamily: NVIDIA-EMEA
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-md:
    fontFamily: NVIDIA-EMEA
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.43
    letterSpacing: 0
    textTransform: uppercase
  caption-sm:
    fontFamily: NVIDIA-EMEA
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0
  caption-xs:
    fontFamily: NVIDIA-EMEA
    fontSize: 11px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0
  utility-xs:
    fontFamily: NVIDIA-EMEA
    fontSize: 10px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
    textTransform: uppercase

rounded:
  none: 0px
  xs: 1px
  sm: 2px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 11px 24px
    height: 44px
  button-primary-active:
    backgroundColor: "{colors.primary-dark}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 11px 13px
  button-outline-on-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
  button-ghost-link:
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
  button-disabled:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ash}"
    rounded: "{rounded.sm}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 10px 18px
  pill-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
  search-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 10px 16px
    height: 40px
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.sm}"
    padding: 24px
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 32px
  resource-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.sm}"
    padding: 24px
  hero-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 80px 48px
  cta-strip-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-xl}"
    rounded: "{rounded.none}"
    padding: 64px 48px
  callout-stat:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    rounded: "{rounded.sm}"
    padding: 32px
  corner-square:
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.none}"
    size: 12px
  utility-bar:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    height: 32px
  primary-nav:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 64px
  breadcrumb-bar:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
    height: 48px
  sub-nav-strip:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    height: 56px
  footer-section:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark-mute}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 48px
  link-inline:
    textColor: "{colors.link-blue}"
    typography: "{typography.link-md}"
  badge-tag:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.sm}"
    padding: 4px 10px
---

# 硬核计算风 · NVIDIA-design-analysis

**定位**：Single-accent system: #76b900；Two-mode surface architecture:；Hyper-angular geometry: 2px on

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #76b900 | brand |
| on-primary | #000000 | primary 上的文字 |
| primary-dark | #5a8d00 | pressed state for the primary button |
| ink | #000000 | headlines and body text on #ffffff |
| canvas | #ffffff | body of every page |
| surface-dark | #000000 | hero chapter, dark CTA strips, footer, primary nav |
| surface-soft | #f7f7f7 | breadcrumb strip, sub-nav, side-by-side comparison panels… |
| surface-elevated | #1a1a1a | nested dark panels inside the footer (column dividers… |
| hairline | #cccccc | 1px card border, table rule, divider between footer link… |
| hairline-strong | #5e5e5e | 1px divider on dark surfaces (footer column rules, dark-mode… |
| body | #1a1a1a | long-form paragraph text where pure black is too heavy |
| mute | #757575 | metadata, breadcrumb separators, footer copyright |
| stone | #898989 | least-emphasis text and disabled state |
| ash | #a7a7a7 | disabled icon color and faint utility text |
| on-dark | #ffffff | primary text on #000000 |
| on-dark-mute | rgba(255,255,255,0.7) | dark-mute 上的文字 |
| link-blue | #0046a4 | inline anchor link color on light canvas |
| blue-700 | #0046a4 |  |
| error | #e52020 | validation messages, destructive confirmation |
| error-deep | #650b0b | pressed state for error buttons; hover-pressed validation icons |
| warning | #df6500 | caution callouts, deprecated documentation banners |
| warning-bright | #ef9100 | inverse warning on dark canvas |
| success-deep | #3f8500 | positive confirmation where NVIDIA Green's saturation would… |
| accent-yellow-pale | #feeeb2 | documentation tip / soft callout fill |
| accent-purple | #952fc6 | research / scientific computing editorial accent |
| accent-purple-deep | #4d1368 | paired dark for purple lockups |
| accent-purple-pale | #f9d4ff | wash background for editorial callouts |
| accent-green-pale | #bff230 | rare highlight tint used in editorial callouts and decorative… |

## 字体

字体族：NVIDIA-EMEA

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 48px | 700 | 1.25 | 0 | Hero headline on hero-card-dark |
| display-lg | 36px | 700 | 1.25 | 0 | Section headline ("Explore Our AI Solutions"), large stat callouts |
| heading-xl | 24px | 700 | 1.25 | 0 | Sub-section title, dark CTA-strip headline |
| heading-lg | 22px | 400 | 1.75 | 0 | Long-form intro paragraph that doubles as a heading |
| heading-md | 20px | 700 | 1.25 | 0 | Card group title, sub-nav anchor heading |
| heading-sm | 18px | 700 | 1.4 | 0 | Side-rail filter group, small section label |
| card-title | 17px | 700 | 1.47 | 0 | Resource card title, product card title |
| body-md | 16px | 400 | 1.5 | 0 | Body copy, default paragraph |
| body-strong | 16px | 700 | 1.5 | 0 | Inline emphasis, primary nav link, label |
| body-sm | 15px | 400 | 1.67 | 0 | Card description, secondary copy |
| button-lg | 18px | 700 | 1.25 | 0 | Hero primary CTA |
| button-md | 16px | 700 | 1.25 | 0 | Standard primary/secondary buttons |
| button-sm | 14.4px | 700 | 1 | 0.144px | Compact pill tab, in-card secondary CTA |
| link-md | 15px | 400 | 1.5 | 0 | Inline anchor link in body prose |
| caption-md | 14px | 700 | 1.43 | 0 | Eyebrow over section heading, breadcrumb (uppercase) |
| caption-sm | 12px | 400 | 1.25 | 0 | Footnote copy, metadata, table caption |
| caption-xs | 11px | 700 | 1 | 0 | Pill chip label, utility-bar text |
| utility-xs | 10px | 700 | 1.5 | 0 | Legal fine-print bar at the very bottom (uppercase) |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 64px

- Base unit: 8px
- Universal section rhythm: every page in the set uses 64px (64px) as the vertical gap between major content blocks. Card grids use 24px (24px) gutters; in-card padding sits at 24px to 32px depending on density.
- Hero chapter padding: 80px vertical / 48px horizontal
- Max width: ~1280px content area at desktop, with 24px gutters that grow to ~48px at ultrawide.
- Card grids: 4-up at desktop, 3-up at 1024px, 2-up at 768px, 1-up at 480px.
- Long-form text: 2-column 60/40 split (body + sidebar) at desktop, single-column at < 960px.
- Footer: 6-up link columns at desktop, collapsing to 2-up on tablet, full accordion on mobile.
- Card aspect: product cards lean to 1:1 or 4:3 with 16:9 imagery on top + 1–2 lines of metadata below. Resource cards are 3:2 imagery with a longer description block.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero chapter, footer, dark CTA strips, primary nav |
| xs | 1px | Decorative micro-rules and inset accent strips |
| sm | 2px | Every interactive element — buttons, cards, inputs, pill tabs, badges |
| full | 9999px | Avatar circles, social-icon dots, brand wordmark icon |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Canvas-on-canvas blocks, hero chapter content, footer column body |
| 1 — Hairline border | 1px solid `#cccccc` | All cards on `#ffffff`, table cells, comparison panels |
| 2 — Hairline strong | 1px solid `#5e5e5e` | Dividers on `#000000` (footer column rules, dark-card edges) |
| 3 — Soft shadow | `0 0 5px 0 rgba(0,0,0,0.3)` | Sticky nav bottom edge when scrolled, sticky CTA bar — used very sparingly |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #76b900 | #000000 | 16px | 2px | 11px 24px |  | the universal NVIDIA CTA |
| button-primary-active | #5a8d00 | #000000 | 16px | 2px |  |  |  |
| button-outline | transparent | #000000 | 16px | 2px | 11px 13px | 2px solid #76b900 border | secondary on light canvas |
| button-outline-on-dark | transparent | #ffffff | 16px | 2px |  |  | outline on `#000000` |
| button-ghost-link |  | #76b900 | 16px | 0px |  | 无边框 | inline arrow link |
| button-disabled | #f7f7f7 | #a7a7a7 |  | 2px |  |  | 禁用态 |
| pill-tab | transparent | #000000 | 14.4px | 2px | 10px 18px |  |  |
| pill-tab-active | #000000 | #ffffff | 14.4px | 2px |  |  |  |
| text-input | #ffffff | #000000 | 16px | 2px | 12px 16px |  | 输入框 |
| text-input-focused | #ffffff | #000000 |  | 2px |  |  | 聚焦态 |
| search-input | #ffffff | #000000 | 16px | 2px | 10px 16px |  |  |
| product-card | #ffffff | #000000 | 17px | 2px | 24px |  |  |
| feature-card | #ffffff | #000000 | 16px | 2px | 32px |  |  |
| resource-card | #ffffff | #000000 | 17px | 2px | 24px |  |  |
| hero-card-dark | #000000 | #ffffff | 48px | 0px | 80px 48px |  |  |
| cta-strip-dark | #000000 | #ffffff | 24px | 0px | 64px 48px |  |  |
| callout-stat | #ffffff | #000000 | 36px | 2px | 32px |  |  |
| corner-square | #76b900 |  |  | 0px |  |  |  |
| utility-bar | #000000 | #ffffff | 12px | 0px | 32px |  |  |
| primary-nav | #000000 | #ffffff | 16px | 0px | 64px |  |  |
| breadcrumb-bar | #f7f7f7 | #1a1a1a | 14px | 0px | 48px |  |  |
| sub-nav-strip | #f7f7f7 | #000000 | 16px | 0px | 56px |  |  |
| footer-section | #000000 | rgba(255,255,255,0.7) | 15px | 0px | 64px 48px |  |  |
| link-inline |  | #0046a4 | 15px |  |  |  |  |
| badge-tag | #f7f7f7 | #1a1a1a | 14px | 2px | 4px 10px |  |  |

## 必须

- Reserve #76b900 for primary CTAs, active states, decorative corner squares, and the NVIDIA…
- Stack hero/footer chapters in #000000 and body sections in #ffffff
- Anchor a corner-square to one corner of every reusable card
- Use 2px (2px) on every interactive element
- Build hierarchy from font weight (400 vs 700) and size, not from color tinting
- Stack content sections at 64px (64px) rhythm with no decorative dividers between them
- Pair button-primary (green fill) with button-outline (green border) for…

## 禁止

- Don't introduce drop shadows on cards or content surfaces
- Don't substitute #3f8500, #bff230, or any other green for…
- Don't use #0046a4 outside of inline body-prose links
- Don't soften the geometry
- Don't pad the hero hero-card-dark symmetrically
- Don't add a second accent color for variety
- Don't put button-primary on a #ffffff background where green-on-white would…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| ultrawide | 1920px+ | Content max-width holds at 1280px; outer gutters grow to ~80px |
| desktop-large | 1440px | Default desktop layout — 4-up card grid, 6-col footer |
| desktop | 1280px | Same as large with slightly narrower outer gutters |
| desktop-small | 1024px | 4-up cards collapse to 3-up; sub-nav remains horizontal |
| tablet | 768px | 3-up cards collapse to 2-up; primary nav becomes hamburger drawer |
| mobile | 480px | Single-column everything; footer columns collapse to accordion |
| mobile-narrow | 320px | Hero `48px` scales from 48px → 32px |

- Primary nav: desktop center cluster → tablet hamburger drawer at 768px.
- Card grid: 4-up → 3-up → 2-up → 1-up at 1024, 768, and 480px; gutters drop from 24px to 16px on mobile.
- Footer: 6-up link columns → 2-up at tablet → full accordion at mobile (each column header becomes a tap-to-expand row).
- Hero copy: desktop 48px (48px) → tablet 36px → mobile 32px; line-height holds at 1.25.
- Sub-nav strip: desktop horizontal anchor row → tablet horizontal scroll → mobile collapses into a select dropdown.
- Section padding: 64px (64px) desktop → 48px tablet → 32px mobile.

## 其他参数

- | 9999px | 9999px / 50% | Avatar circles, social-icon dots, brand wordmark icon |
- "60% lower cost",
