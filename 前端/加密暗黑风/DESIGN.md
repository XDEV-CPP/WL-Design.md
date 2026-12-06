---
version: alpha
name: Binance-design-analysis
description: "加密暗黑风：，主色 #fcd535，正文色 #181a20，标题字体 BinanceNova, -apple-system, BlinkMacSystemFont, sans-serif，卡片圆角 8px。"

colors:
  primary: "#fcd535"
  primary-active: "#f0b90b"
  primary-disabled: "#3a3a1f"
  ink: "#181a20"
  body: "#eaecef"
  body-on-light: "#181a20"
  muted: "#707a8a"
  muted-strong: "#929aa5"
  hairline-on-light: "#eaecef"
  hairline-on-dark: "#2b3139"
  border-strong: "#cdd1d6"
  canvas-light: "#ffffff"
  canvas-dark: "#0b0e11"
  surface-card-dark: "#1e2329"
  surface-elevated-dark: "#2b3139"
  surface-soft-light: "#fafafa"
  surface-strong-light: "#f5f5f5"
  on-primary: "#181a20"
  on-dark: "#ffffff"
  trading-up: "#0ecb81"
  trading-down: "#f6465d"
  accent-turquoise: "#2dbdb6"
  info: "#3b82f6"
  info-ring: "#3b82f6"

typography:
  hero-display:
    fontFamily: "BinanceNova, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -1px
  display-lg:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.5px
  display-md:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.3px
  display-sm:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0
  title-lg:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  title-md:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0
  title-sm:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  number-display:
    fontFamily: "BinancePlex, BinanceNova, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.3px
  number-md:
    fontFamily: "BinancePlex, BinanceNova, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  number-sm:
    fontFamily: "BinancePlex, BinanceNova, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  button:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  nav-link:
    fontFamily: "BinanceNova, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 24px
    height: 40px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.muted}"
    rounded: "{rounded.md}"
  button-primary-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 14px 32px
  button-secondary-on-dark:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 24px
  button-secondary-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 24px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.button}"
  button-trading-up:
    backgroundColor: "{colors.trading-up}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 8px 20px
  button-trading-down:
    backgroundColor: "{colors.trading-down}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 8px 20px
  button-subscribe:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 6px 16px
    height: 28px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  top-nav-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 64px
  top-nav-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  hero-band-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.hero-display}"
    padding: 80px
  stat-callout-card:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.number-display}"
  trust-badge:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.lg}"
    padding: 16px 20px
  markets-table-card:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 24px
  markets-row:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.number-md}"
    padding: 12px 0
  price-up-cell:
    backgroundColor: transparent
    textColor: "{colors.trading-up}"
    typography: "{typography.number-md}"
  price-down-cell:
    backgroundColor: transparent
    textColor: "{colors.trading-down}"
    typography: "{typography.number-md}"
  search-input-on-dark:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 10px 16px
    height: 40px
  text-input-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 40px
  funds-safu-band:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.primary}"
    typography: "{typography.display-lg}"
    padding: 80px
  feature-photo-card:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.xl}"
  qr-promo-card:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  faq-row:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.md}"
    padding: 20px 0
  cta-band-dark:
    backgroundColor: "{colors.surface-card-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.xl}"
    padding: 48px
  arena-hero-gradient:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.primary}"
    typography: "{typography.display-lg}"
    padding: 80px
  cookie-consent-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 16px
  buy-crypto-amount-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.number-display}"
    rounded: "{rounded.lg}"
    padding: 24px
  steps-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.lg}"
    padding: 24px
  price-chart-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  conversion-cell:
    backgroundColor: transparent
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
  trader-row:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    padding: 12px 0
  footer-light:
    backgroundColor: "{colors.surface-soft-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    padding: 64px
---

# 加密暗黑风 · Binance-design-analysis

**定位**：Single accent color: #fcd535 does；Custom type stack: BinanceNova and；Multi-theme: marketing pages default dark

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #fcd535 | single brand color |
| primary-active | #f0b90b | press / hover-darker variant |
| primary-disabled | #3a3a1f | desaturated dark-yellow used on disabled CTAs over dark canvas |
| ink | #181a20 | strongest text on light surfaces |
| body | #eaecef | Default running-text on dark canvas |
| body-on-light | #181a20 | light-mode body text reuses the ink token |
| muted | #707a8a | Footer links, breadcrumbs, captions, table column headers |
| muted-strong | #929aa5 | second-tier muted for emphasized labels |
| hairline-on-light | #eaecef | 1px border tone on light surfaces |
| hairline-on-dark | #2b3139 | 1px border tone on dark surfaces |
| border-strong | #cdd1d6 | heavier border tone used on disabled secondary buttons |
| canvas-light | #ffffff | page floor on transactional pages (buy crypto, deposit forms… |
| canvas-dark | #0b0e11 | primary page floor |
| surface-card-dark | #1e2329 | Cards, navigation dropdowns, secondary buttons over dark… |
| surface-elevated-dark | #2b3139 | One step lighter, used for nested cards, hovered nav items, and… |
| surface-soft-light | #fafafa | Footer surface and disabled states |
| surface-strong-light | #f5f5f5 | Form input backgrounds in muted contexts |
| on-primary | #181a20 | Black text on yellow primary CTAs |
| on-dark | #ffffff | Pure white for high-contrast headlines on dark canvas |
| trading-up | #0ecb81 | Price-up green, used as text color in tables, charts, and… |
| trading-down | #f6465d | Price-down red |
| accent-turquoise | #2dbdb6 | small secondary accent used very sparingly on Smart Money's… |
| info | #3b82f6 | Inline info badges and the focus-ring base |
| info-ring | #3b82f6 |  |

## 字体

字体族：BinanceNova, -apple-system, BlinkMacSystemFont, sans-serif、BinanceNova, sans-serif、BinancePlex, BinanceNova, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 64px | 700 | 1.1 | -1px | Homepage h1 ("316,258,026 USERS TRUST US") |
| display-lg | 48px | 700 | 1.1 | -0.5px | Brand-claim headlines ("FUNDS ARE SAFU"), prize-pool hero ("Futures Masters Arena") |
| display-md | 40px | 600 | 1.15 | -0.3px | Section heads on long-scroll pages |
| display-sm | 32px | 600 | 1.2 | 0 | CTA band headlines ("Secure, Low-Fee Trading on Binance") |
| title-lg | 24px | 600 | 1.3 | 0 | Sub-section titles |
| title-md | 20px | 600 | 1.35 | 0 | QR-promo cards, feature card titles |
| title-sm | 16px | 600 | 1.4 | 0 | Trust badges, FAQ rows, step labels |
| number-display | 40px | 700 | 1.1 | -0.3px | Big stat numbers (15,000 BTC, $429,423,449) — BinancePlex |
| number-md | 16px | 500 | 1.4 | 0 | Markets table prices, table cells — BinancePlex |
| number-sm | 14px | 500 | 1.4 | 0 | Inline prices, % changes — BinancePlex |
| body-md | 14px | 400 | 1.5 | 0 | Default running-text — BinanceNova |
| body-sm | 13px | 400 | 1.5 | 0 | Cookie consent text, footer body |
| caption | 12px | 500 | 1.4 | 0 | Small meta labels |
| button | 14px | 600 | 1 | 0 | Standard CTA button labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 80px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 80px.
- Section padding (vertical): 80px (80px) — slightly tighter than airy marketing sites (96px) because Binance pages mix marketing bands with dense product surfaces (markets tables, FAQ accordions).
- Card internal padding: 24px (24px) for content cards and markets tables; 32px (32px) for QR-promo cards and CTA bands; 16px (16px) for trust badges and table rows.
- Gutters: 24px (24px) between cards in 3-up grids; 16px (16px) inside footer column gutters and dense FAQ lists.
- Max content width: ~1280px centered on marketing pages; ~1440px on product surfaces (markets, smart-money tables) where horizontal density matters.
- Editorial body: Single 12-column grid; product pages often use 8/4 split (main panel + side rail).
- Markets table: 5-column header (Pair / Last Price / 24h Change / 24h Volume / Action), with the first column carrying coin icon + symbol pair.
- Footer: 6-column link list at desktop, wrapping to 2-up at tablet and 1-up on mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | Almost no use — reserved for very small badges |
| sm | 4px | Small inline buttons (subscribe, trading-up / trading-down inline) |
| md | 6px | Standard CTA buttons, primary buttons, primary input fields |
| lg | 8px | Search input, content cards, trust badges, sub-cards |
| xl | 12px | Elevated card containers (markets-table-card, QR-promo-card, CTA bands) |
| pill | 9999px | Prominent feature CTAs ("Sign Up" pill on dark, futures-arena "Join Now") |
| full | 9999px | Coin icons, avatars |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, hero bands, footer |
| Soft hairline | 1px `#2b3139` or `#eaecef` | Inputs, table dividers, FAQ row separators, secondary buttons |
| Card surface | `#1e2329` background on dark canvas, `#ffffff` on light context — no shadow | All elevated cards (markets-table-card, QR-promo-card, feature-photo-card, trust-badges) |
| Subtle drop shadow | Faint shadow visible only when a card sits over imagery | Used sparingly on the buy-crypto-amount-card on transactional pages |
| Focus ring | `0 0 0 2px #3b82f6` at 50% alpha | Input + button keyboard focus state |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #fcd535 | #181a20 | 14px | 6px | 12px 24px |  | Background `#fcd535`, text `#181a20` (black on… |
| button-primary-active | #f0b90b | #181a20 |  | 6px |  |  |  |
| button-primary-disabled | #3a3a1f | #707a8a |  | 6px |  |  | 禁用态 |
| button-primary-pill | #fcd535 | #181a20 | 14px | 9999px | 14px 32px |  | A larger pill variant of the primary CTA used for top-of-page sign-up… |
| button-secondary-on-dark | #1e2329 | #ffffff | 14px | 6px | 12px 24px |  | Used over `#0b0e11` for less-emphasized actions |
| button-secondary-on-light | #ffffff | #181a20 | 14px | 6px | 12px 24px |  | Background `#ffffff` with `#eaecef`… |
| button-tertiary-text | transparent | #eaecef | 14px |  |  |  | Inline text button with no background |
| button-trading-up | #0ecb81 | #ffffff | 14px | 4px | 8px 20px |  | A solid green button used on price-up signals (Buy / Long actions) |
| button-trading-down | #f6465d | #ffffff | 14px | 4px | 8px 20px |  | Symmetric red variant for Sell / Short actions |
| button-subscribe | #fcd535 | #181a20 | 14px | 4px | 6px 16px |  | Compact yellow CTA used in the Smart Money traders table to subscribe… |
| text-link | transparent | #fcd535 | 14px |  |  |  | Inline body links in `#fcd535` (yellow on dark, also yellow… |
| top-nav-dark | #0b0e11 | #ffffff | 14px |  | 64px |  | The marketing top nav on dark canvas |
| top-nav-light | #ffffff | #181a20 | 14px |  | 64px |  | The transactional top nav on light canvas (buy crypto, deposit pages) |
| hero-band-dark | #0b0e11 | #ffffff | 64px |  | 80px |  | Full-width dark band carrying the homepage h1 + sub-headline + dual… |
| stat-callout-card | transparent | #fcd535 | 40px |  |  |  | Inline yellow stat numbers (15,000 BTC, 7,488,223, $429,423,449) |
| trust-badge | #1e2329 | #ffffff | 16px | 8px | 16px 20px |  | Small dark cards holding "No.1 Customer Service" / "No.1 Trading… |
| markets-table-card | #1e2329 | #ffffff | 14px | 12px | 24px |  | The right-side markets table on the homepage |
| markets-row | transparent | #ffffff | 16px |  | 12px 0 |  | A single row inside the markets table |
| price-up-cell | transparent | #0ecb81 | 16px |  |  |  |  |
| price-down-cell | transparent | #f6465d | 16px |  |  |  |  |
| search-input-on-dark | #1e2329 | #ffffff | 14px | 8px | 10px 16px |  | The "Search currencies" input on the homepage hero |
| text-input-on-light | #ffffff | #181a20 | 14px | 6px | 10px 16px |  | Standard input on transactional pages |
| funds-safu-band | #0b0e11 | #fcd535 | 48px |  | 80px |  | The yellow-headlined "FUNDS ARE SAFU" band |
| feature-photo-card | #1e2329 | #ffffff |  | 12px |  |  | The "Trade on the go" section's photo strip — 3 lifestyle photos… |
| qr-promo-card | #1e2329 | #ffffff | 20px | 12px | 32px |  | Anywhere, anytime." card with QR code |
| faq-row | transparent | #ffffff | 16px | 6px | 20px 0 |  | Transparent background, padding 20px vertical, hairline divider… |
| cta-band-dark | #1e2329 | #ffffff | 32px | 12px | 48px |  | The "Secure, Low-Fee Trading on Binance" pre-footer CTA band |
| arena-hero-gradient | #0b0e11 | #fcd535 | 48px |  | 80px |  | The Futures Arena product-launch hero |
| cookie-consent-card | #ffffff | #181a20 | 13px | 8px | 16px |  | The cookie banner card visible on the homepage |
| buy-crypto-amount-card | #ffffff | #181a20 | 40px | 8px | 24px |  | The right-rail card on the Buy BTC page |
| steps-card | #ffffff | #181a20 | 16px | 8px | 24px |  | The "How to Buy Crypto" 3-up cards (Enter Amount → Confirm Order →… |
| price-chart-card | #ffffff | #181a20 | 14px | 8px | 24px |  | The "Bitcoin Markets" card carrying the BTC price chart |
| conversion-cell | transparent | #181a20 | 14px |  |  |  | A single row in the BTC ↔ USD conversion table |
| trader-row | transparent | #ffffff | 14px |  | 12px 0 |  | A single row in the top-traders table on /smart-money |
| footer-light | #fafafa | #181a20 | 14px |  | 64px |  | The light-gray footer that closes every page (including dark-canvas… |

## 必须

- Reserve #fcd535 (Binance Yellow) for primary actions, brand-claim headlines, and the…
- Keep button-primary (yellow with black text) as the universal primary CTA across both…
- Use button-trading-up (green) and button-trading-down (red) only for…
- Use BinancePlex for every number
- Choose canvas mode by surface intent: dark for marketing / product showcase / trading dashboards…
- Anchor every editorial band with 80px (80px)

## 禁止

- Don't introduce a second brand color
- Don't use yellow for body text or large surface fills
- Don't use #0ecb81 / #f6465d as background fills on cards
- Don't soften display weight
- Don't add atmospheric gradients to the canvas (mesh, aurora, glow effects)
- Don't invert button-primary's text color

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Top nav collapses to hamburger; hero h1 drops from 64px to ~36px; markets table converts to a horizontally-scrollable card list; demo grids drop to 1-up; footer 6 columns wrap to 2 |
| Tablet | 768–1024px | Top nav stays horizontal but tightens, secondary menu items hide behind a "More" dropdown; markets table 2-up; pricing/feature grids 2-up |
| Desktop | 1024–1440px | Full top-nav with all primary menu items; 5-column markets table; trading dashboards in 8/4 split (chart + side rail) |
| Wide | > 1440px | Same as desktop with more outer breathing room; max content width caps at 1280-1440px depending on surface |

- Top nav collapses to hamburger at < 768px; the menu opens as a full-screen sheet with the same yellow accent CTAs anchored to the bottom of the sheet.
- Markets table reflows to a horizontally-scrollable single card per coin pair on mobile.
- The hero stat numbers ("316M USERS") shrink proportionally rather than wrapping — Binance's biggest claim must always read as a single block.
- Trading dashboards switch from chart + side-rail to chart-only with a separate "Trade" tab on mobile.
- The light footer stays full-bleed at every breakpoint — it does not collapse to a separate dark variant.

## 其他参数

- Adjust display headlines down by ~3% in line-height to match BinanceNova's tighter cap height.
- Top row carries pair selector ($79,065.04, +0.45%)
- Coin icons in markets tables are 32 × 32px, with the entire row tappable for 44px+ effective target.
