---
version: alpha
name: Dell 1996 Inspired
description: "企业可靠风：浅色界面，画布 #ffffff，主色 #e91d2a，正文色 #000000，标题字体 Arial Black。"

colors:
  primary: "#e91d2a"
  on-primary: "#ffffff"
  canvas: "#ffffff"
  surface: "#ffffff"
  ink: "#000000"
  frame-ink: "#000000"
  yellow-sticker: "#fcc20f"
  purple-stripe: "#6a26a4"
  link: "#0000ee"

  # Ribbon-card tint family (one per product line)
  tint-olive: "#8e8a25"
  tint-sage: "#b3bd95"
  tint-salmon: "#d77a7a"
  tint-peach: "#e6915d"
  tint-lime: "#c0d4a7"
  tint-sky: "#9ab6c8"
  tint-steel: "#a5b8c0"
  tint-periwinkle: "#8c9ae0"

typography:
  display:
    fontFamily: Arial Black
    fontSize: 36px
    fontWeight: 900
    lineHeight: 1.0
    letterSpacing: 0
  heading-1:
    fontFamily: Arial Black
    fontSize: 24px
    fontWeight: 900
    lineHeight: 1.05
    letterSpacing: 0
  heading-2:
    fontFamily: Helvetica
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading-3:
    fontFamily: Helvetica
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  body:
    fontFamily: Times New Roman
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body-sm:
    fontFamily: Times New Roman
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption:
    fontFamily: Times New Roman
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0
  button:
    fontFamily: Helvetica
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  link:
    fontFamily: Times New Roman
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  ui-label:
    fontFamily: Helvetica
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0

rounded:
  none: 0px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  s: 6px
  sm: 8px
  m: 10px
  md: 12px
  lg: 16px
  xl: 20px
  xxl: 24px
  section-sm: 32px
  section: 40px
  section-lg: 48px

components:
  # ─── Brand-native components ───
  page-frame:
    backgroundColor: "{colors.frame-ink}"
    textColor: "{colors.canvas}"
    rounded: "{rounded.none}"
    padding: 8px

  top-banner:
    backgroundColor: "{colors.frame-ink}"
    textColor: "{colors.canvas}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  section-eyebrow-olive:
    backgroundColor: "{colors.tint-olive}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.none}"
    padding: 24px 16px

  section-eyebrow-salmon:
    backgroundColor: "{colors.tint-salmon}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.none}"
    padding: 24px 16px

  ribbon-card-title:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.heading-3}"
    rounded: "{rounded.none}"
    padding: 6px 12px

  ribbon-card-body-sage:
    backgroundColor: "{colors.tint-sage}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  ribbon-card-body-salmon:
    backgroundColor: "{colors.tint-salmon}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  ribbon-card-body-peach:
    backgroundColor: "{colors.tint-peach}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  ribbon-card-body-lime:
    backgroundColor: "{colors.tint-lime}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  ribbon-card-body-sky:
    backgroundColor: "{colors.tint-sky}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  ribbon-card-body-steel:
    backgroundColor: "{colors.tint-steel}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  ribbon-card-body-periwinkle:
    backgroundColor: "{colors.tint-periwinkle}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 12px 16px

  cta-block-red:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 16px

  phone-callout:
    backgroundColor: "{colors.frame-ink}"
    textColor: "{colors.primary}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.none}"
    padding: 4px 8px

  buy-a-dell-sticker:
    backgroundColor: "{colors.yellow-sticker}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 4px 8px

  new-burst-sticker:
    backgroundColor: "{colors.yellow-sticker}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 4px 8px

  cert-seal:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.canvas}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    size: 64px

  icon-label-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.none}"
    padding: 8px

  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 4px 6px

  button-primary:
    backgroundColor: "{colors.frame-ink}"
    textColor: "{colors.on-primary}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 6px 16px

  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 6px 16px

  button-text-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.link}"
    typography: "{typography.link}"
    rounded: "{rounded.none}"

  footer-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    typography: "{typography.body-sm}"
    padding: 16px

  # ─── Examples (illustrative, kit-mirror) — injected by derive-examples-block.mjs ───

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with the base white surface."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.frame-ink}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
    item-divider: "{colors.frame-ink}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.none}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.s} {spacing.md}"
    rowBorder: "{colors.frame-ink}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.none}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 企业可靠风 · Dell 1996 Inspired

**定位**：Literal page frame: every page sits inside；Flat color-block "ribbon cards" tint each；Chunky display typography in

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e91d2a | brand's signature red |
| on-primary | #ffffff | primary 上的文字 |
| canvas | #ffffff | True white inside the frame |
| surface | #ffffff |  |
| ink | #000000 | Body text, headings, link copy before visit |
| frame-ink | #000000 | Pure black |
| yellow-sticker | #fcc20f | "BUY a DELL" tab in the top banner, and the angled "NEW!"… |
| purple-stripe | #6a26a4 | accent stripe behind the lowercase ".com" / "DELL" wordmark text |
| link | #0000ee | Classic Mosaic / Netscape 3.x default link blue |
| tint-olive | #8e8a25 | "DIMENSION DESKTOPS" eyebrow block |
| tint-sage | #b3bd95 | Latitude Notebooks ribbon body |
| tint-salmon | #d77a7a | "OPTIPLEX DESKTOP SYSTEMS" eyebrow + GX Series body |
| tint-peach | #e6915d | Dimension card body + OptiPlex Gs body |
| tint-lime | #c0d4a7 | OptiPlex G Series body |
| tint-sky | #9ab6c8 | Dellware ribbon body |
| tint-steel | #a5b8c0 | Dimension XPS Pro ribbon body |
| tint-periwinkle | #8c9ae0 | PowerEdge ribbon body |

## 字体

字体族：Arial Black、Helvetica、Times New Roman

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 36px | 900 | 1.0 | 0 | Section eyebrow titles ("DIMENSION DESKTOPS", "OPTIPLEX DESKTOP SYSTEMS") |
| heading-1 | 24px | 900 | 1.05 | 0 | Sub-page hero headlines |
| heading-2 | 16px | 700 | 1.2 | 0 | Top banner copy, product-line H1 ("Reliable PC's for High-Performance Computing.") |
| heading-3 | 14px | 700 | 1.2 | 0 | Ribbon-card title bar ("OPTIPLEX GX PRO", "DIMENSION XPS") |
| body | 14px | 400 | 1.4 | 0 | Default paragraph copy, ribbon-card body, CTA-panel copy |
| body-sm | 12px | 400 | 1.4 | 0 | "This site is best viewed with browser versions 3.0 and higher." |
| caption | 11px | 400 | 1.35 | 0 | Footer copyright text |
| button | 12px | 700 | 1.0 | 0 | Button labels, "NEW!" sticker, BUY-a-DELL sticker |
| link | 14px | 400 | 1.4 | 0 |  |
| ui-label | 12px | 700 | 1.0 | 0 | Icon-label nav uppercase labels ("FIND", "HOME", "ONLINE STORE", "SERVICE & SUPPORT") |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 6px / 8px / 10px / 12px / 16px / 20px / 24px / 32px / 40px / 48px

- Base unit: 4 px (with 2 / 6 / 10 intermediates). 1996 page layout was driven by HTML table cell padding (cellpadding="4" / cellspacing="0") rather than a designed scale.
- Tokens: 2px · 4px · 6px · 8px · 10px · 12px · 16px · 20px · 24px · 32px · 40px · 48px.
- Card interior padding: 12px 12 px vertical / 16px 16 px horizontal on ribbon-card bodies.
- Section vertical rhythm: 40px 40 px between product-ribbon stacks; 32px 32 px between the eyebrow color block and its first ribbon-card.
- Fixed-width table layout pinned around 760 px wide — the de facto 1996 standard targeting 800×600 monitors with a small scrollbar gutter.
- Two-column outer structure: left rail (~28 %) carries the homepage icon-link grid + CTA red panel; right column (~72 %) carries the product ribbon stack.
- At ≤ 768 px, the homepage's left-rail icon-link grid (Online Store / Service / Why Dell? / Government / Worldwide / Order Status / Company Info / U.S. Careers) collapses from a 2 × 4 grid to a single-column stack
- Footer icon-label nav stays 4-up at all widths

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Universal default — buttons, cards, inputs, banners, page frame, ribbon-card bodies, eyebrow blocks |
| full | 9999px | Circular award seals (PC Magazine Readers' Choice), the round "h" sticker on the HOME icon |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flush | No shadow, no border | Body text, copyright row, footer band background |
| 1 — Hairline | `1px solid #000000` | Ribbon-card outer edge, table-cell dividers |
| 2 — Frame | `8px solid #000000` | The page-frame border around the entire viewport |
| 3 — Bevel | Hard-edge 1 px highlight + 1 px shadow on GIF stickers and product photos | "BUY a DELL" yellow sticker, NEW! bursts, award seals, product photographs |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| page-frame | #000000 | #ffffff |  | 0px | 8px |  | the literal black border around the entire viewport |
| top-banner | #000000 | #ffffff | 16px | 0px | 12px 16px |  | pure-black strip running across the top with white "BUILD YOUR OWN… |
| section-eyebrow-olive | #8e8a25 | #000000 | 36px | 0px | 24px 16px |  | large tinted color block holding the chunky stenciled section title… |
| section-eyebrow-salmon | #d77a7a | #000000 | 36px | 0px | 24px 16px |  | same chrome with the OptiPlex line's salmon-pink fill ("OPTIPLEX… |
| ribbon-card-title | #ffffff | #000000 | 14px | 0px | 6px 12px |  |  |
| ribbon-card-body-sage | #b3bd95 | #000000 | 14px | 0px | 12px 16px |  |  |
| ribbon-card-body-salmon | #d77a7a | #000000 | 14px | 0px | 12px 16px |  |  |
| ribbon-card-body-peach | #e6915d | #000000 | 14px | 0px | 12px 16px |  |  |
| ribbon-card-body-lime | #c0d4a7 | #000000 | 14px | 0px | 12px 16px |  |  |
| ribbon-card-body-sky | #9ab6c8 | #000000 | 14px | 0px | 12px 16px |  |  |
| ribbon-card-body-steel | #a5b8c0 | #000000 | 14px | 0px | 12px 16px |  |  |
| ribbon-card-body-periwinkle | #8c9ae0 | #000000 | 14px | 0px | 12px 16px |  |  |
| cta-block-red | #e91d2a | #ffffff | 14px | 0px | 16px |  | the homepage's vivid Dell-red panel ("At Dell.com, we'll help you… |
| phone-callout | #000000 | #e91d2a | 16px | 0px | 4px 8px |  | top-right phone number ("1-800-213-DELL") rendered as red on the… |
| buy-a-dell-sticker | #fcc20f | #000000 | 12px | 0px | 4px 8px |  | yellow rectangular sticker with "BUY a DELL" in Helvetica Bold, the… |
| new-burst-sticker | #fcc20f | #000000 | 12px | 0px | 4px 8px |  | angled yellow burst with "NEW!" in Helvetica Bold black, overlapping… |
| cert-seal | #e91d2a | #ffffff | 12px | 9999px |  |  | round red award seal: center reads "PC MAGAZINE", ringed by "SERVICE… |
| icon-label-nav | #ffffff | #000000 | 12px | 0px | 8px |  | bottom-of-page navigation row: four hand-drawn icons (eyeglasses-FIND… |
| text-input | #ffffff | #000000 | 14px | 0px | 4px 6px |  | White fill, 1 px solid black border, Times Roman 14 inside |
| button-primary | #000000 | #ffffff | 12px | 0px | 6px 16px |  | black filled button with white Helvetica Bold uppercase label |
| button-secondary | #ffffff | #000000 | 12px | 0px | 6px 16px |  | Same chrome with inverted colours |
| button-text-link | #ffffff | #0000ee | 14px | 0px |  |  | bare underlined anchor in classic-Mosaic blue |
| footer-band | #ffffff | #000000 | 12px |  | 16px |  | the bottom of every page: icon-label nav row, classic-blue Copyright… |
| ex-pricing-tier | #ffffff | #000000 |  | 0px | 16px |  | Re-uses feature-card chrome with the base white surface |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 0px | 16px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 0px | 16px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 0px | 16px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 0px | 8px 12px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 0px | 16px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 0px | 16px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 0px | 20px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 12px | 0px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Keep the literal page-frame black border on every page
- Reserve #e91d2a (Dell red) for the cta-block-red panel and the…
- Use the eight ribbon-card tint colors (#8e8a25 / sage / salmon / peach / lime / sky /…
- Set every display headline in 36px (Arial Black 36 / weight 900)
- Keep body copy in 14px Times Roman 14
- Render every CTA / button at 0px (0 px)
- Use hand-painted bevels / hard-edge GIF shadows on stickers and product photos

## 禁止

- Don't introduce a chromatic accent outside the eight catalog tints + Dell red + Dell yellow +…
- Don't soften any corner
- Don't replace Times Roman body with Arial / Helvetica / Inter / a webfont
- Don't add soft drop-shadows or atmospheric gradients
- Don't crop or "tuck" product photos with border-radius or clip-path
- Don't pair two cta-block-red panels on the same page
- Don't strip the phone-callout from the top banner

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Period default | 800 × 600 | Fixed 760 px layout, designed for the era's standard monitor |
| Modern desktop | 1280+ px | Layout sits centered with generous side gutters — emulates "magazine spread in the middle of the screen" |
| Tablet | 768 px | Black frame compresses to 4 px; ribbon-cards stack at full width inside |
| Mobile | < 480 px | Black frame to 2 px; two-column structure collapses to single column; left rail icon grid stacks above the right-column product stack |

## 其他参数

- Modern reproductions need to widen the icon-label nav targets to 44 × 44 px minimum at mobile (the 1996 icons sat at
- Photo notch — the GIF sits in the rightmost ~25 % of the row,
- Slight rotation (~15°) gives it the pinned-on-with-tape feel.
