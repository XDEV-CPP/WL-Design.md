---
version: alpha
name: Meta-design-analysis
description: "元宇宙社交风：浅色界面，画布 #ffffff，主色 #0064e0，正文色 #1c1e21，标题字体 Optimistic VF，卡片圆角 8px。"

colors:
  primary: "#0064e0"
  primary-deep: "#0457cb"
  primary-soft: "#0091ff"
  on-primary: "#ffffff"
  ink-button: "#000000"
  on-ink-button: "#ffffff"
  fb-blue: "#1876f2"
  meta-link: "#385898"
  oculus-purple: "#a121ce"
  success: "#31a24c"
  success-bg: "#24e400"
  attention: "#f2a918"
  warning: "#f7b928"
  warning-bg: "#ffe200"
  critical: "#e41e3f"
  critical-strong: "#f0284a"
  canvas: "#ffffff"
  surface-soft: "#f1f4f7"
  ink-deep: "#0a1317"
  ink: "#1c1e21"
  charcoal: "#444950"
  slate: "#4b4c4f"
  steel: "#5d6c7b"
  stone: "#8595a4"
  hairline: "#ced0d4"
  hairline-soft: "#dee3e9"
  disabled-text: "#bcc0c4"

typography:
  hero-display:
    fontFamily: Optimistic VF
    fontSize: 64px
    fontWeight: 500
    lineHeight: 1.16
    fontFeature: "ss01, ss02"
  display-lg:
    fontFamily: Optimistic VF
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.17
    fontFeature: "ss01, ss02"
  heading-lg:
    fontFamily: Optimistic VF
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.28
    fontFeature: "ss01, ss02"
  heading-md:
    fontFamily: Optimistic VF
    fontSize: 28px
    fontWeight: 300
    lineHeight: 1.21
    fontFeature: "ss01, ss02"
  heading-sm:
    fontFamily: Optimistic VF
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.25
    fontFeature: "ss01, ss02"
  subtitle-lg:
    fontFamily: Optimistic VF
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.44
  subtitle-md:
    fontFamily: Optimistic VF
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.44
  body-md-bold:
    fontFamily: Optimistic VF
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.50
    letterSpacing: -0.16px
  body-md:
    fontFamily: Optimistic VF
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: -0.16px
  body-sm-bold:
    fontFamily: Optimistic VF
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.43
    letterSpacing: -0.14px
  body-sm:
    fontFamily: Optimistic VF
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.14px
  caption-bold:
    fontFamily: Optimistic VF
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.33
  caption:
    fontFamily: Optimistic VF
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
  button-md:
    fontFamily: Optimistic VF
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.43
    letterSpacing: -0.14px
  link-md:
    fontFamily: Optimistic VF
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.50
    letterSpacing: -0.16px

rounded:
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 16px
  xxl: 24px
  xxxl: 32px
  feature: 40px
  full: 100px
  circle: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 10px
  md: 12px
  base: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  xxxl: 40px
  section-sm: 48px
  section: 64px
  section-lg: 80px
  hero: 120px

components:
  button-primary:
    backgroundColor: "{colors.ink-button}"
    textColor: "{colors.on-ink-button}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "14px 30px"
  button-primary-pressed:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.on-ink-button}"
  button-primary-disabled:
    backgroundColor: "{colors.disabled-text}"
    textColor: "{colors.canvas}"
  button-buy-cta:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "14px 30px"
  button-buy-cta-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "12px 28px"
    border: "2px solid {colors.ink-deep}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
    border: "2px solid rgba(10, 19, 23, 0.12)"
  button-pill-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-bold}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    border: "1px solid {colors.hairline}"
  button-pill-tab-active:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.canvas}"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.circle}"
    size: 40px
  card-product-feature:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
  card-feature-photo:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "0"
    border: "none"
  card-promo-strip:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.section}"
  card-icon-feature:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  card-checkout-summary:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
    shadow: "rgba(20, 22, 26, 0.3) 0px 1px 4px 0px"
  product-thumbnail:
    backgroundColor: "{colors.surface-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.base}"
    aspect-ratio: "1 / 1"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
    border: "1px solid {colors.hairline}"
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "2px solid {colors.fb-blue}"
  text-input-error:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "1px solid {colors.critical-strong}"
  search-pill:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.md} {spacing.lg}"
    height: 40px
  radio-option:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    border: "1px solid rgba(10, 19, 23, 0.12)"
  radio-option-selected:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    border: "2px solid #0143b5"
  color-swatch-circle:
    rounded: "{rounded.circle}"
    size: 32px
    border: "2px solid {colors.canvas}"
  badge-promo-yellow:
    backgroundColor: "{colors.warning}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-attention:
    backgroundColor: "{colors.attention}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-critical:
    backgroundColor: "{colors.critical}"
    textColor: "{colors.canvas}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  promo-banner:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.canvas}"
    typography: "{typography.body-sm-bold}"
    padding: "{spacing.md} {spacing.xl}"
  faq-accordion-item:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  why-buy-tile:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl} {spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  warranty-card:
    backgroundColor: "{colors.surface-soft}"
    rounded: "{rounded.xxl}"
    padding: "{spacing.xxl}"
  footer-region:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
  hero-band-marketing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.canvas}"
    typography: "{typography.hero-display}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.section-lg}"
  product-gallery-pdp:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.base}"
  color-sku-picker-row:
    backgroundColor: "{colors.surface-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.base}"
  feature-icon-row:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  tech-specs-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    border: "1px solid {colors.hairline-soft}"
  testimonial-customer-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
---

# 元宇宙社交风 · Meta-design-analysis

**定位**：Stark white canvas carrying full-bleed；Two-tier primary button system: marketing；Optimistic VF as the universal display +

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0064e0 | buy-now CTA color |
| primary-deep | #0457cb | Pressed-state and dark-surface variant of the cobalt primary… |
| primary-soft | #0091ff | Translucent background tint for informational callouts… |
| on-primary | #ffffff | primary 上的文字 |
| ink-button | #000000 |  |
| on-ink-button | #ffffff | ink-button 上的文字 |
| fb-blue | #1876f2 | Selected radio/checkbox state and inline form-control… |
| meta-link | #385898 | Reserved for legacy navigation and footer link affordances |
| oculus-purple | #a121ce | VR product accent |
| success | #31a24c | "In stock", "Free returns" affirmations |
| success-bg | #24e400 |  |
| attention | #f2a918 | Mid-priority alerts and timed callouts |
| warning | #f7b928 | Promotional banners ("Get 25% off…") and limited-time tags |
| warning-bg | #ffe200 |  |
| critical | #e41e3f | Validation errors, destructive feedback |
| critical-strong | #f0284a | Form-input error border and inline error labels |
| canvas | #ffffff | Page background and primary card surface |
| surface-soft | #f1f4f7 | Subtle product-thumbnail and warranty-card background; also the… |
| ink-deep | #0a1317 | Primary headline and body text on light surfaces |
| ink | #1c1e21 | Standard body and secondary headline text |
| charcoal | #444950 | Tertiary body text and form-button labels |
| slate | #4b4c4f | Section-header copy and supporting microcopy |
| steel | #5d6c7b | Quieter caption text and footer link hierarchy |
| stone | #8595a4 | Disabled or de-emphasized labels |
| hairline | #ced0d4 | 1px input border and form-control divider |
| hairline-soft | #dee3e9 | Quieter divider used on cards, footer separators, and section… |
| disabled-text | #bcc0c4 |  |

## 字体

字体族：Optimistic VF

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 64px | 500 | 1.16 |  | Homepage hero ("Get 25% off…", category opener) |
| display-lg | 48px | 500 | 1.17 |  | Section-opener display ("Made for prescriptions. Built for comfort.") |
| heading-lg | 36px | 500 | 1.28 |  | Subsection headlines ("Why buy from Meta", "Tech specs") |
| heading-md | 28px | 300 | 1.21 |  | Editorial subheads in lighter weight ("Look forward", "Built for prescriptions") |
| heading-sm | 24px | 500 | 1.25 |  | Card titles, feature-tile headers |
| subtitle-lg | 18px | 700 | 1.44 |  | Bold callouts, FAQ question titles |
| subtitle-md | 18px | 400 | 1.44 |  | Body lead and longer-line subtitles |
| body-md-bold | 16px | 700 | 1.5 | -0.16px | Body emphasis and link-md |
| body-md | 16px | 400 | 1.5 | -0.16px | Primary body text |
| body-sm-bold | 14px | 700 | 1.43 | -0.14px | Pill tab labels, footer headings |
| body-sm | 14px | 400 | 1.43 | -0.14px | Secondary body, helper text |
| caption-bold | 12px | 700 | 1.33 |  | Badge labels, timestamps |
| caption | 12px | 400 | 1.33 |  | Footer fine print, legal microcopy |
| button-md | 14px | 700 | 1.43 | -0.14px | Pill button labels |
| link-md | 16px | 700 | 1.5 | -0.16px | Inline navigation links |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 10px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 80px / 120px

- Base unit: 4px increment with 8px as the dominant primary step.
- Tokens: 4px (4px) · 8px (8px) · 10px (10px) · 12px (12px) · 16px (16px) · 20px (20px) · 24px (24px) · 32px (32px) · 40px (40px) · 48px (48px) · 64px (64px) · 80px (80px) · 120px (120px).
- Section rhythm: Marketing sections separate at 80px (80px); product detail sections compress to 64px (64px); FAQ stacks tighten further to 32px (32px).
- Card internal padding: Standard 32px (32px); icon-feature tiles compress to 24px (24px); promo-strip cards expand to 64px (64px) for hero presence.
- Marketing page max-width sits around 1280px with 32–48px gutters.
- The PDP layout uses a 2-column split: hero gallery (~58% width) + sticky purchase rail (~42%, with max-width: 380px on the rail).
- Three-up feature grids ("Why buy from Meta") use a 24px column gap; six-up product thumbnail rows (color/SKU pickers) use a 12px gap.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | Inline checkbox marks, fine UI corners |
| sm | 4px | Tags, micro-controls |
| md | 6px | Square thumbnail rounding |
| lg | 8px | Form inputs, radio-option containers |
| xl | 16px | Standard feature cards, FAQ accordion items |
| xxl | 24px | Warranty / accessory tiles, ghost-style action cards |
| xxxl | 32px | Photographic feature cards, big promo strips |
| feature | 40px | Accessory hero panels, "Built for prescriptions" cards |
| full | 100px | Pill buttons, tab chips, badges |
| circle | 9999px | Color swatches, circular icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `32px` rounding + `#dee3e9` border | Default product cards, why-buy tiles |
| 1 (subtle) | `rgba(0, 0, 0, 0.2) 1px 0px` | Pill-tab activation indicator |
| 2 (sticky panel) | `rgba(20, 22, 26, 0.3) 0px 1px 4px 0px` | PDP right-rail purchase summary, sticky mobile checkout bar |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #ffffff | 14px | 100px | 14px 30px |  | Black pill primary CTA for marketing surfaces ("Shop", "Pre-order") |
| button-primary-pressed | #444950 | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #bcc0c4 | #ffffff |  |  |  |  | 禁用态 |
| button-buy-cta | #0064e0 | #ffffff | 14px | 100px | 14px 30px |  | Cobalt pill primary CTA for commerce flows ("Add to cart"… |
| button-buy-cta-pressed | #0457cb | #ffffff |  |  |  |  | 按下态 |
| button-secondary | transparent | #0a1317 | 14px | 100px | 12px 28px |  | Outlined ghost CTA, often paired with primary in dual-CTA hero… |
| button-ghost | transparent | #0a1317 | 14px | 100px | 10px 22px | 无边框 | Quieter outlined variant used for tertiary CTAs |
| button-pill-tab | #ffffff | #1c1e21 | 14px | 100px | 8px 16px |  |  |
| button-pill-tab-active | #0a1317 | #ffffff |  |  |  |  |  |
| button-icon-circular | #ffffff | #1c1e21 |  | 9999px |  |  | 40×40px circular utility buttons (carousel arrows, share, favorite) |
| card-product-feature | #ffffff |  |  | 32px | 32px |  | White feature card with product photography and copy (homepage… |
| card-feature-photo | #ffffff |  |  | 32px | 0 | 无边框 | Edge-to-edge photographic showcase tile with NO chrome (homepage… |
| card-promo-strip | #0a1317 | #ffffff |  | 32px | 64px |  | Dark full-width promo card with embedded copy + CTAs (homepage "Meta… |
| card-icon-feature | #ffffff |  |  | 16px | 24px |  | Three-up feature tile with line icon, headline, and short copy ("Free… |
| card-checkout-summary | #ffffff |  |  | 16px | 24px |  | PDP right-rail sticky summary with title, price, color picker, "Add… |
| product-thumbnail | #f1f4f7 |  |  | 16px | 16px |  | Square product image cell used in color/SKU pickers and "People also… |
| text-input | #ffffff | #1c1e21 | 16px | 8px | 12px |  | Standard form field (footer email subscribe, support form) |
| text-input-focused | #ffffff | #1c1e21 |  |  |  |  | Activated state |
| text-input-error | #ffffff | #1c1e21 |  |  |  |  | Validation error state |
| search-pill | #f1f4f7 | #5d6c7b | 14px | 100px | 12px 20px |  | Top-nav search field |
| radio-option | #ffffff |  |  | 8px | 20px |  |  |
| radio-option-selected | #ffffff |  |  | 8px |  |  | 选中态 |
| color-swatch-circle |  |  |  | 9999px |  |  | Round color/material picker (Ray-Ban frame finishes, glass colors) |
| badge-promo-yellow | #f7b928 | #0a1317 | 12px | 100px | 4px 10px |  | Limited-time offer chip ("Limited time", "Sale") |
| badge-attention | #f2a918 | #ffffff | 12px | 100px | 4px 10px |  | Mid-priority status indicator ("Almost gone", "Selling fast") |
| badge-success | #31a24c | #ffffff | 12px | 100px | 4px 10px |  | Affirmative status ("In stock", "Verified", "Free shipping") |
| badge-critical | #e41e3f | #ffffff | 12px | 100px | 4px 10px |  | Urgent/destructive label ("Out of stock", "Discontinued", error chips) |
| promo-banner | #0a1317 | #ffffff | 14px |  | 12px 24px |  | Sticky full-width promotional strip ABOVE the top nav ("Get 25% off… |
| faq-accordion-item | #ffffff |  |  | 16px | 24px |  |  |
| why-buy-tile | #ffffff |  |  | 16px | 32px 24px |  | 4-up reassurance tile row in the lower marketing zone |
| warranty-card | #f1f4f7 |  |  | 24px | 32px |  | Promo callout for warranty + finance offers ("1y Warranty", "Meta… |
| footer-region | #ffffff | #5d6c7b | 14px |  | 64px 32px |  | Dense multi-column site footer |
| hero-band-marketing | #ffffff | #ffffff | 64px | 32px | 80px |  | Full-bleed photographic hero with overlaid copy + dual-CTA pair |
| product-gallery-pdp | #ffffff |  |  | 32px | 16px | 1px #dee3e9 border | Product detail page main hero: 4-up vertical thumbnail strip on the… |
| color-sku-picker-row | #f1f4f7 |  |  | 8px | 16px |  | Six-up grid of square product variants with name + price below each |
| feature-icon-row | #ffffff |  |  | 16px | 24px |  | Four reassurance benefits ("Free 2-day delivery", "Free 30-day… |
| tech-specs-table | #ffffff | #1c1e21 | 14px | 8px | 20px |  | Two-column key/value table for product specifications |
| testimonial-customer-card | #ffffff | #1c1e21 | 16px | 16px | 32px |  | Small editorial card with author + quote + photo |

## 必须

- Reserve #0064e0 (cobalt) for buy-now CTAs only
- Use #000000 (black) for marketing-surface primary CTAs
- Apply 100px to every button, every category pill, every badge, every chip
- Apply 32px to photographic product cards and 16px to icon-feature tiles to…
- Switch on ss01, ss02 together for any Optimistic VF heading
- Use the 300-weight 28px for editorial subheads

## 禁止

- Don't use #0064e0 (cobalt) for marketing-surface primary buttons
- Don't introduce additional accent colors beyond cobalt + Oculus purple
- Don't soften the corners of pill buttons below 100px
- Don't run feature cards without rounding
- Don't reduce 16px line-height below 1.50
- Don't apply heavy shadows to marketing cards

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero text drops to `48px` or smaller. Pill tabs collapse into hamburger drawer. PDP gallery stacks above purchase rail; rail becomes sticky bottom bar. |
| Mobile (large) | 480 – 767px | Same as small but feature tiles render two-up. |
| Tablet | 768 – 1023px | Two-column feature grids. Pill-tab nav returns. PDP gallery + purchase rail render side-by-side at compressed proportions (~60/40). |
| Desktop | 1024 – 1359px | Full three- and four-up feature grids; full pill-tab category nav; PDP at standard 58/42 split. |
| Wide Desktop | ≥ 1360px | Same as desktop with wider hero gutters and larger product photography. |

- Promo banner stays full-width on all breakpoints; truncates with ellipsis on small mobile, retains the inline link affordance.
- Pill-tab nav below 768px collapses into a hamburger drawer; the active tab is rendered as a label inside the closed nav.
- PDP layout: gallery stacks above the purchase summary at < 1024px; the summary becomes a sticky bottom bar with price + "Add to cart" button at < 768px. The full summary remains scrollable above the sticky bar.
- Feature grids (3-up, 4-up) collapse to 2-up at 768–1023px and 1-up at < 768px. Card padding compresses from 32px to 24px at the 1-up breakpoint.
- Hero typography: 64px (64px) drops to 36px (36px) at < 768px and 24px (24px) at < 480px.
- Footer: 6-column desktop layout reflows to 2-column at tablet and accordion-collapsed groups at mobile.

## 其他参数

- Hero sections give product imagery 50–70% of the viewport height
- | 9999px | 50% | Color swatches, circular icon buttons |
- Main image area: ~720×720px on desktop, 32px rounding, photographic surface.
- To hit AAA, the swatch carries a 12px clear hit zone around it (effective hit target ~56px).
- recommend 150–250ms ease-out for primary surface transitions and 300ms ease-in-out for accordion expand/collapse.
