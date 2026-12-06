---
version: alpha
name: Renault-design-analysis
description: "法式现代主义：浅色界面，画布 #ffffff，主色 #ffed00，正文色 #000000，标题字体 NouvelR，卡片圆角 4px。"

colors:
  primary: "#ffed00"
  primary-deep: "#e6d200"
  on-primary: "#000000"
  ink: "#000000"
  body: "#222222"
  charcoal: "#333333"
  mute: "#666666"
  ash: "#8a8a8a"
  stone: "#c4c4c4"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.72)"
  canvas: "#ffffff"
  surface-soft: "#f7f7f7"
  surface-card: "#ffffff"
  surface-dark: "#000000"
  surface-deep: "#111111"
  hairline: "#f2f2f2"
  hairline-strong: "#000000"
  divider-dark: "rgba(255,255,255,0.16)"
  badge-new: "#ffed00"
  link: "#0000ee"
  error: "#be6464"
  warning: "#f0ad4e"
  success: "#8dc572"
  info: "#337ab7"

typography:
  display-xl:
    fontFamily: NouvelR
    fontSize: 56px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  display-lg:
    fontFamily: NouvelR
    fontSize: 40px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  display-md:
    fontFamily: NouvelR
    fontSize: 32px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  heading-lg:
    fontFamily: NouvelR
    fontSize: 24px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  heading-md:
    fontFamily: NouvelR
    fontSize: 20px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0
  heading-sm:
    fontFamily: NouvelR
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  subtitle:
    fontFamily: NouvelR
    fontSize: 19.2px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: NouvelR
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: NouvelR
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body-sm:
    fontFamily: NouvelR
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.57
    letterSpacing: 0
  button-lg:
    fontFamily: NouvelR
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  button-md:
    fontFamily: NouvelR
    fontSize: 14.4px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.144px
  button-sm:
    fontFamily: NouvelR
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.13px
  caption:
    fontFamily: NouvelR
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  overline:
    fontFamily: NouvelR
    fontSize: 10px
    fontWeight: 700
    lineHeight: 1.45
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 3px
  md: 4px
  pill: 46px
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
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 14px 24px
    height: 48px
  button-primary-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
  button-secondary-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 14px 24px
  button-outline-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 13px 23px
  button-outline-light:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 13px 23px
  button-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
    height: 36px
  button-icon-square:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xs}"
    size: 40px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 12px 16px
    height: 48px
  hero-banner:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
    padding: 0
  promo-tile-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 32px
  promo-tile-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 32px
  promo-tile-yellow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 32px
  vehicle-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: 0
  configurator-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px 0
  configurator-swatch:
    backgroundColor: "{colors.surface-soft}"
    rounded: "{rounded.full}"
    size: 56px
  badge-new:
    backgroundColor: "{colors.badge-new}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 6px 14px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    height: 60px
  sub-nav-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  footer:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 24px
---

# 法式现代主义 · Renault-design-analysis

**定位**：Two-tone canvas system；A single brand accent；NouvelR everywhere, with

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffed00 | brand accent |
| primary-deep | #e6d200 | active/pressed state of #ffed00 buttons and tiles |
| on-primary | #000000 | label colour on top of #ffed00 surfaces |
| ink | #000000 | primary text colour on white surfaces |
| body | #222222 | secondary body text where pure black would feel too heavy in… |
| charcoal | #333333 | captions, metadata, and small labels |
| mute | #666666 | supporting text and inactive nav labels |
| ash | #8a8a8a | placeholder text, disabled labels |
| stone | #c4c4c4 | disabled-state foreground |
| on-dark | #ffffff | primary text on #000000 surfaces |
| on-dark-mute | rgba(255,255,255,0.72) | dark-mute 上的文字 |
| canvas | #ffffff | default page background and card surface |
| surface-soft | #f7f7f7 | subtle elevation step for grouped configurator rows and… |
| surface-card | #ffffff |  |
| surface-dark | #000000 | alternate canvas, used for hero bands, footer, and full-bleed… |
| surface-deep | #111111 | one-step-up elevation inside #000000 regions for… |
| hairline | #f2f2f2 | soft 1px divider between rows on white surfaces |
| hairline-strong | #000000 | full-strength dividers on white, plus all card / button outlines |
| divider-dark | rgba(255,255,255,0.16) |  |
| badge-new | #ffed00 |  |
| link | #0000ee | unstyled-anchor default kept for fallback inline text links |
| error | #be6464 | muted desaturated red used for inline form errors |
| warning | #f0ad4e | amber alert |
| success | #8dc572 | muted green confirmation |
| info | #337ab7 | desaturated mid-blue used in informational chips |

## 字体

字体族：NouvelR

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 56px | 700 | 0.95 | 0 | Hero headlines, campaign titles ("E-TECH ELEKTRİKLİ", "REVOLUTION"). |
| display-lg | 40px | 700 | 0.95 | 0 | Secondary section titles. |
| display-md | 32px | 700 | 0.95 | 0 | Page-level H1 on sub-pages and configurator panels. |
| heading-lg | 24px | 700 | 0.95 | 0 | Section headers, card titles. |
| heading-md | 20px | 700 | 0.95 | 0 | Sub-section headers, prominent labels. |
| heading-sm | 18px | 700 | 1.0 | 0 | Tile titles, list group headers. |
| subtitle | 19.2px | 600 | 1.3 | 0 | Lead paragraphs, hero subtitles. |
| body-lg | 18px | 400 | 1.5 | 0 | Long-form body. |
| body-md | 16px | 400 | 1.4 | 0 | Default body and form fields. |
| body-sm | 14px | 400 | 1.57 | 0 | Captions, metadata. |
| button-lg | 16px | 700 | 1.0 | 0 | Large CTAs in hero bands. |
| button-md | 14.4px | 700 | 1.0 | 0.144px | Default button label across the system. |
| button-sm | 13px | 600 | 1.2 | 0.13px | Sub-nav pills, small in-card actions. |
| caption | 12px | 400 | 1.4 | 0 | Footer disclosure, regulatory text. |
| overline | 10px | 700 | 1.45 | 0 | Short uppercase labels above titles. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 80px

- Base unit: 4px, with the working scale built on multiples of 4 and 8.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 40px · 80px.
- Section padding (full-bleed band → next band): 80px (80px) on desktop, collapsing to 40px (40px) on mobile.
- Promo-tile internal padding: 32px (32px) all sides on desktop.
- Configurator row vertical padding: 24px (24px) top/bottom with hairline divider between rows.
- Max content width ≈ 1440px. Beyond that, content remains centred and the dark/light bands extend full-bleed.
- Promo grid on the homepage: a 2-column tile grid on desktop, dropping to 1-up on mobile. Each tile is square-cornered (0px) with the photography or solid colour as the background.
- Vehicle range grids: 3 to 4 cars per row at desktop, collapsing 2-up at tablet and 1-up at small mobile.
- Configurator uses a fixed left visualisation pane (~60% width) with a right-hand scrolling option list (~40% width) on desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Tiles, vehicle cards, dividers, banner bands, full-bleed images. |
| xs | 2px | Default buttons (primary yellow, secondary black, outline). |
| sm | 3px | Tab panels, small chips. |
| md | 4px | Form labels, inline tags. |
| pill | 46px | Sub-nav pills, "yeni" / "NEW" badges, decorative carousel chips. |
| full | 9999px | Configurator colour swatches, avatar dots. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — flat | No shadow, no border | Default page surface, full-bleed bands. |
| 1 — outline | 1px solid `#000000` or `#f2f2f2` | Promo tiles on light, vehicle cards, configurator panels. |
| 2 — colour-blocked elevation | Surface colour shift (e.g. `#ffffff` card sitting inside a `#f7f7f7` band) | Configurator detail cards, related-content rows. |
| 3 — dark inversion | Card swaps to `#000000` against a `#ffffff` band | "Ticari araç" hero promo tiles, lifestyle storytelling cards. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ffed00 | #000000 | 14.4px | 2px | 14px 24px |  | yellow CTA |
| button-primary-pressed | #e6d200 | #000000 | 14.4px | 2px |  |  | 按下态 |
| button-secondary-dark | #000000 | #ffffff | 14.4px | 2px | 14px 24px |  | solid black CTA |
| button-outline-dark | #ffffff | #000000 | 14.4px | 2px | 13px 23px |  | outlined CTA on light |
| button-outline-light | #000000 | #ffffff | 14.4px | 2px | 13px 23px |  | outlined CTA on dark |
| button-pill | #ffffff | #000000 | 13px | 46px | 8px 16px |  | sub-nav chip |
| button-icon-square | #ffffff | #000000 |  | 2px |  |  | small icon button |
| text-input | #ffffff | #000000 | 16px | 0px | 12px 16px | 1px bottom border | default input |
| hero-banner | #000000 | #ffffff |  | 0px |  |  | full-bleed hero |
| promo-tile-light | #ffffff | #000000 | 24px | 0px | 32px |  | white promo tile |
| promo-tile-dark | #000000 | #ffffff | 24px | 0px | 32px |  | black promo tile |
| promo-tile-yellow | #ffed00 | #000000 | 24px | 0px | 32px |  | accent promo tile |
| vehicle-card | #ffffff | #000000 |  | 0px |  |  | car listing card |
| configurator-row | #ffffff | #000000 | 16px | 0px | 24px 0 |  | option list row |
| configurator-swatch | #f7f7f7 |  |  | 9999px |  |  | circular colour pick |
| badge-new | #ffed00 | #000000 | 14.4px | 9999px | 6px 14px |  | "yeni" badge |
| nav-bar | #ffffff | #000000 | 14.4px | 0px | 60px | 60px, hairline #f2f2f2 bottom… | top nav (desktop) |
| sub-nav-pill | #ffffff | #000000 | 13px | 46px | 8px 16px |  | pill-style sub-nav |
| footer | #000000 | #ffffff | 14px | 0px | 64px 24px |  | global footer |

## 必须

- Reserve #ffed00 exclusively for primary CTAs, "yeni"/"NEW" badges, and at most one accent…
- Pair #ffed00 only with #000000 text
- Set everything in NouvelR
- Hold display headlines at 56px weight 700 with lineHeight: 0.95 so they stack…
- Use 2px (2px) on every standard button
- Switch full bands between #ffffff and #000000 for storytelling rhythm
- Show vehicle photography full-bleed inside vehicle-card with copy stacked beneath…
- Use sub-nav-pill (46px) only for sub-nav and small filter rows

## 禁止

- Don't introduce a secondary accent colour
- Don't round vehicle cards or promo tiles
- Don't soften body weights to 500 or 600
- Don't apply #ffed00 to body text or large surfaces beyond the single accent tile per band
- Don't add atmospheric gradient washes outside the dedicated R5 / E-TECH hero contexts
- Don't pair light grey text on white
- Don't add drop shadows to vehicle cards or promo tiles

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop XL | ≥ 1440px | Full max-width container, 3–4 column vehicle grid, 2-up promo tile grid. |
| Desktop | 1280–1439px | Same layout, container shrinks to viewport with `24px` side padding. |
| Tablet Large | 1024–1279px | Vehicle grid drops to 3-up, configurator left/right panes resize to 55/45. |
| Tablet | 768–1023px | Promo tile grid collapses to 2-up, sub-nav pills become horizontal scroll. |
| Mobile Large | 426–767px | Vehicle grid 2-up, configurator switches to stacked panes (visualisation on top, options below), nav collapses to hamburger. |
| Mobile | ≤ 425px | All grids 1-up, hero `56px` clamps to ~40px, section padding `80px` collapses to `40px`. |

- Top-level nav collapses to hamburger at < 1024px; the logo and login icon stay anchored.
- 2-up promo grid collapses to 1-up at < 768px; tile padding shrinks from 32px to 20px.
- Configurator switches from side-by-side to stacked at < 1024px, with the visualisation pinned to the top of the viewport on scroll.
- Display headlines clamp: 56px → 40px → 32px across the breakpoint ladder.
- Sub-nav pills convert from a wrap row to a horizontal scroll-rail at < 768px.

## 其他参数

- When they appear, they are very subtle (~10% opacity, 2–4px blur)
- All buttons ship at minimum 44×44px on mobile
