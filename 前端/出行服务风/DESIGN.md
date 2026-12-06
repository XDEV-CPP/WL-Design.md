---
version: alpha
name: Uber-Inspired-design-analysis
description: "出行服务风：浅色界面，画布 #ffffff，主色 #000000，正文色 #000000，标题字体 UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif，卡片圆角 12px。"

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink: "#000000"
  body: "#5e5e5e"
  mute: "#afafaf"
  hairline-mid: "#4b4b4b"
  canvas: "#ffffff"
  canvas-soft: "#efefef"
  canvas-softer: "#f3f3f3"
  surface-pressed: "#e2e2e2"
  link: "#0000ee"
  on-dark: "#ffffff"
  black-elevated: "#282828"

typography:
  display-xxl:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 52px
    fontWeight: 700
    lineHeight: 64px
  display-xl:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
  display-lg:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
  display-md:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
  display-sm:
    fontFamily: UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
  body-lg:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 500
    lineHeight: 24px
  body-md:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md-strong:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20px
  body-sm:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-sm-strong:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 16px
  caption:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 20px
  button-large:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 500
    lineHeight: 24px
  button-md:
    fontFamily: UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20px

rounded:
  none: 0px
  md: 8px
  lg: 12px
  xl: 16px
  pill: 999px
  pill-tab: 36px
  full: 9999px

spacing:
  xxs: 4px
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    padding: "{spacing.lg} {spacing.3xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.md}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.md}"
  button-subtle:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.lg}"
  button-floating:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md}"
  button-large-rounded:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-large}"
    rounded: "{rounded.xl}"
    padding: "{spacing.lg} {spacing.xl}"
  button-tab-translucent:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.pill-tab}"
  text-input:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  text-input-on-soft:
    backgroundColor: "{colors.canvas-softer}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  card-content:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  card-elevated:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  card-soft-tinted:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  promo-card-illustrated:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  promo-card-on-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  request-form-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.lg}"
  request-form-input-row:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  category-button:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.lg}"
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    padding: "{spacing.lg} 0"
  app-download-pill:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.pill}"
    padding: "{spacing.md} {spacing.xl}"
  hero-band-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  hero-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  showcase-image-card:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xxl}"
    rounded: "{rounded.xl}"
    padding: "{spacing.3xl}"
  link-blue:
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
  link-on-dark:
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
  link-mute:
    textColor: "{colors.hairline-mid}"
    typography: "{typography.body-md}"
  link-mute-soft:
    textColor: "{colors.mute}"
    typography: "{typography.body-md}"
  icon-button-circular:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.3xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default tier card. Mirrors card-content chrome with canvas-soft surface and a faint border."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.surface-pressed}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to ink with white text."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-product-selector:
    description: "Plan picker — re-purposed for the brand's Ride / Eats / Reserve tier picker. Uses category-button pills inside the frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.none}"
    padding: "{spacing.2xl}"
  ex-cart-drawer:
    description: "Subscription summary — line items per add-on (NOT a literal e-commerce cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
    item-divider: "{colors.surface-pressed}"
  ex-app-shell-row:
    description: "Sidebar nav row. Active state uses brand primary as a left-edge indicator bar."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses body-sm-strong 500 weight; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.body-sm-strong}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.surface-pressed}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Mirrors card-content chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as card-content with Level 2 drop shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.2xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame. Generous padding on canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — flat-cornered card-content chrome with Level 2 drop shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 出行服务风 · Uber-Inspired-design-analysis

**定位**：A two-colour CTA hierarchy: black；The pill is the single signature shape；Every headline is sentence-case in

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | brand's only conversion colour |
| on-primary | #ffffff | primary 上的文字 |
| ink | #000000 | Every heading and body paragraph on light surfaces |
| body | #5e5e5e | captions, sub-headings, supporting copy |
| mute | #afafaf | placeholder text, fine print, low-priority metadata |
| hairline-mid | #4b4b4b | mid-gray used for muted link text inside footer columns and… |
| canvas | #ffffff | default page background |
| canvas-soft | #efefef | soft gray fill for category chips, form-input rows inside the… |
| canvas-softer | #f3f3f3 | slightly lighter gray used as a nested-input fill on white… |
| surface-pressed | #e2e2e2 | pressed-state fill for white pills |
| link | #0000ee |  |
| on-dark | #ffffff | All text on #000000 surfaces (footer, dark promo bands) |
| black-elevated | #282828 | near-black used on hover for the translucent white tab-toggle… |

## 字体

字体族：UberMove, UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif、UberMoveText, system-ui, Helvetica Neue, Arial, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 52px | 700 | 64px |  | Hero headline ("Go anywhere with Uber", "Drive when you want"). |
| display-xl | 36px | 700 | 44px |  | Page section headlines ("Plan for later", "Safety, simplified"). |
| display-lg | 32px | 700 | 40px |  | Promo-card headlines. |
| display-md | 24px | 700 | 32px |  | Card titles, illustrated-promo headlines. |
| display-sm | 20px | 700 | 28px |  | Sub-card headings. |
| body-lg | 18px | 500 | 24px |  | Lead paragraphs and larger body. |
| body-md | 16px | 400 | 24px |  | Default paragraph body. |
| body-md-strong | 16px | 500 | 20px |  | Bolded inline body and most button labels. |
| body-sm | 14px | 400 | 20px |  | Captions, secondary metadata. |
| body-sm-strong | 14px | 500 | 16px |  | Bold caption / chip labels. |
| caption | 12px | 400 | 20px |  | Fine print, footer secondary lines. |
| button-large | 18px | 500 | 24px |  | Large rounded buttons inside the ride-request form. |
| button-md | 16px | 500 | 20px |  | Default button label. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 6px / 8px / 12px / 16px / 20px / 24px / 32px

- Base unit: 4 px. Most captured values are multiples of 4 with a few 6-px sub-multiples (10, 14) inside button padding.
- Tokens: 4px 4 px · 6px 6 px · 8px 8 px · 12px 12 px · 16px 16 px · 20px 20 px · 24px 24 px · 32px 32 px.
- Section padding: marketing bands sit at 32px 32 px top/bottom on tighter pages and 32px for hero bands; promo cards inset at 24px 24 px.
- Card interior padding: content cards sit at 24px 24 px; the ride-request form uses 16px 16 px to keep the form compact.
- Inline gap: button rows, category chip rows, app-store pill rows use 12px 12 px between siblings.
- Max width: ~1200 px container; centred with horizontal gutters of 32px 32 px on desktop, 16px 16 px on mobile.
- Promo-card rows: 2-up at desktop (image left + content right, alternating sides), 1-up at mobile.
- App-download pills: 2-up at desktop (Rider + Driver), 1-up at mobile.
- Ride-request form card: at desktop, the form sits inside a max-490-px 16px card with shadow. At mobile, full-width with edge-to-edge.
- Annual showcase card: scales from a 2:3 desktop frame to a 4:3 mobile frame; date text resizes proportionally.
- Editorial illustrations: 4:3 or 16:9 hard-edge rectangles; never cropped to a circle, never tilted. Aspect preserved.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed hero bands, footer fill, raw image edges. |
| md | 8px | Form-input fields inside the ride-request card. |
| lg | 12px | Smaller secondary card chrome. |
| xl | 16px | Canonical card radius — promo cards, content cards, ride-request form card, annual-showcase card, large rounded buttons. |
| pill | 999px | The brand's signature interactive shape — every pill button, category chip, app-download pill, icon button. |
| pill-tab | 36px | The translucent-white tab-toggle pill on the hero (Ride / Drive). |
| full | 9999px | Identical effect to 999px for circular icon containers. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default — most cards and surfaces lean on hairline-of-canvas contrast. |
| Level 1 — Subtle Drop | `rgba(0, 0, 0, 0.12) 0px 4px 16px 0px` | Card-elevated frames around promo cards on light bands. |
| Level 2 — Card Drop | `rgba(0, 0, 0, 0.16) 0px 4px 16px 0px` | The ride-request form card on the hero; large content cards with embedded forms. |
| Level 3 — Pill Float | `rgba(0, 0, 0, 0.16) 0px 2px 8px 0px` | The floating white pill button (the one that floats over hero photography). |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #000000 | 16px |  | 16px 32px |  | the sticky top nav |
| nav-link |  | #000000 | 16px |  |  |  | the link row inside `nav-bar` |
| button-primary | #000000 | #ffffff | 16px | 999px | 12px |  | the canonical black pill, the brand's conversion target |
| button-secondary | #ffffff | #000000 | 16px | 999px | 12px |  | the white pill paired with the black primary |
| button-subtle | #efefef | #000000 | 16px | 999px | 12px 16px |  | the gray secondary pill used for tertiary actions inside cards (e.g.… |
| button-floating | #ffffff | #000000 | 16px | 999px | 12px |  | the white pill with a subtle drop-shadow that floats over a dark or… |
| button-large-rounded | #000000 | #ffffff | 18px | 16px | 16px 20px |  | the bigger black call-to-action used inside the ride-request flow… |
| button-tab-translucent | #ffffff | #000000 | 16px | 36px |  |  | the tab-toggle on the hero ride-request form (Ride / Drive) |
| text-input | #efefef | #000000 | 16px | 0px | 16px |  | the canonical text input |
| text-input-on-soft | #f3f3f3 | #000000 | 16px | 0px | 16px |  | the nested input on a white card (slightly lighter fill) |
| card-content | #ffffff | #000000 | 16px | 16px | 24px |  | the canonical content card |
| card-elevated | #ffffff | #000000 | 16px | 16px | 24px |  | the content card with Level 1 subtle drop |
| card-soft-tinted | #efefef | #000000 | 16px | 16px | 24px |  | the gray-tinted card used as a sub-region inside the page (e.g.… |
| promo-card-illustrated | #ffffff | #000000 | 24px | 16px | 24px |  | the 2-column promo card with illustration on one side and copy on the… |
| promo-card-on-dark | #000000 | #ffffff | 24px | 16px | 24px |  | the polarity-flipped promo card in black |
| request-form-card | #ffffff | #000000 | 16px | 16px | 16px |  | the hero ride-request form chrome |
| request-form-input-row | #efefef | #000000 | 16px | 0px | 16px |  | the per-field row inside the request-form card |
| category-button | #efefef | #000000 | 14px | 999px | 8px 16px |  | the horizontal-scroll category row ("Reserve / Rentals / Teens /… |
| faq-row | #ffffff | #000000 | 16px |  | 16px 0 |  | the FAQ accordion item |
| app-download-pill | #000000 | #ffffff | 16px | 999px | 12px 20px |  | the "Download the Rider app" / "Download the Driver app" pill |
| hero-band-light | #ffffff | #000000 | 52px |  | 32px |  | the white hero with the ride-request card |
| hero-band-dark | #000000 | #ffffff | 52px |  | 32px |  | the rare black hero (used on Uber Eats and Drive landing) |
| showcase-image-card | #000000 | #ffffff | 52px | 16px | 32px |  | the giant "GO•GET 2026" annual showcase card |
| link-blue |  | #0000ee | 16px |  |  |  | the system-default browser-blue link inside legal / footer fine print |
| link-on-dark |  | #ffffff | 16px |  |  |  | the white link inside dark bands |
| link-mute |  | #4b4b4b | 16px |  |  |  | the muted gray link inside footer columns |
| link-mute-soft |  | #afafaf | 16px |  |  |  | the lightest gray link, used for low-priority secondary text on dark… |
| icon-button-circular | #efefef | #000000 |  | 9999px |  |  | the round icon container used in the nav and inside the ride-request… |
| footer | #000000 | #ffffff | 14px |  | 32px |  | the deep-black footer band |
| ex-pricing-tier | #efefef | #000000 |  | 16px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 16px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #efefef |  |  | 0px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 16px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 8px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #efefef |  |  | 16px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 16px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #efefef |  |  | 16px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 16px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #000000 for every primary CTA pill
- Use 999px 999 px on every interactive element (buttons, chips, app pills)
- Render cards in 16px 16 px
- Set every headline in {typography.display-*} weight 700 in sentence-case
- Use polarity-flipped black promo bands mid-page to break up white-on-white rhythm
- Anchor every promo card with a 4:3 editorial illustration; never use generic stock imagery

## 禁止

- Don't introduce a second brand accent colour (orange, blue, green)
- Don't render the primary CTA as a 16px rectangle except inside the larger ride-request flow…
- Don't use all-caps display headlines
- Don't drop a soft drop-shadow on every card
- Don't reduce the brand to its illustration system alone
- Don't tighten or loosen letter-spacing on the display face
- Don't use 9999px 9999 px for square cards

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 600px | Nav collapses to hamburger; promo cards stack; ride-request form becomes full-width. |
| Mobile-Large | 600–767px | Same as Mobile; chip rows enable horizontal scroll. |
| Tablet | 768–1119px | 2-up promo grid at upper widths; nav stays horizontal until ≥ 1120 px. |
| Desktop | 1120–1135px | Full nav row visible; promo cards 2-up. |
| Desktop-Large | ≥ 1136px | Container caps at ~1200 px; bands stay edge-to-edge while content centres. |

## 其他参数

- The pill button-primary renders at ~44 px tall (10 px vertical padding + 24 px label line-height)
