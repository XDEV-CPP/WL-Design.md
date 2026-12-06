---
version: alpha
name: DJI Analysis
description: "航拍科技风：，画布 '#ffffff'           # page canvas, cards, nav, purchase bar，主色 '#0070d5'          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link，正文色 '#262626'              # headings and body (black at 85%)，标题字体 Open Sans。"

colors:
  primary: "#0070d5"          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link
  store-blue: "#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links
  store-blue-tint: "#deeafd"  # Add to Cart pill fill (store blue at 13% on white)
  on-primary: "#ffffff"       # labels on blue and dark pills, hero text over photography
  link-blue: "#1890ff"        # "Learn More ›" / "Buy Now ›" text links on product cards
  tier-orange: "#be4e04"      # product tier eyebrows ("Flagship", "Advanced")
  badge-orange: "#fa8c16"     # option corner badge
  error: "#f5222d"            # "Out of Stock"
  canvas: "#ffffff"           # page canvas, cards, nav, purchase bar
  canvas-soft: "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer
  panel: "#f6f8f9"            # product benefits panel
  fog: "#f5f5f5"              # Explore More band, product-card backdrop, region pill
  announce: "#fafafa"         # announcement bar, category icon strip
  media-black: "#000000"      # store feature media tiles
  footer: "#272727"           # brand-site footer
  footer-pill: "#383838"      # Download App pill on the footer
  footer-divider: "#414141"   # footer rules
  ink: "#262626"              # headings and body (black at 85%)
  ink-secondary: "#595959"    # secondary text, inactive tabs (black at 65%)
  ink-tertiary: "#8c8c8c"     # tile eyebrows (black at 45%)
  store-ink: "#333333"        # store product and option titles
  graphite: "#3b3e40"         # store body copy and section headings
  nav-ink: "#303233"          # nav labels on white
  slate: "#6c7073"            # store footer links, input text, footer field border
  steel: "#9fa3a6"            # spec captions
  footer-link: "#b3b3b3"      # brand footer links (white at 65%)
  hairline: "#f0f0f0"         # tab track rule
  divider: "#e8e8e8"          # FAQ rows, purchase-bar rule
  card-border: "#d9d9d9"      # option card border
  dashed-border: "#dddddd"    # unavailable option card (dashed)
  input-border: "#d4d7d9"     # store email field
  control-border: "#cccccc"   # quantity stepper, checkbox

typography:
  display-xl:
    fontFamily: Open Sans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: -1.44px
  display:
    fontFamily: Open Sans
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -1.2px
  spec-value:
    fontFamily: Open Sans
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -1.2px
  heading:
    fontFamily: Open Sans
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.125
    letterSpacing: -0.96px
  card-title-lg:
    fontFamily: Open Sans
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.125
    letterSpacing: 0
  news-title:
    fontFamily: Open Sans
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.14
    letterSpacing: 0
  title-md:
    fontFamily: Open Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.17
    letterSpacing: -0.72px
  product-name:
    fontFamily: Open Sans
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.17
    letterSpacing: -0.72px
  price:
    fontFamily: Open Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.4px
  subhead:
    fontFamily: Open Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.6px
  feature-title:
    fontFamily: Open Sans
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  option-title:
    fontFamily: Open Sans
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.36px
  body:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.32px
  button:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.32px
  faq:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: -0.32px
  ui:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: -0.28px
  nav:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.28px
  caption:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: -0.24px
  badge:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.24px
  footer-heading:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 2.0
    letterSpacing: 0
  micro:
    fontFamily: Open Sans
    fontSize: 10px
    fontWeight: 600
    lineHeight: 1.8
    letterSpacing: -0.2px

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  xl: 60px
  xxl: 64px
  pill: 100px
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
  huge: 48px
  section: 64px

components:
  announcement-bar:
    backgroundColor: "{colors.announce}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"
  nav-bar-overlay:
    textColor: "{colors.on-primary}"
    typography: "{typography.nav}"
    rounded: "{rounded.none}"
    height: 64px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.nav-ink}"
    typography: "{typography.nav}"
    rounded: "{rounded.none}"
    height: 64px
  button-store-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.nav}"
    rounded: "{rounded.full}"
    padding: "8px 16px 8px 34px"
    height: 32px
  region-pill:
    backgroundColor: "{colors.fog}"
    textColor: "{colors.ink}"
    typography: "{typography.nav}"
    rounded: "{rounded.pill}"
    padding: "0px 12px"
    height: 32px
  button-hero-ghost:
    textColor: "{colors.on-primary}"
    borderColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xxl}"
    padding: "5px 16px"
    height: 32px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: "0px 16px"
    height: 40px
  button-outline:
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: "0px 15px"
    height: 40px
  button-outline-lg:
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: "14px 16px"
    height: 48px
  button-store-buy:
    backgroundColor: "{colors.store-blue}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: "14px 32px"
    height: 48px
  button-store-cart:
    backgroundColor: "{colors.store-blue-tint}"
    textColor: "{colors.store-blue}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: "14px 32px"
    height: 48px
  button-dark-pill:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"
    padding: "6px 12px"
    height: 32px
  button-download-app:
    backgroundColor: "{colors.footer-pill}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "10px 16px"
    height: 40px
  compare-options-button:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "24px"
  text-link:
    textColor: "{colors.primary}"
    typography: "{typography.ui}"
  text-link-store:
    textColor: "{colors.store-blue}"
    typography: "{typography.ui}"
  card-text-link:
    textColor: "{colors.link-blue}"
    typography: "{typography.body}"
  product-tile:
    backgroundColor: "{colors.fog}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
  tile-eyebrow:
    textColor: "{colors.ink-tertiary}"
    typography: "{typography.ui}"
  tier-eyebrow:
    textColor: "{colors.tier-orange}"
    typography: "{typography.caption}"
  product-card:
    backgroundColor: "{colors.fog}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.none}"
  category-strip:
    backgroundColor: "{colors.announce}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    height: 124px
  comparison-tabs:
    textColor: "{colors.ink-secondary}"
    borderColor: "{colors.hairline}"
    typography: "{typography.ui}"
    padding: "14px 0px"
  comparison-tab-active:
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.ui}"
  spec-column:
    textColor: "{colors.ink}"
    typography: "{typography.spec-value}"
  spec-caption:
    textColor: "{colors.steel}"
    typography: "{typography.ui}"
  explore-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
  field-card:
    textColor: "{colors.on-primary}"
    typography: "{typography.card-title-lg}"
    rounded: "{rounded.none}"
  news-card:
    textColor: "{colors.ink}"
    typography: "{typography.news-title}"
    rounded: "{rounded.none}"
  feature-link-band:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.feature-title}"
    padding: "64px 0px"
  store-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"
  care-tag:
    backgroundColor: "{colors.store-blue}"
    textColor: "{colors.on-primary}"
    typography: "{typography.micro}"
    rounded: "{rounded.xs}"
    padding: "0px 4px"
  benefits-panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.graphite}"
    typography: "{typography.ui}"
    rounded: "{rounded.sm}"
    padding: "16px"
  option-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.store-ink}"
    borderColor: "{colors.card-border}"
    typography: "{typography.option-title}"
    rounded: "{rounded.sm}"
    padding: "24px"
  option-card-active:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.store-ink}"
    borderColor: "{colors.store-blue}"
    typography: "{typography.option-title}"
    rounded: "{rounded.sm}"
    padding: "23px"
  option-card-disabled:
    textColor: "{colors.store-ink}"
    borderColor: "{colors.dashed-border}"
    typography: "{typography.option-title}"
    rounded: "{rounded.sm}"
    padding: "24px"
  option-badge:
    backgroundColor: "{colors.badge-orange}"
    textColor: "{colors.on-primary}"
    typography: "{typography.badge}"
    padding: "2px 8px"
  media-toggle:
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"
    height: 32px
  media-toggle-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"
    height: 32px
  quantity-stepper:
    textColor: "{colors.store-ink}"
    borderColor: "{colors.control-border}"
    typography: "{typography.ui}"
  purchase-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.divider}"
    typography: "{typography.price}"
    padding: "16px 0px"
  region-banner:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.graphite}"
    typography: "{typography.ui}"
    padding: "20px 12px"
  media-tile:
    backgroundColor: "{colors.media-black}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
  in-box-tile:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"
  faq-row:
    textColor: "{colors.ink}"
    borderColor: "{colors.divider}"
    typography: "{typography.faq}"
  footnote-panel:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
  floating-circle-button:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    size: 40px
  newsletter-input:
    textColor: "{colors.on-primary}"
    borderColor: "{colors.slate}"
    typography: "{typography.ui}"
    padding: "4px 0px 4px 12px"
    height: 32px
  footer:
    backgroundColor: "{colors.footer}"
    textColor: "{colors.footer-link}"
    borderColor: "{colors.footer-divider}"
    typography: "{typography.footer-heading}"
    padding: "32px 16px"
  footer-store:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.slate}"
    typography: "{typography.caption}"

  # ─── Examples (illustrative) — kit-mirror surfaces composed from the primitives above ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.card-border}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "Color/size picker chrome — fashion / DTC variant selector."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  ex-cart-drawer:
    description: "Shopping cart drawer — DTC / fashion brand actual cart chrome."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
    item-divider: "{colors.divider}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.divider}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.sm}"
    padding: "{spacing.huge}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body}"
---

# 航拍科技风 · DJI Analysis

**定位**：Photography-first: full-bleed hero carousel；One action colour: "#0070d5"          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link on the；Secondary actions are 1px "#262626"              # headings and body (black at 85%)

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | "#0070d5" # DJI Blue — Store pill, Buy Now pills, active selector, announcement link | brand-site action colour: nav Store pill, "Buy Now" pills, the… |
| store-blue | "#0060ef" # store Buy Now, Add to Cart label, selected option border, store links | store's action colour: Buy Now, Add to Cart label, the selected… |
| store-blue-tint | "#deeafd" # Add to Cart pill fill (store blue at 13% on white) | pale fill of Add to Cart |
| on-primary | "#ffffff" # labels on blue and dark pills, hero text over photography | white labels on blue and dark pills, and hero text over… |
| link-blue | "#1890ff" # "Learn More ›" / "Buy Now ›" text links on product cards | "Learn More ›" and "Buy Now ›" text links on product and… |
| tier-orange | "#be4e04" # product tier eyebrows ("Flagship", "Advanced") | small eyebrows that mark product rank |
| badge-orange | "#fa8c16" # option corner badge | corner badge on a highlighted store option |
| error | #f5222d" # "Out of Stock | "Out of Stock" on unavailable store options |
| canvas | "#ffffff" # page canvas, cards, nav, purchase bar | page background, nav, cards, purchase bar |
| canvas-soft | "#f7f9fa" # feature-link band, store panels, In the Box tiles, store footer | feature-link band, store panels, In the Box tiles, footnote… |
| panel | "#f6f8f9" # product benefits panel | product benefits panel |
| fog | "#f5f5f5" # Explore More band, product-card backdrop, region pill | Explore More band, product-card backdrop and the Other Regions… |
| announce | "#fafafa" # announcement bar, category icon strip | announcement bar and the category icon strip |
| media-black | "#000000" # store feature media tiles | store feature media tiles |
| footer | "#272727" # brand-site footer |  |
| footer-pill | "#383838" # Download App pill on the footer |  |
| footer-divider | "#414141" # footer rules |  |
| ink | "#262626" # headings and body (black at 85%) | headings and body on white |
| ink-secondary | "#595959" # secondary text, inactive tabs (black at 65%) | secondary copy, inactive tabs |
| ink-tertiary | "#8c8c8c" # tile eyebrows (black at 45%) | product-tile eyebrows |
| store-ink | "#333333" # store product and option titles | store product and option titles |
| graphite | "#3b3e40" # store body copy and section headings | store body copy and section headings |
| nav-ink | "#303233" # nav labels on white | nav labels on the white header |
| slate | "#6c7073" # store footer links, input text, footer field border | store footer links and the dark footer's field border |
| steel | "#9fa3a6" # spec captions | spec captions in the comparison table |
| footer-link | "#b3b3b3" # brand footer links (white at 65%) | links on the charcoal footer |
| hairline | "#f0f0f0" # tab track rule |  |
| divider | "#e8e8e8" # FAQ rows, purchase-bar rule |  |
| card-border | "#d9d9d9" # option card border |  |
| dashed-border | "#dddddd" # unavailable option card (dashed) |  |
| input-border | "#d4d7d9" # store email field |  |
| control-border | "#cccccc" # quantity stepper, checkbox |  |

## 字体

字体族：Open Sans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 48px | 600 | 1.08 | -1.44px | Category page title ("Camera Drones") |
| display | 40px | 600 | 1.2 | -1.2px | Section headings ("Popular Drone Comparisons", "Explore More") |
| spec-value | 40px | 400 | 1.2 | -1.2px | Comparison spec values ("1063 g", "100 MP") |
| heading | 32px | 600 | 1.125 | -0.96px | Store product title, store and home section headings |
| card-title-lg | 32px | 500 | 1.125 | 0 | Field-card titles over photography |
| news-title | 28px | 600 | 1.14 | 0 | Editorial/news card titles |
| title-md | 24px | 600 | 1.17 | -0.72px | Explore card titles |
| product-name | 24px | 400 | 1.17 | -0.72px | Model names in the comparison table |
| price | 20px | 600 | 1.2 | -0.4px | Purchase-bar price |
| subhead | 20px | 600 | 1.2 | -0.6px | Store sub-sections ("Select Option") |
| feature-title | 20px | 500 | 1.4 | 0 | Feature-link band titles |
| option-title | 18px | 600 | 1.33 | -0.36px | Store option titles |
| body | 16px | 400 | 1.5 | -0.32px | Body copy, card text links |
| button | 16px | 400 | 1.25 | -0.32px | Pill button labels |
| faq | 16px | 600 | 1.5 | -0.32px | FAQ questions |
| ui | 14px | 400 | 1.43 | -0.28px | Tabs, store lists, hero ghost labels, inline links |
| nav | 14px | 400 | 1.0 | -0.28px | Top navigation and nav pills |
| caption | 12px | 400 | 1.33 | -0.24px | Tier eyebrows, category labels, footnotes |
| badge | 12px | 600 | 1.33 | -0.24px | Option corner badge |
| footer-heading | 12px | 500 | 2.0 | 0 | Footer column headings |
| micro | 10px | 600 | 1.8 | -0.2px | DJI Care tag |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px

- Base unit: 4px, mostly in 8px steps.
- The comparison table is four columns; explore and support cards are two-up inside a 1200px container.
- The store product page splits into a large photo gallery on the left and a 500px purchase column on the right.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Photo tiles, cards, media tiles, bands |
| xs | 4px | DJI Care tag |
| sm | 8px | Store option cards, benefits panel, Compare Options |
| xl | 60px | Product-card Buy Now / Learn More pills |
| xxl | 64px | Hero ghost pills |
| pill | 100px | Region pill, media toggle, Download App |
| full | 9999px | Store pill, store CTAs, large outline pill, dark pill |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow | Tiles, cards, bands, footer |
| Outlined | 1px border (`"#d9d9d9"      # option card border`, `"#e8e8e8"          # FAQ rows, purchase-bar rule`, ink outline pills) | Option cards, FAQ rows, outline buttons |
| Selected | 2px `"#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links` ring | Selected store option |
| Floating | Soft shadow, 0 8px 16px at 10% black | Floating circular buttons (support, back to top), the sticky purchase bar |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| announcement-bar | "#fafafa"         # announcement bar, category icon strip | "#262626"              # headings and body (black at 85%) | 14px | 0px |  |  | slim strip above the nav |
| nav-bar-overlay |  | "#ffffff"       # labels on blue and dark pills, hero text over photography | 14px | 0px | 64px |  | the home nav over the hero photo |
| nav-bar | "#ffffff"           # page canvas, cards, nav, purchase bar | "#303233"          # nav labels on white | 14px | 0px | 64px |  | the white nav on inner pages |
| button-store-pill | "#0070d5"          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link | "#ffffff"       # labels on blue and dark pills, hero text over photography | 14px | 9999px | 8px 16px 8px 34px |  | the blue Store button in the nav |
| region-pill | "#f5f5f5"              # Explore More band, product-card backdrop, region pill | "#262626"              # headings and body (black at 85%) | 14px | 100px | 0px 12px |  | "Other Regions" selector |
| button-hero-ghost |  | "#ffffff"       # labels on blue and dark pills, hero text over photography | 14px | 64px | 5px 16px | 1px "#ffffff"       # labels on blue and dark pills, hero text over photography border | white ghost pill over hero photography ("Learn More ›", "Buy Now ›") |
| button-primary | "#0070d5"          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link | "#ffffff"       # labels on blue and dark pills, hero text over photography | 16px | 60px | 0px 16px |  | blue pill ("Buy Now", active model selector, "Where to Buy") |
| button-outline |  | "#262626"              # headings and body (black at 85%) | 16px | 60px | 0px 15px | 1px "#262626"              # headings and body (black at 85%) border | outline pill ("Learn More", inactive model selector) |
| button-outline-lg |  | "#262626"              # headings and body (black at 85%) | 16px | 9999px | 14px 16px | 1px "#262626"              # headings and body (black at 85%) border | larger outline pill ("Compare DJI Camera Drones ›") |
| button-store-buy | "#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links | "#ffffff"       # labels on blue and dark pills, hero text over photography | 16px | 9999px | 14px 32px |  | store Buy Now |
| button-store-cart | "#deeafd"  # Add to Cart pill fill (store blue at 13% on white) | "#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links | 16px | 9999px | 14px 32px |  | store Add to Cart |
| button-dark-pill | "#262626"              # headings and body (black at 85%) | "#ffffff"       # labels on blue and dark pills, hero text over photography | 14px | 9999px | 6px 12px |  | compact dark pill ("switch now") |
| button-download-app | "#383838"      # Download App pill on the footer | "#ffffff"       # labels on blue and dark pills, hero text over photography | 16px | 100px | 10px 16px |  | footer pill ("Download App") |
| compare-options-button | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer | "#262626"              # headings and body (black at 85%) | 14px | 8px | 24px |  | full-width store panel button ("Compare Options") |
| text-link |  | "#0070d5"          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link | 14px |  |  |  |  |
| text-link-store |  | "#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links | 14px |  |  |  |  |
| card-text-link |  | "#1890ff"        # "Learn More ›" / "Buy Now ›" text links on product cards | 16px |  |  |  |  |
| product-tile | "#f5f5f5"              # Explore More band, product-card backdrop, region pill | "#262626"              # headings and body (black at 85%) | 16px | 0px |  |  | home and category photo tile |
| tile-eyebrow |  | "#8c8c8c"     # tile eyebrows (black at 45%) | 14px |  |  |  | tile kicker ("Beginner-Friendly Camera Drones") |
| tier-eyebrow |  | "#be4e04"      # product tier eyebrows ("Flagship", "Advanced") | 12px |  |  |  | product rank label ("Flagship", "Triple-Lens Flagship Camera Drone") |
| product-card | "#f5f5f5"              # Explore More band, product-card backdrop, region pill | "#262626"              # headings and body (black at 85%) | 40px | 0px |  |  | category-page product card |
| category-strip | "#fafafa"         # announcement bar, category icon strip | "#262626"              # headings and body (black at 85%) | 12px | 0px | 124px |  | icon row under the category-page nav |
| comparison-tabs |  | "#595959"    # secondary text, inactive tabs (black at 65%) | 14px |  | 14px 0px |  |  |
| comparison-tab-active |  | "#262626"              # headings and body (black at 85%) | 14px |  |  |  |  |
| spec-column |  | "#262626"              # headings and body (black at 85%) | 40px |  |  |  |  |
| spec-caption |  | "#9fa3a6"            # spec captions | 14px |  |  |  |  |
| explore-card | "#ffffff"           # page canvas, cards, nav, purchase bar | "#262626"              # headings and body (black at 85%) | 24px | 0px |  |  | white card on the `"#f5f5f5"              # Explore More band, product-card backdrop, region pill` band |
| field-card |  | "#ffffff"       # labels on blue and dark pills, hero text over photography | 32px | 0px |  |  | photo card with overlaid title ("Video Production", "Enterprise") |
| news-card |  | "#262626"              # headings and body (black at 85%) | 28px | 0px |  |  | editorial photo card |
| feature-link-band | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer | "#262626"              # headings and body (black at 85%) | 20px |  | 64px 0px |  | "Where to Buy / Support / Fly Safe" band |
| store-nav | "#ffffff"           # page canvas, cards, nav, purchase bar | "#262626"              # headings and body (black at 85%) | 14px | 0px |  |  | store header |
| care-tag | "#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links | "#ffffff"       # labels on blue and dark pills, hero text over photography | 10px | 4px | 0px 4px |  | small "DJI Care" tag in the store nav |
| benefits-panel | "#f6f8f9"            # product benefits panel | "#3b3e40"         # store body copy and section headings | 14px | 8px | 16px | 1px {colors.card-border | shipping and feature summary beside the title |
| option-card | "#ffffff"           # page canvas, cards, nav, purchase bar | "#333333"        # store product and option titles | 18px | 8px | 24px |  |  |
| option-card-active | "#ffffff"           # page canvas, cards, nav, purchase bar | "#333333"        # store product and option titles | 18px | 8px | 23px |  |  |
| option-card-disabled |  | "#333333"        # store product and option titles | 18px | 8px | 24px |  | 禁用态 |
| option-badge | "#fa8c16"     # option corner badge | "#ffffff"       # labels on blue and dark pills, hero text over photography | 12px |  | 2px 8px |  | corner badge on a highlighted option |
| media-toggle |  | "#262626"              # headings and body (black at 85%) | 14px | 100px | 8px 16px |  |  |
| media-toggle-active | "#262626"              # headings and body (black at 85%) | "#ffffff"       # labels on blue and dark pills, hero text over photography | 14px | 100px | 8px 16px |  |  |
| quantity-stepper |  | "#333333"        # store product and option titles | 14px |  |  |  | accessory quantity control |
| purchase-bar | "#ffffff"           # page canvas, cards, nav, purchase bar | "#262626"              # headings and body (black at 85%) | 20px |  | 16px 0px |  | sticky bar with delivery, price and CTAs |
| region-banner | "#ffffff"           # page canvas, cards, nav, purchase bar | "#3b3e40"         # store body copy and section headings | 14px |  | 20px 12px |  | region suggestion bar at the top of the store |
| media-tile | "#000000"      # store feature media tiles | "#ffffff"       # labels on blue and dark pills, hero text over photography |  | 0px |  |  | store feature tile |
| in-box-tile | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer | "#262626"              # headings and body (black at 85%) | 14px | 0px |  |  | "In the Box" item |
| faq-row |  | "#262626"              # headings and body (black at 85%) | 16px |  |  |  | FAQ question row |
| footnote-panel | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer | "#595959"    # secondary text, inactive tabs (black at 65%) | 12px | 0px |  |  | numbered spec footnotes |
| floating-circle-button | "#ffffff"           # page canvas, cards, nav, purchase bar | "#262626"              # headings and body (black at 85%) |  |  |  |  | floating support and back-to-top buttons |
| newsletter-input |  | "#ffffff"       # labels on blue and dark pills, hero text over photography | 14px |  | 4px 0px 4px 12px | 1px "#6c7073"            # store footer links, input text, footer field border border | footer email field on the dark footer |
| footer | "#272727"           # brand-site footer | "#b3b3b3"      # brand footer links (white at 65%) | 12px |  | 32px 16px |  | brand-site footer |
| footer-store | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer | "#6c7073"            # store footer links, input text, footer field border | 12px |  |  |  | store footer |
| ex-pricing-tier | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer | "#262626"              # headings and body (black at 85%) |  | 8px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | "#262626"              # headings and body (black at 85%) | "#ffffff"       # labels on blue and dark pills, hero text over photography |  | 8px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer |  |  | 8px | 16px |  | Color/size picker chrome — fashion / DTC variant selector |
| ex-cart-drawer | "#ffffff"           # page canvas, cards, nav, purchase bar |  |  | 8px | 16px |  | Shopping cart drawer — DTC / fashion brand actual cart chrome |
| ex-app-shell-row | "#ffffff"           # page canvas, cards, nav, purchase bar |  |  | 8px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer |  |  | 8px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | "#ffffff"           # page canvas, cards, nav, purchase bar |  |  | 8px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer |  |  | 8px | 48px |  | Empty-state illustration frame |
| ex-toast | "#ffffff"           # page canvas, cards, nav, purchase bar |  | 16px | 8px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Let product photography fill square, gutter-separated tiles; keep text centred above the render
- Use "#0070d5"          # DJI Blue — Store pill, Buy Now pills, active selector, announcement link (brand site) or "#0060ef"       # store Buy Now, Add to Cart label, selected option border, store links (store) for every primary action, always…
- Pair a filled blue pill with a 1px "#262626"              # headings and body (black at 85%) outline pill for the secondary action
- Use white button-hero-ghost pills over dark hero photography
- Set all text in Open Sans with slight negative tracking, and use the ink opacity steps…
- Mark product rank with a small tier-eyebrow in "#be4e04"      # product tier eyebrows ("Flagship", "Advanced")
- In the store, group choices into 8px option cards and show selection with a 2px…
- Close pages with the "#272727"           # brand-site footer footer on the brand site and "#f7f9fa"      # feature-link band, store panels, In the Box tiles, store footer in the store

## 禁止

- Don't round photo tiles, cards or media tiles; only pills, option cards and small tags are rounded
- Don't use more than one blue on the same surface; the brand site and the store each have their own
- Don't use orange for buttons or large fills; it is reserved for small rank labels and the option…
- Don't use pure black for text; use "#262626"              # headings and body (black at 85%)
- Don't add drop shadows to tiles or cards; keep shadows for floating buttons and the sticky purchase…
- Don't set headings heavier than 600 or track type positively

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1200px | Full desktop grids, 1200px store container |
| Desktop | 1024–1199px | Store gallery and purchase column tighten |
| Tablet | 769–1023px | Nav condenses; two-up tiles remain |
| Mobile | ≤ 768px | Nav collapses to a menu; tiles, comparison columns and the store split stack to one column |
| Small | ≤ 456px | Compact type and tile heights |

## 其他参数

- Letter-spacing is consistently negative: about −0.02em at body sizes and −0.03em at heading sizes,
- FAQ rows are about 49px tall.
