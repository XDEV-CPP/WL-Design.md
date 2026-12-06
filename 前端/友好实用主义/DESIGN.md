---
version: alpha
name: Airbnb-design-analysis
description: "友好实用主义：浅色界面，画布 #ffffff，主色 #ff385c，正文色 #222222，标题字体 'Airbnb Cereal VF', Circular, -apple-system, system-ui, Roboto, 'Helvetica Neue', sans-serif，卡片圆角 20px。"

colors:
  primary: "#ff385c"
  primary-active: "#e00b41"
  primary-disabled: "#ffd1da"
  primary-error-text: "#c13515"
  primary-error-text-hover: "#b32505"
  luxe: "#460479"
  plus: "#92174d"
  ink: "#222222"
  body: "#3f3f3f"
  muted: "#6a6a6a"
  muted-soft: "#929292"
  hairline: "#dddddd"
  hairline-soft: "#ebebeb"
  border-strong: "#c1c1c1"
  canvas: "#ffffff"
  surface-soft: "#f7f7f7"
  surface-card: "#ffffff"
  surface-strong: "#f2f2f2"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  legal-link: "#428bff"
  star-rating: "#222222"
  scrim: "#000000"

typography:
  display-xl:
    fontFamily: "'Airbnb Cereal VF', Circular, -apple-system, system-ui, Roboto, 'Helvetica Neue', sans-serif"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.43
    letterSpacing: 0
  display-lg:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.18
    letterSpacing: -0.44px
  display-md:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 21px
    fontWeight: 700
    lineHeight: 1.43
    letterSpacing: 0
  display-sm:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.20
    letterSpacing: -0.18px
  title-md:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  title-sm:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0
  rating-display:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -1px
  body-md:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  caption:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.29
    letterSpacing: 0
  caption-sm:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.23
    letterSpacing: 0
  badge:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: 0
  micro-label:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: 0
  uppercase-tag:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 8px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.32px
    textTransform: uppercase
  button-md:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0
  button-sm:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.29
    letterSpacing: 0
  link:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  nav-link:
    fontFamily: "'Airbnb Cereal VF', Circular, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 14px
  lg: 20px
  xl: 32px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  base: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 14px 24px
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 13px 23px
    height: 48px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
  button-pill-rausch:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 10px 20px
  search-orb:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    height: 48px
  icon-button-circle:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    height: 32px
  icon-button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    height: 40px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 80px
  product-tab-active:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
  product-tab-inactive:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.nav-link}"
  search-bar-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 14px 24px
    height: 64px
  search-field-segment:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    padding: 8px 24px
  category-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.button-sm}"
  category-tab-active:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
  property-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
  property-card-photo:
    rounded: "{rounded.md}"
  experience-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.md}"
  city-link-block:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.title-sm}"
  rating-display-card:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.rating-display}"
  guest-favorite-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.badge}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  new-tag:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.uppercase-tag}"
    rounded: "{rounded.full}"
    padding: 2px 6px
  amenity-row:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 12px 0
  reviews-card:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
  host-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 24px
  reservation-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  date-picker-day:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
  date-picker-day-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 12px
    height: 56px
  footer-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: 48px 80px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
  legal-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.caption-sm}"
---

# 友好实用主义 · Airbnb-design-analysis

**定位**：Single accent color: #ff385c；Custom variable type: Airbnb Cereal VF.；Three-product top nav: Homes, Experiences

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff385c | single brand color |
| primary-active | #e00b41 | press / pointer-down variant |
| primary-disabled | #ffd1da | pale tint used on disabled CTAs |
| primary-error-text | #c13515 | Inline error text for form validation |
| primary-error-text-hover | #b32505 | Darkens on link hover |
| luxe | #460479 | Sub-brand accent for Airbnb Luxe |
| plus | #92174d | Sub-brand accent for Airbnb Plus |
| ink | #222222 | dominant text color on light surfaces |
| body | #3f3f3f | secondary running-text color used inside long-form review and… |
| muted | #6a6a6a | Sub-titles inside city link blocks ("Cottage rentals", "Villa… |
| muted-soft | #929292 | Disabled link text |
| hairline | #dddddd | search bar dividers, table separators, footer column splitters… |
| hairline-soft | #ebebeb | lighter divider used on long-scrolling editorial body separators |
| border-strong | #c1c1c1 | heavier stroke used on disabled outline buttons and form input… |
| canvas | #ffffff | default page floor for every public page |
| surface-soft | #f7f7f7 | used on disabled fields, sub-nav hover backgrounds, and the… |
| surface-card | #ffffff |  |
| surface-strong | #f2f2f2 | circular icon-button surface (e.g., the breadcrumb back-arrow… |
| on-primary | #ffffff | White text on Rausch CTAs |
| on-dark | #ffffff | dark 上的文字 |
| legal-link | #428bff | Inline links inside legal copy (Privacy, Terms) |
| star-rating | #222222 | Airbnb's star icon and "4.81" rating numbers all render in ink… |
| scrim | #000000 | global modal backdrop tone |

## 字体

字体族：'Airbnb Cereal VF', Circular, -apple-system, system-ui, Roboto, 'Helvetica Neue', sans-serif、'Airbnb Cereal VF', Circular, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 28px | 700 | 1.43 | 0 | Homepage h1 ("Inspiration for future getaways") |
| display-lg | 22px | 500 | 1.18 | -0.44px | Listing detail h1 ("Close to Fethiye Aliyah Bali Beach…") |
| display-md | 21px | 700 | 1.43 | 0 | Section heads inside listing detail ("What this place offers") |
| display-sm | 20px | 600 | 1.2 | -0.18px | Sub-section titles ("Things to know") |
| title-md | 16px | 600 | 1.25 | 0 | City link block titles ("Wilmington", "Athens") |
| title-sm | 16px | 500 | 1.25 | 0 | Footer column heads ("Support", "Hosting", "Airbnb") |
| rating-display | 64px | 700 | 1.1 | -1px | Listing detail rating display ("4.81") |
| body-md | 16px | 400 | 1.5 | 0 | Default running-text inside listing copy |
| body-sm | 14px | 400 | 1.43 | 0 | Card meta lines, dates, prices, distance text |
| caption | 14px | 500 | 1.29 | 0 | Search field segment labels ("Where", "When", "Who") |
| caption-sm | 13px | 400 | 1.23 | 0 | Footer legal line ("© 2026 Airbnb, Inc.") |
| badge | 11px | 600 | 1.18 | 0 | "Guest favorite" floating badge text |
| micro-label | 12px | 700 | 1.33 | 0 | Card amenity micro-labels ("Inline 6") |
| uppercase-tag | 8px | 700 | 1.25 | 0.32px | "NEW" badge on product nav tabs |
| button-md | 16px | 500 | 1.25 | 0 | Primary CTA button labels |
| button-sm | 14px | 500 | 1.29 | 0 | Pill button labels (category strip) |
| link | 14px | 400 | 1.43 | 0 | Inline body links |
| nav-link | 16px | 600 | 1.25 | 0 | Top product-nav labels (Homes, Experiences, Services) |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

- Base unit: 4px (with 2px micro-step).
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 48px · 64px.
- Section padding (vertical): 64px (64px) for major page bands; tighter than typical SaaS marketing (80–96px) because marketplace pages need higher card density per scroll.
- Card internal padding: 24px (24px) for host-card and reservation-card; 16px (16px) for property-card meta block; 8px (8px) for caption / date-row gutters.
- Gutters: 16px (16px) between cards in the homepage city grid; 24px (24px) inside footer column gutters; 4px (4px) on dense category-strip dividers.
- Max content width: ~1280px centered on the homepage and editorial pages. Listing detail pages cap closer to 1080px to keep the photo banner and reservation rail readable.
- City link grid (homepage footer): 6-column grid at desktop with each cell housing a city name in 16px and a category sub-label in 14px muted.
- Listing detail: 2-column with photo / amenity body on the left (~64% width) and a sticky reservation card (reservation-card) on the right (~32%).
- Footer: 3-column link list (Support / Hosting / Airbnb) at desktop, collapsing to 1-column on mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px |  |
| xs | 4px |  |
| sm | 8px |  |
| md | 14px |  |
| lg | 20px |  |
| xl | 32px |  |
| full | 9999px |  |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ff385c | #ffffff | 16px | 8px | 14px 24px |  | Rausch fill, white text, 8px radius, 14×24px padding, 48px height… |
| button-primary-active | #e00b41 | #ffffff |  | 8px |  |  | Background flips to `#e00b41` |
| button-primary-disabled | #ffd1da | #ffffff |  | 8px |  |  | Pale Rausch tint at #ffd1da with white text |
| button-secondary | #ffffff | #222222 | 16px | 8px | 13px 23px |  | White fill with ink text and a 1px ink outline |
| button-tertiary-text | transparent | #222222 | 16px |  |  |  | Plain ink text, no surface, no border |
| button-pill-rausch | #ff385c | #ffffff | 14px | 9999px | 10px 20px |  | A pill-shaped Rausch CTA used on featured cells (e.g., "Become a… |
| search-orb | #ff385c | #ffffff |  | 9999px | 48px |  | The circular Rausch orb terminating the right edge of the search bar |
| icon-button-circle | #f2f2f2 | #222222 |  | 9999px | 32px |  |  |
| icon-button-outline | #ffffff | #222222 |  | 9999px | 40px |  |  |
| top-nav | #ffffff | #222222 | 16px |  | 80px |  | White surface, 80px height, 1px bottom hairline |
| product-tab-active | transparent | #222222 | 16px | 0px |  |  | Ink label in `16px`, 32px hand-illustrated icon, 2px… |
| product-tab-inactive | transparent | #6a6a6a | 16px |  |  |  | Muted label, illustrated icon, no underline |
| search-bar-pill | #ffffff | #222222 | 14px | 9999px | 14px 24px |  | The signature global search bar |
| search-field-segment | transparent | #222222 | 14px |  | 8px 24px |  |  |
| category-strip | #ffffff | #6a6a6a | 14px |  |  |  |  |
| category-tab-active | transparent | #222222 | 14px | 0px |  |  |  |
| property-card | #ffffff | #222222 | 14px | 14px |  |  | 1:1 aspect-ratio image with `14px` corner clipping, image… |
| property-card-photo |  |  |  | 14px |  |  | The photo plate itself, separated as a token because some surfaces… |
| experience-card | #ffffff | #222222 | 16px | 14px |  |  | A taller-aspect card (4:5) for experience listings |
| city-link-block | transparent | #222222 | 16px |  |  |  |  |
| rating-display-card | transparent | #222222 | 64px |  |  |  | The signature listing-detail moment |
| guest-favorite-badge | #ffffff | #222222 | 11px | 9999px | 4px 10px |  | White rounded pill (`9999px`) at 11px / 600 weight |
| new-tag | #ffffff | #222222 | 8px | 9999px | 2px 6px |  | A tiny rounded-pill badge (`9999px`) anchored top-right of an… |
| amenity-row | transparent | #222222 | 16px |  | 12px 0 |  | A 1-column list of amenity icons + ink labels in… |
| reviews-card | transparent | #222222 | 14px |  |  |  | A 2-column grid of review excerpts |
| host-card | #ffffff | #222222 | 14px | 14px | 24px |  | A white card with `14px` rounding and 24px padding holding a… |
| reservation-card | #ffffff | #222222 | 16px | 14px | 24px |  | The sticky right-rail card on listing detail pages |
| date-picker-day | transparent | #222222 | 14px | 9999px |  |  | A 40×40px circular cell carrying the day number in… |
| date-picker-day-selected | #222222 | #ffffff |  | 9999px |  |  | Ink fill, white text, full circle (`9999px`) |
| text-input | #ffffff | #222222 | 16px | 8px | 14px 12px |  | White surface, 1px hairline outline, `8px` 8px radius, 56px… |
| footer-light | #ffffff | #222222 | 14px |  | 48px 80px |  | White surface (matches the page canvas — Airbnb has no contrast… |
| footer-link | transparent | #222222 | 14px |  |  |  |  |
| legal-band | #ffffff | #6a6a6a | 13px |  |  |  | A bottom strip beneath the footer columns carrying the copyright… |

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 744px | Top nav collapses to logo + hamburger; product tabs hide behind a sheet; search bar collapses to a single tappable pill; property cards stack 1-up; city grid 1-column; listing detail collapses reservation card to a sticky bottom bar. |
| Tablet | 744–1128px | Top nav keeps product tabs but search bar narrows; property cards 2-up; city grid 2–3 column; reservation card stays sticky right-rail at narrower width. |
| Desktop | 1128–1440px | Full top nav with three product tabs centered; search bar at full pill width with all 3 segments visible; property cards 4-up; city grid 6-column; listing detail 2-column with reservation rail. |
| Wide | > 1440px | Content width caps at 1440px on listing/search pages and ~1280px on editorial; gutters absorb the rest. |

- Top product tabs collapse into a hamburger sheet below 744px.
- Search bar's 3 segments collapse into a single-tap entry that opens a full-screen search overlay on mobile.
- Property and city-link grids drop column counts cleanly at each breakpoint — never reflow rows; always reduce columns.
- Reservation card on listing detail switches from sticky right-rail to a sticky bottom bar on mobile, carrying just the "Reserve" CTA + nightly price summary.

## 其他参数

- Used scarcely — most pages are 90% white + ink with one or two Rausch moments.
- Scrim (#000000 — #000000 at 50% opacity): The global modal backdrop tone — date picker,
- Adjust display headlines down by ~2% in line-height to match Cereal's slightly tighter cap height
- Flat (no shadow): Body, hero, footer, all editorial bands — 95% of surfaces.
