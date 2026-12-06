---
version: alpha
name: NerdWallet Analysis
description: "指导顾问风：浅色界面，画布 #ffffff，主色 #008254，正文色 #000000，标题字体 Gotham，卡片圆角 8px。"

colors:
  primary: "#008254"
  primary-deep: "#006642"
  forest: "#00482f"
  on-primary: "#ffffff"
  lime-hero: "#9ae600"
  lime-panel: "#e8fdac"
  lime-accent: "#ddfa88"
  lime-ribbon: "#a8ea4c"
  logo-lime: "#8dc63f"
  canvas: "#ffffff"
  canvas-soft: "#f7f7f7"
  mint-50: "#effcf8"
  mint-100: "#e3faf2"
  mint-200: "#b7ecda"
  hairline: "#ebebec"
  hairline-strong: "#d8d9da"
  ink: "#000000"
  body: "#3d4045"
  muted: "#64666a"
  faint: "#b1b3b5"
  link: "#005fb9"
  info: "#4b99e6"
  error: "#de2828"

typography:
  display-xl:
    fontFamily: Gotham
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0
  display-lg:
    fontFamily: GothamDisplay
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading-1:
    fontFamily: GothamDisplay
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading-2:
    fontFamily: Gotham
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  heading-3:
    fontFamily: GothamDisplay
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  heading-4:
    fontFamily: Gotham
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  stat-value:
    fontFamily: Gotham
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  body-lg:
    fontFamily: Gotham
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: Gotham
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: Gotham
    fontSize: 14px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  ui-label:
    fontFamily: Gotham
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  ui-sm:
    fontFamily: Gotham
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  caption:
    fontFamily: Gotham
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  eyebrow:
    fontFamily: Gotham
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  micro:
    fontFamily: Gotham
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
  xxs: 1px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 10px
  xxl: 12px
  xxxl: 16px
  tooltip: 20px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  section: 40px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"

  logo-wordmark:
    textColor: "{colors.primary}"
    typography: "{typography.heading-4}"

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.md}"

  button-secondary:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.md}"

  button-outline:
    textColor: "{colors.primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.lg}"
    padding: "8px 16px"
    borderColor: "{colors.hairline-strong}"

  text-input:
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"

  hero-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"

  breadcrumb:
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"

  editorial-badge:
    textColor: "{colors.lime-panel}"
    typography: "{typography.micro}"

  expert-tip-panel:
    backgroundColor: "{colors.lime-panel}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"

  stat-block-dark:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.stat-value}"
    rounded: "{rounded.lg}"

  stat-chip-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.lg}"

  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    borderColor: "{colors.hairline-strong}"

  category-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xxl}"

  section-panel-mint:
    backgroundColor: "{colors.mint-50}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xxxl}"

  media-frame-mint:
    backgroundColor: "{colors.mint-100}"
    rounded: "{rounded.xxxl}"

  award-ribbon-pill:
    backgroundColor: "{colors.mint-100}"
    textColor: "{colors.primary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.none}"

  icon-circle-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"

  icon-circle-inactive:
    backgroundColor: "{colors.mint-50}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"

  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"

  spec-cell:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"

  accordion-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.lg}"

  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body-sm}"

  link-green:
    textColor: "{colors.primary}"
    typography: "{typography.body-sm}"

  eyebrow-label:
    textColor: "{colors.muted}"
    typography: "{typography.eyebrow}"

  footer:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"

  rate-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xxl}"

  badge-compare:
    backgroundColor: "{colors.lime-panel}"
    textColor: "{colors.primary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.xl}"

  carousel-control:
    backgroundColor: "{colors.mint-50}"
    textColor: "{colors.primary}"
    rounded: "{rounded.full}"

  marquee-ribbon:
    backgroundColor: "{colors.lime-ribbon}"
    textColor: "{colors.primary}"
    typography: "{typography.ui-label}"

  # ─── Examples (illustrative) ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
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
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.eyebrow}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 指导顾问风 · NerdWallet Analysis

**定位**：One deep green, #008254, fills；A three-step mint ladder carries the；Buttons are nearly square at 2px

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #008254 | brand |
| primary-deep | #006642 | fill of {stat-block-dark}, the dark statistic panel that sits… |
| forest | #00482f | deepest green, used where the hero gradient lands darkest and… |
| on-primary | #ffffff | primary 上的文字 |
| lime-hero | #9ae600 | vivid lime that sets the brand name inside the homepage hero… |
| lime-panel | #e8fdac | fill of {expert-tip-panel} and the colour of {editorial-badge}… |
| lime-accent | #ddfa88 | brighter lime used for highlight marks on the comparison pages |
| lime-ribbon | #a8ea4c | only place the lime family covers a large surface |
| logo-lime | #8dc63f | lime inside the wordmark's leading mark |
| canvas | #ffffff | page, the nav bar and every card |
| canvas-soft | #f7f7f7 | page tint behind long comparison pages and the fill of… |
| mint-50 | #effcf8 | palest wash, used for {section-panel-mint} and… |
| mint-100 | #e3faf2 | one step up, used for {media-frame-mint} and {award-ribbon-pill} |
| mint-200 | #b7ecda | most saturated mint, reserved for small emphasis fills |
| hairline | #ebebec | rules between table rows and inside cards |
| hairline-strong | #d8d9da | visible border on {product-card} and {button-outline} |
| ink | #000000 | every heading and product name |
| body | #3d4045 | running copy and {spec-cell} labels |
| muted | #64666a | captions, disclosure lines and {eyebrow-label} |
| faint | #b1b3b5 | quietest tier, used for de-emphasised metadata |
| link | #005fb9 | inline links inside tables and cards, always underlined |
| info | #4b99e6 | lighter blue used for supporting informational marks |
| error | #de2828 | system's validation and destructive red, reserved for form… |

## 字体

字体族：Gotham、GothamDisplay

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 52px | 700 | 1.15 | 0 | Homepage hero headline |
| display-lg | 40px | 700 | 1.2 | 0 | Editorial page headline |
| heading-1 | 36px | 700 | 1.2 | 0 | Section headline |
| heading-2 | 28px | 700 | 1.25 | 0 | Sub-section headline |
| heading-3 | 20px | 700 | 1.3 | 0 | Card title |
| heading-4 | 20px | 500 | 1.3 | 0 | Light sub-heading |
| stat-value | 24px | 700 | 1.2 | 0 | Statistic figure |
| body-lg | 18px | 300 | 1.5 | 0 | Lead paragraph |
| body-md | 16px | 300 | 1.5 | 0 | Body copy |
| body-sm | 14px | 300 | 1.5 | 0 | Table copy, captions |
| ui-label | 14px | 700 | 1.2 | 0 | Button and nav labels |
| ui-sm | 13px | 500 | 1.3 | 0 | Dense interface text |
| caption | 12px | 500 | 1.4 | 0 | Field labels, disclosures |
| eyebrow | 12px | 700 | 1.2 | 0 | Uppercase section labels |
| micro | 11px | 500 | 1.4 | 0 | Trust badges, fine print |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px

- Base unit: 8px.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 40px.
- 16px is the universal control padding — both {button-primary} and {button-secondary} use a flat 16px on all sides, which is what gives the buttons their square, chunky proportion.
- {button-outline} breaks that pattern with 8px 16px, making it visibly shorter than the filled buttons beside it.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | {text-input}, {award-ribbon-pill}, table edges |
| xxs | 1px | Inline marks |
| xs | 2px | {button-primary}, {button-secondary}, search field |
| sm | 4px | Small containers and inline blocks |
| md | 6px | App-store badges |
| lg | 8px | {product-card}, {button-outline}, {accordion-row}, {expert-tip-panel}, {stat-block-dark} |
| xl | 10px | Labels and small spans |
| xxl | 12px | {category-tile} |
| xxxl | 16px | {section-panel-mint}, {media-frame-mint} |
| tooltip | 20px | Tooltip surfaces |
| full | 9999px | Avatars, {icon-circle-active}, {icon-circle-inactive} |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat on `#ffffff` | Body copy, table rows, headings |
| 1 | 1px `#ebebec` rule | Row dividers, spec-cell separators |
| 2 | 1px `#d8d9da` border | `{product-card}`, `{button-outline}`, `{accordion-row}` |
| 3 | `rgba(100,102,106,0.05) 0 4px 16px` plus `rgba(100,102,104,0.05) 0 16px 40px` | `{button-primary}` and the few floating surfaces |
| 4 | `oklab(0 0 0 / 0.04) 0 20px 25px -5px` plus `0 8px 10px -6px` | Overlay surfaces |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #000000 | 14px |  |  |  |  |
| logo-wordmark |  | #008254 | 20px |  |  |  |  |
| button-primary | #008254 | #ffffff | 14px | 2px | 16px |  | the green action ("SIGN UP", "APPLY NOW", "LEARN MORE") |
| button-secondary | #f7f7f7 | #008254 | 14px | 2px | 16px |  | the quiet companion ("SIGN IN") |
| button-outline |  | #008254 | 14px | 8px | 8px 16px | 1px #d8d9da border | the compact utility control |
| text-input |  | #000000 | 16px | 0px |  |  | 输入框 |
| hero-band | #008254 | #ffffff | 16px |  |  |  |  |
| breadcrumb |  | #ffffff | 12px |  |  |  |  |
| editorial-badge |  | #e8fdac | 11px |  |  |  |  |
| expert-tip-panel | #e8fdac | #000000 | 16px | 8px |  |  |  |
| stat-block-dark | #006642 | #ffffff | 24px | 8px |  |  |  |
| stat-chip-light | #ffffff | #64666a | 12px | 8px |  |  |  |
| product-card | #ffffff | #000000 | 16px | 8px |  |  |  |
| category-tile | #ffffff | #000000 | 14px | 12px |  |  |  |
| section-panel-mint | #effcf8 | #000000 |  | 16px |  |  |  |
| media-frame-mint | #e3faf2 |  |  | 16px |  |  |  |
| award-ribbon-pill | #e3faf2 | #008254 | 12px | 0px |  |  |  |
| icon-circle-active | #008254 | #ffffff |  | 9999px |  |  |  |
| icon-circle-inactive | #effcf8 | #008254 |  | 9999px |  |  |  |
| comparison-row | #ffffff | #000000 | 14px |  |  |  |  |
| spec-cell | #ffffff | #3d4045 | 12px |  |  |  |  |
| accordion-row | #ffffff | #000000 | 14px | 8px |  |  |  |
| link-inline |  | #005fb9 | 14px |  |  |  |  |
| link-green |  | #008254 | 14px |  |  |  |  |
| eyebrow-label |  | #64666a | 12px |  |  |  |  |
| footer | #f7f7f7 | #3d4045 | 14px |  |  |  |  |
| rate-card | #ffffff | #000000 | 14px | 12px |  |  |  |
| badge-compare | #e8fdac | #008254 | 12px | 10px |  |  |  |
| carousel-control | #effcf8 | #008254 |  | 9999px |  |  |  |
| marquee-ribbon | #a8ea4c | #008254 | 14px |  |  |  |  |
| ex-pricing-tier | #f7f7f7 | #000000 |  | 8px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #008254 | #ffffff |  | 8px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #f7f7f7 |  |  | 8px | 20px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 8px | 20px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 4px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #f7f7f7 |  |  | 8px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 8px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #f7f7f7 |  |  | 8px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 8px | 12px 20px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Spend #008254 on actions and active states only
- Reach for the mint ladder (#effcf8 → #b7ecda) when a section needs separation…
- Keep controls at 2px and cards at 8px; save 16px for decorative panels…
- Separate table rows with a single #ebebec rule and no vertical dividers
- Use the lime family for emphasis that has to survive on a green ground, where #008254…
- Set headings in #000000 pure black and body copy at weight 300
- Give every comparison figure a 12px label above it in #3d4045, never inline
- Open editorial pages with {hero-band} and then drop immediately to a light canvas; do not carry the…

## 禁止

- Don't round the filled buttons
- Don't add drop shadows to cards
- Don't use #005fb9 blue and #008254 green interchangeably; blue is a supporting…
- Don't extend {hero-band} green into body sections or use it as a card fill
- Don't introduce a warm accent
- Don't set body copy above weight 300 or headings below 700
- Don't place #e8fdac on white as a text colour; the lime tier only works as a fill on…
- Don't give {text-input} a radius or a border of its own; the containing chrome supplies both

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Small mobile | < 425px | Single column; comparison tables become stacked cards; nav reduces to logo plus menu |
| Mobile | 425–599px | Single column; spec grids collapse to one-per-row |
| Large mobile | 600–767px | Two-up category tiles; table columns begin to drop |
| Tablet | 768–1023px | Category rail scrolls horizontally; product cards keep their action column |
| Laptop | 1024–1279px | Full table layout with tightened gutters |
| Desktop | ≥ 1280px | Full layout at container width |

## 其他参数

- Content centres in a container of roughly 1200px inside the 1280px viewport.
- {icon-circle-active} and {icon-circle-inactive} render near 44px in the category rail.
- Both shadow definitions sit at 4–5% opacity and spread very wide,
- Illustration is used at roughly 64px square inside {category-tile}.
