---
version: alpha
name: Oura Analysis
description: "健康科技风：浅色界面，画布 #f7f1e8，主色 #2a72de，正文色 #1c1b1a，标题字体 Editorial New，卡片圆角 24px。"

colors:
  primary: "#2a72de"
  on-primary: "#ffffff"
  stone: "#4a4741"
  on-stone: "#ffffff"
  clay: "#6b443d"
  espresso: "#39221e"
  gold: "#af751b"
  ochre: "#bc924c"
  gold-soft: "#ddaa61"
  gold-pale: "#ddbe78"
  gold-deep: "#684d07"
  forest: "#224228"
  olive: "#5c6f5d"
  sage: "#849671"
  sage-mute: "#7b886d"
  sage-pale: "#ced4b8"
  canvas: "#f7f1e8"
  surface: "#ffffff"
  surface-grey: "#ececec"
  silver: "#cccac7"
  ink-band: "#000000"
  ink-band-soft: "#19191c"
  ink: "#1c1b1a"
  ash: "#838280"
  mute: "#a8a5a0"
  on-dark: "#ffffff"
  hairline: "#e1dcd3"
  error: "#e33a22"

typography:
  display:
    fontFamily: Editorial New
    fontSize: 110px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: 0
  display-2:
    fontFamily: Editorial New
    fontSize: 80px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: 0
  heading-1:
    fontFamily: Editorial New
    fontSize: 68px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: 0
  heading-2:
    fontFamily: Editorial New
    fontSize: 40px
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: 0
  heading-3:
    fontFamily: AkkuratLL
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0
  title:
    fontFamily: AkkuratLL
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0
  lead:
    fontFamily: Editorial New
    fontSize: 24px
    fontWeight: 100
    lineHeight: 1.25
    letterSpacing: 0
  body-lg:
    fontFamily: AkkuratLL
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: AkkuratLL
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: AkkuratLL
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: AkkuratLL
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  ui:
    fontFamily: AkkuratLL
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption:
    fontFamily: AkkuratLL
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  eyebrow:
    fontFamily: AkkuratLL
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 1px

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 24px
  xl: 40px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px

components:
  # ─── Brand-native components (extracted) ───
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.stone}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"

  announcement-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.none}"

  hero:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.none}"

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"

  button-secondary:
    backgroundColor: "{colors.stone}"
    textColor: "{colors.on-stone}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"

  button-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.stone}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"

  button-outline:
    backgroundColor: "{colors.ink-band}"
    textColor: "{colors.on-dark}"
    borderColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"

  button-outline-stone:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.stone}"
    borderColor: "{colors.stone}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"

  button-icon-circular:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.stone}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"

  text-input:
    backgroundColor: "{colors.stone}"
    textColor: "{colors.on-stone}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"

  text-input-focused:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.error}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"

  feature-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"

  feature-card-elevated:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"

  product-card:
    backgroundColor: "{colors.surface-grey}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"

  person-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"

  stat-badge:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.stone}"
    typography: "{typography.title}"
    rounded: "{rounded.full}"

  pill-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.stone}"
    borderColor: "{colors.silver}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"

  eyebrow-label:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.none}"

  news-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"

  footer:
    backgroundColor: "{colors.ink-band-soft}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"

  # ─── Examples (illustrative, kit-mirror) ───
  # (derived in Step 7.5 by scripts/derive-examples-block.mjs)

  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "Color/size picker chrome — fashion / DTC variant selector."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  ex-cart-drawer:
    description: "Shopping cart drawer — DTC / fashion brand actual cart chrome."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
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
    headerTypography: "{typography.eyebrow}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"
---

# 健康科技风 · Oura Analysis

**定位**：Warm-paper canvas as the default surface；A two-typeface voice: 110px；One decisive action blue reserved strictly

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #2a72de | single conversion color |
| on-primary | #ffffff | primary 上的文字 |
| stone | #4a4741 | warm taupe-brown brand neutral |
| on-stone | #ffffff | stone 上的文字 |
| clay | #6b443d | warm reddish-brown used for accent bands and content cards… |
| espresso | #39221e | darkest brown, for deep accent fills and rich text on gold… |
| gold | #af751b |  |
| ochre | #bc924c |  |
| gold-soft | #ddaa61 |  |
| gold-pale | #ddbe78 |  |
| gold-deep | #684d07 | mustard ramp |
| forest | #224228 |  |
| olive | #5c6f5d |  |
| sage | #849671 |  |
| sage-mute | #7b886d |  |
| sage-pale | #ced4b8 | olive ramp, used for calm accent bands, illustration, and… |
| canvas | #f7f1e8 | signature warm-paper background for all editorial and marketing… |
| surface | #ffffff | pure white, for elevated cards, inputs-on-cream, and the… |
| surface-grey | #ececec | light end of the product-page gradient and light utility fills |
| silver | #cccac7 | cool grey used on product-showcase pages and as the… |
| ink-band | #000000 | true-black stage for the footer / news band |
| ink-band-soft | #19191c | near-black used for the footer surface, a hair warmer than pure… |
| ink | #1c1b1a | primary heading and body text on cream |
| ash | #838280 | muted grey for meta text, titles-under-names, and utility… |
| mute | #a8a5a0 | warm grey for the quietest captions and for secondary text on… |
| on-dark | #ffffff | text and icons on the ink and silver worlds |
| hairline | #e1dcd3 | warm 1px divider on cream (a low-opacity ink wash blended onto… |
| error | #e33a22 | validation and focus-error state on form fields (the focused… |

## 字体

字体族：Editorial New、AkkuratLL

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 110px | 300 | 1.05 | 0 | light, high-contrast transitional serif used for display… |
| display-2 | 80px | 300 | 1.1 | 0 | Secondary-page display headlines |
| heading-1 | 68px | 300 | 1.1 | 0 | Large page titles |
| heading-2 | 40px | 300 | 1.15 | 0 | Section headlines |
| heading-3 | 40px | 400 | 1.25 | 0 | subheads, body, UI labels, buttons, captions |
| title | 32px | 400 | 1.25 | 0 | Card titles, sub-section titles |
| lead | 24px | 100 | 1.25 | 0 | Light-serif intro / lead paragraphs |
| body-lg | 20px | 400 | 1.5 | 0 | Emphasised body copy |
| body | 18px | 400 | 1.5 | 0 | Default body text |
| body-sm | 16px | 400 | 1.5 | 0 | Dense body, links, form text |
| button | 16px | 600 | 1 | 0 | Button labels |
| ui | 14px | 400 | 1.4 | 0 | Nav links, tabs, utility UI |
| caption | 13px | 400 | 1.4 | 0 | Captions, footnotes |
| eyebrow | 12px | 700 | 1.2 | 1px | Small-caps overlines ("IN THE NEWS", "FEATURED ARTICLE") |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px

- Base unit: 8px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px.
- Card grids run 3-up (person cards, benefit trios) and 4-up (news / expert carousels), collapsing toward 1-up on narrow screens.
- Multi-column card grids collapse 4-up → 2-up → 1-up.
- Footer link columns reflow from a 4-column row into stacked groups.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed imagery, bands, nav |
| xs | 4px | Small utility chips, tight controls |
| sm | 8px | Small cards, badges, list items |
| md | 12px | Form fields (email input) |
| lg | 24px | Content cards, person cards, news cards |
| xl | 40px | Large product-image cards on the store page |
| full | 9999px | Pill buttons, tabs, circular icon buttons, stat badges |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No shadow; separation by color-world shift or `#e1dcd3` rule | Default on cream; most sections |
| 1 — Resting card | Very soft, low-opacity drop shadow | News cards on the black band, the Technical Specifications card |
| 2 — Floating | Slightly deeper, more diffuse soft shadow | Product-showcase media cards, elevated content cards |
| 3 — Overlay | Strong diffuse shadow + scrim | Modals / dialogs (rare) |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #f7f1e8 | #4a4741 | 14px | 0px |  |  | Top navigation on cream |
| announcement-bar | #f7f1e8 | #1c1b1a | 12px | 0px |  |  | Top promo strip |
| hero | #f7f1e8 | #1c1b1a | 110px | 0px |  |  | Page-opening statement |
| button-primary | #2a72de | #ffffff | 16px | 9999px |  |  | Primary conversion CTA |
| button-secondary | #4a4741 | #ffffff | 16px | 9999px |  |  | Editorial / secondary action |
| button-on-dark | #f7f1e8 | #4a4741 | 16px | 9999px |  |  | Cream pill on dark surfaces |
| button-outline | #000000 | #ffffff | 16px | 9999px |  | 1px #ffffff border | Outline pill on dark/photo |
| button-outline-stone | #f7f1e8 | #4a4741 | 16px | 9999px |  | 1px #4a4741 border | Outline pill on cream |
| button-icon-circular | #ffffff | #4a4741 |  | 9999px |  |  | Circular icon control |
| text-input | #4a4741 | #ffffff | 16px | 12px |  |  | Newsletter / email field |
| text-input-focused | #ffffff | #1c1b1a | 16px | 12px |  |  | Focused / error field |
| feature-card | #ffffff | #1c1b1a | 18px | 24px | 24px |  | Content / benefit card |
| feature-card-elevated | #f7f1e8 | #1c1b1a | 18px | 24px | 24px |  | Floating content card |
| product-card | #ececec | #1c1b1a | 18px | 40px |  |  | Product-showcase media card |
| person-card | #f7f1e8 | #1c1b1a | 16px | 24px |  |  | Expert / leadership card |
| stat-badge | #f7f1e8 | #4a4741 | 32px | 9999px |  |  | Circular stat readout |
| pill-tab | #f7f1e8 | #4a4741 | 14px | 9999px |  | 2px) border | Product selector tab |
| eyebrow-label | #f7f1e8 | #1c1b1a | 12px | 0px |  |  | Section overline |
| news-card | #f7f1e8 | #1c1b1a | 18px | 24px | 24px |  | News clipping on the dark band |
| footer | #19191c | #ffffff | 16px | 0px |  |  | Site footer |
| ex-pricing-tier | #ffffff | #1c1b1a |  | 24px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #1c1b1a | #ffffff |  | 24px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 24px | 16px |  | Color/size picker chrome — fashion / DTC variant selector |
| ex-cart-drawer | #ffffff |  |  | 24px | 24px |  | Shopping cart drawer — DTC / fashion brand actual cart chrome |
| ex-app-shell-row | #f7f1e8 |  |  | 8px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 24px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 24px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 24px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 16px | 24px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #2a72de strictly for the primary conversion CTA
- Default every surface to #f7f1e8 (warm paper), not white
- Use #4a4741 for the wordmark, secondary pills, outlines, form fills, and links
- Pair 110px (thin serif) at large sizes with 18px (grotesque) for…
- Keep pills fully rounded (9999px) and cards softly rounded (24px); use 40px…
- Let the earth-tone ramps (gold, clay, olive) live in bands, illustration, and data-viz
- Give sections large vertical breathing room; treat empty cream as structure

## 禁止

- Don't use #2a72de for links, accents, icons, or decorative fills
- Don't put the mustard/olive accent colors on buttons
- Don't set body copy in 110px; the thin serif is display-only and gets illegible at…
- Don't default backgrounds to white
- Don't add heavy or hard-edged shadows; elevation here is soft, warm, and low-opacity
- Don't crowd sections

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop | ≥ 1280px | Full multi-column grids, horizontal nav, large display type |
| Laptop | 1024–1279px | Slightly tightened gutters, same structure |
| Tablet | 768–1023px | 4-up grids → 2-up, nav begins to condense |
| Mobile | ≤ 767px | Single-column stacks, hamburger nav, display type scales down (110px → ~48px), pill CTAs go full-width-ish |

## 其他参数

- (Breakpoint ladder observed in the extracted media-query data spans 1280 → 1024 → 896 → 768 → 600 → 480 → 320px.)
- keep interactive controls at a minimum 44×44px on touch.
- Stat readouts ("99%", "95%", "90%") sit in perfect circles (9999px).
