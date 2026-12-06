---
version: alpha
name: Mintlify-design-analysis
description: "文档美学风：浅色界面，画布 #ffffff，主色 #0a0a0a，正文色 #0a0a0a，标题字体 Inter，卡片圆角 12px。"

colors:
  primary: "#0a0a0a"
  on-primary: "#ffffff"
  brand-green: "#00d4a4"
  brand-green-deep: "#00b48a"
  brand-green-soft: "#7cebcb"
  brand-tag: "#3772cf"
  brand-warn: "#c37d0d"
  brand-annotate: "#1ba673"
  brand-error: "#d45656"
  brand-cursor: "#888888"
  hero-sky-from: "#87a8c8"
  hero-sky-to: "#f5e9d8"
  hero-dark-from: "#1a3d4a"
  hero-dark-to: "#2d5a4f"
  testimonial-orange: "#f55a3c"
  testimonial-orange-deep: "#cc3a1f"
  canvas: "#ffffff"
  canvas-dark: "#0a0a0a"
  surface: "#f7f7f7"
  surface-soft: "#fafafa"
  surface-code: "#1c1c1e"
  hairline: "#e5e5e5"
  hairline-soft: "#ededed"
  hairline-dark: "#1f1f1f"
  ink: "#0a0a0a"
  charcoal: "#1c1c1e"
  slate: "#3a3a3c"
  steel: "#5a5a5c"
  stone: "#888888"
  muted: "#a8a8aa"
  on-dark: "#ffffff"
  on-dark-muted: "#b3b3b3"

typography:
  hero-display:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -2px
  display-lg:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -1.5px
  heading-1:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -1px
  heading-2:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.20
    letterSpacing: -0.5px
  heading-3:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
  heading-4:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.30
  heading-5:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.40
  subtitle:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
  body-md-medium:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.50
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  body-sm-medium:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.40
  caption-bold:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.40
  micro:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.40
  micro-uppercase:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.40
    letterSpacing: 0.5px
  button-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.30
  code-md:
    fontFamily: Geist Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  code-sm:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.40
  code-inline:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.30

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 24px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  xxxl: 40px
  section-sm: 48px
  section: 64px
  section-lg: 96px
  hero: 120px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 20px"
  button-primary-pressed:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.muted}"
  button-accent-green:
    backgroundColor: "{colors.brand-green}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 20px"
  button-on-dark:
    backgroundColor: "{colors.on-dark}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 20px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 20px"
    border: "1px solid {colors.hairline}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
    padding: "0"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 32px
    border: "1px solid {colors.hairline}"
  card-base:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-feature:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-help:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-startup-perk:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  pricing-card-featured:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "2px solid {colors.brand-green}"
    shadow: "rgba(0, 212, 164, 0.08) 0px 8px 24px"
  testimonial-card-feature:
    backgroundColor: "{colors.testimonial-orange}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: "{spacing.section}"
  testimonial-card-quote:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    border: "1px solid {colors.hairline}"
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "2px solid {colors.brand-green}"
  search-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs} {spacing.md}"
    height: 36px
    border: "1px solid {colors.hairline}"
  segmented-tab:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
    border: "0 0 2px transparent solid"
  segmented-tab-active:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
    border: "0 0 2px {colors.ink} solid"
  pill-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    border: "1px solid {colors.hairline}"
  pill-tab-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    border: "1px solid {colors.primary}"
  toggle-monthly-yearly:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "4px"
  badge-discount:
    backgroundColor: "{colors.brand-green}"
    textColor: "{colors.primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "2px 8px"
  badge-required:
    backgroundColor: "{colors.brand-error}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro-uppercase}"
    rounded: "{rounded.sm}"
    padding: "2px 6px"
  badge-type:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.code-sm}"
    rounded: "{rounded.sm}"
    padding: "2px 6px"
  badge-tag:
    backgroundColor: "rgba(55, 114, 207, 0.15)"
    textColor: "{colors.brand-tag}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  promo-banner:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
  code-block:
    backgroundColor: "{colors.surface-code}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  code-block-header:
    backgroundColor: "{colors.surface-code}"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.caption}"
    padding: "{spacing.xs} {spacing.md}"
    border: "0 0 1px {colors.hairline-dark} solid"
  code-inline:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.charcoal}"
    typography: "{typography.code-inline}"
    rounded: "{rounded.xs}"
    padding: "2px 6px"
    border: "1px solid {colors.hairline}"
  property-row:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.md} 0"
    border: "0 0 1px {colors.hairline-soft} solid"
  feature-comparison-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.hairline}"
  feature-comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    padding: "{spacing.md} {spacing.lg}"
    border: "0 0 1px {colors.hairline-soft} solid"
  sidebar-nav-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.md}"
  sidebar-nav-item-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
  sidebar-section-header:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.micro-uppercase}"
    padding: "{spacing.md} {spacing.md} {spacing.xs}"
  doc-toc-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
  doc-toc-item-active:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
  copy-code-button:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs} {spacing.xs}"
    border: "1px solid {colors.hairline-dark}"
  hero-band-sky:
    backgroundColor: "{colors.hero-sky-from}"
    textColor: "{colors.on-dark}"
    rounded: "0"
    padding: "{spacing.hero}"
  hero-band-dark:
    backgroundColor: "{colors.hero-dark-from}"
    textColor: "{colors.on-dark}"
    rounded: "0"
    padding: "{spacing.hero}"
  hero-product-mockup:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "0"
    border: "1px solid {colors.hairline-soft}"
    shadow: "rgba(0, 0, 0, 0.12) 0px 24px 48px -8px"
  logo-wall-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-md-medium}"
    padding: "{spacing.lg}"
  faq-accordion-item:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  footer-region:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
    border: "1px solid {colors.hairline}"
  footer-link:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
  startup-program-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  founder-quote-card:
    backgroundColor: "{colors.testimonial-orange}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
---

# 文档美学风 · Mintlify-design-analysis

**定位**：Atmospheric gradient hero bands provide；Signature Mintlify mint green reserved for；Black-pill primary buttons for marketing

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0a0a0a |  |
| on-primary | #ffffff | primary 上的文字 |
| brand-green | #00d4a4 | used on hero "Get started" pill button, green checkmarks in… |
| brand-green-deep | #00b48a | Pressed/active variant of the mint accent |
| brand-green-soft | #7cebcb | Subtle background tint for success states and confirmation… |
| brand-tag | #3772cf | Documentation tag and reference color (used in <Tabs> JSX-style… |
| brand-warn | #c37d0d | Code warning highlight (deprecated, caution) |
| brand-annotate | #1ba673 | Inline code annotation green (used in twoslash code annotation… |
| brand-error | #d45656 | Red used for required-field labels and error highlight |
| brand-cursor | #888888 |  |
| hero-sky-from | #87a8c8 | Atmospheric sky-blue to soft cream gradient on the homepage hero |
| hero-sky-to | #f5e9d8 |  |
| hero-dark-from | #1a3d4a | Dark teal to mint gradient on the startups hero |
| hero-dark-to | #2d5a4f |  |
| testimonial-orange | #f55a3c | Warm coral-orange used on the "Cursor" testimonial card and… |
| testimonial-orange-deep | #cc3a1f |  |
| canvas | #ffffff | Primary page and card background |
| canvas-dark | #0a0a0a | Promo banner, dark inversion surfaces, code editor wrapper |
| surface | #f7f7f7 | Subtle section backgrounds, search-pill rest, code-inline… |
| surface-soft | #fafafa | Quieter section backgrounds and FAQ accordion |
| surface-code | #1c1c1e | Dark code-block wrapper background |
| hairline | #e5e5e5 | 1px borders and primary dividers |
| hairline-soft | #ededed | Quieter table-row dividers and secondary section breaks |
| hairline-dark | #1f1f1f |  |
| ink | #0a0a0a | Primary headlines and CTA text |
| charcoal | #1c1c1e | Body text, code-inline foreground |
| slate | #3a3a3c | Secondary text and metadata |
| steel | #5a5a5c | Tertiary text, table headers, sidebar inactive items, footer… |
| stone | #888888 | Captions, twoslash cursor color, muted labels |
| muted | #a8a8aa | De-emphasized labels and disabled text |
| on-dark | #ffffff | White text on dark surfaces (hero bands, code blocks, promo… |
| on-dark-muted | #b3b3b3 | Reduced-opacity white for code-block headers and metadata on… |

## 字体

字体族：Inter、Geist Mono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 72px | 600 | 1.05 | -2px | Marketing hero display ("The intelligent Knowledge Platform") |
| display-lg | 56px | 600 | 1.1 | -1.5px | Major section opener ("Built for the intelligence age") |
| heading-1 | 48px | 600 | 1.1 | -1px | Page-level headlines ("Pricing on your terms") |
| heading-2 | 36px | 600 | 1.2 | -0.5px | Section headlines ("Apply to the Mintlify startup program") |
| heading-3 | 28px | 600 | 1.25 |  | Subsection headers, "Tabs" docs page title |
| heading-4 | 22px | 600 | 1.3 |  | Card titles, larger feature headers |
| heading-5 | 18px | 600 | 1.4 |  | Smaller feature headers, FAQ question titles |
| subtitle | 18px | 400 | 1.5 |  | Hero subtitle, lead body |
| body-md | 16px | 400 | 1.5 |  | Primary body text |
| body-md-medium | 16px | 500 | 1.5 |  | Body emphasis |
| body-sm | 14px | 400 | 1.5 |  | Secondary body, table cells, navigation |
| body-sm-medium | 14px | 500 | 1.5 |  | Active sidebar nav, button labels, tab labels |
| caption | 13px | 400 | 1.4 |  | Helper text, fine print, code-block headers |
| caption-bold | 13px | 600 | 1.4 |  | Badge labels |
| micro | 12px | 500 | 1.4 |  | Footer microcopy, label chips |
| micro-uppercase | 11px | 600 | 1.4 | 0.5px | Sidebar section headers, "REQUIRED" labels |
| button-md | 14px | 500 | 1.3 |  | Pill button labels |
| code-md | 14px | 400 | 1.5 |  | Code block content |
| code-sm | 13px | 400 | 1.4 |  | Smaller code, type signatures |
| code-inline | 13px | 500 | 1.3 |  | Inline <Tabs> references in body |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 96px / 120px

- Base unit: 4px (8px primary increment)
- Tokens: 4px (4px) · 8px (8px) · 12px (12px) · 16px (16px) · 20px (20px) · 24px (24px) · 32px (32px) · 40px (40px) · 48px (48px) · 64px (64px) · 96px (96px) · 120px (120px)
- Section rhythm: Marketing pages use 96px (96px) between major bands; pricing comparison tightens to 64px (64px); documentation surfaces use 32px (32px) between subsections
- Card internal padding: Standard 24px (24px) for compact cards; 32px (32px) for pricing cards and feature panels; testimonial card pushes to 64px (64px) for hero-card presence
- Marketing pages use a 1280px max-width with 32px gutters
- Hero and feature bands often use 2-column splits (text left, illustration/mockup right)
- Pricing page renders 3 tier cards in a row at desktop (FREE / Lift Off / Custom), then a comprehensive feature comparison table below
- Documentation pages use a strict 3-column grid: left sidebar nav (~240px), center prose (~720px max-width), right TOC (~200px)
- Logo walls use 6-up rows of customer logos at 80–100px height each

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Inline code chips, micro tags |
| sm | 6px | Sidebar nav items, type badges |
| md | 8px | Inputs, search pill, code blocks, secondary cards |
| lg | 12px | Standard cards, pricing tiers, hero mockup, FAQ items |
| xl | 16px | Larger feature panels |
| xxl | 24px | Featured product showcase tiles |
| full | 9999px | All buttons, pill tabs, badges |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `#e5e5e5` border | Default cards, table rows, form inputs |
| 1 (subtle) | `rgba(0, 0, 0, 0.04) 0px 1px 2px 0px` | Hover-elevated tiles, subtle highlights |
| 2 (card) | `rgba(0, 0, 0, 0.08) 0px 4px 12px 0px` | Standard feature cards |
| 3 (mockup) | `rgba(0, 0, 0, 0.12) 0px 24px 48px -8px` | Hero product mockup framing — the deep diffuse drop on the homepage hero docs preview |
| 4 (brand-tinted) | `rgba(0, 212, 164, 0.08) 0px 8px 24px` | Featured pricing tier glow |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0a0a0a | #ffffff | 14px | 9999px | 10px 20px |  | Black pill primary CTA, the dominant action across all surfaces |
| button-primary-pressed | #1c1c1e | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #e5e5e5 | #a8a8aa |  |  |  |  | 禁用态 |
| button-accent-green | #00d4a4 | #0a0a0a | 14px | 9999px | 10px 20px |  | Mint green pill for brand-emphasis CTAs (hero "Get started", featured… |
| button-on-dark | #ffffff | #0a0a0a | 14px | 9999px | 10px 20px |  | White pill for use on dark hero bands (startups page "Get started") |
| button-secondary | transparent | #0a0a0a | 14px | 9999px | 10px 20px |  | Outlined pill for secondary actions |
| button-ghost | transparent | #0a0a0a | 14px | 8px | 8px 12px |  | Quieter rectangular ghost button (sidebar action, tertiary nav) |
| button-link | transparent | #0a0a0a | 14px |  | 0 |  | Inline text link styled as a subtle button |
| button-icon-circular | #ffffff | #0a0a0a |  | 9999px |  |  | 32×32px circular utility button (close, copy, arrow) |
| card-base | #ffffff |  |  | 12px | 24px |  | Standard documentation/feature card |
| card-feature | #f7f7f7 |  |  | 12px | 32px |  | Feature panel on light gray surface |
| card-help | #ffffff |  |  | 12px | 24px |  | "Need help?" CTA cards below the pricing comparison ("Quickstart… |
| card-startup-perk | #ffffff |  |  | 12px | 24px |  | Startup-program perk grid item ("Discounts and credits", "Priority… |
| pricing-card | #ffffff |  |  | 12px | 32px |  | Standard pricing tier card |
| pricing-card-featured | #ffffff |  |  | 12px | 32px |  | Highlighted pricing tier (Lift Off / featured plan) |
| testimonial-card-feature | #f55a3c | #ffffff |  | 12px | 64px |  | Bright orange large testimonial card with photo + quote ("Cursor —… |
| testimonial-card-quote | #ffffff | #0a0a0a |  | 12px | 32px |  | Smaller white testimonial card on the startups page |
| text-input | #ffffff | #0a0a0a | 16px | 8px | 12px 16px |  | Standard text field |
| text-input-focused | #ffffff | #0a0a0a |  |  |  |  | Activated state |
| search-pill | #f7f7f7 | #5a5a5c | 14px | 8px | 8px 16px | 36px, border | Documentation top-bar search |
| segmented-tab | transparent | #5a5a5c | 14px |  | 12px 16px |  |  |
| segmented-tab-active | transparent | #0a0a0a | 14px |  |  |  |  |
| pill-tab | #ffffff | #5a5a5c | 14px | 9999px | 8px 16px |  |  |
| pill-tab-active | #0a0a0a | #ffffff |  | 9999px |  |  |  |
| toggle-monthly-yearly | #f7f7f7 | #0a0a0a |  | 9999px | 4px |  | Two-state pill toggle (Monthly / Annual on pricing page) |
| badge-discount | #00d4a4 | #0a0a0a | 13px | 9999px | 2px 8px |  | Small green "Save 20%" badge attached to annual toggle |
| badge-required | #d45656 | #ffffff | 11px | 6px | 2px 6px |  | Red "REQUIRED" label on documentation property rows |
| badge-type | #f7f7f7 | #5a5a5c | 13px | 6px | 2px 6px |  | Type signature chip in documentation (e.g |
| badge-tag | rgba(55, 114, 207, 0.15) | #3772cf | 13px | 6px | 2px 8px |  | `<Tabs>` reference highlighted in body text) |
| promo-banner | #0a0a0a | #ffffff | 14px |  | 12px 16px |  | Sticky black promo strip ABOVE the top nav (when present) |
| code-block | #1c1c1e | #ffffff | 14px | 8px | 16px |  | Syntax-highlighted code container |
| code-block-header | #1c1c1e | #b3b3b3 | 13px |  | 8px 16px |  | Header bar above the code with language label + copy button |
| code-inline | #f7f7f7 | #1c1c1e | 13px | 4px | 2px 6px | 6px, border | Inline `<Tabs>` reference in body prose |
| property-row | transparent | #0a0a0a | 14px |  | 16px 0 |  | API property documentation row (e.g |
| feature-comparison-table | #ffffff | #0a0a0a | 14px | 8px |  |  | Detailed pricing-page feature comparison table |
| feature-comparison-row | #ffffff | #0a0a0a |  |  | 16px 20px |  | Individual row inside the comparison table |
| sidebar-nav-item | transparent | #5a5a5c | 14px | 6px | 8px 16px |  |  |
| sidebar-nav-item-active | #f7f7f7 | #0a0a0a | 14px |  |  |  |  |
| sidebar-section-header | transparent | #5a5a5c | 11px |  | 16px 8px |  | Uppercase section header inside sidebar (e.g |
| doc-toc-item | transparent | #5a5a5c | 14px |  | 4px 0 |  |  |
| doc-toc-item-active | transparent | #0a0a0a | 14px |  |  |  |  |
| copy-code-button | transparent | #b3b3b3 | 13px | 6px | 4px 8px |  | "Copy code" button in code-block header |
| hero-band-sky | #87a8c8 | #ffffff |  | 0 | 120px |  | Homepage hero with atmospheric sky-blue to cream gradient and cloud… |
| hero-band-dark | #1a3d4a | #ffffff |  | 0 | 120px |  | Startups hero with dark teal-to-mint gradient and rocket launch… |
| hero-product-mockup | #ffffff |  |  | 12px | 0 |  | Code-editor mockup framed inside the homepage hero |
| logo-wall-item | transparent | #5a5a5c | 16px |  | 20px |  | Customer logo cell in 6-up trust-row grids ("Anthropic / Cognition /… |
| faq-accordion-item | #ffffff |  |  | 8px | 24px |  | Frequently-asked-questions panel item (visible on pricing page) |
| footer-region | #ffffff | #5a5a5c | 14px |  | 64px 32px |  | Multi-column site footer |
| footer-link | transparent | #5a5a5c | 14px |  | 4px 0 |  | Individual link entry in the footer |
| startup-program-card | #ffffff |  |  | 12px | 32px |  | Larger application/program card containing perks grid + apply CTA |
| founder-quote-card | #f55a3c | #ffffff |  | 12px | 32px |  | Cursor founder testimonial card variant on the orange surface |

## 必须

- Reserve #00d4a4 (Mintlify mint) for accent CTAs and active state indicators only
- Use #0a0a0a (black) as the dominant CTA on light backgrounds; switch to button-on-dark…
- Apply 9999px to every button and pill; never soften pill corners
- Pair Inter (UI prose) with Geist Mono (code)
- Use atmospheric gradient hero bands sparingly (only the homepage and startups page); keep deeper…
- Apply 12px (12px) consistently on cards; use 8px (8px) only on compact UI like…
- Keep documentation prose at 16px (16px) with 1.50 line-height

## 禁止

- Don't use #00d4a4 on body text or large surfaces
- Don't introduce additional accent colors beyond mint, tag-blue, error-red, and the testimonial…
- Don't apply heavy shadows on flat documentation cards; reserve elevation for the hero product mockup
- Don't reduce documentation line-height below 1.50
- Don't combine atmospheric gradients with multiple competing color accents in the same hero
- Don't use Inter for code or Geist Mono for prose

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero scales to 36px. Pill nav collapses to hamburger. Pricing tiers stack 1-up. Footer 1-column accordion. |
| Mobile (large) | 480 – 767px | Same as small but feature tiles render 2-up. Hero scales to 44px. |
| Tablet | 768 – 1023px | 2-column feature grids. Pill-tab nav returns. Documentation sidebar collapses to drawer. Hero scales to 56px. |
| Desktop | 1024 – 1279px | Full 3-column docs grid (sidebar / body / TOC). 3-tier pricing card row. Hero at 72px. |
| Wide Desktop | ≥ 1280px | Wider hero gutters, larger product mockup, fixed 240px sidebar. |

- Promo banner stays full-width; truncates at < 480px
- Top nav below 1024px collapses to hamburger; horizontal links move into drawer
- Hero band: 2-column hero (text + mockup) collapses to stacked at < 1024px; mockup rendered below text on mobile
- Documentation grid: 3-column desktop → sidebar-drawer at < 1024px → single-column at < 768px
- Pricing comparison: 3-column tiers → 1-column stacked at < 768px; comparison table becomes horizontal-scroll
- Hero typography: 72px (72px) → 56px tablet → 44px mobile-large → 36px mobile-small

## 其他参数

- #87a8c8 0%,
- recommend 150–200ms ease for hover/focus state transitions
