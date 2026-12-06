---
version: alpha
name: mydealz Analysis
description: "社区促销风：浅色界面，画布 #f3f5f7，主色 #30a83c，正文色 #000000，标题字体 Averta CY，卡片圆角 8px。"

colors:
  primary: "#30a83c"
  on-primary: "#ffffff"
  green-strong: "#197e25"
  discount-surface: "#defde4"
  hot: "#ce1736"
  cold: "#034eb1"
  warm: "#fb6001"
  premium: "#7457dd"
  canvas: "#f3f5f7"
  surface: "#ffffff"
  ink: "#000000"
  body: "#6b6d70"
  muted: "#a7a9ac"
  hairline: "#dfe1e4"
  warning-surface: "#faf9ca"
  warning-text: "#9f5c0c"

typography:
  display:
    fontFamily: Averta CY
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0
  heading-lg:
    fontFamily: Averta CY
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading:
    fontFamily: Averta CY
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  lead:
    fontFamily: Averta CY
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body:
    fontFamily: Averta CY
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  ui:
    fontFamily: Averta CY
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  caption:
    fontFamily: Averta CY
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  micro:
    fontFamily: Averta CY
    fontSize: 10px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  mono:
    fontFamily: monospace
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 2px
  sm: 4px
  md: 8px
  full: 540px
  circle: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 40px

components:
  nav-bar:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    borderColor: "{colors.hairline}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "0px 14px"
  button-outline-green:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "0px 14px"
    borderColor: "{colors.primary}"
  button-outline-neutral:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "0px 12px"
    borderColor: "{colors.hairline}"
  button-muted:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "0px 14px"
    borderColor: "{colors.hairline}"
  button-tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "0px 4px"
  search-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body}"
    typography: "{typography.body}"
    rounded: "{rounded.full}"
    borderColor: "{colors.hairline}"
  deal-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "16px"
  temperature-control:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.hot}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    borderColor: "{colors.hairline}"
  temperature-up:
    textColor: "{colors.hot}"
    typography: "{typography.ui}"
  temperature-down:
    textColor: "{colors.cold}"
    typography: "{typography.ui}"
  price-lockup:
    textColor: "{colors.primary}"
    typography: "{typography.heading-lg}"
  discount-badge:
    backgroundColor: "{colors.discount-surface}"
    textColor: "{colors.green-strong}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  badge-neutral-subtle:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "0px 4px"
  badge-filled:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
    borderColor: "{colors.surface}"
  premium-badge:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.premium}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
  warning-badge:
    backgroundColor: "{colors.warning-surface}"
    textColor: "{colors.warning-text}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  text-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.full}"
    padding: "9px 35px"
  email-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "9px 16px"
  timestamp-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
  sidebar-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "16px"
  avatar:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.circle}"
    borderColor: "{colors.surface}"
  country-selector:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    borderColor: "{colors.hairline}"
  footer:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.body}"
    borderColor: "{colors.hairline}"

  # ─── Examples (illustrative) — kit-mirror surfaces ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body}"
---

# 社区促销风 · mydealz Analysis

**定位**：One brand green owns every action and every；Signature hot/cold temperature control:；Fully-round 540px pills for

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #30a83c | brand's core |
| on-primary | #ffffff | primary 上的文字 |
| green-strong | #197e25 | darker green for green text on light surfaces (discount-badge… |
| discount-surface | #defde4 | soft green pill behind a saving percentage |
| hot | #ce1736 | deal's degree reading and the up-vote arrow |
| cold | #034eb1 | down-vote arrow |
| warm | #fb6001 | warm accent for rising/trending deals, sitting between cold and… |
| premium | #7457dd | Highlight accent for premium / featured content markers |
| canvas | #f3f5f7 | cool light-gray page ground that stacked white cards sit on |
| surface | #ffffff | every card, the nav, the footer, buttons |
| ink | #000000 | True black for deal titles, headings, and primary text |
| body | #6b6d70 | Mid gray for secondary copy, metadata, muted button labels |
| muted | #a7a9ac | Light gray for the quietest captions and placeholder text |
| hairline | #dfe1e4 | 1px border on cards, buttons, and dividers |
| warning-surface | #faf9ca | soft-yellow pill and amber-brown text used for expiring /… |
| warning-text | #9f5c0c |  |

## 字体

字体族：Averta CY、monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 48px | 700 | 1.1 | 0 | Page hero headline |
| heading-lg | 24px | 700 | 1.2 | 0 | Section titles, deal price |
| heading | 20px | 700 | 1.25 | 0 | Card / block headings |
| lead | 18px | 500 | 1.4 | 0 | Lead paragraphs, prominent links |
| body | 16px | 500 | 1.5 | 0 | Body copy, deal descriptions |
| ui | 14px | 700 | 1.3 | 0 | Button labels, temperature, badges |
| caption | 12px | 500 | 1.3 | 0 | Metadata, timestamps |
| micro | 10px | 700 | 1.2 | 0 | Micro-labels, counts |
| mono | 16px | 500 | 1.4 | 0 | Voucher codes |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 40px

- Base unit: 8px

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | Tightest inline chips |
| sm | 4px | Discount / filled badges, small tags |
| md | 8px | Deal cards, sidebar cards, thumbnails, tag buttons |
| full | 540px | Buttons, search pill, temperature control, filter chips — the pill signature |
| circle | 9999px | Avatars, icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat on `#f3f5f7` | Page ground, footer |
| 1 | 1px `#dfe1e4` border | Deal cards, sidebar cards, buttons, inputs |
| 2 | Soft shadow `rgba(11,22,44,0.09) 0 4px 12px` | Elevated / hovered cards, dropdowns |
| 3 | Deeper drop `rgba(0,0,0,0.38) -1px 11px 15px -11px` | Overlays, sticky bars |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #000000 | 14px |  |  |  |  |
| button-primary | #30a83c | #ffffff | 14px | 540px | 0px 14px |  | the green action ("Zum Deal", "Deal-Alarm anlegen", "Hinzufügen") |
| button-outline-green | #ffffff | #30a83c | 14px | 540px | 0px 14px |  | brand-tinted secondary ("+ Beitrag") |
| button-outline-neutral | #ffffff | #000000 | 14px | 540px | 0px 12px |  | quiet chrome ("Menü") |
| button-muted | #ffffff | #6b6d70 | 14px | 540px | 0px 14px |  | de-emphasized action ("Ohne Zustimmung weiter") |
| button-tag | #ffffff | #000000 | 16px | 8px | 0px 4px |  | compact utility control |
| search-pill | #ffffff | #6b6d70 | 16px | 540px |  |  | the header search |
| deal-card | #ffffff | #000000 |  | 8px | 16px |  | the feed's atom |
| temperature-control | #ffffff | #ce1736 | 14px | 540px |  |  | the brand's defining component |
| temperature-up |  | #ce1736 | 14px |  |  |  |  |
| temperature-down |  | #034eb1 | 14px |  |  |  |  |
| price-lockup |  | #30a83c | 24px |  |  |  | the deal's number |
| discount-badge | #defde4 | #197e25 | 14px | 4px | 4px 8px |  | the saving |
| badge-neutral-subtle | #ffffff | #000000 | 16px | 8px | 0px 4px |  |  |
| badge-filled | #f3f5f7 | #6b6d70 | 16px | 4px | 4px 8px |  |  |
| premium-badge | #ffffff | #7457dd | 14px | 4px |  |  | highlighted-content marker |
| warning-badge | #faf9ca | #9f5c0c | 14px | 4px | 4px 8px |  | expiring / caution state |
| text-input | #ffffff | #000000 | 16px | 540px | 9px 35px |  | 输入框 |
| email-input | #ffffff | #000000 | 16px | 8px | 9px 16px |  |  |
| timestamp-pill | #f3f5f7 | #6b6d70 | 12px | 8px |  |  | "Gepostet vor …" marker |
| sidebar-card | #ffffff | #000000 |  | 8px | 16px |  | coupon / news / discussion tiles |
| avatar | #f3f5f7 |  |  | 9999px |  |  | author / community |
| country-selector | #ffffff | #000000 | 16px | 8px |  |  |  |
| footer | #ffffff | #6b6d70 |  |  |  |  |  |
| ex-pricing-tier | #ffffff | #000000 |  | 8px | 16px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 8px | 16px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 8px | 16px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 8px | 16px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #f3f5f7 |  |  | 4px | 8px 12px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 8px | 16px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 8px | 16px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 8px | 24px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 16px | 8px | 8px 12px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #30a83c green for actions and prices
- Keep the temperature-control pairing intact: #034eb1 down, #ce1736 up and temperature
- Pill every button, chip, search, and the temperature control to 540px; keep content cards…
- Put savings in the #defde4 mint badge beside the green price
- Hold typography to Averta CY 500 / 700; bold every price and temperature
- Separate cards with #dfe1e4 borders and the #f3f5f7 gutter, not heavy shadows

## 禁止

- Don't recolor prices or primary actions away from #30a83c green
- Don't split the temperature pairing or recolor the vote arrows
- Don't introduce shadows on resting feed cards; the soft 4–12px shadow is for elements that lift
- Don't use a third or fourth type weight
- Don't let #fb6001 orange or #7457dd violet drift into decorative use; they are…
- Don't square off the pills

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Single-column feed; sidebar drops; nav collapses to the "Menü" pill; temperature control and CTA stack under the card body |
| Desktop | ≥ 768px | Feed + right sidebar two-column shell; full nav row with search pill and category strip |
