---
version: alpha
name: Vodafone-Inspired-design-analysis
description: "电信连接风：浅色界面，画布 #ffffff，主色 #e60000，正文色 #25282b，标题字体 Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif。"

colors:
  primary: "#e60000"
  on-primary: "#ffffff"
  ink: "#25282b"
  body: "#7e7e7e"
  mute: "#bebebe"
  canvas: "#ffffff"
  canvas-soft: "#f2f2f2"
  on-dark: "#ffffff"

typography:
  display-hero:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 144px
    fontWeight: 800
    lineHeight: 114px
    letterSpacing: -1px
  display-xxl:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 126px
    fontWeight: 800
    lineHeight: 113px
    letterSpacing: -1px
  display-xl:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 90px
    fontWeight: 800
    lineHeight: 84px
  display-lg:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 48px
    fontWeight: 300
    lineHeight: 52px
  display-md:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 40px
    fontWeight: 300
    lineHeight: 44px
  display-sm:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
  display-xs:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 24px
    fontWeight: 700
    lineHeight: 24px
  eyebrow-uppercase:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 800
    lineHeight: 24px
  body-lg:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 22px
    fontWeight: 400
    lineHeight: 24px
  body-md:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
  body-md-strong:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
  body-sm:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 20px
  body-sm-strong:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
  caption:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 16px
  caption-strong:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 700
    lineHeight: 21px
  caption-uppercase:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5691px
  button-md:
    fontFamily: Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px

rounded:
  none: 0px
  xs: 1px
  sm: 6px
  card: 6px
  pill-md: 32px
  pill-lg: 60px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px

components:
  nav-bar:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.lg} {spacing.3xl}"
  nav-link:
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    borderColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill-lg}"
    padding: "{spacing.md} {spacing.2xl}"
  button-outline-red:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    borderColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill-lg}"
    padding: "{spacing.md} {spacing.2xl}"
  button-outline-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill-lg}"
    padding: "{spacing.md} {spacing.2xl}"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.canvas}"
    rounded: "{rounded.full}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  badge-chip:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-strong}"
    rounded: "{rounded.pill-md}"
    padding: "{spacing.xs} {spacing.md}"
  card-content:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  card-hero:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  hero-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-hero}"
    padding: "{spacing.3xl} {spacing.3xl}"
  hero-band-red:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-xl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  content-band-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    padding: "{spacing.3xl} {spacing.3xl}"
  speechmark-logo-orb:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
  divider-on-dark:
    borderColor: "{colors.on-dark}"
  footer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.3xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default tier card. Mirrors card-content chrome with canvas-soft surface and a hairline border."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.mute}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to ink with white text and white pill CTA inside."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "Tariff-tier picker — repurposed as the brand's plan selector with badge-chip chips inside the frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — line items per tariff add-on, light hairline dividers."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
    item-divider: "{colors.mute}"
  ex-app-shell-row:
    description: "Sidebar nav row. Active state uses brand primary as a left-edge indicator bar."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "Default data-table cell chrome. Header uses caption-uppercase mono-style eyebrow; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption-uppercase}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.mute}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Mirrors card-content chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as card-content; brand uses scrim, not card shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame on canvas-soft with generous interior padding."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.card}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — card-content shape with caption-strong body."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 电信连接风 · Vodafone-Inspired-design-analysis

**定位**：A single primary CTA color #e60000；Massive uppercase display weight 800 is the；The speechmark-logo-orb

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e60000 | single brand accent |
| on-primary | #ffffff | primary 上的文字 |
| ink | #25282b | used as the dark hero band, the nav background, and the footer… |
| body | #7e7e7e | Secondary body text on light surfaces |
| mute | #bebebe | placeholder text, low-key footer links |
| canvas | #ffffff | default light content background |
| canvas-soft | #f2f2f2 | near-white tint used as the badge-chip background |
| on-dark | #ffffff | All text on #25282b surfaces (hero, footer, nav) |

## 字体

字体族：Vodafone, Vodafone Rg, Helvetica Neue, Arial, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-hero | 144px | 800 | 114px | -1px | The hero stencil ("STAY CONNECTED") — uppercase, ultra-tight tracking, brand's signature size. |
| display-xxl | 126px | 800 | 113px | -1px | Slightly smaller hero variant. |
| display-xl | 90px | 800 | 84px |  | Mid-hero scale. |
| display-lg | 48px | 300 | 52px |  | Section-headline sub-display in the lighter weight. |
| display-md | 40px | 300 | 44px |  | Sub-section displays. |
| display-sm | 32px | 700 | 40px |  | Card headings, story-card titles. |
| display-xs | 24px | 700 | 24px |  | Inline display micro-headings. |
| eyebrow-uppercase | 16px | 800 | 24px |  | Uppercase eyebrow tags above section headlines. |
| body-lg | 22px | 400 | 24px |  | Lead body paragraphs. |
| body-md | 18px | 400 | 28px |  | Default paragraph body. |
| body-md-strong | 18px | 600 | 28px |  | Bolded inline body. |
| body-sm | 16px | 400 | 20px |  | Secondary body. |
| body-sm-strong | 16px | 700 | 22px |  | Bolded short body. |
| caption | 14px | 400 | 16px |  | Captions, fine print. |
| caption-strong | 14px | 700 | 21px |  | Bold captions, badge labels. |
| caption-uppercase | 12px | 600 | 16px | 0.5691px | Uppercase metadata, footer eyebrows. |
| button-md | 18px | 400 | 28px |  | Default button label. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 32px

- Base unit: 4 px (mostly multiples of 4; a few 5/7 px appear inside icon-padding compensation).
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 20px 20 px · 24px 24 px · 32px 32 px.
- Section padding: hero bands and content bands use 32px 32 px gutters; vertical spacing inside hero is fluid (fill-the-band).
- Card interior padding: story cards use 16px 16 px around image + headline.
- Inline gap: button rows and chip rows use 12px 12 px between siblings.
- Marketing content uses a wide container (effectively edge-to-edge with 32px gutters on desktop, shrinking on mobile).
- Story-card grids: 2-up at desktop, 1-up at mobile.
- Story-card grid: 2-up → 1-up at the breakpoint above.
- Speechmark logo orb: stays at consistent size relative to surrounding content; never shrinks below ~48 px.
- Hero photography: full-bleed 16:9 or 4:3 portraits at desktop; tighter crops at mobile.
- Story-card thumbnails: 16:9 landscape inside 6px 6 px chrome.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed hero bands, footer, banner strips. |
| xs | 1px | Tightest inline indicator (rarely used). |
| sm | 6px | The brand's canonical content radius — applied to images and inputs. |
| card | 6px | Card chrome and image frames (alias for sm). |
| pill-md | 32px | Badge / chip pills. |
| pill-lg | 60px | The brand's signature CTA pill — every primary and secondary button. |
| full | 9999px | Circular icon containers (e.g., video play/pause). |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default for most cards and panels — surface contrast does the elevation work. |
| Level 1 — Hairline | 1 px solid `#25282b` border. | Form inputs, the `divider-on-dark` between footer columns. |
| Level 2 — Border on Dark | 1 px solid `#ffffff` border on `#25282b` surfaces. | Outline buttons sitting on the dark hero band. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #25282b | #ffffff | 16px |  | 16px 32px |  | the dark top nav, fixed to the page top |
| nav-link |  | #ffffff | 16px |  |  |  | the link items inside `nav-bar` |
| button-primary | #e60000 | #ffffff | 18px | 60px | 12px 24px |  | the red pill CTA, brand's primary conversion target |
| button-outline-red | #ffffff | #e60000 | 18px | 60px | 12px 24px |  | the secondary pill, red-text-on-white with red border |
| button-outline-dark | #ffffff | #25282b | 18px | 60px | 12px 24px |  | the tertiary pill, ink-text-on-white with ink border |
| button-icon-circular | #ffffff | #25282b |  | 9999px |  |  | the round white icon button (video play / pause / chevron) |
| text-input | #ffffff | #25282b | 16px | 6px | 12px 16px |  | the canonical text input |
| badge-chip | #f2f2f2 | #25282b | 14px | 32px | 4px 12px |  | the inline metadata pill used for category tags inside story cards |
| card-content | #ffffff | #25282b | 18px | 6px | 16px |  | the default story-card chrome |
| card-hero | #ffffff | #25282b | 32px | 6px | 16px |  | the slightly larger card variant used as the lead story |
| hero-band-dark | #25282b | #ffffff | 144px |  | 32px |  | the dark navy/ink hero band hosting the massive display headline |
| hero-band-red | #e60000 | #ffffff | 90px |  | 32px |  | the rare full-bleed red hero used on signature campaigns |
| content-band-light | #ffffff | #25282b | 40px |  | 32px |  | the white content band that follows every hero |
| speechmark-logo-orb | #e60000 | #ffffff |  | 6px |  |  | the red square hosting Vodafone's quotation-mark icon |
| divider-on-dark |  |  |  |  |  |  | the 1 px hairline used between sections / columns on dark surfaces |
| footer | #25282b | #ffffff | 16px |  | 32px |  | the dark footer band |
| ex-pricing-tier | #f2f2f2 | #25282b |  | 6px | 16px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #25282b | #ffffff |  | 6px | 16px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #f2f2f2 |  |  | 6px | 16px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 6px | 16px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 6px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #f2f2f2 |  |  | 6px | 16px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 6px | 16px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #f2f2f2 |  |  | 6px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 16px | 6px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #e60000 Vodafone Red for primary CTAs and the speechmark-logo-orb
- Set hero headlines in 144px weight 800 UPPERCASE with tight -1px tracking
- Use 60px 60 px on every interactive pill
- Cycle page surfaces in #25282b dark hero → #ffffff light content → #25282b footer
- Pair editorial portrait photography with the massive display headline overlay
- Render the speechmark logo orb at consistent size relative to surrounding content

## 禁止

- Don't introduce a second accent colour
- Don't render headlines in sentence case at hero scale
- Don't render the primary CTA as a square rectangle
- Don't drop a soft drop-shadow on cards
- Don't substitute the speechmark logo orb with a wordmark or a different shape
- Don't pair the weight 800 display face with letter-spacing 0 at 144 px

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 600px | Hero display scales down to ~64 px; story-card grid drops to 1-up; nav collapses to hamburger. |
| Tablet | 600–1023px | Story-card grid 2-up; display headlines drop to 90 – 110 px. |
| Desktop | 1024–1399px | Full display headline at 126 – 144 px; 2-up story grid. |
| Ultra-wide | ≥ 1400px | Container caps at ~1400 px; bands stay edge-to-edge in colour. |

## 其他参数

- | 12px | 12px | 600 | 16px | 0.57px | Uppercase metadata, footer eyebrows.
- 1 px solid #ffffff (often at 25 % opacity at the component level).
