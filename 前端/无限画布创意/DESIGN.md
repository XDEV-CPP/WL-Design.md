---
version: alpha
name: Miro-design-analysis
description: "无限画布创意：浅色界面，画布 #ffffff，主色 #1c1c1e，正文色 #1c1c1e，标题字体 Roobert PRO，卡片圆角 12px。"

colors:
  primary: "#1c1c1e"
  on-primary: "#ffffff"
  brand-yellow: "#ffd02f"
  brand-yellow-deep: "#fcb900"
  yellow-light: "#fff4c4"
  yellow-dark: "#746019"
  brand-blue: "#4262ff"
  blue-450: "#5b76fe"
  blue-pressed: "#2a41b6"
  brand-coral: "#ff9999"
  coral-light: "#ffc6c6"
  coral-dark: "#600000"
  brand-rose: "#ffd8f4"
  rose-light: "#fde0f0"
  brand-pink: "#fde0f0"
  brand-teal: "#0fbcb0"
  teal-light: "#c3faf5"
  moss-dark: "#187574"
  brand-orange-light: "#ffe6cd"
  brand-red: "#fbd4d4"
  brand-red-dark: "#e3c5c5"
  success-accent: "#00b473"
  canvas: "#ffffff"
  surface: "#f7f8fa"
  surface-soft: "#fafbfc"
  surface-yellow: "#fff8e0"
  surface-pricing-featured: "#f5f3ff"
  hairline: "#e0e2e8"
  hairline-soft: "#eef0f3"
  hairline-strong: "#c7cad5"
  ink-deep: "#050038"
  ink: "#1c1c1e"
  charcoal: "#2c2c34"
  slate: "#555a6a"
  steel: "#6b6f7e"
  stone: "#8e91a0"
  muted: "#a5a8b5"
  on-dark: "#ffffff"
  on-dark-muted: "#a5a8b5"
  footer-bg: "#1c1c1e"

typography:
  hero-display:
    fontFamily: Roobert PRO
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -2px
  display-lg:
    fontFamily: Roobert PRO
    fontSize: 60px
    fontWeight: 500
    lineHeight: 1.10
    letterSpacing: -1.5px
  heading-1:
    fontFamily: Roobert PRO
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -1px
  heading-2:
    fontFamily: Roobert PRO
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.5px
  heading-3:
    fontFamily: Roobert PRO
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.25
  heading-4:
    fontFamily: Roobert PRO
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.30
  heading-5:
    fontFamily: Roobert PRO
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.40
  subtitle:
    fontFamily: Roobert PRO
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
  body-md:
    fontFamily: Roobert PRO
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
  body-md-medium:
    fontFamily: Roobert PRO
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.50
  body-sm:
    fontFamily: Roobert PRO
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  body-sm-medium:
    fontFamily: Roobert PRO
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: Roobert PRO
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.40
  caption-bold:
    fontFamily: Roobert PRO
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.40
  micro:
    fontFamily: Roobert PRO
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.40
  micro-uppercase:
    fontFamily: Roobert PRO
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.40
    letterSpacing: 0.5px
  button-md:
    fontFamily: Roobert PRO
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.30
  stat-display:
    fontFamily: Roobert PRO
    fontSize: 64px
    fontWeight: 500
    lineHeight: 1.10
    letterSpacing: -1.5px

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 20px
  xxxl: 28px
  feature: 32px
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
    padding: "12px 24px"
  button-primary-pressed:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.muted}"
  button-yellow:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
  button-blue:
    backgroundColor: "{colors.brand-blue}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    border: "1px solid {colors.hairline-strong}"
  button-on-dark:
    backgroundColor: "{colors.on-dark}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.brand-blue}"
    typography: "{typography.body-sm-medium}"
    padding: "0"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 36px
    border: "1px solid {colors.hairline}"
  card-base:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
  card-feature-yellow:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.primary}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xxl}"
  card-feature-coral:
    backgroundColor: "{colors.coral-light}"
    textColor: "{colors.primary}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xxl}"
  card-feature-teal:
    backgroundColor: "{colors.teal-light}"
    textColor: "{colors.primary}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xxl}"
  card-feature-rose:
    backgroundColor: "{colors.rose-light}"
    textColor: "{colors.primary}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xxl}"
  card-customer-story:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "0"
    border: "1px solid {colors.hairline-soft}"
  card-stat:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.stat-display}"
    padding: "{spacing.lg}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  pricing-card-featured:
    backgroundColor: "{colors.surface-pricing-featured}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
    border: "2px solid {colors.brand-blue}"
  pricing-card-enterprise:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    border: "1px solid {colors.hairline-strong}"
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "2px solid {colors.brand-blue}"
  search-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs} {spacing.md}"
    height: 40px
    border: "1px solid {colors.hairline}"
  filter-dropdown:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.md}"
    border: "1px solid {colors.hairline-strong}"
  pill-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.md}"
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
  badge-promo:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-tag-yellow:
    backgroundColor: "{colors.surface-yellow}"
    textColor: "{colors.yellow-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-tag-purple:
    backgroundColor: "{colors.surface-pricing-featured}"
    textColor: "{colors.brand-blue}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-tag-coral:
    backgroundColor: "{colors.coral-light}"
    textColor: "{colors.coral-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-success:
    backgroundColor: "{colors.success-accent}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-discount:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 6px"
  promo-banner:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
  comparison-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.hairline}"
  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    padding: "{spacing.md} {spacing.lg}"
    border: "0 0 1px {colors.hairline-soft} solid"
  template-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md}"
    border: "1px solid {colors.hairline}"
  whiteboard-mockup:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "0"
    border: "1px solid {colors.hairline-soft}"
    shadow: "rgba(5, 0, 56, 0.08) 0px 12px 32px -4px"
  faq-accordion-item:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    border: "0 0 1px {colors.hairline} solid"
  logo-wall-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-md-medium}"
    padding: "{spacing.lg}"
  hero-band-marketing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.hero-display}"
    rounded: "0"
    padding: "{spacing.hero}"
  cta-banner-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.feature}"
    padding: "{spacing.section}"
  industry-tile:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  capterra-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    border: "1px solid {colors.hairline}"
  footer-region:
    backgroundColor: "{colors.footer-bg}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
  footer-link:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
  app-store-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
---

# 无限画布创意 · Miro-design-analysis

**定位**：Stark white canvas + Miro wordmark in；Black-pill primary CTAs as the dominant；Pastel feature cards that echo the actual

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1c1c1e |  |
| on-primary | #ffffff | primary 上的文字 |
| brand-yellow | #ffd02f | wordmark color, top promo banner, "yellow tag" pills |
| brand-yellow-deep | #fcb900 | Darker variant for hover states and emphasis |
| yellow-light | #fff4c4 | Pale yellow background tint for tag chips |
| yellow-dark | #746019 | Yellow-tag text color (dark olive) for chip foreground |
| brand-blue | #4262ff | Action blue for inline links and featured-pricing-tier border |
| blue-450 | #5b76fe |  |
| blue-pressed | #2a41b6 | Pressed-state blue |
| brand-coral | #ff9999 | Coral accent for warm callouts |
| coral-light | #ffc6c6 | Pale coral for feature card backgrounds |
| coral-dark | #600000 | Coral-tag text color (deep wine) |
| brand-rose | #ffd8f4 | Soft rose-pink for feature card variants |
| rose-light | #fde0f0 |  |
| brand-pink | #fde0f0 | Pale pink for soft callouts |
| brand-teal | #0fbcb0 | Brand teal |
| teal-light | #c3faf5 | Pale teal for feature card backgrounds |
| moss-dark | #187574 | Deep teal-green text color |
| brand-orange-light | #ffe6cd | Soft orange for feature card backgrounds |
| brand-red | #fbd4d4 | Soft red for error backgrounds |
| brand-red-dark | #e3c5c5 | Stronger red for error borders |
| success-accent | #00b473 | Confirmation/success indicator green |
| canvas | #ffffff | Page background and primary card surface |
| surface | #f7f8fa | Subtle section backgrounds, search-pill rest |
| surface-soft | #fafbfc | Quieter section divisions |
| surface-yellow | #fff8e0 | Pale yellow-tinted surface for tag chip |
| surface-pricing-featured | #f5f3ff | Pale lavender for featured pricing tier |
| hairline | #e0e2e8 | 1px borders and primary dividers |
| hairline-soft | #eef0f3 | Quieter table-row dividers |
| hairline-strong | #c7cad5 | Stronger 1px border for inputs |
| ink-deep | #050038 | Headlines on lighter feature cards |
| ink | #1c1c1e | Primary headlines and body text |
| charcoal | #2c2c34 | Body emphasis text |
| slate | #555a6a | Secondary text, metadata |
| steel | #6b6f7e | Tertiary text, footer links |
| stone | #8e91a0 | Captions, muted labels |
| muted | #a5a8b5 | Disabled labels, input placeholders |
| on-dark | #ffffff | White text on dark surfaces |
| on-dark-muted | #a5a8b5 | Reduced-opacity white on dark |
| footer-bg | #1c1c1e |  |

## 字体

字体族：Roobert PRO

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 80px | 500 | 1.05 | -2px | Marketing hero ("See how teams get great done with Miro") |
| display-lg | 60px | 500 | 1.1 | -1.5px | Major section openers |
| heading-1 | 48px | 500 | 1.15 | -1px | Page-level headlines |
| heading-2 | 36px | 500 | 1.2 | -0.5px | Subsection headlines |
| heading-3 | 28px | 500 | 1.25 |  | Card titles |
| heading-4 | 22px | 500 | 1.3 |  | Feature tile titles |
| heading-5 | 18px | 500 | 1.4 |  | FAQ questions, smaller cards |
| subtitle | 18px | 400 | 1.5 |  | Hero subtitle |
| body-md | 16px | 400 | 1.5 |  | Primary body text |
| body-md-medium | 16px | 500 | 1.5 |  | Logo wall labels |
| body-sm | 14px | 400 | 1.5 |  | Secondary body, table cells |
| body-sm-medium | 14px | 500 | 1.5 |  | Filter dropdowns, button labels |
| caption | 13px | 400 | 1.4 |  | Helper text |
| caption-bold | 13px | 600 | 1.4 |  | Badge labels, tag chips |
| micro | 12px | 500 | 1.4 |  | Footer microcopy |
| micro-uppercase | 11px | 600 | 1.4 | 0.5px | Section dividers in tables |
| button-md | 14px | 500 | 1.3 |  | Pill button labels |
| stat-display | 64px | 500 | 1.1 | -1.5px | "100M+ users" stat callouts |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 96px / 120px

- Base unit: 4px (8px primary increment)
- Tokens: 4px (4px) · 8px (8px) · 12px (12px) · 16px (16px) · 20px (20px) · 24px (24px) · 32px (32px) · 40px (40px) · 48px (48px) · 64px (64px) · 96px (96px) · 120px (120px)
- Section rhythm: Marketing pages use 96px (96px); pricing comparison tightens to 64px (64px); customer story stack uses 32px (32px)
- Card internal padding: 24px (24px) for compact cards; 32px (32px) for feature panels
- Marketing pages use 1280px max-width with 32px gutters
- Pricing page renders 4-tier card row at desktop (Free / Starter / Business / Enterprise)
- Customer stories page uses 2-column grid with filter dropdowns
- AI Workflows page uses 2-column hero, then 3-up feature grid

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chips, micro-controls |
| sm | 6px | Discount badges |
| md | 8px | Inputs, search-pill |
| lg | 12px | Standard cards, table containers |
| xl | 16px | Pricing cards, feature panels |
| xxl | 20px | Larger feature cards |
| xxxl | 28px | Pastel feature cards (yellow, rose, coral, teal) |
| feature | 32px | Hero CTA banner cards |
| full | 9999px | All buttons, pill tabs, badges |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `#eef0f3` border | Default cards, table rows, form inputs |
| 1 (subtle) | `rgba(5, 0, 56, 0.04) 0px 1px 2px 0px` | Subtle hover-elevated tiles |
| 2 (card) | `rgba(5, 0, 56, 0.06) 0px 4px 12px 0px` | Standard feature cards |
| 3 (mockup) | `rgba(5, 0, 56, 0.08) 0px 12px 32px -4px` | Hero whiteboard mockup framing |
| 4 (modal) | `rgba(5, 0, 56, 0.12) 0px 16px 48px -8px` | Modals, dropdowns |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #1c1c1e | #ffffff | 14px | 9999px | 12px 24px |  | Black pill primary CTA, the dominant action ("Get started free") |
| button-primary-pressed | #2c2c34 | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #e0e2e8 | #a5a8b5 |  |  |  |  | 禁用态 |
| button-yellow | #ffd02f | #1c1c1e | 14px | 9999px | 12px 24px |  | Brand-yellow pill for moments of brand emphasis |
| button-blue | #4262ff | #ffffff | 14px | 9999px | 12px 24px |  | Brand-blue pill for inline action callouts |
| button-secondary | transparent | #1c1c1e | 14px | 9999px | 12px 24px |  | Outlined pill for secondary actions ("Book a demo") |
| button-on-dark | #ffffff | #1c1c1e | 14px | 9999px | 12px 24px |  | White pill for dark CTA banners |
| button-ghost | transparent | #1c1c1e | 14px | 8px | 8px 12px |  | Quieter rectangular ghost button |
| button-link | transparent | #4262ff | 14px |  | 0 |  | Inline text link |
| button-icon-circular | #ffffff | #1c1c1e |  | 9999px |  |  | 36×36px circular utility button |
| card-base | #ffffff |  |  | 16px | 24px |  | Standard content card |
| card-feature | #ffffff |  |  | 28px | 32px |  | White feature card with larger 28px corners |
| card-feature-yellow | #ffd02f | #1c1c1e |  | 28px | 32px |  | Pastel-yellow feature card |
| card-feature-coral | #ffc6c6 | #1c1c1e |  | 28px | 32px |  | Pastel-coral feature card variant |
| card-feature-teal | #c3faf5 | #1c1c1e |  | 28px | 32px |  | Pastel-teal feature card variant |
| card-feature-rose | #fde0f0 | #1c1c1e |  | 28px | 32px |  | Pastel-rose feature card variant |
| card-customer-story | #ffffff |  |  | 28px | 0 |  | Customer story card |
| card-stat | transparent | #1c1c1e | 64px |  | 20px |  | Stat-row cell for "100M+ users" |
| pricing-card | #ffffff |  |  | 16px | 32px |  | Standard pricing tier card |
| pricing-card-featured | #f5f3ff |  |  | 16px | 32px |  | Featured pricing tier (Business — lavender background + blue border) |
| pricing-card-enterprise | #1c1c1e | #ffffff |  | 16px | 32px |  | Dark-canvas enterprise tier card |
| text-input | #ffffff | #1c1c1e | 16px | 8px | 12px 16px |  | Standard text field |
| text-input-focused | #ffffff | #1c1c1e |  |  |  |  | Activated state |
| search-pill | #f7f8fa | #6b6f7e | 14px | 8px | 8px 16px | 40px, border | Search bar |
| filter-dropdown | #ffffff | #1c1c1e | 14px | 9999px | 8px 16px |  | Pill-shaped filter dropdown ("Company use" / "Industry" / "Use case") |
| pill-tab | #ffffff | #6b6f7e | 14px | 9999px | 8px 16px |  |  |
| pill-tab-active | #1c1c1e | #ffffff |  | 9999px |  |  |  |
| toggle-monthly-yearly | #f7f8fa | #1c1c1e |  | 9999px | 4px |  | Two-state pill toggle (Monthly / Annual on pricing) |
| badge-promo | #ffd02f | #1c1c1e | 13px | 9999px | 4px 10px |  | Yellow promo banner badge |
| badge-tag-yellow | #fff8e0 | #746019 | 13px | 9999px | 4px 10px |  | Soft-yellow feature tag chip ("Yellow" tag on AI Workflows page) |
| badge-tag-purple | #f5f3ff | #4262ff | 13px | 9999px | 4px 10px |  | Lavender feature tag chip ("AI agent" tag) |
| badge-tag-coral | #ffc6c6 | #600000 | 13px | 9999px | 4px 10px |  | Coral feature tag chip variant |
| badge-success | #00b473 | #ffffff | 13px | 9999px | 4px 10px |  | Green success indicator |
| badge-discount | #ffd02f | #1c1c1e | 13px | 6px | 2px 6px |  | Yellow rectangular discount pill ("Save 15%") |
| promo-banner | #1c1c1e | #ffffff | 14px |  | 12px 16px |  | Sticky black promo strip ABOVE the top nav |
| comparison-table | #ffffff | #1c1c1e | 14px | 8px |  |  | Pricing feature comparison table |
| comparison-row | #ffffff | #1c1c1e |  |  | 16px 20px |  | Individual feature row |
| template-card | #ffffff |  |  | 16px | 16px |  | Template thumbnail card |
| whiteboard-mockup | #ffffff |  |  | 16px | 0 |  | Real Miro-board UI rendered as feature illustration |
| faq-accordion-item | #ffffff |  |  | 8px | 24px |  | FAQ panel item |
| logo-wall-item | transparent | #6b6f7e | 16px |  | 20px |  | Customer logo wordmark cell |
| hero-band-marketing | #ffffff | #1c1c1e | 80px | 0 | 120px |  | Marketing hero band |
| cta-banner-dark | #1c1c1e | #ffffff |  | 32px | 64px |  | Dark CTA banner at the bottom of feature pages |
| industry-tile | #ffffff |  |  | 16px | 24px |  | Industry-vertical tile |
| capterra-badge | #ffffff | #1c1c1e | 13px | 8px | 12px 16px |  | Review/rating badge in the footer |
| footer-region | #1c1c1e | #ffffff | 14px |  | 64px 32px |  | Massive multi-column dark footer |
| footer-link | transparent | #a5a8b5 | 14px |  | 4px 0 |  | Individual link in the footer |
| app-store-badge | #ffffff | #1c1c1e | 13px | 8px | 12px 16px |  | App store / Google Play download pill |

## 必须

- Reserve #ffd02f for the wordmark, top promo banner, and "yellow tag" chips
- Use #1c1c1e (black) as the dominant CTA on all surfaces
- Pair pastel feature cards (yellow, rose, coral, teal) with white feature cards in the same viewport
- Apply 9999px to every button, every pill tab, every status badge
- Apply 28px (28px) to pastel feature cards
- Use real Miro-board mockups as feature illustrations
- Maintain Roobert PRO across every UI surface

## 禁止

- Don't use #ffd02f on standard CTAs or large background surfaces
- Don't introduce additional accent colors beyond yellow + brand pastels
- Don't soften corners on buttons; the pill is a brand signature
- Don't reduce hero leading below 1.05
- Don't apply heavy shadows on flat documentation cards; reserve elevation for whiteboard mockups
- Don't use stock photography

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero scales to 36px. Pill nav collapses to hamburger. Pricing tiers stack 1-up. |
| Mobile (large) | 480 – 767px | Feature tiles 2-up. Hero scales to 48px. |
| Tablet | 768 – 1023px | 2-column feature grids. Pill-tab nav returns. |
| Desktop | 1024 – 1279px | 4-tier pricing card row. Customer story grid 2-up. Hero at 64px. |
| Wide Desktop | ≥ 1280px | Full hero presentation, 80px hero display. |

- Promo banner stays full-width; truncates at < 480px
- Top nav below 1024px collapses to hamburger
- Hero band: 2-column hero collapses to stacked at < 1024px
- Pricing comparison: 4-column tiers → 2-column tablet → 1-column mobile; comparison table becomes horizontal-scroll
- Customer story grid: 2-up → 1-up at < 768px
- Hero typography: 80px → 60px tablet → 48px mobile-large → 36px mobile-small

## 其他参数

- Customer logos wall presents wordmarks inline at consistent 100px height
- recommend 150–200ms ease
