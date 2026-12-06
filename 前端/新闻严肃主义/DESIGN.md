---
version: alpha
name: Al Jazeera Analysis
description: "新闻严肃主义：浅色界面，画布 #ffffff，主色 #fa9000，正文色 #000000，标题字体 Roboto，卡片圆角 18px。"

colors:
  primary: "#fa9000"
  on-primary: "#ffffff"
  live-red: "#c31833"
  ink: "#000000"
  charcoal: "#333333"
  slate: "#595959"
  canvas: "#ffffff"
  soft: "#f0f0f0"
  hairline: "#d8d8d8"
  silver: "#bebebe"
  indigo: "#272967"
  night-navy: "#100e2f"
  network-canvas: "#181818"
  gold: "#dba200"
  amber: "#ffa000"
  select-gold: "#ffc500"
  rail-teal: "#00cbca"
  rail-red: "#bc0000"
  mist: "#dddddd"
  graphite: "#323232"

typography:
  headline-xl:
    fontFamily: Roboto
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  headline-lg:
    fontFamily: Roboto
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  headline-md:
    fontFamily: Roboto
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  headline-sm:
    fontFamily: Roboto
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: 0
  network-display:
    fontFamily: Roboto
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  section-eyebrow:
    fontFamily: Roboto
    fontSize: 24px
    fontWeight: 300
    lineHeight: 1.2
    letterSpacing: 0
  label-black:
    fontFamily: Roboto
    fontSize: 14px
    fontWeight: 900
    lineHeight: 1
    letterSpacing: 0
  body:
    fontFamily: Roboto
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: Roboto
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0
  caption:
    fontFamily: Roboto
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  button:
    fontFamily: Roboto
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0

rounded:
  xs: 2px
  sm: 4px
  md: 10px
  lg: 18px
  xl: 22px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  xxl: 24px
  huge: 30px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    padding: 0px 15px

  logo-block:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"

  button-pill-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    padding: 6px 17px

  button-pill-mini:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 1px 6px

  section-eyebrow-lockup:
    textColor: "{colors.slate}"
    typography: "{typography.section-eyebrow}"
    borderColor: "{colors.primary}"

  news-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.headline-md}"

  media-thumb:
    rounded: "{rounded.md}"

  live-badge:
    textColor: "{colors.live-red}"
    typography: "{typography.label-black}"
    rounded: "{rounded.xs}"

  breaking-band:
    backgroundColor: "{colors.live-red}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-sm}"

  live-strip-item:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    borderColor: "{colors.silver}"

  most-popular-row:
    textColor: "{colors.ink}"
    typography: "{typography.headline-sm}"
    borderColor: "{colors.hairline}"
    padding: 16px 0px

  popular-numeral:
    textColor: "{colors.slate}"
    typography: "{typography.headline-lg}"

  newsletter-card:
    backgroundColor: "{colors.soft}"
    textColor: "{colors.ink}"
    typography: "{typography.headline-md}"
    padding: 20px

  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    borderColor: "{colors.slate}"
    rounded: "{rounded.xl}"
    padding: 0px 15px

  avatar-circle:
    rounded: "{rounded.full}"

  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"

  network-utility-strip:
    backgroundColor: "{colors.night-navy}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"

  network-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.graphite}"
    typography: "{typography.body-sm}"

  network-nav-active:
    textColor: "{colors.amber}"
    typography: "{typography.body-sm}"

  network-hero-panel:
    backgroundColor: "{colors.indigo}"
    textColor: "{colors.on-primary}"
    typography: "{typography.network-display}"
    padding: 24px

  leader-band:
    textColor: "{colors.on-primary}"
    typography: "{typography.network-display}"

  leader-card:
    backgroundColor: "{colors.network-canvas}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline-md}"

  section-rail-teal:
    backgroundColor: "{colors.rail-teal}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"

  section-rail-red:
    backgroundColor: "{colors.rail-red}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"

  award-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.graphite}"
    typography: "{typography.headline-sm}"

  network-select:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.graphite}"
    typography: "{typography.body-sm}"
    borderColor: "{colors.select-gold}"

  network-footer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.mist}"
    typography: "{typography.body-sm}"

  # ─── Examples (illustrative, kit-mirror) ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.lg}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.huge}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 新闻严肃主义 · Al Jazeera Analysis

**定位**：Flat white paper with zero elevation；One-color signature: #fa9000；A dedicated live-news color system

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #fa9000 | masthead logo block and the section-eyebrow bar |
| on-primary | #ffffff | primary 上的文字 |
| live-red | #c31833 | breaking bands, LIVE badges, timeline dots, live labels |
| ink | #000000 | headlines, standing labels, and the black pill fills |
| charcoal | #333333 | article body text |
| slate | #595959 | secondary text, eyebrow labels, the oversized Most Popular… |
| canvas | #ffffff | news canvas, the nav, the footer |
| soft | #f0f0f0 | newsletter card fill and the faintest divider tone |
| hairline | #d8d8d8 |  |
| silver | #bebebe | list dividers, card edges, and the live-timeline rail |
| indigo | #272967 | network hero panel behind page titles |
| night-navy | #100e2f | network's slim utility strip |
| network-canvas | #181818 | network pages' dark ground for portrait cards |
| gold | #dba200 | network's rule and control-border gilding |
| amber | #ffa000 | active nav links on network pages |
| select-gold | #ffc500 | network's heavy 3px control border on filters |
| rail-teal | #00cbca |  |
| rail-red | #bc0000 | vertical section-label rails beside leadership grids |
| mist | #dddddd | light text on the network's dark surfaces |
| graphite | #323232 | network body text and rules on light bands |

## 字体

字体族：Roboto

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| headline-xl | 40px | 700 | 1.2 | 0 | Live-blog and article lead headlines |
| headline-lg | 32px | 700 | 1.25 | 0 | Front-page top stories |
| headline-md | 24px | 700 | 1.3 | 0 | Card headlines, newsletter title |
| headline-sm | 18px | 700 | 1.35 | 0 | List headlines, Most Popular rows |
| network-display | 36px | 700 | 1.2 | 0 | Network page titles and leader names |
| section-eyebrow | 24px | 300 | 1.2 | 0 | Uppercase section labels behind the orange bar |
| label-black | 14px | 900 | 1 | 0 | Trending, LIVE, and status labels |
| body | 16px | 400 | 1.5 | 0 | Article and interface body |
| body-sm | 14px | 400 | 1.45 | 0 | Metadata, nav links, footer columns |
| caption | 12px | 400 | 1.4 | 0 | Timestamps, credits, fine print |
| button | 16px | 400 | 1 | 0 | Pill labels |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 30px

- Base unit: 8px with tight 2/4px steps for chrome and metadata.
- The front page runs a packed 1100px multi-column news grid: lead story + secondary column + rail, then full-width bands (video carousel, features, galleries).
- Network pages run full-bleed bands: hero panels, then 4-up portrait grids with the vertical rail occupying the left margin.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | LIVE badges, network buttons |
| sm | 4px | Tooltips, small tags |
| md | 10px | Video-carousel cards, thumbnail images |
| lg | 18px | The black pill buttons |
| xl | 22px | The email capsule input |
| full | 9999px | Mini count pills, circular icon buttons, avatars |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | None — rules only | The entire news surface |
| Rule | 1px `#d8d8d8` / `#f0f0f0` dividers; 1px `#000000` bottom rules | Lists, cards, section boundaries |
| Dropdown | 0 6px 12px rgba(0, 0, 0, 0.175) | Network menus — the system's only shadow |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #000000 | 16px |  | 0px 15px |  | Top Nav (Desktop, news) |
| logo-block | #fa9000 | #ffffff |  |  |  |  |  |
| button-pill-dark | #000000 | #ffffff | 16px | 18px | 6px 17px |  | Sign up, Subscribe, the LIVE masthead control |
| button-pill-mini | #000000 | #ffffff | 12px | 9999px | 1px 6px |  |  |
| section-eyebrow-lockup |  | #595959 | 24px |  |  |  |  |
| news-card | #ffffff | #000000 | 24px |  |  |  |  |
| media-thumb |  |  |  | 10px |  |  |  |
| live-badge |  | #c31833 | 14px | 2px |  |  |  |
| breaking-band | #c31833 | #ffffff | 18px |  |  |  |  |
| live-strip-item |  | #000000 | 14px |  |  |  |  |
| most-popular-row |  | #000000 | 18px |  | 16px 0px |  |  |
| popular-numeral |  | #595959 | 32px |  |  |  |  |
| newsletter-card | #f0f0f0 | #000000 | 24px |  | 20px |  |  |
| text-input | #ffffff | #000000 | 16px | 22px | 0px 15px | 1px #595959 border | the email capsule |
| avatar-circle |  |  |  | 9999px |  |  |  |
| footer | #ffffff | #000000 | 14px |  |  |  |  |
| network-utility-strip | #100e2f | #ffffff | 14px |  |  |  |  |
| network-nav | #ffffff | #323232 | 14px |  |  |  |  |
| network-nav-active |  | #ffa000 | 14px |  |  |  |  |
| network-hero-panel | #272967 | #ffffff | 36px |  | 24px |  |  |
| leader-band |  | #ffffff | 36px |  |  |  |  |
| leader-card | #181818 | #ffffff | 24px |  |  |  |  |
| section-rail-teal | #00cbca | #ffffff | 14px |  |  |  |  |
| section-rail-red | #bc0000 | #ffffff | 14px |  |  |  |  |
| award-card | #ffffff | #323232 | 18px |  |  |  |  |
| network-select | #ffffff | #323232 | 14px |  |  |  |  |
| network-footer | #000000 | #dddddd | 14px |  |  |  |  |
| ex-pricing-tier | #ffffff | #000000 |  | 10px | 20px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 10px | 20px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 10px | 20px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 10px | 20px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 10px | 8px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 10px | 20px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 10px | 20px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 10px | 30px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 10px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Keep #fa9000 to identity duty
- Reserve #c31833 strictly for live/breaking state: badges, bands, timeline dots
- Open every editorial section with the section-eyebrow-lockup (orange bar + 300-weight uppercase…
- Keep the news surface flat: hairline rules and weight contrast, never shadows or tonal cards
- Run photography dense and square in article grids; save 10px for carousels and thumbs
- On network pages, keep the gilded family
- Use the wide Roboto weight spread deliberately: 300 eyebrows, 700 headlines, 900 urgent labels

## 禁止

- Don't fill buttons or links with #fa9000
- Don't use #c31833 decoratively; if it isn't live coverage, it isn't red
- Don't add shadows, gradients, or card fills to news grids
- Don't round article photography; square crops are part of the wire-service voice
- Don't mix the network's gold/amber/indigo family into the news surface, or the orange eyebrow…
- Don't soften the eyebrows
- Don't introduce new accent hues; the palette's color budget is spent on orange, live-red, and the…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop | 1280px | Full news grid with right rail |
| Laptop | 1024px | Rail folds under; grids step to 2-up |
| Tablet | 768-992px | Nav condenses; carousels show fewer cards |
| Mobile-lg | 600px | Single-column stacking; thumbnails shift beside headlines |
| Mobile | 480px and below | Full-width media; pills persist at compact size |
