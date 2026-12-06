---
version: alpha
name: Nike-design-analysis
description: "运动激励主义：浅色界面，画布 #ffffff，主色 #111111，正文色 #111111，标题字体 Nike Futura ND，卡片圆角 30px。"

colors:
  primary: "#111111"
  on-primary: "#ffffff"
  canvas: "#ffffff"
  soft-cloud: "#f5f5f5"
  ink: "#111111"
  charcoal: "#39393b"
  ash: "#4b4b4d"
  mute: "#707072"
  stone: "#9e9ea0"
  hairline: "#cacacb"
  hairline-soft: "#e5e5e5"
  sale: "#d30005"
  sale-deep: "#780700"
  success: "#007d48"
  success-bright: "#1eaa52"
  info: "#1151ff"
  info-deep: "#0034e3"
  accent-pink: "#ed1aa0"
  accent-pink-soft: "#ffb0dd"
  accent-purple-soft: "#beaffd"
  accent-purple-pale: "#d6d1ff"
  accent-teal: "#0a7281"
  accent-pink-deep: "#4c012d"

typography:
  display-campaign:
    fontFamily: Nike Futura ND
    fontSize: 96px
    fontWeight: 500
    lineHeight: 0.9
    letterSpacing: 0
    textTransform: uppercase
  heading-xl:
    fontFamily: Helvetica Now Display Medium
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  heading-lg:
    fontFamily: Helvetica Now Display Medium
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  heading-md:
    fontFamily: Helvetica Now Display Medium
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.75
    letterSpacing: 0
  body-md:
    fontFamily: Helvetica Now Text
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: Helvetica Now Text Medium
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  button-lg:
    fontFamily: Helvetica Now Display Medium
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  button-md:
    fontFamily: Helvetica Now Text Medium
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  button-sm:
    fontFamily: Helvetica Now Text Medium
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  link-md:
    fontFamily: Helvetica Now Text
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.75
    letterSpacing: 0
    textDecoration: underline
  caption-md:
    fontFamily: Helvetica Now Text Medium
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  caption-sm:
    fontFamily: Helvetica Now Text Medium
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  utility-xs:
    fontFamily: Helvetica Neue
    fontSize: 9px
    fontWeight: 500
    lineHeight: 1.75
    letterSpacing: 0

rounded:
  none: 0px
  sm: 18px
  md: 24px
  lg: 30px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 18px
  xl: 24px
  xxl: 30px
  section: 48px

components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 16px 32px
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  button-secondary:
    backgroundColor: "{colors.soft-cloud}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 16px 32px
    height: 48px
  button-outline-on-image:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 12px 24px
  button-icon-circular:
    backgroundColor: "{colors.soft-cloud}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 40px
  search-pill:
    backgroundColor: "{colors.soft-cloud}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 40px
  search-pill-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  filter-chip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
  filter-chip-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  badge-promo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.full}"
    padding: 4px 12px
  badge-sale-text:
    textColor: "{colors.sale}"
    typography: "{typography.caption-md}"
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 0px
  product-card-image:
    backgroundColor: "{colors.soft-cloud}"
    rounded: "{rounded.none}"
  swatch-dot:
    backgroundColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 12px
  swatch-dot-active:
    backgroundColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 12px
  campaign-tile:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-campaign}"
    rounded: "{rounded.none}"
  category-icon-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
  member-benefit-card:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.none}"
    padding: 24px 0px
  pdp-disclosure-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 24px 0px
  utility-bar:
    backgroundColor: "{colors.soft-cloud}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    height: 36px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 56px
  filter-sidebar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.mute}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
---

# 运动激励主义 · Nike-design-analysis

**定位**：Editorial campaign hero with；Pure black/white/single-gray UI palette:；Pill geometry everywhere: every CTA, search

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #111111 |  |
| on-primary | #ffffff | Equal partner to black |
| canvas | #ffffff |  |
| soft-cloud | #f5f5f5 | most-used non-white surface in the entire system |
| ink | #111111 | brand's only "color." It is the primary CTA, the swatch dot… |
| charcoal | #39393b | Slightly softer body where ink is too heavy |
| ash | #4b4b4d | Disabled secondary border on dark surfaces and very… |
| mute | #707072 | Product category subtitles ("Men's Trail Running Shoes")… |
| stone | #9e9ea0 | Inverse secondary text on dark surfaces and lowest-emphasis… |
| hairline | #cacacb | 1px dividers between filter rows, footer columns, and PDP… |
| hairline-soft | #e5e5e5 | Inset 1px shadow under sticky bars and tab strips, the only… |
| sale | #d30005 | Discounted price color and "% off" copy |
| sale-deep | #780700 | Sale price hover/pressed and dark-mode sale anchor |
| success | #007d48 | Confirmation messages, in-stock indicators, eligibility ticks |
| success-bright | #1eaa52 | Inverse success on dark surfaces |
| info | #1151ff | Informational link/badge accent in member-experience callouts |
| info-deep | #0034e3 | Pressed state for info accent |
| accent-pink | #ed1aa0 | SKIMS / women's collection moments |
| accent-pink-soft | #ffb0dd | Soft tinting on member-experience tiles |
| accent-purple-soft | #beaffd | Editorial swatch dot, soft category chip |
| accent-purple-pale | #d6d1ff | Lightest soft-tile fill |
| accent-teal | #0a7281 | Trail / outdoor / ACG editorial accent in lockups |
| accent-pink-deep | #4c012d | Deepest editorial overlay tint, used as wash on heritage /… |

## 字体

字体族：Nike Futura ND、Helvetica Now Display Medium、Helvetica Now Text、Helvetica Now Text Medium、Helvetica Neue

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-campaign | 96px | 500 | 0.9 | 0 | Editorial campaign headline burned into hero photography (uppercase) |
| heading-xl | 32px | 500 | 1.2 | 0 | Section headers — "FEATURED FOOTWEAR", "LATEST IN CLOTHING", PDP product title block |
| heading-lg | 24px | 500 | 1.2 | 0 | Subsection / member-benefit card title, large CTA label, PDP price |
| heading-md | 16px | 500 | 1.75 | 0 | Card title, FAQ row label, filter group header |
| body-md | 16px | 400 | 1.5 | 0 | Body copy, search-pill placeholder, product description |
| body-strong | 16px | 500 | 1.5 | 0 | Product card name, filter row label, primary nav link |
| button-lg | 24px | 500 | 1.2 | 0 | Pressed-letter campaign CTA inside hero blocks |
| button-md | 16px | 500 | 1.5 | 0 | Standard pill CTAs across the system |
| button-sm | 14px | 500 | 1.5 | 0 | Compact pill CTA, badge label, geo-selector button |
| link-md | 16px | 500 | 1.75 | 0 | Underlined inline link, "View Product Details" |
| caption-md | 14px | 500 | 1.5 | 0 | Product subtitle ("Men's Trail Running Shoes"), filter count, footer link |
| caption-sm | 12px | 500 | 1.5 | 0 | Filter chip label, badge text, color count |
| utility-xs | 9px | 500 | 1.75 | 0 | Legal copyright / fine-print row at the very bottom |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 18px / 24px / 30px / 48px

- Base unit: 8px
- Universal rhythm: every page in the set uses 48px (48px) as the vertical gap between major content blocks (campaign hero → trending row → featured row → shop-by-sport → latest-in-clothing → footer). PLP card grids use 8px (8px) gutters. PDP disclosure rows are stacked at 24px (24px) vertical padding.
- Card internal padding: product cards use 0px internal padding — image is full-bleed; metadata rows sit directly below with 8px (8px) gap between name, subtitle, and price.
- Max width: ~1440px content area with edge gutters that grow to ~80px at 1920px (the system lets very wide viewports breathe rather than stretch).
- Column patterns: PLP listing uses 3-up at desktop, collapsing to 2-up at 1023px and 1-up at 599px. The men's home /men mixes a 2-up campaign hero row, a 3- or 4-up "Trending Now" row, a horizontal-scroll "Shop by Sport" rail, and a 4-up "Latest in Clothing" thumbnail grid.
- Filter sidebar: ~220px fixed-width left rail on PLP at desktop, collapsing into a Hide Filters toggle button at narrow widths.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Cards, campaign tiles, product imagery, navigation, footer — every container in the system |
| sm | 18px | Avatar / icon container in member-benefit lockups |
| md | 24px | Search pill, search submit, filter input |
| lg | 30px | Every CTA pill — primary, secondary, on-image, filter chip, geo-selector, "Notify Me" |
| full | 9999px | Color swatch dots and circular icon buttons (back, share, favorite, carousel paddle) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No shadow, no border | Default for cards, buttons, sections — the dominant treatment |
| 1 — Hairline divider | 1px solid `#cacacb` | Filter row separators, footer column borders, PDP disclosure-row separators |
| 2 — Inset bottom-line | `box-shadow: inset 0 -1px 0 #e5e5e5` | Sticky utility/sub-nav bar bottom edge, tab strip underline |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #111111 | #ffffff | 16px | 9999px | 16px 32px |  | the universal Nike CTA |
| button-primary-active | #111111 | #ffffff | 16px | 9999px |  |  |  |
| button-secondary | #f5f5f5 | #111111 | 16px | 9999px | 16px 32px |  | soft alternative on light surfaces |
| button-outline-on-image | #ffffff | #111111 | 16px | 9999px | 12px 24px |  | overlay CTA on photography |
| button-icon-circular | #f5f5f5 | #111111 |  | 9999px |  |  | chrome icon controls |
| search-pill | #f5f5f5 | #111111 | 16px | 24px | 8px 16px |  |  |
| search-pill-focused | #ffffff | #111111 |  | 24px |  |  | 聚焦态 |
| filter-chip | #ffffff | #111111 | 16px | 9999px | 8px 16px |  |  |
| filter-chip-active | #111111 | #ffffff | 16px | 9999px |  |  |  |
| badge-promo | #ffffff | #111111 | 12px | 9999px | 4px 12px |  |  |
| badge-sale-text |  | #d30005 | 14px |  |  |  |  |
| product-card | #ffffff | #111111 | 16px | 0px | 0px |  |  |
| product-card-image | #f5f5f5 |  |  | 0px |  |  |  |
| swatch-dot | #111111 |  |  | 9999px |  |  |  |
| swatch-dot-active | #111111 |  |  | 9999px |  |  |  |
| campaign-tile | #111111 | #ffffff | 96px | 0px |  | 12px circle, rounded 9999px, no… | the brand's signature editorial unit |
| category-icon-card | #ffffff | #111111 | 14px | 0px |  |  |  |
| member-benefit-card | #111111 | #ffffff | 24px | 0px |  |  |  |
| faq-row | #ffffff | #111111 | 16px | 0px | 24px 0px |  | `/membership` FAQ accordion |
| pdp-disclosure-row | #ffffff | #111111 | 16px | 0px | 24px 0px |  | PDP information accordion rows |
| utility-bar | #f5f5f5 | #111111 | 12px | 0px | 36px |  | top utility strip |
| primary-nav | #ffffff | #111111 | 16px | 0px | 56px |  | main navigation |
| filter-sidebar | #ffffff | #111111 | 16px | 0px |  |  | PLP left rail |
| footer | #ffffff | #707072 | 14px | 0px |  |  |  |

## 必须

- Reserve 96px exclusively for editorial campaign hero lockups
- Use button-primary (#111111 pill) as the single primary action per viewport
- Stage every product photograph on #f5f5f5
- Keep all CTAs pill-shaped at 30px (30px)
- Use #d30005 only on price rows
- Stack content sections at 48px (48px) rhythm with no decorative dividers between them…
- Anchor on-image CTAs with button-outline-on-image (white pill) at bottom-left

## 禁止

- Don't introduce drop shadows or card elevation
- Don't use any of the category accent colors (#ed1aa0, #beaffd…
- Don't replace #111111 with a near-black gray like #39393b for a CTA
- Don't pad inside product cards
- Don't put two campaign-tile lockups in the same row at the same scale
- Don't underline anything other than 16px inline links and the active primary-nav…
- Don't introduce a third button shape

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| ultrawide | 1920px+ | Content max-width holds at ~1440px; outer gutters grow to ~80px on each side |
| desktop-large | 1440px | Default desktop layout — 3-up product grid, 4-up clothing strip, full primary nav |
| desktop | 1200px | Same as large with slightly narrower outer gutters |
| desktop-small | 1024px | Filter sidebar starts compressing; sport rail shows ~3 visible tiles |
| tablet | 1023–961px | 3-up PLP collapses to 2-up; "Hide Filters" becomes a default toggle |
| tablet-narrow | 960–640px | Primary nav center cluster collapses to a hamburger drawer; search pill becomes icon-only |
| mobile-landscape | 639–600px | 2-up PLP collapses to 1-up; product cards become full-width with image and metadata stacking |
| mobile | 599–320px | Single-column everything; campaign tiles render at full screen width with shorter Futura sizes (~64px) |

- Primary nav: desktop center cluster → mobile drawer triggered by hamburger at left of the swoosh.
- PLP grid: 3-up → 2-up → 1-up at 1023, 599, and below; gutters drop from 8px to 4px on mobile.
- Filter sidebar: 220px fixed → "Hide Filters" toggle → off-canvas full-screen filter drawer at mobile.
- Sport rail: desktop horizontal scroll with ~5 visible → mobile horizontal scroll with ~1.5 visible (peek-next-card pattern).
- Section spacing: 48px desktop → 32px tablet → 24px mobile to keep editorial rhythm tight on small screens.
- Editorial campaign headline: desktop 96px → tablet 64px → mobile 48px, line-height stays at 0.9 across all sizes.

## 其他参数

- and #f5f5f5 carry ~95% of the chrome surface area
- Tighten letter-spacing slightly (-0.5%) on the substitute to approximate Futura ND's optical weight.
- All interactive elements meet WCAG AAA (44×44px minimum).
