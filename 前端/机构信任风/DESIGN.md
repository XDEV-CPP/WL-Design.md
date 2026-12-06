---
version: alpha
name: Coinbase-design-analysis
description: "机构信任风：浅色界面，画布 #ffffff，主色 #0052ff，正文色 #0a0b0d，标题字体 'Coinbase Display', -apple-system, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif，卡片圆角 16px。"

colors:
  primary: "#0052ff"
  primary-active: "#003ecc"
  primary-disabled: "#a8b8cc"
  ink: "#0a0b0d"
  body: "#5b616e"
  body-strong: "#0a0b0d"
  muted: "#7c828a"
  muted-soft: "#a8acb3"
  hairline: "#dee1e6"
  hairline-soft: "#eef0f3"
  canvas: "#ffffff"
  surface-soft: "#f7f7f7"
  surface-card: "#ffffff"
  surface-strong: "#eef0f3"
  surface-dark: "#0a0b0d"
  surface-dark-elevated: "#16181c"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-dark-soft: "#a8acb3"
  semantic-up: "#05b169"
  semantic-down: "#cf202f"
  accent-yellow: "#f4b000"

typography:
  display-mega:
    fontFamily: "'Coinbase Display', -apple-system, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 80px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -2px
  display-xl:
    fontFamily: "'Coinbase Display', sans-serif"
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -1.6px
  display-lg:
    fontFamily: "'Coinbase Display', sans-serif"
    fontSize: 52px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -1.3px
  display-md:
    fontFamily: "'Coinbase Display', sans-serif"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.09
    letterSpacing: -1px
  display-sm:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.11
    letterSpacing: -0.5px
  title-lg:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: -0.4px
  title-md:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: 0
  title-sm:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  body-md:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-strong:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  number-display:
    fontFamily: "'Coinbase Mono', 'Coinbase Sans', monospace"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  button:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: 0
  nav-link:
    fontFamily: "'Coinbase Sans', sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  pill: 100px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  base: 16px
  md: 20px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  top-nav-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  top-nav-on-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 20px
    height: 44px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  button-secondary-light:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 20px
    height: 44px
  button-secondary-dark:
    backgroundColor: "{colors.surface-dark-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 20px
    height: 44px
  button-outline-on-dark:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 11px 19px
    height: 44px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.button}"
  button-pill-cta:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 16px 32px
    height: 56px
  hero-band-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-mega}"
    padding: 96px
  hero-band-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 96px
  product-ui-card-dark:
    backgroundColor: "{colors.surface-dark-elevated}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.xl}"
    padding: 32px
  product-ui-card-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 32px
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  asset-row:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 16px 0
  price-up-cell:
    backgroundColor: transparent
    textColor: "{colors.semantic-up}"
    typography: "{typography.number-display}"
  price-down-cell:
    backgroundColor: transparent
    textColor: "{colors.semantic-down}"
    typography: "{typography.number-display}"
  pricing-tier-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  cta-band-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-lg}"
    padding: 96px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 14px 16px
    height: 48px
  search-input-pill:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    padding: 12px 20px
    height: 44px
  badge-pill:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-strong}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  asset-icon-circular:
    backgroundColor: "{colors.surface-strong}"
    rounded: "{rounded.full}"
    size: 32px
  footer-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
  legal-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.caption}"
---

# 机构信任风 · Coinbase-design-analysis

**定位**：Single accent color: #0052ff；Modest display weights；Editorial pill geometry: every CTA is

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0052ff | single brand color |
| primary-active | #003ecc | Press-state darken on the primary pill |
| primary-disabled | #a8b8cc | Faded-blue tint for disabled CTAs |
| ink | #0a0b0d | Display headings, primary nav, body emphasis |
| body | #5b616e | Default running-text |
| body-strong | #0a0b0d | Same as ink, used for stronger emphasis |
| muted | #7c828a | Sub-titles, breadcrumbs, footer secondary |
| muted-soft | #a8acb3 | Disabled link text |
| hairline | #dee1e6 | Default 1px divider on white surfaces |
| hairline-soft | #eef0f3 | Lighter divider |
| canvas | #ffffff | default page floor |
| surface-soft | #f7f7f7 | Subtle alternating band surface |
| surface-card | #ffffff |  |
| surface-strong | #eef0f3 | light-gray fill behind secondary buttons, search pills… |
| surface-dark | #0a0b0d | Deep near-black canvas for full-bleed dark heroes, CTA bands |
| surface-dark-elevated | #16181c | One step lighter, used for floating product-UI mockup cards… |
| on-primary | #ffffff | White text on Coinbase Blue CTAs |
| on-dark | #ffffff | White text on dark heroes |
| on-dark-soft | #a8acb3 | Muted off-white for secondary text on dark |
| semantic-up | #05b169 | "Price up" green, text color only |
| semantic-down | #cf202f | "Price down" red, text color only |
| accent-yellow | #f4b000 | small sub-brand accent used very sparingly on Bitcoin/asset… |

## 字体

字体族：'Coinbase Display', -apple-system, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif、'Coinbase Display', sans-serif、'Coinbase Sans', sans-serif、'Coinbase Mono', 'Coinbase Sans', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 80px | 400 | 1.0 | -2px | Homepage hero h1 |
| display-xl | 64px | 400 | 1.0 | -1.6px | Subsidiary heroes |
| display-lg | 52px | 400 | 1.0 | -1.3px | Section heads |
| display-md | 44px | 400 | 1.09 | -1px | CTA-band headlines |
| display-sm | 36px | 400 | 1.11 | -0.5px | Sub-section heads — CoinbaseSans |
| title-lg | 32px | 400 | 1.13 | -0.4px | Card group titles |
| title-md | 18px | 600 | 1.33 | 0 | Component titles, asset row primary |
| title-sm | 16px | 600 | 1.25 | 0 | List labels |
| body-md | 16px | 400 | 1.5 | 0 | Default body |
| body-strong | 16px | 700 | 1.5 | 0 | Emphasized body |
| body-sm | 14px | 400 | 1.5 | 0 | Footer body |
| caption | 13px | 400 | 1.5 | 0 | Photo captions |
| caption-strong | 12px | 600 | 1.5 | 0 | Badge pill labels |
| number-display | 18px | 500 | 1.4 | 0 | Asset prices, percent changes — CoinbaseMono |
| button | 16px | 600 | 1.15 | 0 | Standard CTA pill |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 48px · 96px.
- Section padding: 96px (96px) for every major editorial band.
- Card internal padding: 32px (32px) for feature cards and product-UI mockups.
- Max content width: ~1200px centered. Hero photography full-bleed.
- Editorial body: Single 12-column grid.
- Feature card grids: 2-up at desktop for hero splits, 3-up for benefit grids.
- Footer: 6-column link list at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Reserved (essentially unused) |
| xs | 4px | Inline tags |
| sm | 8px | Compact rows |
| md | 12px | Form inputs |
| lg | 16px | Mid-size cards |
| xl | 24px | Feature cards, product-UI mockups, pricing tiers |
| pill | 100px | All CTA buttons, search pills, badges |
| full | 9999px | Asset icon circles, avatars |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | 80% of surfaces |
| Hairline border | 1px `#dee1e6` | Feature card outlines on white |
| Soft drop | `0 4px 12px rgba(0, 0, 0, 0.04)` | Single shadow tier — hovered cards |
| Photographic | Full-bleed product-UI mockups | Hero depth |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav-light | #ffffff | #0a0b0d | 14px |  | 64px |  | Background `#ffffff`, text `#0a0b0d`, height 64px |
| top-nav-on-dark | #0a0b0d | #ffffff | 14px |  | 64px |  | Background `#0a0b0d`, text `#ffffff` |
| button-primary | #0052ff | #ffffff | 16px | 100px | 12px 20px |  | The signature Coinbase Blue pill |
| button-primary-active | #003ecc | #ffffff |  | 100px |  |  | Background `#003ecc`, deeper blue |
| button-primary-disabled | #a8b8cc | #ffffff |  | 100px |  |  | Background `#a8b8cc` |
| button-secondary-light | #eef0f3 | #0a0b0d | 16px | 100px | 12px 20px |  | Soft-gray secondary on white surfaces |
| button-secondary-dark | #16181c | #ffffff | 16px | 100px | 12px 20px |  | Background `#16181c`, text `#ffffff`… |
| button-outline-on-dark | transparent | #ffffff | 16px | 100px | 11px 19px |  | Transparent pill with white outline |
| button-tertiary-text | transparent | #0052ff | 16px |  |  |  | Background transparent, text `#0052ff`, type… |
| button-pill-cta | #0052ff | #ffffff | 16px | 100px | 16px 32px |  | Larger pill CTA used on the homepage hero ("Get started") |
| hero-band-dark | #0a0b0d | #ffffff | 80px |  | 96px |  | The signature full-bleed dark hero |
| hero-band-light | #ffffff | #0a0b0d | 80px |  | 96px |  | White-canvas variant used on Wealth and Explore |
| product-ui-card-dark | #16181c | #ffffff |  | 24px | 32px |  | Background `#16181c`, text `#ffffff`… |
| product-ui-card-light | #ffffff | #0a0b0d |  | 24px | 32px |  | Light-canvas variant used on Explore for asset cards |
| feature-card | #ffffff | #0a0b0d | 18px | 24px | 32px |  | Background `#ffffff`, text `#0a0b0d`, type… |
| asset-row | transparent | #0a0b0d | 16px |  | 16px 0 |  | Horizontal row in asset lists (Explore, Wealth) |
| price-up-cell | transparent | #05b169 | 18px |  |  |  |  |
| price-down-cell | transparent | #cf202f | 18px |  |  |  |  |
| pricing-tier-card | #ffffff | #0a0b0d | 16px | 24px | 32px |  | Standard pricing tier on Developer Platform |
| pricing-tier-featured | #0a0b0d | #ffffff | 16px | 24px | 32px |  | Background `#0a0b0d`, text `#ffffff` |
| cta-band-dark | #0a0b0d | #ffffff | 52px |  | 96px |  | Pre-footer "Take control of your money" band |
| text-input | #ffffff | #0a0b0d | 16px | 12px | 14px 16px |  | Background `#ffffff`, text `#0a0b0d`, rounded… |
| search-input-pill | #eef0f3 | #0a0b0d | 16px | 100px | 12px 20px |  | Background `#eef0f3`, rounded `100px`… |
| badge-pill | #eef0f3 | #0a0b0d | 12px | 100px | 4px 12px |  | Small uppercase pill used as section labels ("INSTITUTIONAL"… |
| asset-icon-circular | #eef0f3 |  |  | 9999px |  |  | Circular plate behind asset glyphs |
| footer-light | #ffffff | #5b616e | 14px |  | 64px 48px |  | Background `#ffffff`, text `#5b616e` |
| footer-link | transparent | #5b616e | 14px |  |  |  | Background transparent, text `#5b616e` |
| legal-band | #ffffff | #7c828a | 13px |  |  |  | Bottom strip beneath footer columns |

## 必须

- Reserve #0052ff (Coinbase Blue) for primary CTAs, wordmark, brand-glyph illustrations…
- Set every CTA as 100px (100px); every asset glyph as 9999px
- Keep CoinbaseDisplay headlines at weight 400
- Use the dark/light band rotation as page rhythm
- Render every numerical value in CoinbaseMono via 18px
- Pair every dark hero with a layered product-UI mockup card stack

## 禁止

- Don't introduce a secondary brand color
- Don't bold display copy
- Don't add drop shadow tiers
- Don't use sharp 0px (0px) on CTAs
- Don't mix CoinbaseDisplay and CoinbaseSans inside the same headline
- Don't use trading green/red as a button background
- Don't extract a CTA color from a third-party widget (cookie consent, OneTrust)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | Hero h1 80→40px; feature card grid 1-up; asset row stacks; nav collapses to hamburger; layered product-UI cards collapse to single card. |
| Tablet | 640–1024px | Hero h1 64px; feature card grid 2-up; asset rows stay horizontal but compress columns. |
| Desktop | 1024–1280px | Full hero h1 80px; feature card grid 3-up; full asset row layout. |
| Wide | > 1280px | Content caps at 1200px; hero photography full-bleed. |

- Top nav switches to hamburger sheet below 768px. Sign Up CTA stays visible.
- Hero h1 steps down: 80 → 64 → 52 → 44 → 36px on smallest screens.
- Layered product-UI mockup cards collapse from 2-3 stacked into a single card on mobile.
- Pricing tier rows: 3-up → 2-up → 1-up.
- Asset rows on mobile stack vertically: ticker line on top, price + change line beneath.

## 其他参数

- CoinbaseDisplay → Inter at weight 400, letter-spacing -1.5%.
